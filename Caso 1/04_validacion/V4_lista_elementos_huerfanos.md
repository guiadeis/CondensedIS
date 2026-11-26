# A4.2 — Lista de Elementos Huérfanos

> **Artefacto A4.2 (obligatorio)** · Fase 4 – Validación de Consistencia · CondensedIS v0.1.0

Resultado de los pasos 4.2 (cobertura), 4.3 (integridad) y 4.4 (frontera limpia). Se revisan las tres categorías de huérfanos que define la metodología.

## 1. Capacidades funcionales sin necesidad operacional

**Ninguna.**

| Capacidad | ¿Aparece en la matriz A4.1? | Necesidad asociada |
| --- | --- | --- |
| CF01 | Sí | N01 |
| CF02 | Sí | N02 |
| CF03 | Sí | N01, N02 |
| CF04 | Sí | N03 |
| CF05 | Sí | N04 |
| CF06 | Sí | N05 |

No hay sobrediseño: el sistema no hace nada que nadie haya pedido en la Vista Operacional.

## 2. Subsistemas sin capacidad funcional asignada

**Ninguno.**

| Subsistema | Capacidad(es) asignadas | Interacciones en A3.2 |
| --- | --- | --- |
| SUB01. Gestor de Admisión | CF01 | 2 |
| SUB02. Clasificador de Urgencia | CF02 | 4 |
| SUB03. Emisor de Turnos | CF03 | 3 |
| SUB04. Gestor de Cola Priorizada | CF04 | 6 |
| SUB05. Vigilante Normativo | CF05 | 3 |
| SUB06. Detector de Saturación | CF06 | 2 |

Ningún componente innecesario que eliminar o fusionar.

## 3. Entradas o salidas externas sin capacidad funcional asociada

**Ninguna.**

| Flujo | Tipo | ¿Consumido / producido por una capacidad? |
| --- | --- | --- |
| FW01 | Entrada | Sí → CF01, CF03 |
| FW02 | Entrada | Sí → CF02 |
| FW03 | Entrada | Sí → CF02, CF05 |
| FW04 | Entrada | Sí → CF04 |
| FW05 | Entrada | Sí → CF06 |
| FW06 | Salida | Sí → CF01 |
| FW07 | Salida | Sí → CF03 |
| FW08 | Salida | Sí → CF02 |
| FW09 | Salida | Sí → CF04 |
| FW10 | Salida | Sí → CF05 |
| FW11 | Salida | Sí → CF06 |

---

## Validación de integridad de capacidades (paso 4.3)

Toda capacidad funcional debe tener al menos una entrada y una salida **que crucen la frontera**. Una capacidad sin entrada no puede activarse; una sin salida es un agujero negro de información.

| Capacidad | Entrada externa | Salida externa | ¿Íntegra? |
| --- | --- | --- | --- |
| CF01. Registrar el ingreso e identificación | FW01 | FW06 | ✅ |
| CF02. Clasificar la urgencia clínica | FW02, FW03 | FW08 | ✅ |
| CF03. Emitir el turno priorizado | FW01 | FW07 | ✅ |
| CF04. Gestionar la cola ordenada por gravedad | FW04 | FW09 | ✅ |
| CF05. Vigilar los tiempos máximos normativos | FW03 | FW10 | ✅ |
| CF06. Detectar la saturación y el riesgo | FW05 | FW11 | ✅ |

**6 de 6 capacidades íntegras.** Ninguna tiene más de 3 entradas ni más de 3 salidas (máximo observado: 2 entradas).

---

## Validación de frontera limpia (paso 4.4)

Se revisó cada entrada y salida de la tabla A2.1 buscando flujos que en realidad fueran **internos** (por ejemplo, «datos del subsistema X» o «prioridad vigente de la cola»).

| Posible contaminación | Verificación | Resultado |
| --- | --- | --- |
| ¿Aparece alguna interacción interna I01–I10 en la tabla de capacidades? | Se compararon las etiquetas de A2.1 con las 10 aristas de A3.2 | ✅ No. Ninguna coincide |
| ¿Alguna salida de CF es un estado interno (p. ej. «cola reordenada»)? | Revisión semántica de las seis salidas | ✅ No. Las seis salidas (FW06–FW11) van a stakeholders identificados |
| ¿CF04 produce algo hacia el exterior si su labor es interna? | Sí: FW09 (llamado del siguiente paciente) va al Personal Médico (S03) | ✅ Correcto, no es un flujo interno |
| ¿La información de prioridad que usa CF04 se declara como entrada externa? | CF04 solo declara FW04 como entrada; la prioridad llega por realimentación interna (I04) y no se declara como entrada de frontera | ✅ Correcto: la frontera se mantiene limpia |

---

## Validación de acoplamiento (paso 4.5)

| Comprobación | Resultado |
| --- | --- |
| ¿Algún subsistema supera 7 interacciones? | ✅ No (máximo 6, SUB04) |
| ¿Algún subsistema con 0 interacciones? | ✅ No (mínimo 2) |
| Subsistemas en amarillo | SUB04 (6), justificado en `../03_vista_logica/V3_auditoria_acoplamiento.md` |
| Riesgo de entropía | Bajo. Ver riesgos R-01 y R-02 en el acta A4.3 |

---

## Conclusión

| Categoría de huérfano | Cantidad encontrada | Acción |
| --- | --- | --- |
| Capacidades funcionales huérfanas | **0** | Ninguna |
| Subsistemas huérfanos | **0** | Ninguna |
| Flujos de frontera huérfanos | **0** | Ninguna |

**No se requiere ninguna corrección que regrese a las Fases 1, 2 o 3.** El bucle de retroalimentación de la Fase 4 se cierra en la primera iteración.
