# Informe de auditoría SOLO LECTURA — PR #81 (Tareas 2.2 y 1.3)

**Repositorio:** `C:\Users\Work\orca\workspaces\sigma-system-specs\coney`
**Rama:** `feat/bidirectional-canonical-anchoring-and-ci`
**Ámbito auditado:** `git diff --cached` (staged): 13 archivos, +6529 / −2523 líneas
**Modo de trabajo:** SOLO LECTURA absoluta. No se modificó, creó ni eliminó ningún archivo dentro del repositorio.
**Archivo de salida único permitido:** `C:\Users\Work\Desktop\sigma-system-specs\.docs\orchestration\runs\atomic-traceability\pr81-nemotron-review.md`
**Contratos contrastados:** `openspec/changes/atomic-normative-traceability/{design.md,tasks.md,specs/bidirectional-canonical-anchoring/spec.md}` y `AGENTS.md` del proyecto.
**Entorno de ejecución:** `.venv\Scripts\python.exe` (Python 3.13.14). `node`/`npx` no disponibles en este entorno.

---

## 1. Ejecución de validadores (resultados reales)

| Validador | Comando | Resultado real |
|---|---|---|
| `check_rbac.py` | `.venv\Scripts\python.exe -X utf8 -m verification.validators.check_rbac` | `[OK] canonical/rbac.yaml cumple rbac.v1` |
| `check_rule_matrix.py` | `.venv\Scripts\python.exe -X utf8 -m verification.validators.check_rule_matrix` | `[OK] rule-matrix (276 reglas, inline=True)` |
| `check_efsm.py` | `.venv\Scripts\python.exe -X utf8 -m verification.validators.check_efsm` | `[OK] canonical/fsm.yaml verificado (EFSM + MECE + 0 ciclos trampa): {'ASC': 37, 'CONV': 15, 'INSC': 25}` |
| `check_referential_integrity.py` | `.venv\Scripts\python.exe -X utf8 -m verification.validators.check_referential_integrity` | `OK: integridad referencial, paridad DBML-DDL PG15 y DAG sin ciclos verificados` |
| `check_citations.py` | `... check_citations --require-coverage` | `[OK] canonical/traceability.yaml y docs/generated/ verificados: {'links': 7, 'suspects': [], 'exempt_targets': 0}` |
| `generate_docs.py` | `... generate_docs --check` | `[OK] docs/generated/ coincide bit a bit con generate_docs.py` |
| `pytest` (9 archivos del CI) | `.venv\Scripts\python.exe -m pytest -q test_qa_stage1.py test_efsm.py test_rbac.py test_rule_matrix.py test_citations.py test_generate_docs.py test_schemas.py test_schema_invariants.py test_referential_integrity.py` | `104 passed in 21.77s` |
| Redocly CLI | `redocly` | **No ejecutable localmente** (no hay Node.js/npx en el entorno). Requisito "0 errores / 0 advertencias" pendiente de verificación en CI. |

---

## 2. Resultado por requisito del PR

### 2.1 `verification/validators/rbac.v1.schema.json` + `test_rbac.py`
**CUMPLE.**

- Esquema: `permission` incorpora las propiedades opcionales `normative_refs` (patrón `^(REG-[A-Z0-9-]+\|OPERATIONAL_EXTENSION)$`), `decision_refs` (`^DEC-[0-9]{2,4}$`) y `adr_refs` (`^ADR-[0-9]{4}$`), todas con `uniqueItems: true`, y se conserva `additionalProperties: false` en `permission` y en todo el esquema (líneas 88–123 del archivo staged).
- `test_rbac.py`: incorpora `test_esquema_permite_anclajes_y_rechaza_claves_arbitrarias_en_permiso` (añade `normative_refs`/`decision_refs`/`adr_refs` válidos y rechaza `clave_arbitraria` con `RbacError`).
- Línea base verificada en `canonical/rbac.yaml` staged: **33 roles** (todos `type: human`), **9 agentes**, **188 permisos** totales; de ellos **135 activos en sprint0** y 53 bloqueados en fase2. Baseline `33/9/188` confirmada.

### 2.2 Anclaje bidireccional en los 6 archivos de `canonical/`
**CUMPLE (salvo Redocly no ejecutable localmente).**

- `canonical/schema.dbml`: 104 tablas; 659 anclajes `[REG-*]` en bloques `Note:`; 12 tablas con `[OPERATIONAL_EXTENSION]`, **todas** con respaldo `ADR-*` en la misma nota (`evento_tramite`/`auditoria_cambio`/`transicion_estado_permitida` → ADR-0003; `usuario`/`sesion_usuario`/`permiso_sistema`/`rol_permiso` → ADR-0002; `agente`/`ejecucion_agente`/`mensaje_agente`/`coleccion_normativa`/`solicitud_intervencion_humana` → ADR-0004).
- `canonical/openapi.yaml`: 207 operaciones `x-phase: sprint0`, **100 %** declaran `x-normative-refs[]` (0 sin declarar); 56 operaciones `fase2` bajo `/api/v1/admin-rsi/*` aisladas fuera de sprint0.
- `canonical/fsm.yaml`: 77 transiciones (ASC 37 / CONV 15 / INSC 25). Los 41 valores de estado SQL (17 ASC / 10 CONV / 14 INSC) se confirman en `canonical/migrations/0001_enums.sql`: `estado_solicitud_ascenso` (17), `estado_concurso_oposicion` (10), `estado_inscripcion_concurso` (14).
- `canonical/stories.yaml`: 57 historias, todas `phase: sprint0`; `HU-TR-02` y `HU-TR-03` declaran `normative_refs: [OPERATIONAL_EXTENSION]` con respaldo `ADR-0001` y `ADR-0004` respectivamente.
- `canonical/ux-routes.yaml`: 13 rutas, todas declaran `normative_refs[]`.
- `canonical/rbac.yaml`: 5 permisos con el tag `OPERATIONAL_EXTENSION` en `normative_refs`; **todos** llevan respaldo en `adr_refs` (`ADR-0001`, `ADR-0002`, `ADR-0004`); 0 referencias `DEC-*`/`ADR-*` desplazadas dentro de `normative_refs`.
- Simetría: `check_rule_matrix.py` confirma coincidencia 1:1 inline ↔ `canonical/rule-matrix.yaml` (276 reglas, `inline=True`); las pruebas negativas de `test_rule_matrix.py` pasan, incluida `OPERATIONAL_EXTENSION` sin `DEC-*`/`ADR-*` y elemento `fase2` mapeado a `IN_SCOPE_S0` → **0 elementos Fase 2 mapeados a `IN_SCOPE_S0`**.

### 2.3 Revisión semántica independiente `RI-01` sobre `TRC-001`–`TRC-007`
**DICTAMEN: VERIFIED en los 7 enlaces; 0 enlaces sospechosos.**

Todos los enlaces de `canonical/traceability.yaml` tienen `independent_reviewer: RI-01`, `semantic_review_status: VERIFIED`, `rejection_finding_id: null`. Los hashes `source_hash`/`target_hash` de los 7 enlaces se recalcularon sobre los archivos staged y **coinciden al 100 %**:

| Link | source_hash | target_hash | TRC-007 historias |
|---|---|---|---|
| TRC-001 | `f517d4c5…` | `88a9dcbc…` (schema.dbml) | — |
| TRC-002 | `0f19f05c…` (institutional-decisions.yaml) | `a420837a…` (rbac.yaml) | — |
| TRC-003 | `88a9dcbc…` (schema.dbml) | `ebaa62b1…` (0001_enums.sql) | — |
| TRC-004 | `a420837a…` (rbac.yaml) | `3360663a…` (fsm.yaml) | — |
| TRC-005 | `a420837a…` (rbac.yaml) | `3f8ae67e…` (openapi.yaml) | — |
| TRC-006 | `3f8ae67e…` (openapi.yaml) | `0c94e34d…` (ux-routes.yaml) | — |
| TRC-007 | `0c94e34d…` (ux-routes.yaml) | `ca47bf9f…` (stories.yaml) | **57** (Sprint 0) |

`docs/generated/traceability-matrix.md` y `traceability-matrix.csv`: 7 filas cada una, idénticas bit a bit a `canonical/traceability.yaml` (`generate_docs --check` OK), 0 enlaces sospechosos, 0 objetivos exentos.

### 2.4 `.github/workflows/ci.yml` (modificación aprobada explícitamente por el usuario, AGENTS.md regla 6)
**CUMPLE.** En `qa-stage-1` se incorporaron:
- pasos validadores: `python -m verification.validators.check_rbac` y `python -m verification.validators.check_rule_matrix`;
- pruebas pytest: `test_rbac.py` y `test_rule_matrix.py`
(además de los ya presentes). Todos pasan en el run de pytest citado arriba (104 passed).

### 2.5 `AGENTS.md`, `tasks.md`, `src/`, secretos/PII
**CUMPLE.**

- `AGENTS.md` del proyecto: 48 líneas totales (41 no blancas) ≤ 400 líneas lógicas no exentas.
- `openspec/changes/atomic-normative-traceability/tasks.md`: en este diff solo pasan de `[ ]` a `[x]` las tareas `1.3` y `2.2` (1.1, 1.2 y 2.1 ya estaban marcadas antes).
- `src/`: 0 cambios (ningún archivo de `src/` aparece en el staged diff).
- Escaneo de secretos/PII en el diff: 0 hallazgos (sin claves AWS, sin patrones de contraseña/token, sin correos electrónicos).

---

## 3. Conteo exacto de hallazgos

| Severidad | Conteo |
|---|---|
| P0 | 0 |
| P1 | 0 |
| P2 | 0 |
| P3 | 0 |

No se abrieron hallazgos bloqueantes. Todas las verificaciones automáticas del proyecto terminan en verde.

---

## 4. Observaciones no bloqueantes

1. **Redocly CLI:** no instalado en este entorno (ausencia de Node.js/npx), por lo que no se pudo ejecutar localmente sobre `canonical/openapi.yaml`. El requisito "0 errores / 0 advertencias" queda sujeto a verificación en la ejecución de CI con Redocly CLI.
2. **Reconciliación flag/tag en `rbac.yaml`:** 3 permisos declaran `normative_refs: [OPERATIONAL_EXTENSION]` pero `operational_extension: false` (`auditoria:consultar_bitacora` → ADR-0002, `rag:gestionar_colecciones` → ADR-0004, `rbac:gestionar_usuarios_roles` → ADR-0002). Todos llevan respaldo `ADR-*`, por lo que cumplen el respaldo obligatorio; las pruebas del proyecto (`check_rule_matrix`, `test_rule_matrix`) pasan. Se deja como observación de ajuste fino de la bandera booleana.
3. `design.md` cita "20 tablas m08–m09" de Fase 2; `schema.dbml` no contiene tablas con prefijo `m08_`/`m09_` (104 tablas totales). No afecta el resultado de los validadores pasados.

---

## 5. Veredicto y elegibilidad

**Veredicto: `APROBADO`**

El PR staged de las Tareas 2.2 y 1.3 satisface los cinco requisitos de auditoría: esquema RBAC con anclajes opcionales y `additionalProperties: false` con baseline `33/9/188`; anclaje bidireccional 1:1 en los 6 archivos canónicos con simetría verificada contra `rule-matrix.yaml`, 0 Fase 2 en `IN_SCOPE_S0` y respaldo `DEC-*`/`ADR-*` en todo `OPERATIONAL_EXTENSION`; revisión `RI-01` `VERIFIED` en `TRC-001`–`TRC-007` con hashes reales validados, `TRC-007` a 57 historias Sprint 0 y matrices generadas bit a bit; `ci.yml` incorpora `check_rbac`, `check_rule_matrix`, `test_rbac.py` y `test_rule_matrix.py` en `qa-stage-1`; y `AGENTS.md` ≤ 400 líneas, solo `1.3`/`2.2` marcados, 0 cambios en `src/`, 0 secretos/PII.

**Elegibilidad para commit/PR:** elegible, con la salvedad de que la verificación de Redocly CLI (0 errores / 0 advertencias) debe completarse en la ejecución de CI, pues no es ejecutable en este entorno local.

---
*Informe generado en modo SOLO LECTURA. Ningún archivo del repositorio fue alterado durante esta auditoría.*