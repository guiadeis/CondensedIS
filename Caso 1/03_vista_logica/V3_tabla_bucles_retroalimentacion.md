# A3.4 — Tabla de Bucles de Retroalimentación

> **Artefacto A3.4 (opcional, para sistemas con regulación o estabilidad)** · Fase 3 – Vista Lógica · CondensedIS v0.1.0

El SGTH es un sistema de **control del flujo de atención**: su teleología no se cumple con una cadena entrada→proceso→salida, sino manteniendo el orden de atención dentro de los límites normativos. Por eso los bucles son parte central de su arquitectura y no un adorno.

## Bucles identificados

| ID | Bucle | Subsistemas involucrados | Tipo | Propósito (homeostasis) |
| --- | --- | --- | --- | --- |
| **B01** | **Reevaluación por riesgo de incumplimiento:** el Vigilante detecta que un paciente en cola está por exceder su tiempo máximo → el Gestor de Cola pide al Clasificador que lo reevalúe → el Clasificador devuelve una prioridad clínica corregida → la cola se reordena | SUB05 → SUB04 → SUB02 → SUB04 | **Negativa** | Evitar que un paciente exceda el tiempo máximo normativo. El bucle corrige la desviación (riesgo de incumplimiento) **antes** de que ocurra, devolviendo la espera a la zona permitida |
| **B02** | **Re-emisión de turno por cambio de prioridad:** el Clasificador actualiza el nivel de urgencia → el Emisor de Turnos regenera el turno → el Gestor de Cola recibe la vigencia actualizada y reordena | SUB02 → SUB03 → SUB04 → SUB02 | **Negativa** | Mantener coherentes el turno que el paciente tiene en la mano y el orden real de llamado. Sin este bucle, el paciente vería un nivel y sería llamado por otro: la inconsistencia sería el error |

**Total: 2 bucles, ambos de retroalimentación negativa (homeostasis).**

---

## Detalle de cada bucle

### B01 — Reevaluación por riesgo de incumplimiento

**Camino cerrado:** SUB05 (Vigilante Normativo) → **I08** advierte riesgo de exceder el tiempo máximo → SUB04 (Gestor de Cola Priorizada) → **I06** solicita reevaluación del paciente → SUB02 (Clasificador de Urgencia) → **I04** envía prioridad clínica vigente → SUB04.

| Aspecto | Descripción |
| --- | --- |
| Disparador | El tiempo de espera acumulado de un paciente se acerca al máximo normativo de su nivel, o aparece nueva evidencia clínica del paciente |
| Señal de entrada del bucle | Advertencia de riesgo (I08) y/o nuevas constantes vitales |
| Acción correctiva | Reevaluación de la urgencia y consiguiente reordenamiento de la cola |
| Punto de ajuste (*setpoint*) | El tiempo máximo de atención de cada nivel, tal como lo define el protocolo vigente (FW03) |
| Efecto esperado | Reducción de la desviación: el paciente sale de la zona de riesgo antes de incumplir |
| Modo asociado | Se refuerza en **M2 · Saturación** (A2.3) y se activa al salir de **M3 · Contingencia** para reevaluar lo clasificado manualmente |

### B02 — Re-emisión de turno por cambio de prioridad

**Camino cerrado:** SUB02 (Clasificador de Urgencia) → **I03** envía nivel de urgencia asignado → SUB03 (Emisor de Turnos) → **I05** informa turno emitido y su vigencia → SUB04 (Gestor de Cola Priorizada) → **I04/I06** realimenta prioridad y reevaluación → SUB02.

| Aspecto | Descripción |
| --- | --- |
| Disparador | Cambio del nivel de urgencia de un paciente ya turnado |
| Señal de entrada del bucle | Nuevo nivel de urgencia calculado (I03) |
| Acción correctiva | Regeneración del turno del paciente y reordenamiento de la cola |
| Punto de ajuste | Coherencia entre el turno entregado al paciente (FW07) y el orden real de llamado (FW09) |
| Efecto esperado | Elimina la discrepancia entre lo que el paciente cree y lo que el sistema hará |
| Modo asociado | Se inhibe en **M4 · Actualización de protocolo** (CF03 no emite turnos con nivel obsoleto) |

---

## Verificación de que no hay ciclos viciosos (positivos)

| Comprobación | Resultado |
| --- | --- |
| ¿Algún bucle amplifica la desviación en lugar de corregirla? | ✅ No. Ambos bucles actúan contra la desviación: reducen el riesgo de incumplimiento (B01) y eliminan la incoherencia de turno (B02) |
| ¿Existe un bucle en el que cada subsistema espere al anterior sin punto de ajuste externo? | ✅ No. Ambos tienen su punto de ajuste anclado en una referencia externa: el protocolo normativo (FW03) para B01 y el turno emitido para B02 |
| ¿Un bucle puede ejecutarse indefinidamente sin cambiar de estado? | ⚠️ Riesgo identificado: B01 podría ciclar si la reevaluación devuelve siempre el mismo nivel. Se mitiga porque el resultado de la reevaluación debe quedar registrado con marca temporal y porque el paciente conserva el turno anterior hasta que se emita uno nuevo (ver riesgo R-02 en A4.3) |
| ¿Todos los bucles recorren al menos tres subsistemas con flujos distintos? | ✅ B01 usa I08, I06, I04; B02 usa I03, I05, I04/I06 |

---

## Coherencia con el resto de la Vista Lógica

- Las aristas que cierran los bucles **ya existen** en el diagrama de bloques (A3.2) y en la matriz de interacción (A3.3); este artefacto no añade ninguna interacción nueva, solo explicita los caminos cerrados.
- La existencia de estos dos bucles es la razón por la que la Vista Funcional **no** necesitó una capacidad «Reevaluar urgencia»: la reevaluación es CF02 disparada por realimentación, no una capacidad distinta (ver notas de condensación en A2.1).
