# Dictamen final — `atomic-normative-traceability`

- **Repositorio:** `C:\Users\Work\orca\workspaces\sigma-system-specs\coney`
- **Rama:** `docs/spec-atomic-normative-traceability`
- **Superficie auditada:** `git diff --cached` — 7 archivos nuevos, 226 inserciones, 0 eliminadas, exclusivamente bajo `openspec/changes/atomic-normative-traceability/`
- **Informes previos:** `spec-big-pickle-review.md` (19 hallazgos) → `spec-big-pickle-delta.md` (8 residuales)
- **Modo:** estrictamente solo lectura sobre el repositorio; único archivo de salida: este dictamen
- **Fecha:** 2026-12-28

## Veredicto

**APROBADO**

| Severidad | Conteo |
| :--- | ---: |
| P0 | 0 |
| P1 | 0 |
| P2 | 0 |
| P3 | 0 |
| **Total** | **0** |

### Validación OpenSpec (ejecutada en solo lectura)

Comando: `C:\Users\Work\AppData\Local\pnpm\bin\openspec.CMD validate --all --strict --no-interactive`

```text
✓ change/atomic-normative-traceability
✓ change/sigma-core-specifications
Totals: 2 passed, 0 failed (2 items)
```

### Límites de `AGENTS.md` y elegibilidad del PR de especificación

| Criterio | Resultado |
| :--- | :--- |
| `<= 400` líneas lógicas | **Conforme** — 226 inserciones en 7 archivos |
| Alcance exclusivo de `openspec/changes/atomic-normative-traceability/` | **Conforme** — sin `src/`, `AGENTS.md`, `lefthook.yml`, `.github/`, `SECURITY.md` ni `.gitleaks.*` |
| Cero secretos, tokens, PII reales o archivos de entorno | **Conforme** — sin coincidencias reales (la única aparición de `secret` corresponde a la palabra «secretos» en `proposal.md:40` y `design.md:31`) |
| Contrato `openspec/config.yaml` | **Conforme** — encabezados, `MUST`/`GIVEN`/`WHEN`/`THEN`, casos de error y autorización, Non-Goals, plan de reversión, áreas sensibles e impacto ADR/arquitectura/threat-model |
| Coherencia con `sigma-core-specifications` y realidad física | **Conforme** — verificado contra `canonical/*`, `docs/normativa/*`, `audit/schemas/*.v1.schema.json` y `verification/validators/*.py` |
| Estado previo a `tasks.md` 1.1–3.3 | **Conforme** — ninguna tarea implementada; el PR contiene solo el delta de especificación |

---

## Verificación de cierre de los 8 hallazgos de `spec-big-pickle-delta.md`

| ID previo | Sev. | Estado | Evidencia de cierre |
| :--- | :--- | :--- | :--- |
| P0-01 | P0 | **Cerrado** | `design.md` D4 (l. 24), `atomic-normative-matrix/spec.md` l. 32 y `bidirectional-canonical-anchoring/spec.md` l. 31 fijan `<tabla>` y `<tabla>.<columna>` sin calificar, con el esquema PostgreSQL derivado de `0008_roles_and_schemas.sql` solo para SQL posterior. Verificado físicamente: `104` `Table <nombre>` sin calificar en `canonical/schema.dbml` (`0` calificados), `104` `CREATE TABLE <nombre>` sin calificar en `canonical/migrations/*.sql` (`0` calificados), `4` `SET SCHEMA sigma_*` en `0008_roles_and_schemas.sql`, y `_parse_dbml` en `check_referential_integrity.py:60` reconoce `\w+`. |
| P1-01 | P1 | **Cerrado** | `bidirectional-canonical-anchoring/spec.md` Req. 1 (l. 10) elimina «conservando intactos validadores» y declara «conservando las compuertas vigentes de `check_rbac.py` y `check_efsm.py` más la línea base (`33` roles humanos, `9` agentes y `188` permisos) mediante la extensión controlada de `rbac.v1.schema.json`», coherente con el Escenario l. 15 y `design.md` D4. |
| P1-02 | P1 | **Cerrado** | `design.md` D3 (l. 17-23) y `atomic-normative-matrix/spec.md` Req. 1 (l. 10, 16) establecen una tabla **ordenada** de precedencia de 6 ramas sobre entradas verificables (`scope_classification`, `validity_status`, `decisions[].conflicting_rules[]`/`institutional_decision_id`, `external_law_refs[]`, `artifacts = []` o `>= 1` artefacto) con `rationale` revisado por `RI` en la rama 6. Las ramas son mutuamente excluyentes y exhaustivas para los `276` `rule_id` activos. |
| P2-01 | P2 | **Cerrado** | `design.md` D3 rama 3 (l. 20), `atomic-normative-matrix/spec.md` l. 16/31 y `tasks.md` 1.2/2.1 declaran explícitamente el join inverso `decisions[].conflicting_rules[]` (además de `institutional_decision_id`) y exigen reciprocidad `rule_id ∈ conflicting_rules` para `BLOCKED_BY_DECISION`. |
| P2-02 | P2 | **Cerrado** | `design.md` «Impacto en ADR» (l. 30), `tasks.md` 3.3 y `proposal.md` Impact (l. 44) citan `docs/adr/ADR-0001.md:17` por línea, identifican la segunda viñeta de `## Consecuencias` y aclaran la instalación única de `ADR-0005` (`rbac.v1.schema.json`, `check_referential_integrity.py`, `rule-matrix.v1.schema.json`) antes del invariante para resoluciones posteriores. |
| P2-03 | P2 | **Cerrado** | `design.md` D2 (l. 16), `atomic-normative-matrix/spec.md` l. 33 y `tasks.md` 1.2 describen `rule-matrix.yaml` como «nodo agregador acíclico» con `edges['rule-matrix.yaml']` apuntando a las fuentes canónicas y ningún otro archivo de `canonical/` importándolo, coherente con la dirección de dependencias de `check_dag_no_cycles()`. |
| P3-01 | P3 | **Cerrado** | `tasks.md` 1.3, 2.1 y 2.2 usan `python -m verification.validators.<módulo>` para todas las invocaciones de validadores y generador, alineados con `qa-stage-1` de `.github/workflows/ci.yml`. |
| P3-02 | P3 | **Cerrado** | `design.md` Non-Goals (l. 11) aclara que no se sustituye el mecanismo `TRC-*` ni la revisión `RI-01`, ambos resincronizados tras anclar los `6` archivos, en coherencia con D1 (l. 15) y `tasks.md` 2.2. |

No se detectaron hallazgos nuevos tras contrastar el diff actualizado con `openspec/config.yaml`, `openspec/changes/sigma-core-specifications/`, `canonical/*`, `docs/normativa/*`, `audit/schemas/*.v1.schema.json` y `verification/validators/*.py`; tampoco se hallaron referencias residuales a los patrones corregidos (`<esquema>.<tabla>`, «conservando intactos validadores», «consecuencia tercera», «nodo sumidero», `0007_seed_data.sql`, `54 historias`).

## Nota de alcance para la implementación

La aprobación se refiere **únicamente al PR de especificación** previo a `tasks.md` 1.1–3.3. Durante la implementación posterior siguen vigentes las compuertas ya declaradas en el propio delta: aprobación humana explícita antes de editar `.github/workflows/ci.yml` (`AGENTS.md` regla 6), PRs acotados `<= 400` líneas, resincronización `TRC-001`–`TRC-007` con `RI-01`, y recertificación `CERT-SPEC v1.2.0`.

*Declaración de solo lectura: no se modificó, creó ni eliminó ningún archivo dentro de `C:\Users\Work\orca\workspaces\sigma-system-specs\coney`; único archivo escrito: este dictamen.*
