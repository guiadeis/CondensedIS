# A1.1 — Diagrama de Contexto

> **Artefacto A1.1 (obligatorio)** · Fase 1 – Vista Operacional · CondensedIS v0.1.0

## Declaración de teleología

> **El sistema SGTH (Sistema de Gestión de Triaje y Turnos Hospitalarios) existe para**
> **clasificar, priorizar y gestionar** el flujo de atención de urgencias
> **a los pacientes que ingresan a la Sala de Urgencias y al personal clínico que los atiende**,
> **mediante** la captura de las constantes vitales del paciente, la asignación de un nivel de urgencia de cinco niveles conforme al protocolo oficial y la gestión dinámica de una cola ordenada por gravedad médica,
> **a cambio de** los datos clínicos del paciente y del uso de la capacidad instalada de la sala.

**Comprobación de legibilidad (no técnico):** un paciente entiende que el sistema sirve para que quien esté más grave sea atendido primero, y no quien llegue antes.

---

## Diagrama de contexto

Notación: un rectángulo central para el Sistema de Interés (SoI) y una forma de estadio por cada *stakeholder* externo. Las flechas son direccionales y cada una lleva el nombre del flujo que cruza la frontera.

```mermaid
flowchart LR
    S01(["S01 · Paciente"])
    S02(["S02 · Enfermería de Triaje"])
    S03(["S03 · Personal Médico"])
    S04(["S04 · Ente Regulador de Salud"])
    S05(["S05 · Dirección del Hospital"])

    SOI[["SGTH<br/>Sistema de Gestión de<br/>Triaje y Turnos Hospitalarios"]]

    S01 -- "FW01 · Identificación y motivo de consulta" --> SOI
    SOI -- "FW06 · Comprobante de ingreso" --> S01
    SOI -- "FW07 · Turno priorizado" --> S01

    S02 -- "FW02 · Constantes vitales y escala de dolor" --> SOI
    SOI -- "FW08 · Nivel de urgencia calculado" --> S02

    S03 -- "FW04 · Disponibilidad de box y cierre de atención" --> SOI
    SOI -- "FW09 · Llamado del siguiente paciente priorizado" --> S03

    S04 -- "FW03 · Protocolo de triaje y tiempos máximos" --> SOI
    SOI -- "FW10 · Reporte de cumplimiento de tiempos normativos" --> S04

    S05 -- "FW05 · Capacidad de sala y umbral de saturación" --> SOI
    SOI -- "FW11 · Alerta de saturación y riesgo de incumplimiento" --> S05
```

**Advertencia de lectura:** dentro del rectángulo del SoI no hay ninguna caja. El sistema se representa como una sola caja negra; su descomposición interna pertenece a la Fase 3.

---

## Aristas del diagrama (lectura sin renderizador)

| # | Origen | Destino | Etiqueta | Sentido respecto a la frontera |
| --- | --- | --- | --- | --- |
| 1 | S01 · Paciente | SoI | FW01 · Identificación y motivo de consulta | Entrada |
| 2 | SoI | S01 · Paciente | FW06 · Comprobante de ingreso | Salida |
| 3 | SoI | S01 · Paciente | FW07 · Turno priorizado | Salida |
| 4 | S02 · Enfermería de Triaje | SoI | FW02 · Constantes vitales y escala de dolor | Entrada |
| 5 | SoI | S02 · Enfermería de Triaje | FW08 · Nivel de urgencia calculado | Salida |
| 6 | S03 · Personal Médico | SoI | FW04 · Disponibilidad de box y cierre de atención | Entrada |
| 7 | SoI | S03 · Personal Médico | FW09 · Llamado del siguiente paciente priorizado | Salida |
| 8 | S04 · Ente Regulador de Salud | SoI | FW03 · Protocolo de triaje y tiempos máximos | Entrada |
| 9 | SoI | S04 · Ente Regulador de Salud | FW10 · Reporte de cumplimiento de tiempos normativos | Salida |
| 10 | S05 · Dirección del Hospital | SoI | FW05 · Capacidad de sala y umbral de saturación | Entrada |
| 11 | SoI | S05 · Dirección del Hospital | FW11 · Alerta de saturación y riesgo de incumplimiento | Salida |

---

## Verificación de consistencia con la Fase 0

| Comprobación | Resultado |
| --- | --- |
| ¿Los *stakeholders* coinciden con los de la Ficha de Preparación (S01–S05)? | ✅ Sí, los cinco y sin agregados |
| ¿Algún flujo cruza la frontera declarada como **excluida**? | ✅ No. No hay flujos de historia clínica, cobros ni farmacia |
| ¿Todos los flujos pertenecen a la frontera declarada como **incluida**? | ✅ Sí: ingreso, evaluación de gravedad, cola priorizada, turnos, llamados y alertas |
| ¿La restricción ≤ 3 min de la Ficha de Preparación se refleja aquí? | ✅ Sí, como atributo de la Fase 2 y como restricción R02 en A1.4 |

---

## Criterios de salida (puerta de calidad)

- [x] Cada *stakeholder* tiene al menos un flujo de entrada o salida (S01: 3, S02: 2, S03: 2, S04: 2, S05: 2).
- [x] Cada flujo está etiquetado y tiene dirección clara (11 flujos, 5 entradas y 6 salidas).
- [x] La teleología está escrita y es comprensible para alguien no técnico.
- [x] La tabla de necesidades operacionales tiene al menos una fila por *stakeholder* (ver A1.3).
- [x] No hay cajas dentro del rectángulo del SoI.
- [ ] La teleología y las necesidades deben ser **validadas y aprobadas** por los *stakeholders* clave (ver bloque de firmas en A4.3).
