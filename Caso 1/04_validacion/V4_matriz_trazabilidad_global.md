# A4.1 — Matriz de Trazabilidad Global

> **Artefacto A4.1 (obligatorio)** · Fase 4 – Validación de Consistencia · CondensedIS v0.1.0

Conecta las tres vistas: **necesidad operacional (Fase 1) → capacidad funcional (Fase 2) → subsistema responsable (Fase 3)**. Si una fila no se puede completar, la arquitectura tiene una trazabilidad rota y debe volver a la fase correspondiente.

## Matriz principal (N → CF → SUB)

| ID Necesidad Operacional (Fase 1) | Capacidad(es) Funcional(es) que la satisfacen (Fase 2) | Subsistema(s) responsable(s) (Fase 3) | ¿Cumple? |
| --- | --- | --- | --- |
| **N01** – El paciente necesita un turno claro con su nivel de urgencia y la certeza de ser atendido a tiempo | CF01. Registrar el ingreso e identificación<br/>CF03. Emitir el turno priorizado | SUB01. Gestor de Admisión<br/>SUB03. Emisor de Turnos | **Sí** |
| **N02** – Enfermería de Triaje necesita la prioridad clínica calculada según el protocolo oficial | CF02. Clasificar la urgencia clínica<br/>CF03. Emitir el turno priorizado | SUB02. Clasificador de Urgencia<br/>SUB03. Emisor de Turnos | **Sí** |
| **N03** – El personal médico necesita el llamado del siguiente paciente ordenado por gravedad | CF04. Gestionar la cola de espera ordenada por gravedad | SUB04. Gestor de Cola Priorizada | **Sí** |
| **N04** – El Ente Regulador necesita verificar de forma auditable el cumplimiento del protocolo y de los tiempos máximos | CF05. Vigilar los tiempos de espera frente a los máximos normativos | SUB05. Vigilante Normativo | **Sí** |
| **N05** – La Dirección necesita ser notificada de inmediato ante saturación o riesgo de incumplimiento | CF06. Detectar la saturación operativa y el riesgo de incumplimiento | SUB06. Detector de Saturación | **Sí** |

**Resultado: 5 de 5 necesidades cubiertas. 0 filas con «No».**

---

## Trazabilidad inversa (CF → N)

Verifica que ninguna capacidad funcional exista sin una necesidad que la justifique (paso 4.2).

| Capacidad funcional | Necesidad(es) que la justifican | ¿Huérfana? |
| --- | --- | --- |
| CF01. Registrar el ingreso e identificación | N01 | No |
| CF02. Clasificar la urgencia clínica | N02 | No |
| CF03. Emitir el turno priorizado | N01, N02 | No |
| CF04. Gestionar la cola de espera ordenada por gravedad | N03 | No |
| CF05. Vigilar los tiempos de espera frente a los máximos normativos | N04 | No |
| CF06. Detectar la saturación operativa y el riesgo de incumplimiento | N05 | No |

**6 de 6 capacidades con al menos una necesidad asociada.**

---

## Trazabilidad inversa (SUB → CF → N)

Verifica que ningún subsistema exista sin responsabilidad funcional (paso 4.2).

| Subsistema | Capacidad(es) que realiza | Necesidad(es) alcanzada(s) | ¿Huérfano? |
| --- | --- | --- | --- |
| SUB01. Gestor de Admisión | CF01 | N01 | No |
| SUB02. Clasificador de Urgencia | CF02 | N02 | No |
| SUB03. Emisor de Turnos | CF03 | N01, N02 | No |
| SUB04. Gestor de Cola Priorizada | CF04 | N03 | No |
| SUB05. Vigilante Normativo | CF05 | N04 | No |
| SUB06. Detector de Saturación | CF06 | N05 | No |

**6 de 6 subsistemas con al menos una capacidad asignada.**

---

## Trazabilidad de flujos externos (FW → CF)

Cierra el circuito con la Vista Operacional: cada flujo que cruza la frontera debe ser consumido o producido por alguna capacidad.

| Flujo (A1.2) | Tipo | Capacidad que lo consume / produce |
| --- | --- | --- |
| FW01. Identificación y motivo de consulta | Entrada | CF01, CF03 |
| FW02. Constantes vitales y escala de dolor | Entrada | CF02 |
| FW03. Protocolo de triaje y tiempos máximos | Entrada | CF02, CF05 |
| FW04. Disponibilidad de box y cierre de atención | Entrada | CF04 |
| FW05. Capacidad de sala y umbral de saturación | Entrada | CF06 |
| FW06. Comprobante de ingreso | Salida | CF01 |
| FW07. Turno priorizado | Salida | CF03 |
| FW08. Nivel de urgencia calculado | Salida | CF02 |
| FW09. Llamado del siguiente paciente priorizado | Salida | CF04 |
| FW10. Reporte de cumplimiento de tiempos normativos | Salida | CF05 |
| FW11. Alerta de saturación y riesgo de incumplimiento | Salida | CF06 |

**11 de 11 flujos cubiertos.**

---

## Lectura de la matriz

- La relación N→CF es **N:M**, como anticipa la metodología: N01 y N02 requieren dos capacidades cada una; CF03 sirve a dos necesidades.
- Ninguna necesidad depende de un único subsistema aislado: N01 y N02 son atendidas por dos subsistemas cooperantes, lo que reduce el riesgo de punto único de falla en la atención al paciente.
- Los cinco stakeholders de la Fase 0 aparecen al menos una vez en la columna de necesidades, sin excepción.

---

## Criterios de salida (puerta de calidad)

- [x] Toda necesidad operacional tiene al menos una capacidad funcional que la satisface.
- [x] Toda capacidad funcional tiene al menos un subsistema responsable.
- [x] Toda capacidad funcional sirve a al menos una necesidad.
- [x] Todo subsistema participa en al menos una capacidad funcional.
- [x] Todos los flujos de frontera están cubiertos.
