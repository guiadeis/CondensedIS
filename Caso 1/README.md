# Proyecto CondensedIS: Sistema de Gestión de Triaje y Turnos Hospitalarios (SGTH)

Aplicación completa de la metodología **CondensedIS** (Fases 0 a 4) al enunciado del **Caso 1**.

| Campo | Valor |
| --- | --- |
| **Sistema de Interés (SoI)** | SGTH — Sistema de Gestión de Triaje y Turnos Hospitalarios |
| **Organización** | Hospital Metropolitano del Sur — Sala de Urgencias |
| **Enunciado fuente** | [`Caso 1.md`](Caso%201.md) (no se modifica: es la entrada del ejercicio) |
| **Metodología aplicada** | [`../Metodología de Ingeniería de Sistemas CondensedIS.md`](../Metodolog%C3%ADa%20de%20Ingenier%C3%ADa%20de%20Sistemas%20CondensedIS.md) |
| **Fecha de inicio** | __________ |
| **Ingeniero de Sistemas** | __________ |
| **Recursividad** | No aplicada (ningún subsistema se descompuso como nuevo SoI) |
| **Estado** | Arquitectura validada — lista para entrega |

---

## Estructura de carpetas

Estructura conforme al **Apéndice B** de la metodología. Nombres de archivo en minúsculas, sin acentos ni espacios.

```
Caso 1/
├── Caso 1.md                                   ← enunciado de entrada (solo lectura)
├── README.md                                   ← este índice
│
├── 00_preparacion/
│   ├── ficha_preparacion_CondensedIS.md        ← A0.1
│   └── V0_tabla_stakeholders.md                ← A0.2
│
├── 01_vista_operacional/
│   ├── V1_diagrama_contexto.md                 ← A1.1 (incluye teleología + diagrama Mermaid)
│   ├── V1_tabla_flujos_frontera.md             ← A1.2
│   ├── V1_tabla_necesidades_operacionales.md   ← A1.3
│   └── V1_tabla_restricciones_operacionales.md ← A1.4
│
├── 02_vista_funcional/
│   ├── V2_tabla_capacidades_funcionales.md     ← A2.1
│   ├── V2_mapa_flujo_funcional.md              ← A2.2
│   └── V2_tabla_modos_capacidades.md           ← A2.3
│
├── 03_vista_logica/
│   ├── V3_tabla_subsistemas.md                 ← A3.1
│   ├── V3_diagrama_bloques.md                  ← A3.2 (diagrama Mermaid)
│   ├── V3_matriz_interaccion.md                ← A3.3
│   ├── V3_tabla_bucles_retroalimentacion.md    ← A3.4
│   └── V3_auditoria_acoplamiento.md            ← auditoría de acoplamiento (pedido por el Caso 1)
│
├── 04_validacion/
│   ├── V4_matriz_trazabilidad_global.md        ← A4.1
│   ├── V4_lista_elementos_huerfanos.md         ← A4.2
│   └── V4_acta_validacion.md                   ← A4.3
│
└── anexos/
    └── glosario_dominio.md                     ← glosario para stakeholders no técnicos
```

No se crea la carpeta `recursivo/` porque no se aplicó descomposición jerárquica: los seis subsistemas lógicos del SGTH tienen responsabilidad única y acoplamiento ≤ 5 interacciones, por lo que no cumplen el criterio del Apéndice A para descomponerse.

---

## Índice de artefactos

| Fase | ID del catálogo | Artefacto | Obligatorio / Opcional | Archivo | Estado |
| --- | --- | --- | --- | --- | --- |
| 0 | A0.1 | Ficha de Preparación | Obligatorio | [00_preparacion/ficha_preparacion_CondensedIS.md](00_preparacion/ficha_preparacion_CondensedIS.md) | Aprobado |
| 0 | A0.2 | Tabla de *stakeholders* clave | Obligatorio | [00_preparacion/V0_tabla_stakeholders.md](00_preparacion/V0_tabla_stakeholders.md) | Aprobado |
| 1 | A1.1 | Diagrama de contexto + teleología | Obligatorio | [01_vista_operacional/V1_diagrama_contexto.md](01_vista_operacional/V1_diagrama_contexto.md) | Aprobado |
| 1 | A1.2 | Tabla de flujos que cruzan la frontera | Opcional | [01_vista_operacional/V1_tabla_flujos_frontera.md](01_vista_operacional/V1_tabla_flujos_frontera.md) | Aprobado |
| 1 | A1.3 | Tabla de necesidades operacionales | Obligatorio | [01_vista_operacional/V1_tabla_necesidades_operacionales.md](01_vista_operacional/V1_tabla_necesidades_operacionales.md) | Aprobado |
| 1 | A1.4 | Tabla de restricciones operacionales | Opcional | [01_vista_operacional/V1_tabla_restricciones_operacionales.md](01_vista_operacional/V1_tabla_restricciones_operacionales.md) | Aprobado |
| 2 | A2.1 | Tabla de capacidades funcionales | Obligatorio | [02_vista_funcional/V2_tabla_capacidades_funcionales.md](02_vista_funcional/V2_tabla_capacidades_funcionales.md) | Aprobado |
| 2 | A2.2 | Mapa de flujo funcional de caja negra | Opcional | [02_vista_funcional/V2_mapa_flujo_funcional.md](02_vista_funcional/V2_mapa_flujo_funcional.md) | Aprobado |
| 2 | A2.3 | Tabla de modos y capacidades activas | Opcional | [02_vista_funcional/V2_tabla_modos_capacidades.md](02_vista_funcional/V2_tabla_modos_capacidades.md) | Aprobado |
| 3 | A3.1 | Tabla de subsistemas | Obligatorio | [03_vista_logica/V3_tabla_subsistemas.md](03_vista_logica/V3_tabla_subsistemas.md) | Aprobado |
| 3 | A3.2 | Diagrama de bloques lógicos | Obligatorio | [03_vista_logica/V3_diagrama_bloques.md](03_vista_logica/V3_diagrama_bloques.md) | Aprobado |
| 3 | A3.3 | Matriz de interacción | Opcional (recomendada > 4 subsistemas) | [03_vista_logica/V3_matriz_interaccion.md](03_vista_logica/V3_matriz_interaccion.md) | Aprobado |
| 3 | A3.4 | Tabla de bucles de retroalimentación | Opcional | [03_vista_logica/V3_tabla_bucles_retroalimentacion.md](03_vista_logica/V3_tabla_bucles_retroalimentacion.md) | Aprobado |
| 3 | — | Auditoría de acoplamiento | Pedido por el Caso 1 | [03_vista_logica/V3_auditoria_acoplamiento.md](03_vista_logica/V3_auditoria_acoplamiento.md) | Aprobado |
| 4 | A4.1 | Matriz de trazabilidad global | Obligatorio | [04_validacion/V4_matriz_trazabilidad_global.md](04_validacion/V4_matriz_trazabilidad_global.md) | Aprobado |
| 4 | A4.2 | Lista de elementos huérfanos | Obligatorio | [04_validacion/V4_lista_elementos_huerfanos.md](04_validacion/V4_lista_elementos_huerfanos.md) | Aprobado |
| 4 | A4.3 | Acta de validación | Obligatorio | [04_validacion/V4_acta_validacion.md](04_validacion/V4_acta_validacion.md) | **Pendiente de firma** |

**Artefacto principal del proyecto:** [`04_validacion/V4_acta_validacion.md`](04_validacion/V4_acta_validacion.md).

---

## Resumen del modelo construido

| Vista | Contenido | Cantidad |
| --- | --- | --- |
| Operacional | *Stakeholders* · flujos de frontera · necesidades · restricciones | 5 · 11 · 5 · 4 |
| Funcional | Capacidades funcionales | 6 |
| Lógica | Subsistemas · interacciones · bucles de retroalimentación | 6 · 10 · 2 |
| Validación | Huérfanos · acoplamiento máximo · necesidades sin cubrir | 0 · 6 (≤ 7) · 0 |

**Regla de separación aplicada:** las tres vistas mantienen el *qué* separado del *cómo*. No aparece ninguna tecnología nombrada (ni base de datos, ni framework, ni protocolo de red) en ningún artefacto; los subsistemas son puramente lógicos y su realización tecnológica queda fuera del alcance de CondensedIS.

---

## Notación de los diagramas

Los diagramas A1.1 y A3.2 se entregan como bloques `mermaid` dentro de su propio artefacto Markdown, para que sean texto plano versionable y se rendericen en GitHub, GitLab o VS Code. Cada diagrama incluye además su lista de aristas en forma de tabla, de modo que el artefacto siga siendo legible aunque no haya renderizador disponible.

---

## Cómo leer este proyecto en 5 minutos

1. `00_preparacion/ficha_preparacion_CondensedIS.md` → qué sistema es y dónde están sus límites.
2. `01_vista_operacional/V1_diagrama_contexto.md` → para qué existe y con quién intercambia qué.
3. `02_vista_funcional/V2_tabla_capacidades_funcionales.md` → qué hace (caja negra, 6 verbos).
4. `03_vista_logica/V3_diagrama_bloques.md` → cómo se descompone internamente (6 subsistemas).
5. `04_validacion/V4_acta_validacion.md` → evidencia de que las tres vistas son consistentes.
