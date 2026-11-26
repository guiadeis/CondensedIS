# A0.1 — Ficha de Preparación

> **Artefacto A0.1 (obligatorio)** · Fase 0 – Preparación · CondensedIS v0.1.0

| Campo | Valor |
| --- | --- |
| **Nombre del Sistema de Interés (SoI)** | **SGTH** — Sistema de Gestión de Triaje y Turnos Hospitalarios |
| **Organización / entorno** | Hospital Metropolitano del Sur — Sala de Urgencias |
| **Fecha** | __________ |
| **Ingeniero de Sistemas** | __________ |
| **Versión de la ficha** | 1.0 (versión única validada) |

---

## 1. Frontera del sistema

### Incluye explícitamente

1. **Captura de datos preliminares e identificación** del paciente en el punto de ingreso a la Sala de Urgencias.
2. **Registro de constantes vitales y escala de dolor** tomados por el personal de enfermería de triaje.
3. **Evaluación de la gravedad clínica** del paciente y asignación de un **nivel de urgencia** según el protocolo oficial de 5 niveles.
4. **Gestión y reordenamiento dinámico de la cola de espera** por prioridad clínica (no por orden de llegada).
5. **Emisión de turnos** al paciente con su nivel de urgencia y tiempo máximo normativo asociado.
6. **Llamado del siguiente paciente** a los consultorios, ordenado estrictamente por gravedad.
7. **Vigilancia de tiempos de espera** frente a los máximos normativos por nivel.
8. **Emisión de alertas de saturación** a la Dirección del Hospital cuando la ocupación supera el 85 % o hay pacientes en riesgo de exceder su tiempo límite.

### Excluye explícitamente

| Exclusión | Responsable actual (fuera del SoI) |
| --- | --- |
| Historia clínica detallada y tratamientos de largo plazo | Sistema HIS central del hospital |
| Caja, cobros y facturación médica | Área administrativa / sistema de facturación |
| Farmacia y entrega física de medicamentos | Servicio de farmacia |
| Diagnóstico definitivo y decisión terapéutica | Personal médico de consultorios (el SGTH solo entrega el orden de atención) |
| Asignación de personal por turno y gestión de camas de hospitalización | Dirección del Hospital |

**Prueba de frontera:** cualquier función que un tercero proponga puede clasificarse sin ambigüedad. Ejemplo: «calcular la dosis de un medicamento» → **fuera** (farmacia / decisión clínica). «Reordenar la cola porque un paciente empeoró» → **dentro**.

---

## 2. Restricciones globales

| ID | Restricción | Tipo | Origen |
| --- | --- | --- | --- |
| **RG01** | El tiempo total de procesamiento en la estación de triaje — desde la toma de datos hasta la emisión del nivel de urgencia — **no debe superar 3 minutos por paciente**. | Desempeño | Caso 1, §3 (Restricción de Desempeño) |
| **RG02** | La clasificación debe seguir obligatoriamente el **Protocolo de Triaje de 5 niveles** con sus tiempos máximos de atención (Nivel 1 Inmediato, Nivel 2 15 min, Nivel 3 60 min, Niveles 4 y 5 según protocolo) | Normativa | S04 – Ente Regulador de Salud |
| **RG03** | La notificación a la Dirección debe ser **automática e inmediata** al superar el **85 % de ocupación** de la sala o al detectar riesgo de exceso de tiempo normativo. | Operativa | S05 – Dirección del Hospital |
| **RG04** | La prioridad de atención se determina **exclusivamente por gravedad clínica**, nunca por orden de llegada. | Operativa | Necesidad del negocio (corrige la práctica FIFO actual) |

---

## 3. Stakeholders clave identificados (máx. 6)

| ID | Stakeholder |
| --- | --- |
| S01 | Paciente |
| S02 | Personal de Enfermería de Triaje |
| S03 | Personal Médico de Consultorios |
| S04 | Ente Regulador de Salud |
| S05 | Dirección del Hospital |

Detalle completo en [`V0_tabla_stakeholders.md`](V0_tabla_stakeholders.md) (A0.2).

---

## 4. Verificación de la puerta de calidad (Fase 0)

- [x] El SoI tiene un nombre claro y único (**SGTH**), distinto de los sistemas vecinos (HIS central, facturación, farmacia).
- [x] Se identificaron 5 stakeholders clave (dentro del rango recomendado de 7 ± 2).
- [x] La frontera incluye y excluye de forma explícita y auditable.
- [x] Existe al menos una restricción global registrada (RG01 – RG04).
- [x] No se diseñó ninguna solución tecnológica en esta fase.

**Salida de Fase 0:** ✅ Ficha completa → se habilita la Fase 1.
