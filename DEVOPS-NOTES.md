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
  - Por pod: `requests: {cpu: 50m, memory: 32Mi}`, `limits: {cpu: 250m, memory: 128Mi}`.
  - Para 10 pods base (2 réplicas x 5 servicios): requests totales de `500m CPU / 320Mi RAM`, muy holgados para la capacidad de `worker-1` y `worker-2` y sin riesgo de exceder cuotas de namespace.
- **Probes calibrados:**
  - Todos los servicios: `readinessProbe` a `/readyz` (periodo 5s, timeout 2s) y `livenessProbe` a `/healthz` (periodo 10s).
  - `catalog`: `startupProbe` dedicado a `/readyz` con `failureThreshold: 12` y `periodSeconds: 5` (permite hasta 60s para warmup sin reinicios prematuros).
- **Despliegues Zero-Downtime:** `strategy: RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`), `terminationGracePeriodSeconds: 30`.
- **Alta Disponibilidad Multi-Nodo:**
  - `replicas: 2` en los 5 servicios.
  - `topologySpreadConstraints` con `maxSkew: 1` por `kubernetes.io/hostname` (`ScheduleAnyway`) para distribuir réplicas equitativamente entre `worker-1` y `worker-2`.
  - `PodDisruptionBudget` (`minAvailable: 1`) para cada uno de los 5 servicios (`storefront-pdb`, `catalog-pdb`, `cart-pdb`, `checkout-pdb`, `payments-mock-pdb`).
- **Autoescalado Horizontal:** `HorizontalPodAutoscaler` v2 para `storefront`, `catalog`, `cart` y `checkout` (`minReplicas: 2`, `maxReplicas: 4`, target 75% CPU).
- **Hardening de Contenedores:** `securityContext` con `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`.

## 4. Incidentes y Hallazgos bajo Tráfico
| ID | Servicio | Síntoma | Evidencia | Causa Raíz | Corrección (sin tocar código) | Verificación Post-Fix |
|---|---|---|---|---|---|---|
| INC-01 | `cart` | _(pendiente Fase 4)_ | | | | |
| INC-02 | `catalog` | _(pendiente Fase 4)_ | | | | |

## 5. Pruebas de Validación Final
- **Zero-downtime deploy:** _(pendiente Fase 5)_
- **Resiliencia ante pérdida de pod/nodo:** _(pendiente Fase 5)_
- **Escalado HPA:** _(pendiente Fase 5)_
