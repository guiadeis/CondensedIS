# A1.3 — Tabla de Necesidades Operacionales

> **Artefacto A1.3 (obligatorio)** · Fase 1 – Vista Operacional · CondensedIS v0.1.0

Cada necesidad está rastreada a por lo menos un flujo del diagrama de contexto (A1.1) y a un stakeholder de la Fase 0 (A0.2). Una necesidad sin flujo, o un flujo sin necesidad, sería una inconsistencia de la Vista Operacional.

| ID | Stakeholder | Necesidad o expectativa | Flujos asociados | Crítico |
| --- | --- | --- | --- | --- |
| **N01** | S01. Paciente | Recibir un turno claro con su nivel de urgencia y la certeza de que su estado de salud será atendido a tiempo y en el orden que su gravedad exige | • FW01. Identificación y motivo de consulta (Entrada)<br/>• FW06. Comprobante de ingreso (Salida)<br/>• FW07. Turno priorizado (Salida) | **Sí** |
| **N02** | S02. Enfermería de Triaje | Obtener del sistema la prioridad clínica del paciente calculada según el protocolo oficial, sin tener que determinarla manualmente | • FW02. Constantes vitales y escala de dolor (Entrada)<br/>• FW08. Nivel de urgencia calculado (Salida) | **Sí** |
| **N03** | S03. Personal Médico | Recibir automáticamente el llamado del siguiente paciente ordenado estrictamente por gravedad médica y no por orden de llegada | • FW04. Disponibilidad de box y cierre de atención (Entrada)<br/>• FW09. Llamado del siguiente paciente priorizado (Salida) | **Sí** |
| **N04** | S04. Ente Regulador de Salud | Verificar de forma auditable el cumplimiento del Protocolo de Triaje y de los tiempos máximos de atención por nivel | • FW03. Protocolo de triaje y tiempos máximos (Entrada)<br/>• FW10. Reporte de cumplimiento de tiempos normativos (Salida) | **Sí** |
| **N05** | S05. Dirección del Hospital | Ser notificada de forma automática e inmediata cuando la ocupación de la sala supere el 85 % o cuando exista riesgo de incumplir un tiempo máximo normativo | • FW05. Capacidad de sala y umbral de saturación (Entrada)<br/>• FW11. Alerta de saturación y riesgo de incumplimiento (Salida) | **Sí** |

---

## Justificación del carácter crítico

Una necesidad se marca como **crítica** cuando su incumplimiento hace que el sistema sea inútil para ese *stakeholder*. En el SGTH las cinco lo son, por estas razones:

| Necesidad | Si falla… |
| --- | --- |
| N01 | El paciente queda sin constancia de su ingreso ni de su prioridad; se reproduce el problema de opacidad que motivó el proyecto |
| N02 | Enfermería vuelve a clasificar manualmente y el sistema no aporta valor: es el núcleo funcional del SGTH |
| N03 | Los médicos seguirían atendiendo por orden de llegada, que es exactamente el fallo que el sistema debe corregir |
| N04 | El hospital seguiría siendo sancionado por el Ente Regulador; el sistema no cumpliría su razón regulatoria |
| N05 | La Dirección volvería a enterarse del colapso cuando ya ocurrió, perdiendo la capacidad de anticipación |

---

## Control cruzado Necesidad ↔ Flujo

### Todo flujo tiene al menos una necesidad asociada

| Flujo | Necesidad(es) que lo justifica(n) |
| --- | --- |
| FW01. Identificación y motivo de consulta | N01 |
| FW02. Constantes vitales y escala de dolor | N02 |
| FW03. Protocolo de triaje y tiempos máximos | N04 |
| FW04. Disponibilidad de box y cierre de atención | N03 |
| FW05. Capacidad de sala y umbral de saturación | N05 |
| FW06. Comprobante de ingreso | N01 |
| FW07. Turno priorizado | N01 |
| FW08. Nivel de urgencia calculado | N02 |
| FW09. Llamado del siguiente paciente priorizado | N03 |
| FW10. Reporte de cumplimiento de tiempos normativos | N04 |
| FW11. Alerta de saturación y riesgo de incumplimiento | N05 |

### Toda necesidad tiene al menos un flujo asociado

| Necesidad | Flujos asociados | Cantidad |
| --- | --- | --- |
| N01 | FW01, FW06, FW07 | 3 |
| N02 | FW02, FW08 | 2 |
| N03 | FW04, FW09 | 2 |
| N04 | FW03, FW10 | 2 |
| N05 | FW05, FW11 | 2 |

**Resultado:** 11 flujos cubiertos por 5 necesidades y 5 necesidades respaldadas por 11 flujos. No hay elementos huérfanos en la Vista Operacional.

---

## Criterios de salida (puerta de calidad)

- [x] Cada necesidad se rastrea a al menos un flujo del diagrama de contexto.
- [x] Cada flujo del diagrama de contexto tiene al menos una necesidad asociada.
- [x] Hay al menos una necesidad por stakeholder (N01–N05).
- [x] La columna «Crítico» está justificada para las cinco necesidades.
