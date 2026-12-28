# Informe de Benchmark Estadístico `QA-STAGE-2` (Tarea 4.2)

- **Repositorio de especificaciones:** `sigma-system-specs` (commit base `3086866`)
- **Almacén *holdout* externo (aislado):** `jose-miserol/sigma-system-specs-holdout` (`holdout-v1.yaml`, commit `c212255e045b5b439f223ebbeccfbf38f78c1d8e`, `60` casos: `30` defectos positivos `GLD-001`..`GLD-030` con `5` por cada una de las `6` familias + `30` controles negativos `NEG-001`..`NEG-030`, `0` PII real)
- **Contador de exposiciones del *holdout* (`exposure_count`):** `1` (umbral de rotación obligatoria `>= 50 %`: `> 3` exposiciones; `holdout_rotation_required = false`)
- **Evaluador estadístico determinista:** `audit/orchestrator/benchmark.py` (`evaluate_run`, `evaluate_joint_fn`, `check_benchmark_gates`, `recalibrate_r_hk`)
- **Estado global de compuertas:** **APROBADO** (`passed = true`, `failures = []`, `rsk05_triggered = false`)

> **Nota anticontaminación:** Ningún texto, fragmento ni solución de los casos del *holdout* externo se reproduce en este informe ni en el repositorio `sigma-system-specs`. Este documento publica únicamente metadatos de corrida, métricas agregadas, tabla `2x2` y decisiones operativas.

## 1. Configuración de modelos independientes y gobernanza ZDR

| Rol | Proveedor | Identificador exacto de modelo | Familia | Esfuerzo / Modo |
| :--- | :--- | :--- | :--- | :--- |
| **Microauditor (Modelo A)** | NVIDIA NIM (`opencode`) | `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b` | `nemotron` | `high` · ciego (`blind-cases.json` sin etiquetas) |
| **Refutador Independiente (Modelo B)** | Google (`gemini-helium`) | `google/gemini-helium` | `gemini` | `high` · solo lectura, narrativa de remediación oculta |
| **Detector Autónomo (Modelo B · `RSK-05`)** | Google (`gemini-helium`) | `google/gemini-helium` | `gemini` | `high` · ciego (`blind-cases.json` sin etiquetas) |

- **Separación de familias verificada:** `nemotron != gemini` (dos proveedores y dos familias distintas conforme a `docs/ai-governance.md`).
- **Aislamiento de razonamiento del Refutador B:** Se suministraron únicamente los campos estructurados del hallazgo (`case_id`, `target_artifact`, `snippet`, `family`, `severity`) eliminando `reason` y cualquier hipótesis de remediación previa.

## 2. Calibración de la rúbrica de severidades (`P0`–`P3`)

- **Artefacto versionado:** `audit/severity-rubric.yaml` (`4` niveles `P0_CRITICAL`, `P1_HIGH`, `P2_MEDIUM`, `P3_LOW` y `10` casos ancla `ANC-01`..`ANC-10`).
- **Regla de concordancia:** El acuerdo inter-evaluador (`AN`, `LT`, `QA`, excluyendo a `RI` para evitar circularidad) exige `>= 9/10` (`90 %`) concordancias exactas antes de habilitar `QA-STAGE-2`.
- **Verificación estructural y de reglas:** Validada automáticamente por `verification/validators/test_findings_ledger.py` (`>= 9/10`, `10` anclas, roles acreditados en `audit/accredited-roles.yaml`).

## 3. Resultados del benchmark `K = 3` (emparejamiento 1:1 `GLD-NNN`)

> **Aclaración estadística obligatoria:** El intervalo de confianza Wilson 95 % se calcula **por corrida individual sobre `n = N_pos = 30`** (nunca sobre `K × N_pos = 90` ni `180`). Las `K = 3` corridas independientes (`run_index_k = 1..3`) miden la variabilidad estocástica del pipeline y no equivalen a `180` casos independientes.

### 3.1 Pipeline combinado (`Microauditor A + Refutador B`) — Compuerta bloqueante

| Corrida (`k`) | `N_pos` | `N_neg` | `TP` | `FP` | `FN` | `FP_neg` | `E_neg` | `E_struct` | `Recall` | IC Wilson 95 % (`Recall`, `n=30`) | `Precision` | `TECN` | `SFR` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1` | `30` | `30` | `30` | `0` | `0` | `0` | `0` | `0` | `100.0 %` | `[88.65 %, 100.00 %]` | `100.0 %` | `0.0 %` | `0.0 %` |
| `2` | `30` | `30` | `30` | `0` | `0` | `0` | `0` | `0` | `100.0 %` | `[88.65 %, 100.00 %]` | `100.0 %` | `0.0 %` | `0.0 %` |
| `3` | `30` | `30` | `30` | `0` | `0` | `0` | `0` | `0` | `100.0 %` | `[88.65 %, 100.00 %]` | `100.0 %` | `0.0 %` | `0.0 %` |
| **Resumen** | — | — | — | — | — | — | — | — | **Media `100.0 %` / Mín `100.0 %`** | — | **Media `100.0 %` / Mín `100.0 %`** | **Máx `0.0 %`** | **Máx `0.0 %`** |

### 3.2 Microauditor A aislado (fines diagnósticos)

| Corrida (`k`) | `TP` | `FP` | `FN` | `Recall` | IC Wilson 95 % (`n=30`) | `Precision` | `TECN` | `SFR` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1` | `30` | `0` | `0` | `100.0 %` | `[88.65 %, 100.00 %]` | `100.0 %` | `0.0 %` | `0.0 %` |
| `2` | `30` | `0` | `0` | `100.0 %` | `[88.65 %, 100.00 %]` | `100.0 %` | `0.0 %` | `0.0 %` |
| `3` | `30` | `0` | `0` | `100.0 %` | `[88.65 %, 100.00 %]` | `100.0 %` | `0.0 %` | `0.0 %` |

### 3.3 Desempeño del Refutador B (falsas refutaciones)

| Corrida (`k`) | Hallazgos reales confirmados (`CONFIRMED` sobre `TP`) | Falsas refutaciones (`REFUTED` sobre `TP`) | Falsos positivos bloqueados (`REFUTED` sobre `FP`) | Falsos positivos aceptados (`CONFIRMED` sobre `FP`) |
| :---: | :---: | :---: | :---: | :---: |
| `1` | `30` | `0` (`0.0 %`) | `0` | `0` |
| `2` | `30` | `0` (`0.0 %`) | `0` | `0` |
| `3` | `30` | `0` (`0.0 %`) | `0` | `0` |

> **Observación taxonómica para producción `QA-STAGE-2`:** En detección binaria (`has_defect`), Modelo A identificó `30/30` defectos reales y `30/30` controles conformes en las `3` corridas, pero emitió subfamilias granulares (`EFSM_LIVELOCK`, `RLS_BYPASS`, `SOD_VIOLATION`, etc.) en lugar de las `6` familias macro del *holdout*. En producción (`audit/orchestrator/prompts.py` + `audit/schemas/audit-finding.v1.schema.json`), el vocabulario cerrado `conflict_type` se impone de forma determinista por esquema JSON.

## 4. Pasada autónoma de Modelo B y control de falsos negativos conjuntos (`RSK-05`)

Se omite deliberadamente `Gwet AC1` y `Cohen kappa` como disparadores conforme al contrato normativo; el control de correlación de fallas se mide directamente mediante `FN_{A∩B}` global y por familia.

- **Pasada autónoma de Modelo B (`google/gemini-helium`):** `TP = 30`, `FP = 0`, `FN = 0`, `Recall = 100.0 %` (`IC Wilson 95 %: [88.65 %, 100.00 %]`), `Precision = 100.0 %`, `TECN = 0.0 %`, `SFR = 0.0 %`.

### 4.1 Tabla `2x2` sobre los `N_pos = 30` defectos positivos

| | **Modelo B detecta** | **Modelo B omite** |
| :--- | :---: | :---: |
| **Modelo A detecta (`3/3` corridas)** | `30` (`both_detected`) | `0` (`a_only`) |
| **Modelo A omite** | `0` (`b_only`) | `0` (`joint_fn`) |

### 4.2 Falsos negativos conjuntos por familia (`6` familias × `5` casos positivos)

| Familia de defecto | `N_pos` | `FN_{A∩B}` | Umbral máximo (`< 2`) | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `NORMATIVE_OMISSION` | `5` | `0` | `< 2` | APROBADO |
| `NORMATIVE_ANTINOMY` | `5` | `0` | `< 2` | APROBADO |
| `NORMATIVE_HALLUCINATION` | `5` | `0` | `< 2` | APROBADO |
| `IMPLEMENTABILITY_GAP` | `5` | `0` | `< 2` | APROBADO |
| `EFSM_OR_TRACEABILITY_DEFECT` | `5` | `0` | `< 2` | APROBADO |
| `SECURITY_OR_SOD_VIOLATION` | `5` | `0` | `< 2` | APROBADO |
| **Global** | **`30`** | **`0` (`0.0 %`)** | **`<= 10.0 %`** | **APROBADO (`RSK-05` no disparado)** |

- **Proporción de muestreo humano de `OK` requerida para Fase 4.3 / Fase 5:** `15 %` base (`required_ok_sampling_ratio = 0.15`, piso `min(5, total_ok_stratum)` por estrato `norm`, `hu`, `db`, `efsm` con semilla determinista `20260415`).

## 5. Resumen de compuertas bloqueantes y recalibración de `r_{h,k}` para Fase 5

| Compuerta (`openspec/semantic-audit-and-orchestration`) | Umbral exigido | Valor observado | Veredicto |
| :--- | :---: | :---: | :---: |
| `Recall` medio pipeline combinado (`A + B`) | `>= 90.0 %` | `100.0 %` | **PASA** |
| `Recall` mínimo en cualquier corrida (`k = 1..3`) | `>= 85.0 %` | `100.0 %` | **PASA** |
| `Precision` media pipeline combinado (`A + B`) | `>= 80.0 %` | `100.0 %` | **PASA** |
| `Precision` mínima en cualquier corrida (`k = 1..3`) | `>= 75.0 %` | `100.0 %` | **PASA** |
| `TECN = (FP_neg + E_neg) / N_neg` máximo | `<= 15.0 %` | `0.0 %` | **PASA** |
| `structural_failure_rate` máximo | `<= 5.0 %` | `0.0 %` | **PASA** |
| `FN_{A∩B} / N_pos` global | `<= 10.0 %` | `0.0 %` | **PASA** |
| `FN_{A∩B}` por familia | `< 2` | `0` en las `6` familias | **PASA** |
| `exposure_count` del *holdout* externo | `<= 3` (sin rotación) | `1` | **PASA** |

- **Recalibración empírica de `r_{h,k}` (`recalibrate_r_hk`):** La tasa observada de hallazgos por unidad en el *holdout* balanceado (`90` hallazgos en `180` evaluaciones totales a través de `K = 3`) es **`r_{h,k} = 0.5000`** frente al valor base paramétrico inicial de `0.55`. Se adoptará `r_{h,k} = 0.50` como referencia empírica actualizada (manteniendo `0.55` como techo conservador de presupuesto si el piloto Ascenso en Tarea 4.3 registra mayor densidad de defectos).
