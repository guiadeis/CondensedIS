# A0.2 — Tabla de Stakeholders Clave

> **Artefacto A0.2 (obligatorio)** · Fase 0 – Preparación · CondensedIS v0.1.0

Los stakeholders listados son **actores externos al SoI**: personas, roles organizacionales o entidades que intercambian flujos con el sistema. Ningún componente interno (base de datos, módulo, cola de espera) aparece aquí.

## Tabla de stakeholders

| ID | Stakeholder | Descripción | Rol respecto al SoI | Interés principal | Expectativa sobre el sistema |
| --- | --- | --- | --- | --- | --- |
| **S01** | **Paciente** | Persona que llega a la Sala de Urgencias buscando atención médica | **Emisor y receptor** (entrega identificación y motivo de consulta; recibe comprobante y turno) | Ser atendido a tiempo según su gravedad real | Recibir un ticket claro con su turno y saber que su estado de salud será atendido a tiempo |
| **S02** | **Personal de Enfermería de Triaje** | Profesional que evalúa físicamente al paciente e ingresa sus constantes vitales | **Emisor y receptor** (entrega constantes vitales; recibe el nivel de urgencia calculado) | Aplicar el protocolo correctamente y rápido | Que el sistema le devuelva o calcule la prioridad clínica según el protocolo oficial |
| **S03** | **Personal Médico de Consultorios** | Médicos que atienden en los boxes de urgencia | **Emisor y receptor** (informa disponibilidad y cierre de atención; recibe el llamado del siguiente paciente) | Atender primero a los casos más graves | Recibir automáticamente la llamada del siguiente paciente ordenado por gravedad médica, no por orden de llegada |
| **S04** | **Ente Regulador de Salud** | Entidad externa que establece y fiscaliza las normativas de atención de urgencias | **Emisor y receptor** (impone el protocolo y los tiempos máximos; recibe evidencia de cumplimiento) | Cumplimiento verificable de la normativa | Exigir el cumplimiento obligatorio del Protocolo de Triaje de 5 niveles con tiempos máximos de atención |
| **S05** | **Dirección del Hospital** | Gestión ejecutiva del hospital | **Emisor y receptor** (declara la capacidad de la sala y el umbral de saturación; recibe alertas) | Visibilidad anticipada del colapso de la sala | Recibir notificación automática e inmediata si la ocupación supera el 85 % o si hay pacientes en riesgo de exceder su tiempo límite |

---

## Verificación de cantidad

| Regla CondensedIS | Resultado |
| --- | --- |
| Recomendación de 7 ± 2 stakeholders | **5 stakeholders** → dentro del rango, sin necesidad de agrupar |
| Todos los stakeholders son externos al SoI | ✅ Sí (el HIS central, la caja y la farmacia quedaron como *exclusiones de frontera*, no como actores) |
| Cada stakeholder aparece en el diagrama de contexto de la Fase 1 | ✅ Sí (S01–S05, ver A1.1) |

---

## Criterios de salida (puerta de calidad)

- [x] Cada stakeholder tiene al menos un flujo de entrada o salida en la Fase 1.
- [x] Cada stakeholder tiene al menos una necesidad operacional en A1.3.
- [x] No hay stakeholders internos ni componentes técnicos en la lista.
- [x] Los IDs S01–S05 se mantienen estables en todas las fases posteriores.
