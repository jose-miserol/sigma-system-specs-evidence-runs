# Informe del Piloto `QA-STAGE-2` sobre Ascenso (Tarea 4.3)

- **Commit base auditado:** `9ee8759`
- **Microauditor (Modelo A):** `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b` (`high`)
- **Refutador Independiente (Modelo B):** `google/gemini-helium` (`high`, solo lectura, `remediation_hypothesis` oculta)
- **Ledger formal (`14` estados):** `audit/findings-ledger.yaml` (`15` registros `FND-2026-0001`..`FND-2026-0015`)
- **Semilla determinista de muestreo `OK` (`RI`):** `20260415` (`base_ratio = 0.15`, piso `min(5, total_ok_stratum)`)

## 1. Cobertura del piloto Ascenso (`73` unidades)

| Estrato | Unidades auditadas | Hallazgos (`audit/findings-ledger.yaml`) | Unidades `OK` | Muestra humana `RI` (`>= 15 %`, piso `min(5, N)`) |
| :--- | :---: | :---: | :---: | :---: |
| `norm` (`REG-RPA-*`) | `34` | `10` | `24` | `5` (`20.8 %`) |
| `hu` (`HU-ASC-*`) | `19` | `2` | `17` | `5` (`29.4 %`) |
| `db` (tablas Ascenso) | `14` | `1` | `13` | `5` (`38.5 %`) |
| `efsm` (`ASC-T01..T06`) | `6` | `2` | `4` | `4` (`100.0 %`) |
| **Total** | **`73`** | **`15`** | **`58`** | **`19` (`32.8 %`)** |

## 2. Distribución de veredictos del Refutador Independiente (Modelo B)

- **`CONFIRMED` (defecto técnico/contractual puro, `1` hallazgo):** `FND-2026-0002` (`P2_MEDIUM`, `CONTRACTUAL`) — discrepancia de permisos entre `canonical/fsm.yaml` (`ascenso:consignar_trabajo` en `ASC-T01`, `ASC-T02`, `ASC-T06`) y `canonical/openapi.yaml` (`ascenso:iniciar_solicitud` en `/consignacion`, `/desistimiento` y `/recaudos`). El Refutador B corrigió además una imprecisión del Microauditor A al verificar que `/trabajos` sí declara `ascenso:consignar_trabajo`.
- **`INSTITUTIONAL_DECISION` (dependientes de `DEC-*` `CLASS_3_FLOW_BLOCKING` en `PENDING_UNEG`, `14` hallazgos):** `FND-2026-0001` (`ASC-T05`/`DEC-11`) y `FND-2026-0003`..`FND-2026-0015` (`DEC-01`, `DEC-02`, `DEC-03`, `DEC-08`, `DEC-09`, `DEC-10`, `DEC-11`, `DEC-19`), conservando las compuertas bloqueantes activas hasta ratificación de la UNEG.
- **Regla de evidencia LLM respetada:** Ningún agente LLM emitió `REPRODUCED` ni `SQL_UNIT_TEST`; todos los registros documentales quedan en `CORROBORATED` con `verification_method = DOCUMENTARY` y `execution_status = NOT_EXECUTED`.

## 3. Muestra estratificada determinista de unidades `OK` para revisión humana por `RI`

Generada con `audit.orchestrator.benchmark.select_stratified_ok_sample(..., base_ratio=0.15, seed=20260415)`:

- **`norm` (5/24):** `REG-RPA-ART-035`, `REG-RPA-ART-045`, `REG-RPA-ART-049`, `REG-RPA-ART-065`, `REG-RPA-ART-199`
- **`hu` (5/17):** `HU-ASC-01`, `HU-ASC-02`, `HU-ASC-12`, `HU-ASC-13`, `HU-ASC-18`
- **`db` (5/13):** `categoria_escalafon`, `distribucion_acta_veredicto`, `factor_baremo`, `jurado`, `postulacion_jurado`
- **`efsm` (4/4):** `ASC-T02`, `ASC-T03`, `ASC-T04`, `ASC-T06`

## 4. Verificación determinista del ledger de `14` estados y pruebas negativas

- Esquema `audit/schemas/findings-ledger.v1.schema.json` (JSON Schema Draft 2020-12): **APROBADO** sobre `audit/findings-ledger.yaml`.
- Invariantes cruzados (`verification/validators/check_schema_invariants.py`): **APROBADO** (`author != corroboration_reviewer`, `evidence.evidence_class == evidence_class`).
- Máquina de `14` estados y pruebas negativas (`verification/validators/test_findings_ledger.py`): verifica el rechazo de transiciones fuera de tabla, la prohibición de salidas desde estados terminales absorbentes (`DISCARDED_NO_EVIDENCE`, `DUPLICATE`), la partición de `REOPENED` y el resguardo obligatorio de `exception_granted_date`, `exception_expiry_date` y `exception_approver` en `transition_history[]` al salir de `TEMPORARY_EXCEPTION`.
