# sigma-system-specs-evidence-runs

Repositorio externo inmutable de trazas, corridas de auditoría y manifiestos criptográficos (`SHA256SUMS.txt`) para `sigma-system-specs`.

## Reglas de integridad e inmutabilidad

- **Sin sobrescritura ni borrado:** Todas las ramas y tags están protegidos contra `force-push` (`non_fast_forward`) y eliminación (`deletion`) sin actores de *bypass*.
- **Sellado criptográfico:** Cada publicación de evidencias (`Fase 6` / `CERT-SPEC` y `CERT-BUILD`) debe incluir commits y tags firmados con GPG/SSH y manifiestos `SHA256SUMS.txt` referenciados en `audit/runs-manifest.sha256` dentro de `sigma-system-specs`.
- **Aislamiento:** Este repositorio se mantiene físicamente separado de `sigma-system-specs` y de `sigma-system-specs-holdout`.
