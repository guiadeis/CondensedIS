# A2.1 — Tabla de Capacidades Funcionales

> **Artefacto A2.1 (obligatorio)** · Fase 2 – Vista Funcional · CondensedIS v0.1.0

El SGTH se describe aquí como **caja negra**: seis capacidades funcionales que transforman las cinco entradas de frontera en las seis salidas de frontera de la Fase 1. No se nombra ninguna tecnología y no se secuencian las capacidades entre sí (eso pertenece a la Fase 3).

## Tabla de capacidades funcionales

| ID | Capacidad Funcional (verbo) | Entradas requeridas | Salidas producidas | Restricciones | Necesidad operacional satisfecha (ID) |
| --- | --- | --- | --- | --- | --- |
| **CF01** | **Registrar** el ingreso e identificación del paciente | FW01. Identificación y motivo de consulta | FW06. Comprobante de ingreso | Procesamiento ≤ 1 min por paciente; no se admiten ingresos sin identificación mínima (R04) | N01 |
| **CF02** | **Clasificar** la urgencia clínica del paciente | FW02. Constantes vitales y escala de dolor<br/>FW03. Protocolo de triaje y tiempos máximos | FW08. Nivel de urgencia calculado | ≤ 2 min desde la recepción de FW02 hasta la emisión de FW08; cinco niveles obligatorios del protocolo vigente (R01, R02, R04) | N02 |
| **CF03** | **Emitir** el turno priorizado del paciente | FW01. Identificación y motivo de consulta | FW07. Turno priorizado | Emisión inmediata al quedar clasificado el paciente; el turno debe mostrar el nivel de urgencia y su tiempo máximo (R01) | N01, N02 |
| **CF04** | **Gestionar** la cola de espera ordenada por gravedad | FW04. Disponibilidad de box y cierre de atención | FW09. Llamado del siguiente paciente priorizado | El orden de llamado nunca puede ser por hora de llegada (R05); reordenamiento inmediato ante cambio de prioridad | N03 |
| **CF05** | **Vigilar** los tiempos de espera frente a los máximos normativos | FW03. Protocolo de triaje y tiempos máximos | FW10. Reporte de cumplimiento de tiempos normativos | Evaluación continua del tiempo acumulado por paciente; evidencia auditable por clasificación (R01, R04) | N04 |
| **CF06** | **Detectar** la saturación operativa y el riesgo de incumplimiento | FW05. Capacidad de sala y umbral de saturación | FW11. Alerta de saturación y riesgo de incumplimiento | Emisión automática e inmediata al superar el 85 % de ocupación o al detectar riesgo (R03) | N05 |

---

## Notas de condensación aplicadas (paso 2.3)

| Decisión | Justificación según la regla de condensación |
| --- | --- |
| La **reevaluación de triaje** (paciente que empeora) **no** es una capacidad separada | Consume exactamente la misma entrada (FW02) y produce exactamente la misma salida (FW08) que CF02. Crear «CF07 Reevaluar urgencia» sería una capacidad redundante; su disparador se modela como bucle de retroalimentación en la Fase 3 (B01, B02). |
| El **cálculo de la ocupación de la sala** **no** es una capacidad separada | Es un paso intermedio de CF06 sin salida propia hacia un stakeholder; la Vista Funcional no necesita granularidad de algoritmo. |
| **Reordenar** la cola **no** es una capacidad separada de CF04 | Es la misma transformación sobre el mismo objeto (la cola) y con la misma salida (FW09); se fusiona en «Gestionar la cola de espera ordenada por gravedad». |
| **Consultar** el estado de un turno **no** aparece | Nadie lo pidió en la Fase 1: no tiene flujo ni necesidad asociada. Incluirlo sería sobrediseño. |

**Cantidad final:** 6 capacidades funcionales (recomendado ≈ 9, máximo 20). El SGTH es un sistema acotado por su frontera, de modo que 6 capacidades cubren las 11 interacciones operacionales sin redundancia.

---

## Verificación de cobertura (pasos 2.6 y 2.7)

### Cada salida de la Fase 1 es producida por al menos una capacidad

| Salida externa | Capacidad que la produce |
| --- | --- |
| FW06. Comprobante de ingreso | CF01 |
| FW07. Turno priorizado | CF03 |
| FW08. Nivel de urgencia calculado | CF02 |
| FW09. Llamado del siguiente paciente priorizado | CF04 |
| FW10. Reporte de cumplimiento de tiempos normativos | CF05 |
| FW11. Alerta de saturación y riesgo de incumplimiento | CF06 |

✅ 6 de 6 salidas cubiertas.

### Cada entrada de la Fase 1 es consumida por al menos una capacidad

| Entrada externa | Capacidad que la consume |
| --- | --- |
| FW01. Identificación y motivo de consulta | CF01, CF03 |
| FW02. Constantes vitales y escala de dolor | CF02 |
| FW03. Protocolo de triaje y tiempos máximos | CF02, CF05 |
| FW04. Disponibilidad de box y cierre de atención | CF04 |
| FW05. Capacidad de sala y umbral de saturación | CF06 |

✅ 5 de 5 entradas cubiertas.

### Cada capacidad tiene al menos una entrada y una salida externa

| Capacidad | Entradas externas | Salidas externas | ¿Íntegra? |
| --- | --- | --- | --- |
| CF01 | 1 (FW01) | 1 (FW06) | ✅ |
| CF02 | 2 (FW02, FW03) | 1 (FW08) | ✅ |
| CF03 | 1 (FW01) | 1 (FW07) | ✅ |
| CF04 | 1 (FW04) | 1 (FW09) | ✅ |
| CF05 | 1 (FW03) | 1 (FW10) | ✅ |
| CF06 | 1 (FW05) | 1 (FW11) | ✅ |

Ninguna capacidad supera el límite de 3 entradas y 3 salidas.

---

## Criterios de salida (puerta de calidad)

- [x] Cada salida del diagrama de contexto aparece como salida de al menos una capacidad funcional.
- [x] Cada entrada del diagrama de contexto es consumida por al menos una capacidad funcional.
- [x] Ninguna capacidad funcional tiene más de 3 entradas o 3 salidas (máximo observado: 2 entradas, 1 salida).
- [x] Cada capacidad funcional tiene un verbo claro y medible en infinitivo (Registrar, Clasificar, Emitir, Gestionar, Vigilar, Detectar). No se usó «Procesar».
- [x] Cada capacidad funcional declara al menos una necesidad operacional satisfecha.
- [ ] Confirmación de los *stakeholders* sobre la cobertura de sus expectativas (ver bloque de firmas en A4.3).
