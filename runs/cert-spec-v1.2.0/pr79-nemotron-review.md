# PR #79 — Auditoría SOLO LECTURA del diff staged (Tarea 1.2)

**Repositorio:** `C:\Users\Work\orca\workspaces\sigma-system-specs\coney`
**Rama:** `feat/check-rule-matrix-validator`
**Entrada:** `git diff --cached` (solo lectura; ningún archivo del repositorio modificado, creado ni eliminado)
**Salida:** este único archivo (fuera del repositorio)
**Modelo configurado:** `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b`, effort=high

---

## Veredicto

**APROBADO** — elegible para commit y apertura de PR.

**Hallazgos:** `P0=0, P1=0, P2=0, P3=0`. No se detectó ningún hallazgo bloqueante ni incumplimiento de los requisitos auditados.

---

## 1. Alcance del diff staged

| Archivo | Estado | Líneas (diff stat) |
|---|---|---|
| `openspec/changes/atomic-normative-traceability/tasks.md` | Modificado | +1 / -1 |
| `verification/validators/check_rule_matrix.py` | Nuevo | 243 inserciones |
| `verification/validators/test_rule_matrix.py` | Nuevo | 152 inserciones |
| **Total** | | **396 inserciones / 1 eliminación** |

- Solo se marca `[x] 1.2` en `tasks.md` (antes `[ ] 1.2`); ningún otro ítem de `tasks.md` tocado.
- Cero cambios en `src/` ni en archivos protegidos (`AGENTS.md`, `lefthook.yml`, `.github/`, `.gitleaks.*`, `SECURITY.md`, `.agents/skills/`).
- `AGENTS.md` no está en el diff staged; tiene 48 líneas lógicas (<= 400 exigido).
- Scan de secretos/PII (patrones de clave, token, API key, DNI, pasaporte, etc.): **negativo** en los tres archivos staged. Los identificadores de prueba son sintéticos (`REG-RPA-ART-*`, `DEC-01`, `EXT-CRBV`, `ADR-0001`, `HU-ASC-01`).

---

## 2. Comprobaciones ejecutadas en modo solo lectura

| Comando | Resultado |
|---|---|
| `uv run ruff check verification/validators/check_rule_matrix.py verification/validators/test_rule_matrix.py` | `All checks passed!` (ruff 0.17.8, 0 hallazgos) |
| `uv run pytest -q verification/validators/test_rule_matrix.py` | `1 passed in 1.37s` (pytest 9.2.0) |

Ambas ejecutadas sin modificar el repositorio; los tests montan un mini-repo efímero en `tmp_path` y copian el esquema real `audit/schemas/rule-matrix.v1.schema.json` para validación (lectura únicamente).

---

## 3. `check_rule_matrix.py` — cobertura de requisitos (punto 1)

Todos los requisitos del punto 1 están implementados y verificados contra el código:

| Requisito | Estado | Evidencia en el código |
|---|---|---|
| DAG acíclico; `rule-matrix.yaml` como nodo agregador acíclico | ✓ | `validate_rule_matrix` invoca `check_dag_no_cycles(repo_root)` y envuelve `ReferentialIntegrityError`; `check_dag_no_cycles` ya registra `rule-matrix.yaml` apuntando a las 7 fuentes canónicas y rechaza ciclos `fsm -> openapi` |
| Esquema Draft 2020-12 `rule-matrix.v1` | ✓ | `validate_matrix_schema` carga `audit/schemas/rule-matrix.v1.schema.json` (`$schema` draft/2020-12, `$id` oficial, `additionalProperties: false`) y valida con `Draft202012Validator` + `FormatChecker` |
| Partición 1:1 dinámica contra `documents[]` activos (sin hardcodear 276) | ✓ | `active` y `cat_rules` se derivan de `documents[]` con `active: true`; `missing = set(cat_rules) - seen` falla si falta alguna regla activa; no aparece el literal `276` en el código |
| Precedencia ordenada de 6 ramas | ✓ | `_check_precedence`: (1) out-scopes/REPEALED → `OUT_OF_SPRINT0_SCOPE`; (2) `PARTIALLY_EXCLUDED_SENIORITY_ONLY` → `PARTIALLY_IMPLEMENTED_SENIORITY_ONLY`; (3) CLASS_3 → `BLOCKED_BY_DECISION`; (4) `EXTERNAL_LAW_BOUNDARY`; (5) `IMPLEMENTED` (>=1 artefacto); (6) `DECLARATIVE_NO_SOFTWARE_FLOW` (sin artefactos); `else` rechaza el resto |
| Join inverso `decisions[].conflicting_rules[]` para `CLASS_3_FLOW_BLOCKING` | ✓ | `_load_normative_context` construye `class3` tanto de `conflicting_rules[]` como de `institutional_decision_id` de decisiones `CLASS_3` con `blocking_gate_active`; rama 3 verifica `decision_refs` ⊆ `class3[rid]` (reciprocidad) y `decision_refs` ⊆ `decs` (existencia) |
| `amendment_note` en `PARTIALLY_AMENDED` | ✓ | `if validity == "PARTIALLY_AMENDED" and not entry.get("amendment_note"): raise` |
| Resolución de `<tabla>` / `<tabla>.<columna>` contra DBML y SQL | ✓ | `_check_entry_refs` exige presencia en `dbml_tables` **y** `sql_tables` para tablas; para columnas divide en `t, c = tc.split(".", 1)` y verifica `c` en ambos índices |
| Reciprocidad `DEC-*` y `EXT-*` (`law_id` / `cited_by_rules`) | ✓ | DEC: rama 3 (`class3`); EXT: `ext_cited = {law_id: set(cited_by_rules)}` y `rid in ext_cited[eid]` para cada `external_refs` |
| Simetría bidireccional en dominio Sprint 0 | ✓ | `_verify_inline_symmetry` construye pares inline (dbml `Note:`, stories, openapi `x-normative-refs`, fsm, rbac, ux-routes) y exige `m_pairs == i_pairs`, fallando con `Asimetría bidireccional` |
| Exclusión de Fase 2 (0 elementos `fase2` mapeados a `IN_SCOPE_S0`) | ✓ | `_check_entry_refs` rechaza tablas/columnas en `fase2_tables` y artefactos con `phase == "fase2"` / `x-phase == "fase2"` en reglas S0; `_check_inline` rechaza regla `IN_SCOPE_S0` citada desde elemento Fase 2 |
| Respaldo obligatorio `DEC-*` / `ADR-*` en `OPERATIONAL_EXTENSION` | ✓ | `_check_inline`: si `"OPERATIONAL_EXTENSION" in nrefs`, exige `DEC-*` en `known_decs` o `ADR-*` en `known_adrs`, y falla con `OPERATIONAL_EXTENSION sin DEC-* ni ADR-* válido` |

Nota de diseño (no defecto): la reciprocidad en rama 3 exige que **todos** los `decision_refs` declarados recursen en `class3[rid]` (interpretación estricta de `rule_id ∈ conflicting_rules`), más exigente que un simple ">= 1", y coherente con el esquema (`minItems: 1` para `BLOCKED_BY_DECISION`).

---

## 4. `test_rule_matrix.py` — cobertura de pruebas (punto 2)

| Caso | Resultado | Vector |
|---|---|---|
| Positivo completo | ✓ (`active_rules == 5`) | Mini-repo con 5 reglas activas, cubriendo `IMPLEMENTED`, `BLOCKED_BY_DECISION`, `EXTERNAL_LAW_BOUNDARY`, `PARTIALLY_IMPLEMENTED_SENIORITY_ONLY`, `OUT_OF_SPRINT0_SCOPE`; simetría inline verificada |
| Negativo 1 | ✓ (`Faltan`) | Regla huérfana (matriz omite una regla activa del catálogo) |
| Negativo 2 | ✓ (`rule-matrix.v1`) | `rule_id` duplicado (esquema `uniqueItems`) |
| Negativo 3 | ✓ (`columna`) | Columna inexistente `solicitud_ascenso.no` |
| Negativo 4 | ✓ (`reciprocidad`) | `DEC-*` sin reciprocidad CLASS_3 (`DEC-99`) |
| Negativo 5 | ✓ (`reciprocidad`) | `EXT-*` sin reciprocidad `cited_by_rules` (`EXT-NO`) |
| Negativo 6 | ✓ (`no admite`) | `OUT_OF_SPRINT0_SCOPE` asignado a regla `IN_SCOPE_S0` |
| Negativo 7 | ✓ (`Asimetría`) | Asimetría inline↔matriz (transición fsm ancla `OPERATIONAL_EXTENSION` sin par en matriz) |
| Negativo 8 | ✓ (`OPERATIONAL_EXTENSION`) | `OPERATIONAL_EXTENSION` sin `DEC-*` / `ADR-*` (ruta UX) |
| Negativo 9 | ✓ (`Fase 2`) | Fuga Fase 2: permiso `fase2` citando regla `IN_SCOPE_S0` |
| Negativo 10 | ✓ (`YAML 1.2`) | YAML con clave duplicada (`allow_duplicate_keys=False`) |
| Negativo 11 | ✓ (`DAG`) | Ciclo DAG (`fsm.yaml` referencia `rule-matrix.yaml`) |

Los 11 vectores negativos exigidos están cubiertos, más el caso positivo. El test arroja `RuleMatrixError` con los `match` esperados en cada vector.

---

## 5. `AGENTS.md` y reglas del PR (punto 4)

| Regla | Estado |
|---|---|
| `AGENTS.md` <= 400 líneas lógicas | ✓ (48 líneas; sin cambios en este PR) |
| Solo `[x] 1.2` marcado en `tasks.md` | ✓ (único cambio: `[ ]` → `[x]`) |
| Cero cambios en `src/` ni archivos protegidos | ✓ |
| Cero secretos/PII | ✓ (scan negativo) |
| PR acotado <= 400 líneas lógicas | ✓ (396 inserciones netas, excluyendo artefactos declarativos exentos) |
| Acompaña cambio funcional con pruebas | ✓ (`test_rule_matrix.py`: positivo + 11 negativos) |

---

## 6. Conclusión y elegibilidad

El PR implementa íntegramente la especificación de la Tarea 1.2 (`check_rule_matrix.py` + `test_rule_matrix.py` + avance de `tasks.md`), pasa lint (`ruff check`) y pruebas (`pytest`), respeta el contrato de solo lectura de esta auditoría, no toca `src/` ni archivos protegidos, y no contiene secretos ni PII.

**Veredicto final: APROBADO.**  
**Hallazgos: P0=0, P1=0, P2=0, P3=0.**  
**Elegible para commit y apertura de PR: SÍ.**

Observación no bloqueante (fuera del alcance de la Tarea 1.2): `canonical/rule-matrix.yaml` aún no existe (población atómica = Tarea 2.1, pendiente), por lo que una ejecución de `check_rule_matrix.py` sobre el repositorio real fallará hasta que se poblen las 276 reglas activas; esto no afecta la validez del presente PR.
