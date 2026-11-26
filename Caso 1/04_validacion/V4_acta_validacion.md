# A4.3 — Acta de Validación

> **Artefacto A4.3 (obligatorio)** · Fase 4 – Validación de Consistencia · CondensedIS v0.1.0
> **Artefacto principal del proyecto.**

## 1. Identificación

| Campo | Valor |
| --- | --- |
| **Proyecto** | Aplicación de CondensedIS al Caso 1 |
| **Sistema de Interés (SoI)** | SGTH — Sistema de Gestión de Triaje y Turnos Hospitalarios |
| **Organización** | Hospital Metropolitano del Sur — Sala de Urgencias |
| **Fecha de la validación** | __________ |
| **Ingeniero de Sistemas** | __________ |
| **Revisor / Aprobador** | __________ |
| **Iteraciones de validación realizadas** | 1 de 2 permitidas por la metodología |
| **Veredicto** | ✅ **Arquitectura validada — lista para entrega** |

---

## 2. Resultado de cada paso de la Fase 4

| Paso | Actividad | Resultado | Evidencia |
| --- | --- | --- | --- |
| 4.1 | Trazabilidad horizontal N → CF → SUB | **OK** | `V4_matriz_trazabilidad_global.md`: 5 de 5 necesidades cubiertas, 0 filas con «No» |
| 4.2 | Cobertura: capacidades y subsistemas sin necesidad | **OK** | `V4_lista_elementos_huerfanos.md`: 0 capacidades huérfanas, 0 subsistemas huérfanos, 0 flujos huérfanos |
| 4.3 | Integridad: cada CF con al menos una entrada y una salida externa | **OK** | 6 de 6 capacidades íntegras; máximo 2 entradas y 1 salida por capacidad |
| 4.4 | Frontera limpia: ningún flujo interno filtrado como externo | **OK** | Las 11 filas de A2.1 se compararon con las 10 aristas internas de A3.2: sin coincidencias |
| 4.5 | Acoplamiento y entropía de la Vista Lógica | **OK con nota** | Máximo 6 interacciones (SUB04, amarillo) y mínimo 2; 0 subsistemas en rojo y 0 aislados. Ver `../03_vista_logica/V3_auditoria_acoplamiento.md` |
| 4.6 | Registro de hallazgos y acciones correctivas | **OK** | Sección 5 de esta acta |

---

## 3. Checklist de la puerta de calidad final

- [x] Toda necesidad operacional tiene al menos una capacidad funcional que la satisface (N01→CF01,CF03 · N02→CF02,CF03 · N03→CF04 · N04→CF05 · N05→CF06).
- [x] Toda capacidad funcional tiene al menos un subsistema responsable (CF01→SUB01, CF02→SUB02, CF03→SUB03, CF04→SUB04, CF05→SUB05, CF06→SUB06).
- [x] No hay capacidades funcionales huérfanas (6 de 6 justificadas por una necesidad).
- [x] No hay subsistemas huérfanos (6 de 6 con capacidad asignada y con al menos 2 interacciones).
- [x] Cada capacidad funcional tiene al menos una entrada y una salida externa.
- [x] Ninguna entrada/salida de capacidad funcional es un flujo interno.
- [x] El acoplamiento máximo por subsistema es ≤ 7 (máximo observado: 6, justificado).
- [ ] El acta está revisada o firmada por los *stakeholders* o un revisor → **pendiente de firma** (sección 7).

**Adicionales verificados:**

- [x] La teleología de la Fase 1 se sostiene frente a los cinco stakeholders de la Fase 0.
- [x] Ningún artefacto nombra una tecnología (ni base de datos, ni framework, ni protocolo, ni proveedor).
- [x] Las 10 interacciones de A3.2 coinciden exactamente con las 10 celdas no vacías de la matriz A3.3.
- [x] Los 2 bucles de A3.4 usan exclusivamente aristas ya existentes en A3.2: no se introdujeron interacciones nuevas.
- [x] La restricción de desempeño ≤ 3 minutos por paciente está descompuesta y asignada (CF01 ≤ 1 min + CF02 ≤ 2 min).

---

## 4. Hallazgos

| ID | Hallazgo | Gravedad | Clasificación |
| --- | --- | --- | --- |
| **H-01** | SUB04 (Gestor de Cola Priorizada) concentra 6 interacciones, en rango amarillo | Leve | Aceptado con justificación |
| **H-02** | El bucle B01 podría ciclar si la reevaluación devuelve siempre el mismo nivel de urgencia | Leve | Aceptado con mitigación |
| **H-03** | En el modo M3 (contingencia) el sistema no puede vigilar tiempos normativos, porque el nivel lo declara enfermería | Media | Aceptado como comportamiento de degradación consciente |

**Errores de trazabilidad encontrados: 0.**
**Necesidades sin capacidad funcional: 0.**
**Capacidades sin subsistema: 0.**

---

## 5. Acciones correctivas

| Acción | Hallazgo que atiende | Responsable | Estado |
| --- | --- | --- | --- |
| Ninguna acción correctiva que obligue a regresar a las Fases 1, 2 o 3 | — | — | No requerida |
| Documentar el riesgo residual R-01 en la transición a arquitectura de detalle | H-01 | Ingeniero de Sistemas | Registrado abajo |
| Registrar marca temporal de cada reevaluación para impedir el ciclo indefinido de B01 | H-02 | Diseño de detalle | Registrado abajo |
| Declarar el modo M3 en el procedimiento operativo de la Sala de Urgencias | H-03 | Dirección del Hospital | Registrado abajo |

**Conclusión:** la Fase 4 se cerró en su **primera iteración**, sin necesidad de consumir la segunda iteración que permite la metodología.

---

## 6. Riesgos residuales transferidos a la arquitectura de detalle

| ID | Riesgo | Impacto | Mitigación propuesta |
| --- | --- | --- | --- |
| **R-01** | Dependencia del nodo coordinador SUB04: si se degrada, la cola pierde el orden por gravedad y el sistema vuelve de facto a FIFO | Alto sobre N03 | En la arquitectura de detalle, separar la disponibilidad del orden vigente de la disponibilidad del motor de cálculo; el orden debe sobrevivir a una caída del coordinador |
| **R-02** | Ciclo de reevaluación sin cambio de nivel (B01) que consumiría tiempo de enfermería | Medio sobre N02 | Registrar marca temporal por reevaluación y limitar la frecuencia de reevaluación de un mismo paciente |
| **R-03** | Indisponibilidad del protocolo vigente (FW03) bloquea CF02 y obliga al modo M3 | Medio sobre N02 y N04 | Conservar la última versión validada del protocolo en operación hasta que la nueva esté validada |

Ninguno de estos riesgos invalida la arquitectura: los tres son decisiones de implementación que se resuelven en la transición a arquitectura de detalle, fuera del alcance de CondensedIS.

---

## 7. Aprobación

Declaro que la arquitectura del SGTH ha sido verificada contra las tres vistas de CondensedIS y que las inconsistencias detectadas son leves y están documentadas con su mitigación.

| Rol | Nombre | Firma | Fecha |
| --- | --- | --- | --- |
| Ingeniero de Sistemas (autor) | __________ | __________ | __________ |
| Dirección del Hospital (S05) | __________ | __________ | __________ |
| Coordinación de Enfermería de Triaje (S02) | __________ | __________ | __________ |
| Personal Médico de Consultorios (S03) | __________ | __________ | __________ |
| Ente Regulador de Salud (S04) | __________ | __________ | __________ |

> El paciente (S01) no firma el acta: su validación se recoge como evidencia de aceptación en la presentación de la teleología y de la tabla de necesidades operacionales.

---

## 8. Declaración final

Con esta acta se cierra la aplicación de CondensedIS al Caso 1. El siguiente paso **no** es de esta metodología: corresponde a la transición hacia arquitectura de detalle, donde cada uno de los seis subsistemas lógicos se asignará a tecnologías, procesos y responsables concretos. **No se aplicó recursividad** (ver Apéndice A): ningún subsistema presentó la complejidad interna que la justifique.
