# A1.4 — Tabla de Restricciones Operacionales

> **Artefacto A1.4 (opcional, recomendado en sistemas regulados)** · Fase 1 – Vista Operacional · CondensedIS v0.1.0

El SGTH opera en un entorno regulado (S04) y con una restricción de desempeño explícita, por lo que este artefacto es pertinente. Cada restricción proviene de un *stakeholder* externo y afecta flujos concretos ya identificados en A1.2.

| ID | Restricción | Fuente (stakeholder externo) | Impacto en flujos | Verificación |
| --- | --- | --- | --- | --- |
| **R01** | La clasificación debe seguir obligatoriamente el **Protocolo de Triaje de 5 niveles** con sus tiempos máximos de atención: Nivel 1 Resucitación (inmediato), Nivel 2 Emergencia (15 min), Nivel 3 Urgencia (60 min), Nivel 4 y 5 (según protocolo) | S04. Ente Regulador de Salud | FW03 (entrada normativa), FW08 (nivel calculado), FW10 (evidencia de cumplimiento) | El nivel emitido en FW08 debe ser uno de los cinco del protocolo vigente en FW03 |
| **R02** | El tiempo total de procesamiento en la estación de triaje —desde la toma de datos hasta la emisión del nivel de urgencia— **no debe superar 3 minutos por paciente** | Caso 1, §3 (restricción de desempeño, asumida por la Dirección) | FW02 → FW08 (tramo completo de clasificación) | Medición del intervalo entre la recepción de FW02 y la emisión de FW08 ≤ 3 min |
| **R03** | La notificación a la Dirección debe ser **automática e inmediata** al superar el **85 % de ocupación** o al detectar riesgo de exceso de tiempo normativo | S05. Dirección del Hospital | FW05 (umbral declarado), FW11 (alerta) | FW11 debe emitirse sin intervención humana y con el umbral vigente de FW05 |
| **R04** | Toda clasificación debe dejar **evidencia auditable**: nivel asignado, marca temporal y constantes que lo sustentan | S04. Ente Regulador de Salud (derivada de R01) | FW02, FW03, FW08, FW10 | Cada registro de FW10 debe poder reconstruirse a partir de los datos de FW02 y FW03 |
| **R05** | La prioridad de atención se determina **exclusivamente por gravedad clínica**, nunca por orden de llegada | Necesidad del negocio y S03 (corrige la práctica FIFO actual) | FW07, FW09 | El orden de FW09 debe ser siempre no decreciente en gravedad, aun con llegadas posteriores |

---

## Trazabilidad restricción → necesidad

| Restricción | Necesidades afectadas |
| --- | --- |
| R01 | N02, N04 |
| R02 | N01, N02 |
| R03 | N05 |
| R04 | N04 |
| R05 | N01, N03 |

---

## Nota de alcance

Estas cinco restricciones son **operacionales**: describen compromisos observables sobre flujos que cruzan la frontera. Las decisiones de implementación que podrían satisfacerlas (mecanismos de cifrado, elección de almacenamiento, protocolos de red) **no** se registran aquí: pertenecen a la arquitectura de detalle, fuera del alcance de CondensedIS.

---

## Criterios de salida (puerta de calidad)

- [x] Cada restricción tiene una fuente externa identificable.
- [x] Cada restricción impacta al menos un flujo ya existente en A1.2.
- [x] Cada restricción es verificable de forma objetiva.
- [x] Ninguna restricción introduce una decisión tecnológica.
