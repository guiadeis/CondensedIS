# Auditoría de Acoplamiento

> **Entregable pedido explícitamente por el Caso 1** (§4.4) · Fase 3 – Vista Lógica · CondensedIS v0.1.0
> Aplica el paso 3.6 de la metodología: contar interacciones por subsistema y emitir el semáforo de entropía.

## Método

Para cada subsistema se suman las **flechas entrantes + flechas salientes** del diagrama de bloques lógicos (A3.2), sin contar las que van hacia sí mismo. Semáforo de la metodología:

| Rango | Color | Lectura |
| --- | --- | --- |
| 0 – 4 | 🟢 Verde | Acoplamiento sano |
| 5 – 7 | 🟡 Amarillo | Aceptable, revisar si alguna interacción es redundante |
| > 7 | 🔴 Rojo | Alta entropía; dividir el subsistema |

## Conteo

| Subsistema | Interacciones entrantes | Interacciones salientes | Total | Semáforo |
| --- | --- | --- | --- | --- |
| SUB01. Gestor de Admisión | 0 | 2 (I01, I02) | **2** | 🟢 Verde |
| SUB02. Clasificador de Urgencia | 2 (I01, I06) | 2 (I03, I04) | **4** | 🟢 Verde |
| SUB03. Emisor de Turnos | 2 (I02, I03) | 1 (I05) | **3** | 🟢 Verde |
| SUB04. Gestor de Cola Priorizada | 3 (I04, I05, I08) | 3 (I06, I07, I10) | **6** | 🟡 Amarillo |
| SUB05. Vigilante Normativo | 1 (I07) | 2 (I08, I09) | **3** | 🟢 Verde |
| SUB06. Detector de Saturación | 2 (I09, I10) | 0 | **2** | 🟢 Verde |
| **Total de aristas (10, contadas una vez)** | — | — | **20** | — |

**Estadísticas:** máximo = 6 (SUB04) · mínimo = 2 (SUB01, SUB06) · promedio = 3,33 · subsistemas en rojo = 0 · subsistemas con 0 interacciones = 0.

---

## Justificación de los casos particulares

### SUB04 · Gestor de Cola Priorizada — 🟡 6 interacciones (el máximo del sistema)

No supera el umbral de 7, pero se documenta el porqué para que sea una decisión consciente y no un descuido:

1. **Es el coordinador de la teleología del sistema.** El SGTH existe para «ordenar el flujo de atención por gravedad»; el subsistema que materializa ese orden necesariamente toca la prioridad (de SUB02), la identidad turnada (de SUB03), el riesgo temporal (de SUB05) y alimenta la detección de saturación (a SUB06).
2. **Sus 6 interacciones son funcionalmente distintas**: ninguna es redundante. I04 transporta prioridad, I05 vigencia de turno, I08 advertencia de riesgo, I06 solicitud de reevaluación, I07 inicio de cronómetro, I10 ocupación de la cola. Si se eliminara cualquiera, se perdería una capacidad funcional completa (CF04 dejaría de poder ordenar o de realimentarse).
3. **¿Puede dividirse?** Se evaluó separar un «Reordenador» de un «Cronometrador», pero ambas responsabilidades operan sobre el mismo objeto (la cola de espera) y sobre el mismo estado; la división introduciría una interacción nueva entre los dos fragmentos, aumentando el total de aristas y la entropía global. **Decisión: no se divide, se acepta en amarillo con justificación.**
4. **Mitigación aplicada:** la vigilancia temporal se extrajo a SUB05 en lugar de dejarla dentro de la cola, de modo que la responsabilidad de *medir contra la norma* no quede acoplada a la responsabilidad de *ordenar*. Sin esa extracción, SUB04 tendría 8+ interacciones (rojo).

### SUB01 · Gestor de Admisión — 🟢 2 interacciones (sin entrantes)

Tiene cero interacciones **entrantes** porque es el punto de entrada del sistema: se activa con FW01, que viene del exterior y no de otro subsistema. No es un subsistema aislado: emite 2 flujos y es indispensable para que exista un episodio que clasificar y turnar. Se declara explícitamente para descartar la alerta de «subsistema huérfano».

### SUB06 · Detector de Saturación — 🟢 2 interacciones (sin salientes)

Tiene cero interacciones **salientes** hacia otros subsistemas porque su producto (FW11) cruza la frontera hacia S05 (Dirección del Hospital) y no se consume internamente. Tampoco es un sumidero pasivo: sintetiza dos fuentes (cumplimiento normativo de SUB05 y ocupación de la cola de SUB04) para emitir la alerta. Se verificó que no falta ninguna flecha de retorno: la alerta no debe modificar la cola, solo informar al exterior.

### Pares con flujos en ambos sentidos

| Par | Flujos | ¿Bidireccional? |
| --- | --- | --- |
| SUB02 ⇄ SUB04 | I04 (prioridad, SUB02→SUB04) e I06 (solicitud de reevaluación, SUB04→SUB02) | **No.** Son dos aristas unidireccionales independientes con etiquetas y propósitos distintos, conforme al Apéndice E |
| SUB04 ⇄ SUB05 | I07 (inicio de cronómetro, SUB04→SUB05) e I08 (advertencia de riesgo, SUB05→SUB04) | **No.** Igual que el caso anterior: sentidos opuestos, flujos distintos |

---

## Conclusión de la auditoría

| Criterio de la puerta de calidad (Fase 3) | Resultado |
| --- | --- |
| Ningún subsistema supera 7 interacciones | ✅ Cumple (máximo 6) |
| Ningún subsistema con 0 interacciones | ✅ Cumple (mínimo 2) |
| Subsistemas en amarillo justificados | ✅ SUB04 justificado arriba |
| Refinamiento requerido | ✅ Ninguno; no se dividió ni fusionó ningún subsistema |
| Riesgo residual | El sistema depende de un nodo coordinador (SUB04); si se degrada, la cola pierde orden. Se registra como riesgo **R-01** en el acta de validación (A4.3) |
