# A3.2 — Diagrama de Bloques Lógicos

> **Artefacto A3.2 (obligatorio)** · Fase 3 – Vista Lógica · CondensedIS v0.1.0

Cada rectángulo es un subsistema lógico; cada flecha es una interacción **unidireccional** y etiquetada. No hay flechas hacia el exterior del diagrama: las once interacciones con el entorno ya quedaron capturadas en la Vista Operacional (A1.1), y aquí solo se representa cómo se relacionan los subsistemas entre sí.

## Diagrama

```mermaid
flowchart TD
    SUB01["SUB01 · Gestor de Admisión"]
    SUB02["SUB02 · Clasificador de Urgencia"]
    SUB03["SUB03 · Emisor de Turnos"]
    SUB04["SUB04 · Gestor de Cola Priorizada"]
    SUB05["SUB05 · Vigilante Normativo"]
    SUB06["SUB06 · Detector de Saturación"]

    SUB01 -- "I01 · solicita clasificación del paciente admitido" --> SUB02
    SUB01 -- "I02 · solicita comprobante y turno del paciente" --> SUB03
    SUB02 -- "I03 · envía nivel de urgencia asignado" --> SUB03
    SUB02 -- "I04 · envía prioridad clínica vigente" --> SUB04
    SUB03 -- "I05 · informa turno emitido y su vigencia" --> SUB04
    SUB04 -- "I06 · solicita reevaluación del paciente" --> SUB02
    SUB04 -- "I07 · informa inicio del tiempo de espera" --> SUB05
    SUB05 -- "I08 · advierte riesgo de exceder el tiempo máximo" --> SUB04
    SUB05 -- "I09 · entrega estado de cumplimiento por nivel" --> SUB06
    SUB04 -- "I10 · informa ocupación de la cola" --> SUB06
```

---

## Tabla de aristas

| ID | Origen | Destino | Etiqueta | Tipo de flujo | Propósito |
| --- | --- | --- | --- | --- | --- |
| **I01** | SUB01. Gestor de Admisión | SUB02. Clasificador de Urgencia | solicita clasificación del paciente admitido | Información | Disparar la clasificación en cuanto el paciente queda registrado |
| **I02** | SUB01. Gestor de Admisión | SUB03. Emisor de Turnos | solicita comprobante y turno del paciente | Información | Vincular el turno al episodio de ingreso ya registrado |
| **I03** | SUB02. Clasificador de Urgencia | SUB03. Emisor de Turnos | envía nivel de urgencia asignado | Información | Que el turno impreso lleve el nivel y su tiempo máximo |
| **I04** | SUB02. Clasificador de Urgencia | SUB04. Gestor de Cola Priorizada | envía prioridad clínica vigente | Información | Que la cola se ordene por gravedad |
| **I05** | SUB03. Emisor de Turnos | SUB04. Gestor de Cola Priorizada | informa turno emitido y su vigencia | Información | Identificar al paciente ya turnado y evitar llamados duplicados |
| **I06** | SUB04. Gestor de Cola Priorizada | SUB02. Clasificador de Urgencia | solicita reevaluación del paciente | Control | Cerrar el bucle de reevaluación cuando aparece nueva evidencia o riesgo temporal |
| **I07** | SUB04. Gestor de Cola Priorizada | SUB05. Vigilante Normativo | informa inicio del tiempo de espera | Información | Arrancar el cronómetro normativo del paciente en cola |
| **I08** | SUB05. Vigilante Normativo | SUB04. Gestor de Cola Priorizada | advierte riesgo de exceder el tiempo máximo | Control | Forzar el reordenamiento o la reevaluación antes del incumplimiento |
| **I09** | SUB05. Vigilante Normativo | SUB06. Detector de Saturación | entrega estado de cumplimiento por nivel | Información | Alimentar la detección de riesgo agregado de la sala |
| **I10** | SUB04. Gestor de Cola Priorizada | SUB06. Detector de Saturación | informa ocupación de la cola | Información | Alimentar el cálculo de ocupación frente al umbral del 85 % |

**Total: 10 interacciones unidireccionales**, ninguna bidireccional.

---

## Cumplimiento de las reglas estrictas de la metodología

| Regla (Fase 3 / Apéndice E) | Cumplimiento |
| --- | --- |
| No hay flechas que entren o salgan del diagrama general | ✅ Las 10 aristas conectan dos subsistemas. Los flujos FW01–FW11 quedan fuera, en la Vista Operacional |
| Cada flecha tiene una etiqueta corta y accionable | ✅ Verbos de acción: «solicita», «envía», «informa», «advierte», «entrega» |
| No se permiten flechas bidireccionales | ✅ Donde hay dos flujos en sentidos opuestos se dibujaron dos aristas separadas con etiqueta propia (SUB02⇄SUB04 vía I04/I06 y SUB04⇄SUB05 vía I07/I08) |
| Disposición sin cruces innecesarios | ✅ Orden arriba→abajo: admisión y clasificación en la parte alta, cola en el centro, vigilancia y detección al final |
| Nombres sin tecnología | ✅ Solo sustantivos de agente lógicos |

---

## Lectura sistémica del diagrama

- **No es una cadena lineal.** SUB04 recibe de tres subsistemas (SUB02, SUB03, SUB05) y envía a tres (SUB02, SUB05, SUB06), lo que lo convierte en el nodo de coordinación del sistema.
- **Existen dos caminos cerrados** (SUB02→SUB03→SUB04→SUB02 y SUB04→SUB05→SUB04), que son los bucles de retroalimentación documentados en A3.4.
- **SUB06 es un sumidero interno por diseño:** recibe de SUB05 y SUB04 y no devuelve nada a los subsistemas, porque su salida cruza la frontera hacia S05 (FW11). Se verificó que esto es una decisión consciente y no una flecha olvidada.
- **SUB01 solo emite:** es el punto de entrada del sistema (recibe FW01 del exterior) y no necesita realimentación interna para cumplir su responsabilidad.

---

## Criterios de salida (puerta de calidad)

- [x] El diagrama no incluye flechas hacia el exterior.
- [x] Ninguna flecha es bidireccional.
- [x] Todos los subsistemas de A3.1 aparecen en el diagrama.
- [x] Ningún subsistema queda con 0 interacciones.
- [x] Cada etiqueta describe la interacción con un verbo, no con un sustantivo genérico como «datos».
