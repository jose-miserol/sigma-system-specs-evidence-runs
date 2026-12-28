# Informe de Auditoría Quirúrgica Dual de Parámetros Duros y Autoridades

## 1. Alcance y familias independientes

- **Especificación:** `openspec/changes/atomic-normative-traceability/specs/hard-parameter-normative-verification/spec.md` (Tareas `3.1` y `3.2`).
- **Familia A (solo lectura, contexto aislado):** `NVIDIA Nemotron 3.5 Super` (`nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b`, `effort=high`, tarea `task_d8de298c4288`).
- **Familia B (solo lectura, contexto aislado):** `Google Gemini Helium` (`Gemini Helium (Medium)`, subagente `5b1f2efa`).
- **Fuentes contrastadas:** `196` unidades `IN_SCOPE_S0` con cifras/plazos/autoridades de `docs/normativa/rule-catalog.yaml` (con páginas PNG en `docs/normativa/images/`), `canonical/migrations/0012_completeness_schema_and_seeds.sql`, `0013_hard_parameters_corrections.sql`, `0007_comments.sql`, `canonical/fsm.yaml`, `canonical/rbac.yaml`, `canonical/stories.yaml`, `canonical/openapi.yaml` y `docs/normativa/institutional-decisions.yaml`.

## 2. Resultado consolidado y convergencia entre familias

Ambas familias convergieron al `100 %` en las discrepancias de semillas SQL y restricciones `CHECK`, confirmaron `0` discrepancias en la correspondencia de los `9` órganos firmantes en `canonical/rbac.yaml`, y Familia B detectó además el corrimiento de numeración en `normative_refs` de `canonical/fsm.yaml`. Todas las discrepancias quedaron registradas y cerradas con recusación en `audit/findings-ledger.yaml`:

| Hallazgo | Severidad | Confirmado por | Descripción exacta | Remediación verificada (`PR#82`) |
| :--- | :--- | :--- | :--- | :--- |
| `FND-2026-0060` | `P1_HIGH` | Familia A + Familia B | `PLAZO_ICO_APERTURA` (`15 DIAS_HABILES`) citaba `'ICO Norma 8'`, pero `REG-ICO-NOR-008` no fija plazo. | `0013_hard_parameters_corrections.sql` (`ON CONFLICT DO UPDATE`) → `'DEC-11 (extensión operativa; sin plazo en ICO/RCO)'` + `03_hard_parameters_seeds.sql` (`pgTAP`). |
| `FND-2026-0061` | `P1_HIGH` | Familia A + Familia B | `PLAZO_RCO_DEFENSA` (`1 MESES`) citaba `'RCO Art. 26'` (casos no previstos) en lugar de `'RPA Art. 41'`. | `0013_hard_parameters_corrections.sql` (`ON CONFLICT DO UPDATE`) → `'RPA Art. 41'` + `03_hard_parameters_seeds.sql` (`pgTAP`). |
| `FND-2026-0062` | `P1_HIGH` | Familia B | Corrimiento de `normative_refs` en `ASC-T06..T37`, `CONV-T10/T12` e `INSC-T05..T17` frente a `RPA 2022` y `RCO 2006`. | Realineación 1:1 en `canonical/fsm.yaml`, `canonical/rule-matrix.yaml`, `canonical/traceability.yaml` y `docs/generated/` (`check_rule_matrix` `276/276` bidireccional en verde). |
| `FND-2026-0063` | `P2_MEDIUM` | Familia A + Familia B | Comentario de `ck_eval_det_horas_carga_40` atribuido a `RPA Art. 15` en vez de `RPA Art. 12` Párrafo Tercero (tope `40 h` combinadas en TC; prohibición externa en DE por Art. 11). | `COMMENT ON CONSTRAINT` en `0013_hard_parameters_corrections.sql` y precisión en `audit/hard-parameters-expected.yaml`. |

## 3. Verificación determinista continua

El catálogo estructurado `audit/hard-parameters-expected.yaml` (`18` parámetros duros con `rule_id`, `expected_value`, `unit`, `authority_role`, `source_page` PNG y `verbatim_quote`) queda verificado en CI por `verification/validators/test_hard_parameters.py` junto con `verification/pgtap/03_hard_parameters_seeds.sql` (`10/10` aserciones PG15 sobre datos precargados de `0012` actualizados por `0013`). Las trazas de ambas familias se promueven en el repositorio externo de evidencias bajo el tag firmado `cert-spec-v1.2.0`.
