# Informe de Expansión Sprint 0 `QA-STAGE-2` y Remediación Verificada (Tarea 5.1)

- **Commit base expandido:** `5f822b4` (reutilizando en caché JCS las `73` unidades ya auditadas del piloto Ascenso en Tarea 4.3)
- **Total de unidades activas cubiertas:** `452` (`276 norm`, `54 hu`, `104 db`, `18 efsm`)
- **Microauditor (Modelo A):** `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b` (`high`)
- **Refutador Independiente (Modelo B):** `google/gemini-helium` (`high`, solo lectura, `remediation_hypothesis` oculta)
- **Ledger formal (`14` estados):** `audit/findings-ledger.yaml` (`56` hallazgos `FND-2026-0001`..`FND-2026-0056`)
- **Proporción de muestreo humano `OK` (`RSK-05` no disparado):** `>= 15 %` por estrato (`seed = 20260415`)

## 1. Cobertura total de Sprint 0 (`452` unidades)

| Estrato | Unidades activas | Hallazgos totales | Unidades `OK` | Muestra humana `RI` (`>= 15 %`, piso `min(5, N)`) |
| :--- | :---: | :---: | :---: | :---: |
| `norm` (`REG-RPA/RCO/ICO-*`) | `276` | `46` | `230` | `35` (`15.2 %`) |
| `hu` (`HU-*`) | `54` | `3` | `51` | `8` (`15.7 %`) |
| `db` (tablas DBML) | `104` | `3` | `101` | `16` (`15.8 %`) |
| `efsm` (`ASC/CONV/INSC`) | `18` | `4` | `14` | `5` (`35.7 %`) |
| **Total** | **`452`** | **`56`** | **`396`** | **`64` (`16.2 %`)** |

## 2. Estado de hallazgos y remediación verificada (`author != approver`)

- **`CLOSED_VERIFIED` (`2` hallazgos técnicos remediados y cerrados con recusación `LT-01 != QA-01`):**
  - `FND-2026-0002` (`P2_MEDIUM`, `CONTRACTUAL`): alineación de `required_permissions` en `canonical/fsm.yaml` (`ASC-T01`, `ASC-T02`, `ASC-T06`) con `canonical/openapi.yaml` (`ascenso:iniciar_solicitud` / `ascenso:consignar_trabajo`).
  - `FND-2026-0056` (`P2_MEDIUM`, `STRUCTURAL`): corrección de `HU-TR-01` en `canonical/stories.yaml` de `phase: fase2` a `phase: sprint0` conforme a `sigma-epicas.md` y `sigma-ux-api.md`.
- **`CONFIRMED` (`4` hallazgos no bloqueantes `P2_MEDIUM`/`P3_LOW` abiertos):** `FND-2026-0052` (`CONV-T05` `PLAZO_ICO_APERTURA`), `FND-2026-0053` (`INSC-T05` `PLAZO_RCO_DEFENSA`), `FND-2026-0054` (`coleccion_normativa` nota UNEG) y `FND-2026-0055` (`transicion_estado_permitida` nota UNEG).
- **`INSTITUTIONAL_DECISION` (`50` hallazgos `P1_HIGH` dependientes de `DEC-*` `CLASS_3_FLOW_BLOCKING` en `PENDING_UNEG`):** `14` del piloto Ascenso + `36` de la expansión Sprint 0 (`DEC-01`..`DEC-11`, `DEC-19`, `DEC-21`), manteniendo las compuertas bloqueantes activas hasta ratificación de la UNEG. `0` hallazgos `P0_CRITICAL` abiertos y `0` hallazgos `P1_HIGH` técnicos sin decisión institucional abiertos.

## 3. Muestra estratificada determinista de unidades `OK` para revisión humana `RI` (`64/396` = `16.2 %`)

- **`norm` (35/230):** `REG-ICO-NOR-012`, `REG-ICO-NOR-017`, `REG-ICO-PAS-004`, `REG-ICO-PAS-013`, `REG-RCO-ART-001`, `REG-RCO-ART-023`, `REG-RPA-ART-001`, `REG-RPA-ART-006`, `REG-RPA-ART-008`, `REG-RPA-ART-009`, `REG-RPA-ART-015`, `REG-RPA-ART-019`, `REG-RPA-ART-021`, `REG-RPA-ART-025`, `REG-RPA-ART-046`, `REG-RPA-ART-048`, `REG-RPA-ART-057`, `REG-RPA-ART-065`, `REG-RPA-ART-074`, `REG-RPA-ART-080`, `REG-RPA-ART-081`, `REG-RPA-ART-091`, `REG-RPA-ART-092`, `REG-RPA-ART-097`, `REG-RPA-ART-100`, `REG-RPA-ART-101`, `REG-RPA-ART-114`, `REG-RPA-ART-116`, `REG-RPA-ART-121`, `REG-RPA-ART-127`, `REG-RPA-ART-160`, `REG-RPA-ART-162`, `REG-RPA-ART-168`, `REG-RPA-ART-173`, `REG-RPA-ART-183`
- **`hu` (8/51):** `HU-ASC-03`, `HU-ASC-11`, `HU-OPO-13B`, `HU-OPO-14`, `HU-OPO-19`, `HU-TR-05`, `HU-TR-06B`, `HU-TR-09`
- **`db` (16/101):** `agente`, `contrato_academico`, `devolucion_mejora`, `distribucion_acta_veredicto`, `evidencia_normativa_ejecucion`, `falta_disciplinaria`, `historial_categoria`, `nivel_tabulador_salarial`, `permiso_sistema`, `persona_correo`, `recaudo_tramite`, `regla_plazo`, `rol_permiso`, `sede`, `serie_ocupacional`, `voto_jurado`
- **`efsm` (5/14):** `ASC-T02`, `ASC-T04`, `CONV-T01`, `INSC-T03`, `INSC-T06`
