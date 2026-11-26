# A3.1 — Tabla de Subsistemas Lógicos

> **Artefacto A3.1 (obligatorio)** · Fase 3 – Vista Lógica · CondensedIS v0.1.0

Los subsistemas son **cajas grises**: se conoce su responsabilidad pero no su implementación. Los nombres son sustantivos lógicos; no aparece ninguna tecnología (ni base de datos, ni lenguaje, ni framework, ni protocolo).

## Tabla de subsistemas (matriz capacidad → subsistema)

| ID | Subsistema | Responsabilidad (una frase) | Capacidades funcionales asignadas |
| --- | --- | --- | --- |
| **SUB01** | **Gestor de Admisión** | Registra la llegada del paciente y emite la constancia de su ingreso al episodio de urgencias | • CF01. Registrar el ingreso e identificación del paciente |
| **SUB02** | **Clasificador de Urgencia** | Determina el nivel de urgencia 1–5 del paciente aplicando el protocolo vigente a sus constantes vitales, y lo reevalúa cuando cambia la evidencia clínica | • CF02. Clasificar la urgencia clínica del paciente |
| **SUB03** | **Emisor de Turnos** | Materializa y entrega al paciente el turno con su nivel de urgencia y el tiempo máximo normativo asociado | • CF03. Emitir el turno priorizado del paciente |
| **SUB04** | **Gestor de Cola Priorizada** | Mantiene la cola de espera ordenada por gravedad y decide a quién corresponde el siguiente llamado | • CF04. Gestionar la cola de espera ordenada por gravedad |
| **SUB05** | **Vigilante Normativo** | Mide el tiempo de espera acumulado de cada paciente contra el máximo normativo y produce la evidencia de cumplimiento | • CF05. Vigilar los tiempos de espera frente a los máximos normativos |
| **SUB06** | **Detector de Saturación** | Evalúa la ocupación de la sala contra el umbral declarado y emite la alerta cuando se supera o cuando hay riesgo de incumplimiento | • CF06. Detectar la saturación operativa y el riesgo de incumplimiento |

---

## Matriz inversa (capacidad → subsistema)

Verifica la regla de la Fase 3: **toda capacidad funcional tiene al menos un subsistema responsable**. No hay relaciones 1:1 obligatorias, pero en el SGTH la cohesión resultó limpia.

| Capacidad funcional | Subsistema responsable | ¿Cubierta? |
| --- | --- | --- |
| CF01. Registrar el ingreso e identificación | SUB01. Gestor de Admisión | ✅ |
| CF02. Clasificar la urgencia clínica | SUB02. Clasificador de Urgencia | ✅ |
| CF03. Emitir el turno priorizado | SUB03. Emisor de Turnos | ✅ |
| CF04. Gestionar la cola ordenada por gravedad | SUB04. Gestor de Cola Priorizada | ✅ |
| CF05. Vigilar los tiempos máximos normativos | SUB05. Vigilante Normativo | ✅ |
| CF06. Detectar la saturación y el riesgo | SUB06. Detector de Saturación | ✅ |

**Cobertura: 6 de 6 capacidades asignadas.**

---

## Criterio de agrupación aplicado (paso 3.1)

Se agrupó por **afinidad sobre el mismo objeto del mundo real**:

| Grupo | Capacidad(es) | Objeto/sustancia sobre el que trabaja |
| --- | --- | --- |
| Admisión | CF01 | El episodio de urgencias del paciente (su registro de ingreso) |
| Clasificación | CF02 | La gravedad clínica del paciente |
| Turnos | CF03 | El documento de turno que ve el paciente |
| Cola | CF04 | El orden de atención vigente |
| Cumplimiento | CF05 | La evidencia temporal frente a la norma |
| Saturación | CF06 | La ocupación de la sala |

Cada grupo terminó con **una sola capacidad**, por lo que no hubo fusión de grupos ni necesidad de dividir subsistemas posteriormente. Los nombres siguen la recomendación de la metodología (sustantivos con sufijo de agente: Gestor, Clasificador, Emisor, Gestor, Vigilante, Detector).

**Nombres descartados por ser tecnológicos o prematuros:** «Base de datos de pacientes», «API de triaje», «Motor de reglas», «Servicio de notificaciones», «Panel web». Ninguno describe responsabilidad lógica, todos comprometen una tecnología.

---

## Criterios de salida (puerta de calidad)

- [x] Cada capacidad funcional de la Fase 2 está asignada a al menos un subsistema.
- [x] Ningún subsistema tiene nombre tecnológico.
- [x] Todos los subsistemas tienen responsabilidad declarada en una sola frase.
- [x] Los subsistemas son 6 (> 4, por lo que se elabora la matriz de interacción A3.3).
