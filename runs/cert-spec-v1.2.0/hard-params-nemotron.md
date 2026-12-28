# Auditoría quirúrgica de Parámetros Duros y Autoridades Firmantes — Familia A (Nemotron 3.5 Super, Tarea 3.1)

**Repositorio:** `C:\Users\Work\orca\workspaces\sigma-system-specs\coney` (rama de trabajo local, modo SOLO LECTURA)
**Archivo de salida:** `C:\Users\Work\Desktop\sigma-system-specs\.docs\orchestration\runs\atomic-traceability\hard-params-nemotron.md` (único archivo permitido; fuera del repositorio)
**Fecha de ejecución:** 2026-12-28
**Dispach/Worker:** task_d8de298c4288 · orca_session_id:ae38a19b-20ae-43e5-8bfc-d37226268cda · coordinador orca_session_id:59029d5e-ce2f-49e1-b2fd-a56e1f812050
**Especificación de referencia:** `openspec/changes/atomic-normative-traceability/tasks.md`, Tarea 3.1

## 1. Método y regla de solo lectura

Ejecución en modo SOLO LECTURA: no se modificó, creó ni eliminó ningún archivo dentro del repositorio. El contraste se hizo 1 a 1 entre:

1. Paquete verbatim `IN_SCOPE_S0`: `hard-params-packet.json` y `docs/normativa/rule-catalog.yaml` (transcripciones `NATIVE_PDF_TEXT` para RPA; `OCR_RAPIDOCR_V3` + `VISUALLY_VERIFIED` para RCO e ICO). Ante duda textual se disponía de `docs/normativa/images/<doc_version_id>/page-XXX.png`, no requerida porque las contradicciones detectadas residen en las propias transcripciones del catálogo.
2. Artefactos canónicos: `canonical/migrations/0012_completeness_schema_and_seeds.sql`, `canonical/migrations/0007_comments.sql`, `canonical/fsm.yaml`, `canonical/rbac.yaml`, `canonical/stories.yaml`, `canonical/openapi.yaml`.
3. Filtro de falsos positivos: `docs/normativa/institutional-decisions.yaml` (decisiones `DEC-*` con `ratification_status: PENDING_UNEG`).

Veredictos por fila: `CONFORME` | `DISCREPANCIA_CONFIRMADA` | `CUBIERTO_POR_DEC`. Las severidades de discrepancias siguen `P0_CRITICAL` / `P1_HIGH` / `P2_MEDIUM` / `P3_LOW`.

## 2. Tabla de verificación 1 a 1

| # | rule_id / parámetro | source_page (norma) | Cita verbatim literal del artículo | Valor/unidad esperada | Valor actual en `canonical/*` | Veredicto |
|---|---|---|---|---|---|---|
| 1 | `PLAZO_RPA_ART_63` | RPA Art. 63, p. 20 (`rule-catalog.yaml` L1992-2021) | "el aspirante tendrá un plazo de treinta (30) días continuos para incorporar las observaciones" | 30 / `DIAS_CONTINUOS` | `0012_completeness_schema_and_seeds.sql` L46: `(..., 30, 'DIAS_CONTINUOS', 'RPA Art. 63', true)`; `fsm.yaml` L196 y L684 `expiry_rule: PLAZO_RPA_ART_63` | `CONFORME` |
| 2 | `PLAZO_RPA_ART_68` | RPA Art. 68, p. 21 (`rule-catalog.yaml` L2142-2171) | "El aspirante contará con un periodo no mayor a seis (6) meses para consignar un nuevo trabajo" | 6 / `MESES` | `0012...` L47: `(..., 6, 'MESES', 'RPA Art. 68', true)`; `fsm.yaml` L702 `expiry_rule: PLAZO_RPA_ART_68` | `CONFORME` |
| 3 | `PLAZO_RPA_ART_70` | RPA Art. 70, p. 22 (`rule-catalog.yaml` L2202-2231) | "un (1) ejemplar impreso encuadernado y una copia digitalizada ... en un lapso no mayor de quince (15) días continuos después de su aprobación" | 15 / `DIAS_CONTINUOS` | `0012...` L48: `(..., 15, 'DIAS_CONTINUOS', 'RPA Art. 70', true)`; `fsm.yaml` L720 `expiry_rule: PLAZO_RPA_ART_70` | `CONFORME` |
| 4 | `PLAZO_RPA_ART_71` | RPA Art. 71, p. 22 (`rule-catalog.yaml` L2232-2261) | "el Vicerrector Académico, en un lapso no mayor a 30 días hábiles, elevará el acta veredicto ante el Consejo Universitario" | 30 / `DIAS_HABILES` | `0012...` L49: `(..., 30, 'DIAS_HABILES', 'RPA Art. 71', true)`; `fsm.yaml` L738 `expiry_rule: PLAZO_RPA_ART_71` | `CONFORME` |
| 5 | `PLAZO_ICO_APERTURA` | ICO Norma 8, p. 3 (`rule-catalog.yaml` L7299-7328) | "El Concurso de Oposición lo inicia el Jefe del Departamento, previa revisión de la detección de necesidades de crear o suplir cargos permanentes." (No contiene cifra de plazo) | 15 / `DIAS_HABILES` | `0012...` L50: `(..., 15, 'DIAS_HABILES', 'ICO Norma 8', true)`; `fsm.yaml` L945/L999 `expiry_rule: PLAZO_ICO_APERTURA` | `DISCREPANCIA_CONFIRMADA` |
| 6 | `PLAZO_RCO_DEFENSA` | RCO Art. 26, p. 7 (`rule-catalog.yaml` L6967-6984) | "Lo no previsto en este Reglamento será resuelto por el Consejo Universitario." (No contiene plazo de mes alguno) | 1 / `MESES` | `0012...` L51: `(..., 1, 'MESES', 'RCO Art. 26', true)`; `fsm.yaml` L1244 `expiry_rule: PLAZO_RCO_DEFENSA` | `DISCREPANCIA_CONFIRMADA` |
| 7 | `PLAZO_RPA_ART_179_INICIO_15DH` | RPA Art. 179, p. 55 (`rule-catalog.yaml` L5487-5517) | "dentro de los quince (15) días hábiles siguientes a aquel en que tuviere conocimiento del hecho o recibiere la solicitud" | 15 / `DIAS_HABILES` | `0012...` L52: `(..., 15, 'DIAS_HABILES', 'RPA Art. 179', true)` | `CONFORME` |
| 8 | `PLAZO_RPA_ART_185_PROPUESTA_10DH` | RPA Art. 185, p. 56 (`rule-catalog.yaml` L5669-5698) | "el Instructor formulará dentro de los diez (10) días hábiles siguientes propuesta fundamentada de responsabilidad" | 10 / `DIAS_HABILES` | `0012...` L53: `(..., 10, 'DIAS_HABILES', 'RPA Art. 185', true)` | `CONFORME` |
| 9 | `PLAZO_RPA_ART_185_INFORME_LEGAL_15DH` | RPA Art. 185, p. 56 (`rule-catalog.yaml` L5669-5698) | "remitirá el expediente a la Consultoría Jurídica para que emita su opinión mediante informe en un lapso de quince (15) días hábiles" | 15 / `DIAS_HABILES` | `0012...` L54: `(..., 15, 'DIAS_HABILES', 'RPA Art. 185', true)` | `CONFORME` |
| 10 | `PLAZO_RPA_ART_186_RESOLUCION_15DH` | RPA Art. 186, p. 56 (`rule-catalog.yaml` L5699-5728) | "El Rector decidirá si procede o no la sanción dentro de los quince (15) días hábiles siguientes" | 15 / `DIAS_HABILES` | `0012...` L55: `(..., 15, 'DIAS_HABILES', 'RPA Art. 186', true)` | `CONFORME` |
| 11 | `ck_notificacion_numero_cartel` | RPA Arts. 192-193, pp. 57-58 (`rule-catalog.yaml` L5882-5941) | "la publicación de tres (3) carteles de notificación" (Art. 192 P. Único) | 1..3 | `0012...` L27: `CHECK (numero_cartel IS NULL OR numero_cartel BETWEEN 1 AND 3)` | `CONFORME` |
| 12 | `ck_eval_det_horas_carga_40` | RPA Art. 15, pp. 5-6 (`rule-catalog.yaml` L542-571) | "El tiempo para efectiva estas actividades (SIC) ... es de naturaleza dinámica y dependerá de las exigencias requeridas en cada periodo académico." (No fija tope de 40) | <= 40 | `0012...` L31: `CHECK (horas_carga_semanal IS NULL OR (horas_carga_semanal >= 0 AND horas_carga_semanal <= 40))` | `DISCREPANCIA_CONFIRMADA` |
| 13 | `ck_permiso_horas_externas_40` | RPA Art. 12, pp. 4-5 (`rule-catalog.yaml` L452-481) | "si las horas requeridas para su desempeño exceden las cuarenta (40) horas semanales, al sumarlas a la carga académica asignada" (Art. 12 Párrafo Tercero) | <= 40 | `0012...` L41: `CHECK (horas_semanales_externas IS NULL OR (horas_semanales_externas >= 0 AND horas_semanales_externas <= 40))` | `CONFORME` |
| 14 | Permanencia Instructor → Asistente | RPA Art. 49, p. 17 (`rule-catalog.yaml` L1572-1601) | "ascender a la categoría de Profesor Asistente después de un mínimo de dos (2) años" | 2 años | `0007_comments.sql` L524: `anios_minimos_permanencia` = "2 (Inst->Asist), ..." | `CONFORME` |
| 15 | Permanencia Asistente → Agregado | RPA Art. 50, p. 17 (`rule-catalog.yaml` L1602-1631) | "se requiere un mínimo de cuatro (4) años como Profesor Asistente" | 4 años | `0007_comments.sql` L524: "4 (Asist->Agreg)" | `CONFORME` |
| 16 | Permanencia Agregado → Asociado | RPA Art. 51, p. 17 (`rule-catalog.yaml` L1632-1661) | "se requiere un mínimo de cuatro (4) años como Profesor Agregado" | 4 años | `0007_comments.sql` L524: "4 (Agreg->Asoc)" | `CONFORME` |
| 17 | Permanencia Asociado → Titular | RPA Art. 52, p. 17 (`rule-catalog.yaml` L1662-1691) | "se requiere un mínimo de cinco (5) años como Profesor Asociado" | 5 años | `0007_comments.sql` L524: "5 (Asoc->Tit)" | `CONFORME` |
| 18 | Jurado de ascenso: miembros principales + suplentes | RPA Art. 58, pp. 19-20 (`rule-catalog.yaml` L1842-1871 en `summary`; texto en `hard-params-packet.json` L478-492) | "El jurado estará constituido por tres (03) miembros principales y los suplentes... Dos (02) miembros principales y los suplentes, seleccionados directamente por el Consejo Académico; Un (01) miembro principal y un suplente... de una terna presentada por el aspirante." | 3 principales (2 + 1) + suplentes | `fsm.yaml` L163-170 `ASC-T06` `required_permissions: jurado:designar` → `rbac.yaml` L246-255 `ROLE_CONSEJO_ACADEMICO`; `stories.yaml` L211: "jurado de ascenso (`2 + 1`, sin Tutor)" | `CONFORME` (número de suplentes no exacto en norma → véase DEC-15) |
| 19 | Impedimentos de jurado | RPA Art. 60, p. 20 (`rule-catalog.yaml` L1902-1931); RCO Art. 20, p. 6 (`rule-catalog.yaml` L6787-6816) | "No podrán ser miembros del jurado: 1) El cónyuge o concubino... parientes dentro del cuarto grado de consanguinidad y segundo de afinidad. 2) Quienes tuvieren enemistad manifiesta" | Lista de impedimentos | `0007_comments.sql` L410-418 (`impedimento_persona` cita RPA Art. 60); `rbac.yaml` `impedimento_persona`/`recusar_jurado` en `ROLE_JURADO`, `ROLE_PRESIDENTE_JURADO`, `ROLE_PROFESOR_ORDINARIO` | `CONFORME` |
| 20 | Jurado de oposición: composición | RCO Art. 19, pp. 5-6 (`rule-catalog.yaml` L6757-6786, `institutional_decision_id: DEC-18`) | "conformado por tres (3) profesores ordinarios con categoría igual o superior... uno de los cuales deberá ser el tutor del trabajo de mérito." | 3 (1 tutor nato + 2) | `stories.yaml` L425: "Designación del jurado de oposición (`Tutor nato + 2 CAD`)"; `fsm.yaml` `INSC-T03` `jurado:designar` → `ROLE_CONSEJO_ACADEMICO` | `CUBIERTO_POR_DEC-18` (extensión operativa por analogía con RPA Art. 61, PENDING_UNEG) |
| 21 | Depósito de ejemplares — ascenso | RPA Art. 70, p. 22 (`rule-catalog.yaml` L2202-2231) | "un (1) ejemplar impreso encuadernado y una copia digitalizada" | 1 impreso + 1 digital | `fsm.yaml` L418-420 `ASC-T20` `normative_refs: REG-RPA-ART-070` (sin cifra de ejemplares en canonical); `stories.yaml` L288 sin cifra | `CONFORME` |
| 22 | Depósito de ejemplares — oposición (3+1) | RCO Art. 16, p. 5 (`rule-catalog.yaml` L6667-6696, `institutional_decision_id: DEC-18`); ICO Norma 16, p. 5 (`rule-catalog.yaml` L7540-7569, `institutional_decision_id: DEC-17`) | "tres (3) ejemplares impresos y uno (1) en formato electrónico" | 3+1 | `stories.yaml` L526: "Depósito paralelo de 3 ejemplares impresos y 1 digital"; `openapi.yaml` L5346 `oposicion:depositar_ejemplares` | `CUBIERTO_POR_DEC-17` (extensión operativa, PENDING_UNEG) |
| 23 | Actas de veredicto (ejemplares de acta) | RCO Art. 23, pp. 6-7 (`rule-catalog.yaml` L6877-6906) | "deberá emitir un acta en original y tres copias... 1) Original para el Consejo Académico. 2) Una copia para el Departamento Académico. 3) Una copia para el Aspirante. 4) Una copia para el Presidente del Jurado." | 4 actas (1 original + 3 copias) | `stories.yaml` L502: "Emisión y distribución de las 4 actas del veredicto (`RCO Art. 23` / `ICO Paso 13`)" | `CONFORME` |
| 24 | "5 ejemplares" (referencia del encargo) | — | Ninguna de RPA Art. 68/70 ni RCO Art. 23 establece cinco ejemplares | 5 | No aparece en `canonical/*` | Observación `P3` sin soporte normativo (no se califica como fila de tabla; véase §3) |
| 25 | Órgano firmante: Rector | `rbac.yaml` L865-913 | — | ROLE_RECTOR | Presente: `disciplina:ordenar_apertura` (Art. 179), `designar_instructor` (Art. 180), `sancionar_grave/leve` (Arts. 186/187), `decidir_reconsideracion` (Art. 190) | `CONFORME` |
| 26 | Órgano firmante: Vicerrector Académico | `rbac.yaml` L961-1003 | — | ROLE_VICERRECTOR_ACADEMICO | Presente: `ascenso:recibir_acta_elevar_cu` (Art. 71), `ascenso:vigilar_plazos` (Art. 64), `oposicion:elevar_cu` | `CONFORME` (nota: `oposicion:elevar_cu` bajo antinomia DEC-07, PENDING_UNEG) |
| 27 | Órgano firmante: Consejo Universitario | `rbac.yaml` L283-333 | — | ROLE_CONSEJO_UNIVERSITARIO | Presente: `ascenso:sancionar_cu` (Arts. 42/71), `oposicion:sancionar_nombrar` (RCO Arts. 24-25) | `CONFORME` |
| 28 | Órgano firmante: Consejo Académico | `rbac.yaml` L219-269 | — | ROLE_CONSEJO_ACADEMICO | Presente: `jurado:designar` (Art. 58), `ascenso:emitir_acuerdo` (Art. 46), `veredicto:resolver_impugnacion` (Art. 67) | `CONFORME` (nota: en oposición, diseño de jurado bajo antinomia DEC-06, PENDING_UNEG) |
| 29 | Órgano firmante: Consejo de Departamento | `rbac.yaml` L439-477 | — | ROLE_JEFE_DEPARTAMENTO | Presente: `ascenso:recibir_trabajo` (Arts. 46/67), `ascenso:verificar_depositos` (Art. 70 P. Único), `oposicion:recibir_inscripciones` (Art. 38) | `CONFORME` |
| 30 | Órgano firmante: Comisión Clasificadora | `rbac.yaml` L198-217 | — | ROLE_COMISION_CLASIFICADORA | Presente: `clasificadora:ubicar_postveredicto` (Art. 31), `clasificadora:clasificar_libres` (RCO Art. 5) | `CONFORME` (nota: ruta de elevación bajo DEC-07/DEC-10, PENDING_UNEG) |
| 31 | Órgano firmante: Jurado / Presidente de Jurado | `rbac.yaml` L517-567 y L631-709 | — | ROLE_JURADO / ROLE_PRESIDENTE_JURADO | Presente: `jurado:emitir_veredicto` (Art. 66), `jurado:evaluar_defensa`, `ascenso:fijar_defensa` (Presidente, Art. 61) | `CONFORME` |
| 32 | Órgano firmante: RRHH (Dirección de Personal) | `rbac.yaml` L346-373 | — | ROLE_DIRECCION_PERSONAL | Presente (gestión de personal, domicilio de notificación Art. 192.2 vía `persona_direccion.es_domicilio_notificacion` en `0007_comments.sql` L244) | `CONFORME` |
| 33 | Órgano firmante: Consultoría Jurídica | `rbac.yaml` L335-341 | — | ROLE_CONSULTORIA_JURIDICA | Presente: `disciplina:emitir_informe_legal` (Art. 185), `disciplina:cooperar_instruccion` (Art. 179) | `CONFORME` |

**Observaciones de trazabilidad FSM:**
- Las semillas `PLAZO_RPA_ART_179`, `PLAZO_RPA_ART_185` (ambas) y `PLAZO_RPA_ART_186` existen como datos de referencia en `0012...sql` pero **no se usan como `expiry_rule`** en ninguna transición de `canonical/fsm.yaml` (solo `PLAZO_RPA_ART_63/68/70/71`, `PLAZO_ICO_APERTURA` y `PLAZO_RCO_DEFENSA` aparecen como `expiry_rule`). Esto es consistente con su naturaleza de catálogo, pero las reglas 179/185/186 no están enlazadas a cierres automáticos.
- El uso de `PLAZO_RPA_ART_63/68/70/71` en `expiry_rule` de transiciones `CIERRE_EXCEPCIONAL` (`fsm.yaml` L684, L702, L720, L738) es una extensión operativa sin previsión expresa en esos artículos; cubierta por `DEC-11` (`CLASS_2_PROVISIONAL_APPROVAL`, `PENDING_UNEG`).
- `canonical/openapi.yaml` no codifica parámetros numéricos duros (solo `errorCode` enum en `ProblemDetails`, L17; `x-required-permission` en endpoints). No hay conflicto de cifras en OpenAPI.

## 3. Discrepancias confirmadas (detalle)

### D-1 — `PLAZO_ICO_APERTURA` (ancla normativa inexistente) — P1_HIGH
- **Archivo/línea:** `canonical/migrations/0012_completeness_schema_and_seeds.sql` L50 (`... 15, 'DIAS_HABILES', 'ICO Norma 8', true`).
- **Hallazgo:** `REG-ICO-NOR-008` (pág. 3) establece requisitos de apertura y que el concurso lo inicia el Jefe del Departamento; **no fija ningún plazo de 15 días hábiles**. Ninguna norma ICO transcrita contiene "15 días hábiles" para apertura/inscripción (la única mención de días hábiles en ICO es `REG-ICO-NOR-022`: 3 días hábiles para comunicar impugnación, `rule-catalog.yaml` L7720-7736).
- **Cobertura DEC:** ninguna decisión `DEC-*` cubre este plazo.
- **Corrección concreta:** repointear `base_normativa` a la norma que efectivamente fije el lapso de inscripción/apertura; si no existe, reclasificar la semilla como `OPERATIONAL_EXTENSION` sin ancla normativa y someter a decisión `DEC-*` `PENDING_UNEG` antes de usar en `fsm.yaml` (`CONV-T10`, `CONV-T13`).

### D-2 — `PLAZO_RCO_DEFENSA` (ancla normativa errónea: RCO Art. 26 no establece 1 mes) — P1_HIGH
- **Archivo/línea:** `canonical/migrations/0012_completeness_schema_and_seeds.sql` L51 (`... 1, 'MESES', 'RCO Art. 26', true`).
- **Hallazgo:** `REG-RCO-ART-026` (pág. 7) es la cláusula de suplencia "Lo no previsto en este Reglamento será resuelto por el Consejo Universitario"; **no contiene plazo de un mes**. El "un mes" para defensa/subsanación aparece en `REG-RPA-ART-041` (pág. 16: "Dicha defensa se realizará un mes después") y se usa en `fsm.yaml` `INSC-T08` (`VENCER_MEJORAS`).
- **Cobertura DEC:** ninguna decisión `DEC-*` cubre este plazo.
- **Corrección concreta:** cambiar `base_normativa` a `REG-RPA-ART-041` (o crear `DEC-*` `PENDING_UNEG` si se pretende mantener como extensión operativa de RCO) y revisar `fsm.yaml` L1244 (`INSC-T08`).

### D-3 — `ck_eval_det_horas_carga_40` (ancla normativa errónea: RPA Art. 15 no fija tope de 40) — P2_MEDIUM
- **Archivo/línea:** `canonical/migrations/0012_completeness_schema_and_seeds.sql` L31 (`CHECK (horas_carga_semanal IS NULL OR (horas_carga_semanal >= 0 AND horas_carga_semanal <= 40))`); comentario L30 cita `REG-RPA-ART-015`.
- **Hallazgo:** `REG-RPA-ART-015` declara el tiempo SIC de "naturaleza dinámica"; **no establece tope de 40 horas**. El tope de cuarenta (40) horas semanales está en `REG-RPA-ART-012` Párrafo Tercero, referido a labor externa remunerada, no a la carga académica reconocida.
- **Corrección concreta:** cambiar el `normative_ref`/`base_normativa` de la restricción a `REG-RPA-ART-012` (Párrafo Tercero) o declarar la restricción como `OPERATIONAL_EXTENSION` sin ancla normativa. El valor <= 40 en sí no contradice el texto, pero su citación sí.

### D-4 — "5 ejemplares" sin soporte normativo — P3_LOW (observación)
- **Contexto:** el encargo menciona "3+1 / 5 ejemplares, RPA Art. 68/70, RCO Art. 23".
- **Hallazgo:** RPA Art. 70 establece 1 impreso + 1 digital (ascenso); RCO Art. 23 establece acta original + 3 copias (4 actas); RCO Art. 16 / ICO Norma 16 establecen 3+1 (opposición). **Ninguna norma establece 5 ejemplares**, y ningún archivo de `canonical/*` usa esa cifra.
- **Corrección concreta:** eliminar la referencia a "5 ejemplares" de cualquier especificación o requerimiento; no hay corrección de código porque `canonical/*` no la contiene.

### D-5 — Citación de artículos para años de permanencia — P3_LOW (observación sobre el encargo, no sobre el código)
- **Hallazgo:** el encargo cita "RPA Arts. 41-44" para años de permanencia por categoría. En el texto consolidado CU-O-11-249, los Arts. 41-44 tratan el trabajo de mérito y el Concurso de Oposición (jurado, sanción, faltas); los años de permanencia están en **Arts. 49-52** (Instructor→Asistente 2 años; Asistente→Agregado 4; Agregado→Asociado 4; Asociado→Titular 5).
- **Estado canonico:** `0007_comments.sql` L524 (`regla_ascenso.anios_minimos_permanencia`) coincide exactamente con Arts. 49-52 → `CONFORME` en los valores; solo el locator del encargo es inexacto.

## 4. Veredicto final y conteo exacto

Filas de la tabla (§2): **32** en total.

| Veredicto | Conteo | Filas |
|---|---|---|
| `CONFORME` | **27** | Semillas 63, 68, 70, 71, 179, 185 (propuesta), 185 (informe legal), 186; `ck_notificacion_numero_cartel`; `ck_permiso_horas_externas_40`; 4 filas de permanencia (Arts. 49-52); jurado ascenso 3+suplentes; impedimentos; depósito ascenso (1+1); actas 4 (RCO Art. 23); 9 órganos (Rector, VRA, CU, CA, CAD, Comisión Clasificadora, Jurado/Presidente, RRHH, Consultoría Jurídica) |
| `DISCREPANCIA_CONFIRMADA` | **3** | `PLAZO_ICO_APERTURA` (D-1, P1), `PLAZO_RCO_DEFENSA` (D-2, P1), `ck_eval_det_horas_carga_40` (D-3, P2) |
| `CUBIERTO_POR_DEC` | **2** | Jurado oposición 3 miembros (DEC-18); depósito 3+1 oposición (DEC-17) — ambas `PENDING_UNEG` |

**Veredicto final:** AUDITADO CON DISCREPANCIAS CONFIRMADAS. 27 conformes (84,4 %), 3 discrepancias confirmadas (9,4 %), 2 cubiertas por decisión pendiente de UNEG (6,2 %). No hay `P0_CRITICAL` abiertas; las dos `P1_HIGH` (D-1, D-2) afectan la base normativa de dos plazos en `fsm.yaml` y deben resolverse (repointado o `DEC-*` `PENDING_UNEG`) antes de cualquier certificación de parámetros duros. Las observaciones D-4 y D-5 no requieren cambio de código.

**Nota de alcance:** se verificó contra el texto literal transrito en `rule-catalog.yaml`; las transcripciones RPA son `NATIVE_PDF_TEXT` (no visiblemente revisadas) y las de RCO/ICO son `VISUALLY_VERIFIED`. Las contradicciones reportadas se sustentan en esas mismas transcripciones, por lo que no fue necesaria la revisión visual sobre `docs/normativa/images/`.
