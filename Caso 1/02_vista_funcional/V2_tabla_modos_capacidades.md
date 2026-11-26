# A2.3 — Tabla de Modos y Capacidades Funcionales Activas

> **Artefacto A2.3 (opcional, para sistemas con modos de operación)** · Fase 2 – Vista Funcional · CondensedIS v0.1.0

El SGTH no se comporta igual en todos los momentos: cuando la sala se satura o cuando la clasificación automática no está disponible, algunas capacidades deben mantenerse y otras inhibirse. Esta tabla hace explícito ese comportamiento condicional.

## Modos del sistema

| Modo | Condición de entrada | Condición de salida | Descripción |
| --- | --- | --- | --- |
| **M1 · Normal** | Ocupación ≤ 85 % y protocolo disponible | Ocupación > 85 % o indisponibilidad del protocolo | Operación habitual de la Sala de Urgencias |
| **M2 · Saturación** | Ocupación > 85 % de la capacidad declarada en FW05 | Ocupación ≤ 85 % | La sala opera al límite; la Dirección debe estar informada de forma continua |
| **M3 · Contingencia** | Indisponibilidad del protocolo vigente (FW03) o del cálculo automático de prioridad | Restablecimiento de FW03 | Triaje manual: enfermería clasifica y el sistema solo registra el nivel declarado |
| **M4 · Actualización de protocolo** | El Ente Regulador entrega una nueva versión de FW03 | Validación de la nueva versión | El protocolo cambia; las reglas de clasificación y de tiempos deben quedar alineadas |

## Capacidades habilitadas e inhibidas por modo

| Modo | Capacidades habilitadas | Capacidades inhibidas | Justificación |
| --- | --- | --- | --- |
| **M1 · Normal** | CF01, CF02, CF03, CF04, CF05, CF06 | Ninguna | Todas las capacidades operan en su forma nominal |
| **M2 · Saturación** | CF01, CF02, CF03, CF04, CF05, **CF06 (frecuencia reforzada)** | Ninguna | No se puede dejar de clasificar ni de llamar pacientes durante una saturación; CF06 pasa a emisión continua en lugar de emisión por umbral |
| **M3 · Contingencia** | CF01, CF03, CF04, CF06 | **CF02 (cálculo automático)**, **CF05 (vigilancia normativa)** | Sin protocolo vigente no puede calcularse la prioridad ni medirse el tiempo máximo contra una norma; el nivel lo declara enfermería y el sistema registra esa declaración. CF04 sigue ordenando por el nivel declarado |
| **M4 · Actualización de protocolo** | CF01, CF04, CF06, CF05 (con el protocolo anterior hasta la validación) | **CF02 (bloqueada hasta validar la nueva versión)**, **CF03 (no emite turnos con nivel obsoleto)** | Evita clasificar con un protocolo a medio cargar; los pacientes ya clasificados conservan la vigencia de su nivel |

---

## Reglas de transición

1. **M1 → M2:** se dispara cuando la ocupación declarada en FW05 se supera; es el mismo evento que produce FW11 en CF06.
2. **M2 → M1:** solo cuando la ocupación vuelve al umbral o por debajo, no por decisión manual.
3. **Cualquier modo → M3:** la indisponibilidad de FW03 tiene prioridad sobre cualquier otra condición; el sistema no debe clasificar «a ciegas».
4. **M3 → M1:** al restablecerse FW03, los pacientes clasificados manualmente **se reevalúan** (bucle B01 de la Fase 3).
5. **M4 es transitorio y nunca puede durar más que el tiempo de validación del protocolo**; si se prolonga, el sistema cae a M3.

---

## Nota de coherencia con la Fase 3

Las transiciones M1↔M2 y M3→M1 son, funcionalmente, los bucles de retroalimentación negativa **B01** y **B02** que se documentan en `../03_vista_logica/V3_tabla_bucles_retroalimentacion.md`. Este artefacto describe *qué capacidades cambian de estado*; los bucles describen *qué subsistemas se realimentan*.

---

## Criterios de salida

- [x] Todos los modos tienen una condición de entrada y una de salida verificable.
- [x] Toda capacidad inhibida en algún modo está justificada.
- [x] Ningún modo deja al paciente sin registro (CF01 siempre habilitada).
- [x] Las transiciones son coherentes con los bucles de retroalimentación de la Fase 3.
