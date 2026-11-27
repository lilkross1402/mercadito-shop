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
- **Migraciones:** Job idempotente `catalog-migrate` antes de actualizar los Deployments.

## 3. Hardening de Producción (Kubernetes)
- **Requests/Limits y Cuotas:** _(pendiente Fase 3)_
- **Probes:** `/healthz`, `/readyz` y `startupProbe` en `catalog`.
- **Alta Disponibilidad:** Multi-réplica + `topologySpreadConstraints` entre `worker-1` y `worker-2` + `PodDisruptionBudget`.
- **Autoescalado:** `HorizontalPodAutoscaler` (v2).
- **Seguridad:** `securityContext` restrictivo (`runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`).

## 4. Incidentes y Hallazgos bajo Tráfico
| ID | Servicio | Síntoma | Evidencia | Causa Raíz | Corrección (sin tocar código) | Verificación Post-Fix |
|---|---|---|---|---|---|---|
| INC-01 | `cart` | _(pendiente)_ | | | | |
| INC-02 | `catalog` | _(pendiente)_ | | | | |

## 5. Pruebas de Validación Final
- **Zero-downtime deploy:** _(pendiente Fase 5)_
- **Resiliencia ante pérdida de pod/nodo:** _(pendiente Fase 5)_
- **Escalado HPA:** _(pendiente Fase 5)_
