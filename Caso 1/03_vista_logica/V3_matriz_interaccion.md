# A3.3 — Matriz de Interacción

> **Artefacto A3.3 (opcional, altamente recomendada para sistemas con más de 4 subsistemas)** · Fase 3 – Vista Lógica · CondensedIS v0.1.0

El SGTH tiene 6 subsistemas, por lo que la matriz es pertinente. Cada celda (fila *i*, columna *j*) indica el flujo que va **desde** el subsistema *i* **hacia** el subsistema *j*. La diagonal se marca con «—» porque un subsistema no se relaciona consigo mismo.

## Matriz cuadrada

| Desde \ Hacia | SUB01. Gestor de Admisión | SUB02. Clasificador de Urgencia | SUB03. Emisor de Turnos | SUB04. Gestor de Cola Priorizada | SUB05. Vigilante Normativo | SUB06. Detector de Saturación |
| --- | --- | --- | --- | --- | --- | --- |
| **SUB01. Gestor de Admisión** | — | I01 · solicita clasificación del paciente admitido | I02 · solicita comprobante y turno del paciente |  |  |  |
| **SUB02. Clasificador de Urgencia** |  | — | I03 · envía nivel de urgencia asignado | I04 · envía prioridad clínica vigente |  |  |
| **SUB03. Emisor de Turnos** |  |  | — | I05 · informa turno emitido y su vigencia |  |  |
| **SUB04. Gestor de Cola Priorizada** |  | I06 · solicita reevaluación del paciente |  | — | I07 · informa inicio del tiempo de espera | I10 · informa ocupación de la cola |
| **SUB05. Vigilante Normativo** |  |  |  | I08 · advierte riesgo de exceder el tiempo máximo | — | I09 · entrega estado de cumplimiento por nivel |
| **SUB06. Detector de Saturación** |  |  |  |  |  | — |

---

## Densidad por fila y por columna

| Subsistema | Salientes (fila) | Entrantes (columna) | Total | Densidad |
| --- | --- | --- | --- | --- |
| SUB01. Gestor de Admisión | 2 (I01, I02) | 0 | **2** | 🟢 Verde |
| SUB02. Clasificador de Urgencia | 2 (I03, I04) | 2 (I01, I06) | **4** | 🟢 Verde |
| SUB03. Emisor de Turnos | 1 (I05) | 2 (I02, I03) | **3** | 🟢 Verde |
| SUB04. Gestor de Cola Priorizada | 3 (I06, I07, I10) | 3 (I04, I05, I08) | **6** | 🟡 Amarillo |
| SUB05. Vigilante Normativo | 2 (I08, I09) | 1 (I07) | **3** | 🟢 Verde |
| SUB06. Detector de Saturación | 0 | 2 (I09, I10) | **2** | 🟢 Verde |
| **Total** | **10** | **10** | **20** | — |

Semaforo de la metodología: 🟢 0–4 interacciones · 🟡 5–7 · 🔴 > 7.

---

## Detección de problemas

| Comprobación | Resultado |
| --- | --- |
| ¿Alguna fila **y** columna completamente vacía (subsistema aislado)? | ✅ No. SUB01 y SUB06 tienen una de las dos dimensiones vacía, pero registran interacciones reales (2 cada uno). Se justifican en A3.4/auditoría |
| ¿Alguna fila o columna densamente poblada (> 7)? | ✅ No. El máximo es SUB04 con 6, en amarillo, justificado en `V3_auditoria_acoplamiento.md` |
| ¿Pares con interacción en ambos sentidos? | Sí, dos pares: SUB02⇄SUB04 (I04/I06) y SUB04⇄SUB05 (I07/I08). Ambos son flujos **distintos** con etiquetas distintas, no una flecha bidireccional |
| ¿Celdas con más de un flujo? | No. Cada par ordenado tiene exactamente un flujo, lo que mantiene la matriz legible |

---

## Interpretación

- **SUB04 es el nodo coordinador:** fila y columna densas. Concentra la información de prioridad (de SUB02), de turno (de SUB03) y de riesgo temporal (de SUB05), y distribuye reevaluación, cronometraje y ocupación. Es el acoplamiento esperable en un sistema cuya teleología es *ordenar el flujo de atención*.
- **SUB01 y SUB06 son terminales:** el primero en el extremo de entrada (solo solicita), el segundo en el extremo de salida (solo recibe y notifica al exterior). Su bajo conteo no indica aislamiento, sino especialización.
- **Ninguna celda fuera de la diagonal queda vacía donde el diagrama dibuja una flecha**, y ninguna flecha del diagrama falta en la matriz: las 10 aristas coinciden exactamente entre A3.2 y esta matriz.
