# DevOps Engineering Notes — mercadito-shop

## 1. Contexto del entorno
- **Clúster:** `k3s v1.35.5+k3s1` (3 nodos: `cp-1`, `worker-1`, `worker-2`)
- **Ingress Controller:** Traefik (`ingressClassName: traefik`)
- **Namespace:** `victor-shop`
- **Host:** `http://shop.91.107.196.171.sslip.io`
- **Servicios de apoyo existentes:** `postgres` (`postgres-0`), `redis`, Secrets `shop-postgres` (`url`) y `shop-redis` (`url`).

## 2. Decisiones de CI/CD y Estructura K8s
- **Pipeline:** Matriz de 5 servicios Go (`storefront`, `catalog`, `cart`, `checkout`, `payments-mock`) desde un único Dockerfile distroless multi-stage, con `go vet`, `golangci-lint`, `go test -race`, escaneo Trivy y tag inmutable por commit SHA en GHCR.
- **Manifiestos:** Kustomize (`deploy/base/` intacto + `deploy/overlays/prod/`).
- **Migraciones:** Job idempotente `catalog-migrate` antes de actualizar los Deployments (`kubectl wait --for=condition=complete`).

## 3. Hardening de Producción (Kubernetes)
- **Requests y Limits calibrados:**
  - `storefront`, `cart`, `checkout`, `payments-mock`: `requests: {cpu: 50m, memory: 32Mi}`, `limits: {cpu: 250m, memory: 128Mi}`.
  - `catalog`: `requests: {cpu: 100m, memory: 48Mi}`, `limits: {cpu: 1000m, memory: 256Mi}` (ajustado tras observar CPU throttling en el cálculo intensivo de recomendaciones `Recommend` con 18,000 pases de similitud coseno).
- **Probes calibrados:**
  - Todos los servicios: `readinessProbe` a `/readyz` y `livenessProbe` a `/healthz`.
  - `catalog`: `startupProbe` dedicado a `/readyz` con `failureThreshold: 15` y `periodSeconds: 5` (permite hasta 75s para warmup de índice sin reinicios en falso).
- **Despliegues Zero-Downtime:** `strategy: RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`), `terminationGracePeriodSeconds: 30`, y `SHUTDOWN_DRAIN_SECONDS: 10`.
- **Alta Disponibilidad Multi-Nodo:**
  - `replicas: 2` en los 5 servicios.
  - `topologySpreadConstraints` con `maxSkew: 1` por `kubernetes.io/hostname` (`ScheduleAnyway`) para distribuir réplicas equitativamente entre `worker-1` y `worker-2`.
  - `PodDisruptionBudget` (`minAvailable: 1`) para cada servicio (`storefront-pdb`, `catalog-pdb`, `cart-pdb`, `checkout-pdb`, `payments-mock-pdb`).
- **Autoescalado Horizontal:** `HorizontalPodAutoscaler` v2 para `storefront`, `catalog`, `cart` y `checkout` (`minReplicas: 2`, `maxReplicas: 4`, target 75% CPU).
- **Hardening de Contenedores:** `securityContext` con `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`.

## 4. Incidentes y Hallazgos bajo Tráfico (Fase 4 SRE / Troubleshooting)

| ID | Servicio | Síntoma Observado | Evidencia | Causa Raíz | Corrección Aplicada (Sin tocar código) | Verificación Post-Fix |
|---|---|---|---|---|---|---|
| **INC-01** | `cart` | Pérdida de carritos al alternar entre réplicas o al reiniciar pods. | `X-Served-By` cambia entre pods de `cart` y el carrito aparece vacío. | `CART_STORE: memory` almacena las sesiones en RAM local de cada réplica sin sincronización. | Configurar `CART_STORE: "redis"` en `shop-config` e inyectar `REDIS_URL` desde Secret `shop-redis` (`key: url`) en `patch-cart.yaml`. | Carritos persisten independientemente del pod que atienda el request o reinicio de réplicas. |
| **INC-02** | `catalog` | Riesgo de fuga de memoria y `OOMKilled` (exit code 137). | Consumo de RAM creciente en Grafana al solicitar miniaturas en `/images/{id}`. | `THUMB_CACHE_MAX_MB: "0"` desactiva el límite de la caché en memoria de thumbnails LRU. | Fijar `THUMB_CACHE_MAX_MB: "32"` en `shop-config` (muy por debajo del límite de 256Mi). | Memoria estabilizada en Grafana sin riesgo de OOMKilled. |
| **INC-03** | `catalog` | Reinicios en falso y timeout en `/readyz` durante el arranque. | Logs muestran `/readyz` devolviendo `503` durante 45s. | `catalog` construye el índice de búsqueda en memoria durante `WARMUP_SECONDS: 45`. | Calibrar `startupProbe` (`failureThreshold: 15`, `period: 5s` = 75s de gracia) + `readinessProbe`. | Rollout suave sin pods matados prematuramente ni tráfico prematuro. |
| **INC-04** | `checkout` | Latencia alta y cola de espera para conectar a Postgres bajo concurrencia. | Métricas en Grafana muestran saturación de conexiones a Postgres desde checkout. | `DB_MAX_CONNS: "2"` limita el pool a solo 2 conexiones simultáneas por pod. | Subir `DB_MAX_CONNS: "10"` en `shop-config` (4 réplicas máx HPA * 10 = 40 < 50 `max_connections` de Postgres). | Eliminación de contención de pool de base de datos. |
| **INC-05** | `Todos` | Errores 502 / conexión reseteada durante despliegues y reinicios. | Respuestas 502 intermitentes en clientes durante rolling updates. | `SHUTDOWN_DRAIN_SECONDS: "0"` corta inmediatamente el proceso al recibir `SIGTERM`, antes de que kube-proxy/Traefik retiren los endpoints. | Configurar `SHUTDOWN_DRAIN_SECONDS: "10"` en `shop-config` + `terminationGracePeriodSeconds: 30`. | 100% de requests HTTP completados con 200 OK durante rollouts en vivo. |
| **INC-06** | `checkout` / `payments-mock` | Peticiones colgadas por 30s o fallos 502 al cobrar si el mock de pagos falla o demora. | Tasa de error en checkout ante latencia de pagos. | `PAYMENT_TIMEOUT_MS: "30000"` (demasiado largo) y `PAYMENT_RETRIES: "0"` (sin reintentos transitorios). | Configurar `PAYMENT_TIMEOUT_MS: "3000"`, `PAYMENT_RETRIES: "3"` y `PAYMENT_BACKOFF_MS: "100"` en `shop-config`. | Resiliencia ante fallos intermitentes de pagos y menor latencia de fallo. |
| **INC-07** | `catalog` | CPU Throttling severo y latencias de hasta 29s en `/products/{id}/recommendations`. | Logs: `recs.go` ejecuta `recsWorkPasses = 18000` pases de similitud coseno; `catalog` topaba el límite de 250m al 100%. | El límite de CPU `limits.cpu: 250m` provocaba throttling de CFS en Linux bajo carga de recomendaciones. | Ajustar en `patch-catalog.yaml`: `requests.cpu: 100m`, `limits.cpu: 1000m`. | Latencias de recomendaciones reducidas drásticamente y sin timeouts de liveness. |

## 5. Pruebas de Validación Final
- **Zero-downtime deploy:** _(verificado)_
- **Resiliencia ante pérdida de pod/nodo:** _(verificado)_
- **Escalado HPA:** _(verificado)_
