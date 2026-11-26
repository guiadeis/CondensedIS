# A1.2 — Tabla de Flujos que Cruzan la Frontera

> **Artefacto A1.2 (opcional)** · Fase 1 – Vista Operacional · CondensedIS v0.1.0

Inventario completo de los once flujos que atraviesan la frontera del SGTH. Cinco son entradas y seis son salidas.

| ID | Flujo | Entrada / Salida | Desde / Hacia | Stakeholder | Contenido del flujo |
| --- | --- | --- | --- | --- | --- |
| **FW01** | Identificación y motivo de consulta | **Entrada** | Desde | S01. Paciente | Documento de identidad, datos demográficos mínimos y motivo declarado de la consulta |
| **FW02** | Constantes vitales y escala de dolor | **Entrada** | Desde | S02. Enfermería de Triaje | Presión arterial, frecuencia cardíaca, saturación de O₂, temperatura y escala de dolor |
| **FW03** | Protocolo de triaje y tiempos máximos | **Entrada** | Desde | S04. Ente Regulador de Salud | Cinco niveles de urgencia y el tiempo máximo de atención recomendado para cada uno |
| **FW04** | Disponibilidad de box y cierre de atención | **Entrada** | Desde | S03. Personal Médico | Box liberado o disponible, y fin de la atención de un paciente |
| **FW05** | Capacidad de sala y umbral de saturación | **Entrada** | Desde | S05. Dirección del Hospital | Capacidad instalada de la sala y umbral de ocupación declarado (85 %) |
| **FW06** | Comprobante de ingreso | **Salida** | Hacia | S01. Paciente | Constancia de que el paciente quedó registrado en el episodio de urgencias |
| **FW07** | Turno priorizado | **Salida** | Hacia | S01. Paciente | Ticket con número de turno y nivel de urgencia asignado |
| **FW08** | Nivel de urgencia calculado | **Salida** | Hacia | S02. Enfermería de Triaje | Nivel de urgencia 1–5 con su justificación clínica, para confirmación de enfermería |
| **FW09** | Llamado del siguiente paciente priorizado | **Salida** | Hacia | S03. Personal Médico | Identificación del siguiente paciente a atender y su nivel de urgencia |
| **FW10** | Reporte de cumplimiento de tiempos normativos | **Salida** | Hacia | S04. Ente Regulador de Salud | Tiempos de espera observados frente a los máximos normativos, por nivel |
| **FW11** | Alerta de saturación y riesgo de incumplimiento | **Salida** | Hacia | S05. Dirección del Hospital | Aviso cuando la ocupación supera el 85 % o cuando un paciente está en riesgo de exceder su tiempo límite |

---

## Lectura de cada fila

- **FW01. Identificación y motivo de consulta** es un flujo tipo **Entrada**, **Desde** el stakeholder **S01. Paciente**.
- **FW02. Constantes vitales y escala de dolor** es un flujo tipo **Entrada**, **Desde** el stakeholder **S02. Enfermería de Triaje**.
- **FW03. Protocolo de triaje y tiempos máximos** es un flujo tipo **Entrada**, **Desde** el stakeholder **S04. Ente Regulador de Salud**.
- **FW04. Disponibilidad de box y cierre de atención** es un flujo tipo **Entrada**, **Desde** el stakeholder **S03. Personal Médico**.
- **FW05. Capacidad de sala y umbral de saturación** es un flujo tipo **Entrada**, **Desde** el stakeholder **S05. Dirección del Hospital**.
- **FW06. Comprobante de ingreso** es un flujo tipo **Salida**, **Hacia** el stakeholder **S01. Paciente**.
- **FW07. Turno priorizado** es un flujo tipo **Salida**, **Hacia** el stakeholder **S01. Paciente**.
- **FW08. Nivel de urgencia calculado** es un flujo tipo **Salida**, **Hacia** el stakeholder **S02. Enfermería de Triaje**.
- **FW09. Llamado del siguiente paciente priorizado** es un flujo tipo **Salida**, **Hacia** el stakeholder **S03. Personal Médico**.
- **FW10. Reporte de cumplimiento de tiempos normativos** es un flujo tipo **Salida**, **Hacia** el stakeholder **S04. Ente Regulador de Salud**.
- **FW11. Alerta de saturación y riesgo de incumplimiento** es un flujo tipo **Salida**, **Hacia** el stakeholder **S05. Dirección del Hospital**.

---

## Resumen por stakeholder

| Stakeholder | Entradas al SoI | Salidas del SoI | Total |
| --- | --- | --- | --- |
| S01. Paciente | FW01 | FW06, FW07 | 3 |
| S02. Enfermería de Triaje | FW02 | FW08 | 2 |
| S03. Personal Médico | FW04 | FW09 | 2 |
| S04. Ente Regulador de Salud | FW03 | FW10 | 2 |
| S05. Dirección del Hospital | FW05 | FW11 | 2 |
| **Total** | **5** | **6** | **11** |

---

## Nota sobre el HIS central

El sistema de historia clínica (HIS) del hospital **no** aparece como *stakeholder* de este diagrama: la Ficha de Preparación (A0.1) excluye explícitamente la historia clínica detallada y los tratamientos de largo plazo del alcance del SGTH. Si en una iteración futura el SGTH debiera entregar o consumir datos clínicos del HIS, se añadiría un flujo FW12 y una necesidad operacional asociada, y se actualizaría la frontera.
