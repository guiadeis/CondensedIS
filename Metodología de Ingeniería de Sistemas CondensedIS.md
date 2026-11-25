# Metodología de Ingeniería de Sistemas CondensedIS

---

v0.1.0

## Introducción

### ¿Qué es CondensedIS?

**CondensedIS** es una metodología de **Ingeniería de Sistemas para** **Arquitectura de Sistemas** (no de software) diseñada para ser *lean*, *rápida* y *altamente eficaz*. Proporciona un proceso paso a paso, con artefactos mínimos y puertas de calidad explícitas, que permite a un ingeniero de sistemas junior concebir, documentar y validar la arquitectura de un sistema en un plazo de menos de **1 par de horas por fase.**

A diferencia de marcos tradicionales como TOGAF, DoDAF o Zachman, que requieren semanas de entrenamiento y decenas de artefactos, CondensedIS reduce la práctica arquitectónica a **cuatro fases secuenciales** basadas en tres únicas vistas:

- **Vista Operacional** (el ecosistema y los *stakeholders*)
- **Vista Funcional** (las capacidades de caja negra)
- **Vista Lógica** (la descomposición en subsistemas)

La validación de consistencia entre estas tres vistas constituye la cuarta fase.

CondensedIS no es un reemplazo de los marcos pesados, sino una **alternativa ágil** para etapas tempranas de diseño, proyectos de tamaño pequeño a mediano, o para formar a ingenieros junior en pensamiento sistémico sin abrumarlos con burocracia.

### Objetivo de la metodología

El objetivo principal de CondensedIS es:

> **Permitir que un ingeniero de sistemas junior cree una arquitectura de sistemas correcta, consistente y comunicable en el menor tiempo posible, eliminando toda actividad que no aporte valor directo a la toma de decisiones.**
> 

Objetivos secundarios:

- Enseñar a separar **qué** (operacional y funcional) del **cómo** (lógico), evitando la tentación de saltar directamente a la tecnología.
- Proporcionar **puertas de calidad** objetivas para que el ingeniero junior pueda autocorregirse sin depender de un arquitecto senior.
- Generar artefactos que sean útiles tanto para la comunicación con *stakeholders* como para la posterior transición a arquitectura de detalle (software, hardware, procesos).

---

### ¿Qué problema resuelve CondensedIS?

En la práctica de la ingeniería de sistemas, los profesionales junior suelen enfrentar tres problemas recurrentes:

1. **Parálisis por exceso de métodos:** TOGAF, NAF, MODAF o el estándar ISO/IEC/IEEE 42010 son completos pero abrumadores. El ingeniero junior no sabe por dónde empezar ni qué artefactos son realmente necesarios.
2. **Salto prematuro a la tecnología:** Ante una necesidad, el ingeniero junior dibuja directamente una base de datos, una API o un microservicio, sin haber definido primero las capacidades lógicas del sistema. Esto genera soluciones acopladas, difíciles de cambiar y a menudo incorrectas desde el punto de vista sistémico.
3. **Inconsistencia entre vistas:** El diagrama de contexto no se corresponde con las funciones, o las funciones no se corresponden con los subsistemas. La arquitectura es incoherente pero nadie lo detecta hasta la implementación.

CondensedIS resuelve estos problemas al:

- **Limitar** el número de artefactos (obligatorios: 5-6, opcionales: 4).
- **Imponer un orden estricto** de fases que impide saltar al diseño tecnológico antes de tiempo.
- **Incluir una fase de validación** que fuerza a verificar la trazabilidad entre todas las vistas.

Además, CondensedIS aborda un problema tácito: la **falta de retroalimentación temprana**. Con sus puertas de calidad, se pueden detectar errores en minutos, no en semanas.

### ¿A quiénes puede ayudar CondensedIS?

La metodología está dirigida principalmente a:

- **Ingenieros de sistemas junior** (recién egresados o con menos de 2 años de experiencia) que necesitan una guía concreta para abordar un proyecto de arquitectura.
- **Ingenieros de software que actúan como arquitectos de sistemas** sin formación formal en sistemas, para que aprendan a separar la lógica del sistema de la implementación tecnológica.
- **Equipos pequeños o startups** que no pueden permitirse un arquitecto dedicado ni procesos pesados, pero necesitan rigor mínimo en el diseño.
- **Profesores y formadores** que deseen enseñar conceptos de Teoría General de Sistemas (teleología, homeostasis, entropía) a través de un caso práctico estructurado.

No está pensada para:

- Sistemas ultracomplejos con decenas de subsistemas y requisitos críticos de seguridad (ej. control de tráfico aéreo, central nuclear). En esos casos, sí se necesita un marco pesado.

Puede adaptarse a:

- Proyectos donde la arquitectura ya existe y solo se requiere documentación retrospectiva (Ver apéndice J).

### Casos de uso y campos de aplicación

CondensedIS es agnóstica del dominio. Se ha diseñado para cualquier sistema que pueda describirse mediante entradas, salidas, capacidades y subsistemas lógicos. Algunos ejemplos concretos:

| Campo | Ejemplo de sistema |
| --- | --- |
| Logística y transporte | Sistema de gestión de flota de autobuses en una terminal terrestre |
| Manufactura | Línea de ensamble semiautomática con sensores y actuadores |
| Salud | Sistema de gestión de turnos para un hospital público |
| Energía | Microred de distribución eléctrica con fuentes renovables |
| Edificación | Sistema de control de accesos y climatización en un edificio inteligente |
| Agroindustria | Sistema de riego automatizado basado en sensores de humedad |
| Comercio | Sistema de punto de venta con gestión de inventario en una cadena de tiendas |

En todos estos casos, CondensedIS permite obtener una arquitectura validada en una jornada de trabajo, lista para ser entregada a equipos de implementación (software, electrónica, procesos).

### Justificación: ¿por qué otra metodología?

Existen docenas de metodologías de arquitectura de sistemas. Sin embargo, la mayoría comparten dos defectos desde la perspectiva de un ingeniero junior:

1. **Sobreingeniería de artefactos:** Piden diagramas y matrices que rara vez se actualizan o consultan después de la fase de diseño.
2. **Falta de secuencia didáctica:** Asumen que el arquitecto ya sabe qué vista debe producir antes que otra.

CondensedIS se justifica por tres principios propios:

- **Principio de condensación:** Cada fase produce exactamente los artefactos necesarios para la siguiente fase. Nada más.
- **Principio de caja negra primero:** La Vista Funcional (caja negra) es obligatoria antes de abrir la caja en la Vista Lógica. Esto evita el diseño prematuro.
- **Principio de validación por trazabilidad:** La única forma de declarar una arquitectura "correcta" es demostrar que cada necesidad operacional se satisface mediante capacidades y subsistemas rastreables.

Estos principios no son nuevos (están en la teoría de sistemas y en métodos como IDEF0 o SADT), pero CondensedIS los empaqueta en una secuencia liviana y accionable para un arquitecto de sistemas junior.

### Beneficios de utilizar CondensedIS

Para el ingeniero junior:

- **Reduce la incertidumbre:** Sabe exactamente qué hacer en cada paso y cuándo pasar al siguiente.
- **Acelera el aprendizaje:** Al aplicar las tres vistas repetidamente, internaliza la diferencia entre operacional, funcional y lógico.
- **Autonomía:** Las puertas de calidad le permiten validar su propio trabajo sin esperar a un revisor.

Para el equipo o la organización:

- **Artefactos consistentes:** Todos los proyectos CondensedIS producen la misma estructura de carpetas y tipos de documentos, facilitando la revisión por pares.
- **Menor tiempo de diseño:** De semanas a horas para sistemas de complejidad media.
- **Trazabilidad explícita:** Las decisiones de arquitectura quedan registradas y justificadas.

Para el proyecto global:

- **Reducción de retrabajo:** Al detectar inconsistencias en la fase de validación (Fase 4), se evitan cambios costosos durante la implementación.
- **Mejor comunicación con stakeholders:** La Vista Operacional (diagrama de contexto + tabla de necesidades) es comprensible incluso para personal no técnico.
- **Base sólida para la arquitectura de detalle:** Una vez validada la Vista Lógica, asignar tecnologías (bases de datos, colas, lenguajes) es una decisión informada y de bajo riesgo.

---

## Fase 0 – Preparación (5-10 min)

### Propósito sistémico

Servir como la **hoja de ruta del proyecto**, permitiendo **alinear el alcance** y establecer las bases fundamentales antes de iniciar el proceso de diseño arquitectónico.

### Estructura detallada (pasos secuenciales)

| Paso | Actividad | Tiempo objetivo | Entregable parcial |
| --- | --- | --- | --- |
| 0.1 | Nombrar el Sistema de Interés (SoI) | 1 min | Nombre claro y único |
| 0.2 | Identificar a los *stakeholders* clave | 2 min | Lista de roles (recomendado máx 6) |
| 0.3 | Definir la frontera del sistema (qué incluye / excluye explícitamente) | 2 min | Declaración de límite |
| 0.4 | Establecer la restricción temporal o de recursos (si existe) | 1 min | Una restricción (ej. "debe operar en <200ms") |
| 0.5 | Registrar el resultado en la plantilla de inicio | 1 min | Hoja de encabezado de proyecto |

### Artefactos de salida

**Artefacto A0.1 (obligatorio):  Ficha de Preparación**

Un documento de una sola página con:

```
Nombre del Sistema: _________________
Fecha: ________  Ingeniero de Sistemas: _________

Frontera del sistema:
- Incluye: ________________________________
- Excluye explícitamente: _________________

Restricciones globales:
________________________________________

```

**Artefacto A0.2 (obligatorio): Tabla de stakeholders clave**

| **ID** | **Stakeholder** | **Descripción** |
| --- | --- | --- |
| **S01** | Red Eléctrica Nacional | La planta suministrará energía eléctrica a la red eléctrica nacional |
| **S02** | Operadores de Planta | Son los encargados de monitorear y llevar el día a día de la planta |
| **S03** | Ente Regulador | Se encarga de establecer y dar cumplimiento de normativas técnicas. |
| **S04** | Medio Ambiente | Proveedor del recurso solar (radiación). |
| **S05** | Inversionistas | Interés en el retorno y desempeño. |

### Instrucciones detalladas

- Se recomienda no diseñar soluciones en esta fase, pero si es estrictamente necesario para el contexto, documéntelo.
- Si un *stakeholder* no puede nombrarse en 2 minutos, probablemente no es relevante para la primera iteración.
- La frontera debe ser tan concreta que otro ingeniero pueda decir "esto está dentro / fuera" sin ambigüedad.

---

## Fase 1 – Vista Operacional (30-60 min)

### Propósito sistémico

Definir el **ecosistema** del sistema de interés (SoI): sus límites, los *stakeholders* que interactúan con él, y los flujos de materia, energía o información que cruzan la frontera. Esta vista responde a la **teleología** (para qué existe el sistema) desde una perspectiva de caja negra, sin especificar cómo funciona internamente.

### Estructura detallada (pasos secuenciales)

| Paso | Actividad | Tiempo objetivo | Entregable parcial |
| --- | --- | --- | --- |
| 1.1 | Dibujar el rectángulo del Sistema de Interés (SoI) | 2 min | Un recuadro en el centro de una hoja o herramienta |
| 1.2 | Listar todos los *stakeholders* externos relevantes | 10 min | Lista de roles (personas, sistemas, entidades físicas, regulaciones) (A0.2) |
| 1.3 | Identificar y dibujar los flujos que **entran** al SoI desde cada *stakeholder* | 10 min | Flechas etiquetadas desde *stakeholder* hacia el SoI |
| 1.4 | Identificar y dibujar los flujos que **salen** del SoI hacia cada *stakeholder* | 10 min | Flechas etiquetadas desde el SoI hacia *stakeholder* |
| 1.5 | Redactar la declaración de teleología (una frase) | 5 min | Frase completa en la ficha |
| 1.6 | Verificar consistencia con la Fase 0 (frontera, stakeholders clave) | 3 min | Checklist de alineación |
| 1.7 | Completar la tabla de necesidades operacionales  A1.2 (artefacto principal) | 10-20 min | Tabla (ver abajo) A1.2 |
| 1.8 | Validación con Stakeholders | 5-10 min | Presentar los artefactos generados |

---

### Artefactos de salida

**Artefacto A1.1 (obligatorio): Diagrama de contexto**

- Notación: un rectángulo (SoI) rodeado de círculos pequeños (cada *stakeholder* externo).
- Flechas direccionales etiquetadas con el nombre del flujo (ej. "solicitud de préstamo", "notificación de pago", "energía eléctrica").
- **Recomendación:** No más de 7 ± 2 *stakeholders*. Si hay más, agrupar por tipo (ej. "Clientes minoristas" como un solo actor).

**Artefacto A1.2 (opcional): Tabla de Flujos que cruzan la frontera**

| **ID** | **Flujo** | **Entrada/Salida** | **Desde/Hacia** | **Stakeholder** |
| --- | --- | --- | --- | --- |
| **FW01** | Radiación solar | Entrada | Desde | S04. Medio Ambiente |
| **FW02** | Comandos de operación | Entrada | Desde | S02. Operadores de Planta |
| **FW03** | Marco Normativo/Regulaciones | Entrada | Desde | S03. Ente Regulador |

Nota: La forma de leer cada fila de la tabla es:

> ***F01.** **Radiación solar**  es un flujo tipo **Entrada,** **Desde** el Stakeholder **S04. Medio Ambiente***
> 

**Artefacto A1.3 (obligatorio): Tabla de Necesidades Operacionales**

| ID | Stakeholder | Necesidad o expectativa | Flujos asociados | Crítico |
| --- | --- | --- | --- | --- |
| **N01** | Red Eléctrica Nacional | Recibir energía estable y constante |   • FW04**.** Energía Eléctrica AC (Salida) | **Sí** |
| **N02** | Operadores de Planta | Realizar cambios en la planta y garantizar el correcto funcionamiento de esta | • FW02. Comandos de operación (Entrada)  • FW05. Reportes de estado (Salida) | **Sí** |

**Instrucción:** Cada necesidad debe poder rastrearse a al menos un flujo en el diagrama de contexto. Si una necesidad no tiene flujo, o el flujo no tiene necesidad asociada, hay inconsistencia.

**Artefacto A1.4 (opcional, pero recomendado para sistemas con regulación): Tabla de restricciones operacionales**

| ID | Restricción | Fuente (stakeholder externo) | Impacto en flujos |
| --- | --- | --- | --- |
| R01 | Solo se permite transmisión cifrada | S02. Ente regulador | Todos los flujos de salida con datos sensibles |

---

### Instrucciones detalladas

**Antes de empezar (verificación de entrada):**

- ¿Tiene completada la Ficha de Preparación de la Fase 0? (nombre del SoI, stakeholders, frontera, restricción)
- ¿Ha separado mentalmente "qué" de "cómo"? No dibuje componentes internos.

**Durante la ejecución:**

1. **Dibuje el rectángulo del SoI** en el centro de una hoja física o herramienta digital (ej. pizarra, [draw.io](http://draw.io/)). Use lápiz por si necesita ajustar.
2. **Liste *stakeholders* externos** preguntándose:
    - ¿Quién o qué envía información/materia/energía al sistema?
    - ¿Quién o qué recibe algo del sistema?
    - ¿Qué entidades externas pueden detener o modificar el comportamiento del sistema (reguladores, condiciones ambientales)?
    - **Consejo:** Si un *stakeholder* solo aparece en requisitos escritos pero no en conversaciones reales, probablemente es secundario.
3. **Dibuje flujos de entrada** (hacia el SoI):
    - Use flechas que apunten al rectángulo.
    - Etiquete cada flecha con un nombre corto (sustantivo): "solicitud", "materia prima", "señal de temporización".
    - Pregúntese: ¿Este flujo es necesario para que el sistema cumpla su teleología? Si no, elimínelo.
4. **Dibuje flujos de salida** (desde el SoI):
    - Flechas que salen del rectángulo hacia los *stakeholders*.
    - Etiquete cada una: "respuesta", "producto", "alerta", "registro".
5. **Redacte la teleología** usando esta plantilla:
    
    > "El sistema [nombre del SoI] existe para [verbo(s) de alto valor] a [beneficiario principal] mediante [mecanismo general], a cambio de [recurso o costo]."
    > 
    - Ejemplo: "El sistema de control de acceso existe para **autorizar o denegar** la entrada a **empleados y visitantes** mediante **validación de credenciales**, a cambio de **tiempo de procesamiento y energía eléctrica**."
6. **Verifique consistencia con la Fase 0**:
    - ¿Los stakeholders listados coinciden con los identificados en Fase 0? Si hay diferencias, justifique o actualice la Ficha de Preparación.
    - ¿Algún flujo cruza la frontera que en Fase 0 se declaró como excluido? Revise.
7. **Complete la tabla de necesidades operacionales**:
    - Para cada *stakeholder*, pregunte: ¿Qué necesita del sistema? (salida) y ¿Qué debe entregar al sistema? (entrada).
    - Marque como "Crítico" si la falla de esa necesidad hace que el sistema sea inútil para el *stakeholder*.

**Errores comunes a evitar:**

- Poner "Base de datos" o "Módulo X" como *stakeholder* externo (son internos).
- Dibujar flechas que van y vienen entre el mismo par sin etiquetas diferentes (puede unificarse en un flujo bidireccional con nota).
- Olvidar *stakeholders* pasivos (ej. "el medio ambiente" si la temperatura afecta al sistema).

### **Criterios de salida (puerta de calidad)**

- [ ]  Cada *stakeholder* tiene al menos un flujo de entrada o salida.
- [ ]  Cada flujo está etiquetado y tiene dirección clara.
- [ ]  La teleología está escrita y es comprensible para alguien no técnico.
- [ ]  La tabla de necesidades operacionales tiene al menos una fila por *stakeholder*.
- [ ]  No hay cajas dentro del rectángulo del SoI (eso pertenece a fases posteriores).
- [ ]  ¿La declaración de teleología y la tabla de necesidades han sido validadas y aprobadas por los stakeholders clave?

---

## Fase 2 – Vista Funcional (45-90 min)

### Propósito sistémico

Definir **qué** hace el sistema como una *caja negra*, mediante un conjunto finito y no redundante de **capacidades** **funcionales** (verbos de alto nivel). Cada capacidad funcional transforma entradas en salidas, y el conjunto completo debe cubrir todas las interacciones identificadas en la Vista Operacional. Esta vista es el puente entre el *para qué* (teleología) y el *cómo* (descomposición lógica).

**Aclaración:** No es la fase más importante en significado, pero sí la que más riesgo tiene de alargarse si no se aplican restricciones fuertes. Por eso, CondensedIS recomienda al rededor de 9 capacidades funcionales y no más de 20 (no limitativo), sin diagramas de flujo internos.

---

### Estructura detallada (pasos secuenciales)

| Paso | Actividad | Tiempo objetivo | Entregable parcial |
| --- | --- | --- | --- |
| 2.1 | Extraer flujos de entradas y salidas nominales del diagrama de contexto (o usar Artefacto A1.2) (Fase 1) (Ver apéndice D) | 5 min | Lista de entradas y salidas (Artefacto A1.2) |
| 2.2 | Identificar capacidades funcionales candidatas (verbos en infinitivo) que relacionen entradas con salidas | 15 min | Lista preliminar de capacidades funcionales (sin límite aún) |
| 2.3 | Aplicar reglas de condensación: fusionar, eliminar redundancias, limitar a 20 máximo | 10 min | Lista depurada |
| 2.4 | Para cada capacidad funcional, definir entradas obligatorias y salidas producidas (tabla) | 15 min | Tabla de capacidades funcionales (A2.1) |
| 2.5 | Asignar restricciones de tiempo o calidad (si existen) y las necesidades operacionales | 5 min | Columna de restricciones y necesidades operacionales en la tabla |
| 2.6 | Verificar cobertura: ¿cada salida de la Fase 1 es producida por al menos una capacidad funcional? | 5 min | Checklist de trazabilidad |
| 2.7 | Verificar necesidad: ¿cada capacidad funcional consume al menos una entrada y produce al menos una salida? | 5 min | Validación interna |
| 2.8 | Validación con Stakeholders | 5-10 min | Presentar los artefactos generados |

**Tiempo total objetivo:** 60 min (rango 45-90 según complejidad).

---

### Artefactos de salida

**Artefacto A2.1 (obligatorio): Tabla de Capacidades Funcionales**

| **ID** | **Capacidad Funcional (Verbo)** | **Entradas requeridas** | **Salidas producidas** | **Restricciones** | **Necesidad operacional satisfecha (ID)** |
| --- | --- | --- | --- | --- | --- |
| **CF01** | **Captar** radiación solar | FW01. Radiación solar | FW04. Energía Eléctrica AC | Eficiencia de conversión >18% | N04, N01 |
| **CF02** | **Realizar** cambios operativos | FW02. Comandos de operación | FW05. Reportes de estado y alertas | Tiempo real (<5 seg) | N02 |

Reglas de llenado:

- Una capacidad funcional **no puede tener más de 3 entradas y 3 salidas**. Si las tiene, probablemente es una composición de varias capacidades funcionales (divídala).
- El verbo debe ser **único y medible**: "Validar", "Calcular", "Transformar", "Almacenar", "Emitir". Evitar "**Procesar**" (es demasiado vago).
- Si dos capacidades funcionales comparten exactamente las mismas entradas y salidas, son redundantes (fusionar).

**Artefacto A2.2 (opcional): Mapa de flujo funcional de caja negra**

- Un diagrama simple con: `[Entradas] → (Capacidad funcional) → [Salidas]`
- **No conectar** capacidades funcionales entre sí. Eso pertenece a la Vista Lógica.
- **Recomendación para CondensedIS:** No hacer este diagrama a menos que el ingeniero junior tenga dificultades para visualizar. Es más útil invertir ese tiempo en la tabla.

**Artefacto A2.3 (opcional, para sistemas con modos de operación): Tabla de modos y capacidades funcionales**

| **Modo del sistema** | **Capacidades habilitadas** | **Capacidades inhibidas** |
| --- | --- | --- |
| Normal | CF01, CF02, CF03 | Ninguna |
| Mantenimiento | CF03 (solo notificación) | CF01, C02F |

Esto ayuda cuando el sistema tiene comportamientos diferentes según el estado (homeostasis).

---

### Instrucciones detalladas

**Antes de empezar (verificación de entrada):**

- ¿Tiene el diagrama de contexto y la tabla de necesidades operacionales de la Fase 1?
- ¿Ha identificado claramente las entradas y salidas de la fase 1? (Puede copiarlas literalmente de las flechas del diagrama.)

**Durante la ejecución (mentalidad de "no sobrepensar"):**

1. **No escriba capacidades funcionales pensando en componentes internos.** Pregúntese: "Si el sistema fuera una persona o una máquina mágica, ¿qué verbos de alto nivel haría?"
2. **Use la técnica de los 5 minutos por capacidad funcional:** Asigne un temporizador. Para cada capacidad funcional candidata, no gaste más de 5 minutos en definirla. Si no la tiene clara, déjela en blanco y vuelva después.
3. **Aplique las reglas de condensación sin piedad:**
    - Si dos capacidades funcionales son "Validar X" y "Validar Y", considere fusionarlas en "Validar credenciales" si el proceso es similar.
    - Si una capacidad parece un paso intermedio (ej. "Obtener hash" antes de "Comparar hash"), elimine el paso intermedio. La Vista Funcional **no necesita granularidad de algoritmo**.
    - **Cantidad recomendada: 9 capacidades funcionales.** Si tiene más de 20 es mejor agrupar. Si tiene menos de 3, probablemente la vista operacional es trivial o el sistema es demasiado simple (aún así, válido).
4. **Para cada capacidad funcional, complete la tabla en este orden:**
    - Primero, el verbo (¿qué hace?).
    - Segundo, las salidas (¿qué produce que un *stakeholder* necesita?).
    - Tercero, las entradas (¿qué necesita del exterior para producir eso?).
    - Último, la restricción (solo si se mencionó explícitamente en la Fase 0 o en las necesidades operacionales).
5. **Nuevas entradas o salidas identificadas:** Si durante el paso 2.2 (identificar capacidades funcionales) notas que falta un flujo esencial (entrada o salida que cruza la frontera):
    1. **Detente brevemente** y regresa a la Fase 1.
    2. Agrega el flujo (entrada o salida) al **Diagrama de Contexto**.
    3. Actualiza la **Tabla de Necesidades Operacionales**, vinculando ese nuevo flujo a un stakeholder.
    4. Retoma la Fase 2 con la "frontera" ya actualizada.
6. **Evite la tentación de secuenciar.** No escriba "Primero hago A, luego B". Eso es diseño de procesos, no capacidades funcionales. Una capacidad funcional es atómica desde el punto de vista del observador externo.

**Si se siente atascado o lento:**

- **Señal de alerta:** Lleva más de 20 minutos en el paso 2.2 (identificar capacidades funcionales candidatas). Solución: Pase al paso 2.3 inmediatamente, aunque la lista esté incompleta. La condensación forzada aclarará redundancias.
- **Señal de alerta:** Quiere dibujar un diagrama de flujo con decisiones (if-then-else). **Deténgase**. Eso es Vista Lógica o incluso de software. La Vista Funcional es una *caja negra*, no un algoritmo.

**Ejemplo rápido de aplicación correcta vs incorrecta:**

| Incorrecto (demasiado detallado) | Correcto (nivel funcional) |
| --- | --- |
| "Leer tarjeta, extraer número, consultar BBDD, comparar, devolver ok/error" | "Validar credencial" |
| "Calcular IVA, sumar subtotal, aplicar descuento y generar total" | "Calcular monto final" |

### **Criterios de salida (puerta de calidad)**

- [ ]  ¿Cada salida del diagrama de contexto aparece como salida de al menos una capacidad funcional?
- [ ]  ¿Cada entrada del diagrama de contexto es consumida por al menos una capacidad funcional?
- [ ]  ¿Ninguna capacidad funcional tiene más de 3 entradas o 3 salidas?
- [ ]  ¿Cada capacidad funcional tiene un verbo claro y medible?
- [ ]  ¿Los stakeholders confirman que las capacidades funcionales identificadas cubren sus expectativas operativas?

### Notas

**Origen de una capacidad funcional**

- Una capacidad funcional **no nace directamente de una necesidad operacional individual**, sino de la **necesidad de transformar entradas en salidas** (originadas en la fase 1 o en esta fase) para satisfacer el conjunto de necesidades.
- No hay una relación 1:1 entre **necesidad operacional y capacidad funcional.**
- Una capacidad puede satisfacer múltiples necesidades, y una necesidad puede requerir múltiples capacidades funcionales. Es una relación **N:M**.

**Repetitividad**

La Vista Funcional es donde los ingenieros junior pueden tender a perder más tiempo porque no están entrenados para **abstraer en verbos gruesos**. En la práctica de CondensedIS, se recomienda:

- **Usar un temporizador audible** para cada paso. Cuando suene, avance aunque no esté perfecto.
- **Pares de juniors (programación en pareja):** Uno escribe la capacidad funcional, el otro desafía: "¿Eso no son dos capacidades funcionales?".
- **Si se siente estancado en esta fase, pase a la Fase 3 de todos modos.** La Vista Lógica a menudo revelará errores en la partición funcional, y entonces se retrocede brevemente. Es mejor iterar de manera efectiva que atascarse.

---

## Fase 3 – Vista Lógica (60-120 min)

Abordamos ahora la **Fase 3 – Vista Lógica**, que es donde la caja negra se abre por primera vez. Aquí el ingeniero junior debe resistir la tentación de nombrar tecnologías (bases de datos, APIs, microservicios) y concentrarse en **subsistemas puramente lógicos** y sus interacciones.

---

### Propósito sistémico

Descomponer el sistema en **subsistemas cohesivos** que interactúan entre sí para **realizar** las capacidades funcional definidas en la Vista Funcional. Cada subsistema es una **caja gris** (se conoce su responsabilidad pero no su implementación). Esta vista responde al **cómo sistémico** sin compromisos tecnológicos, y es la base para que posteriormente equipos de software, hardware o procesos diseñen sus soluciones particulares.

**Aclaración:** La Vista Lógica de CondensedIS es **agnóstica del lenguaje de implementación**. Un subsistema puede realizarse con software, con un circuito eléctrico, con un procedimiento manual, o con una combinación. Eso se decidirá después.

---

### Estructura detallada (pasos secuenciales)

| Paso | Actividad | Tiempo objetivo | Entregable parcial |
| --- | --- | --- | --- |
| 3.1 | Agrupar capacidades funcionales de la Fase 2 por afinidad (cohesión funcional) | 15 min | Lista de grupos |
| 3.2 | Nombrar cada grupo como un subsistema (sustantivo, sin verbos) | 5 min | Nombres tentativos: "Autenticador", "Gestor de inventario", "Notificador" |
| 3.3 | Para cada subsistema, listar las capacidades funcionales que lo componen (trazabilidad) | 10 min | Tabla de subsistemas (A3.1) |
| 3.4 | Dibujar el diagrama de bloques: subsistemas como cajas, interacciones como flechas etiquetadas | 20-30 min | Diagrama de bloques (A3.2) |
| 3.5 | Identificar y documentar bucles de retroalimentación (homeostasis) | 10 min | Lista de bucles (ej. "el subsistema A ajusta su salida según la salida de B") (A3.4) |
| 3.6 | Evaluar acoplamiento: contar interacciones por subsistema (entrantes + salientes) | 10 min | Medida de acoplamiento (alerta si >7) |
| 3.7 | Refinar: dividir subsistemas con >7 interacciones o <1 interacción | 10-20 min | Diagrama revisado |
| 3.8 | Completar la matriz de interacción (opcional pero recomendada) | 15 min | Matriz (A3.3) |
| 3.9 | Validación con Stakeholders | 5-10 min | Presentar los artefactos generados |

**Tiempo total objetivo:** 90 min (rango 60-120 según complejidad).

---

### Artefactos de salida

**Artefacto A3.1 (obligatorio): Tabla de subsistemas** 

La tabla de subsistemas funciona perfectamente como una matriz de trazabilidad capacidad funcional → subsistema.

| **ID** | **Subsistema** | **Capacidades Funcionales** |
| --- | --- | --- |
| SUB01 | Captador de Energía |   • CF01. Validar credencial
  • Cf04. Bloquear usuario |
| SUB02 | Generador Financiero |   • CF02. Registrar intento |
| SUB03 | Controlador Operativo |   • CF03. Actuar sobre puerta |
| SUB04 | Validador Normativo |   • CF 05. Realizar cambios |

**Regla:** Cada capacidad funcional debe tener al menos un subsistema asignado. Una capacidad funcional puede ser realizada por múltiples subsistemas (cooperación).

**Artefacto A3.2 (obligatorio): Diagrama de bloques lógicos**

- **Notación:** Cada subsistema es un rectángulo con su nombre. Las flechas entre rectángulos representan **flujos de información, control o energía**.
- **Reglas estrictas:**
    - No se permiten flechas que entren o salgan del diagrama general (eso ya se capturó en la Vista Operacional). Todas las flechas conectan subsistemas (rectángulos) entre sí.
    - Cada flecha debe tener una etiqueta corta: "orden de cálculo", "evento de tiempo", "señal de habilitación".
    - No dibujar flechas bidireccionales a menos que realmente haya dos flujos distintos en sentidos opuestos (las interacciones entre subsistemas son **direccionales** por naturaleza).
- **Formato recomendado:** Disposición de arriba a abajo o de izquierda a derecha, evitando cruces de flechas.

![f1_diagrama_de_contexto_1-Page-2.drawio.png](Metodolog%C3%ADa%20de%20Ingenier%C3%ADa%20de%20Sistemas%20CondensedIS/f1_diagrama_de_contexto_1-Page-2.drawio.png)

**Artefacto A3.3 (opcional, altamente recomendada para sistemas con más de 4 subsistemas): Matriz de interacción**

Matriz cuadrada donde filas y columnas son los subsistemas. En cada celda (i,j) se indica el tipo de flujo desde el subsistema i hacia el subsistema j.

| Desde \ Hacia | SUB 01. Captador de Energía | SUB 02. Generador Financiero | SUB 03. Controlador Operativo | SUB 04. Validador Normativo |
| --- | --- | --- | --- | --- |
| SUB 01. Captador de Energía | - |  | nivel_energía_disponible | - |
| SUB 02. Generador Financiero | - | - | alerta_de_presupuesto | pautas_regulatorias_financieras |
| SUB 03. Controlador Operativo | nivel_energía_disponible | alerta_de_presupuesto | - | propuesta_de_cambio, resultado_cumplimiento |
| SUB 04. Validador Normativo |  | pautas_regulatorias_financieras | propuesta_de_cambio, resultado_cumplimiento | - |

**Utilidad:** Detectar subsistemas con demasiadas interacciones (fila o columna densa) o subsistemas aislados (fila y columna vacías).

**Artefacto A3.4 (opcional, para sistemas con regulación o estabilidad): Tabla de bucles de retroalimentación**

| **ID** | **Bucle** | **Subsistemas involucrados** | **Tipo** | **Propósito** |
| --- | --- | --- | --- | --- |
| B01 | Evaluación de propuesta de cambio | SUB 02. Validador → SUB 04. Registrador → SUB 02. Validador | Negativa | Bloquear tras 3 fallos |

---

### Instrucciones detalladas

**Antes de empezar (verificación de entrada):**

- ¿Tiene la Tabla de Capacidades Funcionales de la Fase 2 completamente definida?
- ¿Ha identificado qué capacidades funcionales son muy similares o podrían agruparse? (Si no, hágalo ahora en 5 minutos.)

**Durante la ejecución (mentalidad de "no nombrar tecnología"):**

1. **Agrupación por afinidad (paso 3.1):**
    - Pregúntese: ¿Qué capacidades funcionales trabajan sobre los mismos datos o el mismo objeto del mundo real? (ej. "Validar credencial" y "Registrar intento" trabajan sobre "evento de autenticación").
    - Use post-its o una hoja aparte: escriba cada capacidad en un trozo de papel y muévalos físicamente para formar grupos.
2. **Nombrar subsistemas (paso 3.2):**
    - Use **sustantivos** que terminen en "-dor", "-or", "-ador" o "-nte" si es posible: "Validador", "Registrador", "Controlador", "Gestor", "Almacén", "Sensor".
    - **Prohibido:** Nombres tecnológicos como "BaseDeDatosSQL", "API_REST", "Microservicio_X". En su lugar use "Almacén de datos" o "Expositor de servicios".
    - Si no se le ocurre un nombre, describa la responsabilidad: "El que decide si la puerta se abre".
3. **Dibujar el diagrama de bloques (paso 3.4):**
    - Empiece con los subsistemas que tienen más interacciones con el exterior (revisando la Vista Operacional). Colóquelos en los bordes.
    - Dibuje una flecha cuando **un subsistema necesita información o activación de otro** para cumplir su tarea.
    - **Evite dibujar flechas de "datos" genéricas.** Prefiera verbos en la etiqueta: "solicita", "envía resultado", "ordena", "notifica".
    - Si dos subsistemas se envían múltiples tipos de flujos, use una sola flecha gruesa con una lista o múltiples flechas paralelas.
4. **Identificar bucles de retroalimentación (paso 3.5):**
    - Recorra el diagrama buscando caminos cerrados: A→B→C→A.
    - Pregunte: ¿Este bucle tiende a estabilizar el sistema (negativo) o a amplificar cambios (positivo)?
    - **Homeostasis (negativa):** Ej. Un termostato: sensor mide temperatura, actuador enfría/calienta, el sistema vuelve al punto de ajuste.
    - **Ciclo vicioso (positivo):** Ej. Un validador que tras un error pide más datos, pero esos datos dependen del mismo validador. Esto es un problema de diseño.
5. **Evaluar acoplamiento (paso 3.6):**
    - Sume para cada subsistema: número de flechas entrantes + número de flechas salientes (sin contar las que van hacia sí mismo).
    - **Semáforo:**
        - Verde (0-4 interacciones): Bien.
        - Amarillo (5-7): Puede ser aceptable, pero revisar si alguna interacción es redundante.
        - Rojo (>7): Alta entropía. Divida el subsistema en dos más pequeños.
    - Un subsistema con 0 interacciones es un **sistema aislado** – probablemente sobra o debería ser parte del entorno.
6. **Refinar (paso 3.7):**
    - Si un subsistema tiene >7 interacciones, pregunte: ¿Puedo separar responsabilidades? Por ejemplo, un "Controlador central" que todo lo hace puede dividirse en "Coordinador" + "Ejecutores especializados".
    - Si un subsistema tiene <1 interacción, pregunte: ¿Realmente es parte del sistema o puede eliminarse? Si es necesario pero no interactúa, probablemente falta una flecha.

**Errores comunes a evitar:**

- **Dibujar el diagrama como una red de pasos secuenciales** (línea recta de A→B→C→D). Eso es un flujo de proceso, no una arquitectura lógica. La arquitectura permite interacciones laterales y bucles.
- **Poner "Base de datos" como subsistema sin especificar su rol lógico.** Mejor: "Repositorio de credenciales" o "Almacén de eventos".
- **Olvidar la retroalimentación.** Si el sistema no tiene bucles, probablemente es un tubo (entrada → procesamiento → salida) sin control de calidad, lo cual puede ser válido pero debe decidirse conscientemente.

### **Criterios de salida (puerta de calidad)**

- [ ]  Cada capacidad funcional de la Fase 2 está asignada a al menos un subsistema.
- [ ]  No hay subsistemas con más de 7 interacciones (flechas totales entrantes+salientes).
- [ ]  No hay subsistemas con 0 interacciones (excepto si es justificado, ej. subsistema pasivo de solo almacenamiento, pero entonces debe tener al menos una interacción de escritura).
- [ ]  El diagrama de bloques no incluye flechas hacia el exterior (solo entre subsistemas).
- [ ]  Ningún subsistema tiene nombre tecnológico (no "MySQL", no "Kafka", no "Spring Boot").
- [ ]  Se han identificado al menos los bucles de retroalimentación negativa más evidentes (si el sistema requiere estabilidad).
- [ ]  ¿Los stakeholders (especialmente los técnicos o reguladores) están de acuerdo con la responsabilidad asignada a cada subsistema lógico?

---

## Fase 4 – Validación de Consistencia (30 min)

### Propósito sistémico

Verificar que las tres vistas (Operacional, Funcional, Lógica) sean **internamente consistentes y estén alineadas** entre sí. Esta fase detecta errores de omisión, contradicción o trazabilidad rota antes de que la arquitectura se entregue a otros equipos. También sirve como **retroalimentación** (bucle de corrección) para que se puedan ajustar fases anteriores sin empezar desde cero.

**Concepto sistémico aplicado:** *Retroalimentación negativa* – el proceso se estabiliza al corregir desviaciones (errores) hasta alcanzar un estado de consistencia.

### Estructura detallada (pasos secuenciales)

| Paso | Actividad | Tiempo objetivo | Entregable parcial |
| --- | --- | --- | --- |
| 4.1 | Validación horizontal: Rastrear cada necesidad operacional → capacidades funcionales → subsistemas | 10 min | Matriz de trazabilidad global (A4.1)  |
| 4.2 | Validación de cobertura: ¿Hay capacidades funcionales o subsistemas que no responden a ninguna necesidad? | 5 min | Lista de elementos huérfanos (si existen) (A4.2) |
| 4.3 | Validación de integridad: ¿Cada capacidad funcional tiene al menos una entrada y una salida externa? | 3 min | Checklist |
| 4.4 | Validación de frontera: ¿Algún flujo interno (entre subsistemas) se filtró como entrada/salida en Fase 2? | 5 min | Corrección de errores |
| 4.5 | Validación de acoplamiento y entropía (revisar Fase 3) | 5 min | Nota de riesgo (si aplica) |
| 4.6 | Registrar hallazgos y acciones correctivas (si las hay) | 2 min | Acta de validación (A.4.3) |

**Tiempo total:** 30 minutos. Si se detectan errores, el ingeniero debe corregirlos (lo que puede añadir tiempo), pero la validación en sí es un proceso de inspección, no de rediseño.

### Artefactos de salida

**Artefacto A4.1 (obligatorio): Matriz de trazabilidad global**

Una tabla que conecta las tres vistas. Formato recomendado:

| **ID Necesidad Operacional (Fase 1)** | **Capacidad(es) Funcional(es) que la satisfacen (Fase 2)** | **Subsistema(s) responsable(s) (Fase 3)** | **¿Cumple? (Sí/No)** |
| --- | --- | --- | --- |
| N01 – Cliente necesita estado de pedido | CF03 – Consultar estado | SUB01. Subsistema "Gestor de pedidos" | Sí |
| N02 – Sistema de pagos necesita confirmación | CF05 – Confirmar transacción | SUB02. Subsistemas "Validador" y "Registro" | Sí |
| N03 – Regulador exige auditoría | (ninguna) | (ninguno) | **No – capacidad funcional faltante** |

**Instrucción:**

Si una necesidad operacional no tiene capacidad funcional asociada, el sistema no satisface a ese *stakeholder*. Debe volver a la Fase 2 y agregar la capacidad funcional faltante (o modificar una existente).

Si una capacidad no tiene subsistema asociado, vuelva a la Fase 3.

**Artefacto A.2 (obligatorio): Lista de elementos huérfanos**

```bash
**Lista de elementos huérfanos**

**Capacidades funcionales sin necesidad operacional:**
- CF23. Ordenar elementos del almacen

**Subsistemas sin capacidad funcional asignada:**
- SUB12. Canalizador de voltaje

**Entradas o salidas externas sin capacidad funcional asociada**
- FW34. Carpetas
- FW35. Carpetas ordenadas
```

- **Capacidades funcionales sin necesidad operacional:** Indica que el sistema hace algo que nadie pidió (sobrediseño).
- **Subsistemas sin capacidad funcional asignada:** Indica un componente innecesario (debe eliminarse o fusionarse).
- **Entradas o salidas externas sin capacidad funcional asociada:** que no tienen alguna capacidad funcional que las consuma/produzca, error de omisión.

**Artefacto A.3 (obligatorio): Acta de validación**

Un registro breve (una página) que documente:

- Fecha, nombre del ingeniero de sistemas.
- Resultado de cada paso (OK / Pendiente / Error).
- Acciones correctivas necesarias (ej. "volver a Fase 2 para añadir capacidad funcional CF06").
- Aprobación (firma del revisor o stakeholder).

---

### Instrucciones detalladas

**Antes de empezar (verificación de entrada):**

- ¿Tiene completas las Fases 0, 1, 2 y 3 con sus artefactos?
- ¿Ha respetado los límites de tiempo aproximados? Si no, igual puede validar, pero es probable que haya errores.

**Durante la ejecución (mentalidad de "auditor", no de diseñador"):**

1. **Paso 4.1 – Trazabilidad horizontal (10 min):**
    - Tome la tabla de Necesidades Operacionales (Fase 1).
    - Para cada necesidad, pregunte: ¿Qué capacidad(es) funcional(es) de la Fase 2 produce(n) o requiere(n) la salida o entrada que satisface esa necesidad? Anótelo.
    - Luego, para cada capacidad, pregunte: ¿Qué subsistema(s) de la Fase 3 la realizan?
    - Complete la matriz. Si en algún punto no encuentra respuesta, **marque como error**.
2. **Paso 4.2 – Elementos huérfanos (5 min):**
    - Revise la lista de capacidades funcionales: ¿alguna no aparece en la columna de capacidades funcionales de la matriz? → Capacidad funcional huérfana.
    - Revise la lista de subsistemas: ¿alguno no aparece como responsable de ninguna capacidad funcional? → Subsistema huérfano.
    - **Decisión:** Si un elemento es huérfano, puede eliminarse (si es redundante) o debe añadirse la relación faltante.
3. **Paso 4.3 – Integridad de capacidades funcionales (3 min):**
    - Para cada capacidad funcional en la Fase 2, verifique que tenga al menos una entrada y una salida que cruce la frontera (según la definición acordada).
    - Si una capacidad funcional no tiene entrada, no puede activarse. Si no tiene salida, es un agujero negro (pérdida de información). Ambas son inválidas.
4. **Paso 4.4 – Frontera limpia (5 min):**
    - Revise la tabla de capacidades funcionales: ¿alguna entrada o salida menciona un flujo que claramente es interno (ej. "datos del subsistema X")?
    - Si encuentra, corrija inmediatamente: reemplace por el *stakeholder* externo correspondiente o elimine la capacidad si no es funcional.
5. **Paso 4.5 – Revisión de acoplamiento (5 min):**
    - Retome el diagrama de bloques de la Fase 3 y el conteo de interacciones por subsistema.
    - Si algún subsistema supera 7 interacciones (rojo), anote como **riesgo de entropía**. No es un error automático, pero requiere justificación (ej. subsistema de coordinación central inevitable).
    - Si hay subsistemas con 0 interacciones, es un error (debe eliminarse o conectarse).
6. **Paso 4.6 – Registrar hallazgos (2 min):**
    - En el acta de validación, escriba qué errores encontró y qué acciones va a tomar.
    - Si no hay errores, marque "Arquitectura validada – lista para entrega".

**¿Qué hacer si se encuentran errores?**

- **Errores leves** (ej. una capacidad funcional sin entrada): corríjalos en el momento (vuelva a la Fase 2, corrija la tabla, y luego revalide).
- **Errores graves** (ej. una necesidad operacional sin ninguna capacidad funcional): requiere volver a la Fase 2 completa, o incluso a la Fase 1 si la necesidad no fue bien capturada.
- **Regla de retroalimentación:** El ingeniero junior puede iterar (corregir y volver a validar) hasta 2 veces. Si necesita más, se recomienda solicitar revisión de un ingeniero senior.

**Errores comunes en la validación:**

- **Confundir "necesidad" con "solución":** Una necesidad como "el sistema debe usar HTTPS" no es operacional; pertenece a restricciones de implementación. Ignorar en Fase 4.
- **Saltarse la validación por falta de tiempo:** Es el error más grave. Sin validación, CondensedIS no garantiza calidad.
- **No documentar las correcciones:** El acta debe reflejar qué se cambió y por qué, para futuras auditorías.

### **Criterios de salida (puerta de calidad final)**

- [ ]  Toda necesidad operacional tiene al menos una capacidad funcional que la satisface.
- [ ]  Toda capacidad funcional tiene al menos un subsistema responsable.
- [ ]  No hay capacidades funcionales huérfanas (todas sirven a alguna necesidad).
- [ ]  No hay subsistemas huérfanos (todos participan en al menos una capacidad funcional).
- [ ]  Cada capacidad funcional tiene al menos una entrada y una salida externa.
- [ ]  Ninguna entrada/salida de capacidad funcional es un flujo interno.
- [ ]  El acoplamiento máximo por subsistema es ≤7 (o está justificado).
- [ ]  El acta de validación está revisada o firmada por los stakeholders o un revisor.

### Nota final sobre el flujo completo de CondensedIS

Con la Fase 4 completada, el ingeniero junior ha producido una **arquitectura de sistemas validada** que:

- Satisface las necesidades de los *stakeholders* (Vista Operacional).
- Define capacidades funcionales medibles y verificables (Vista Funcional).
- Descompone el sistema en subsistemas cohesivos y con acoplamiento controlado (Vista Lógica).
- Está libre de errores de trazabilidad (Validación).

Los pasos siguientes serían la aplicación de recursividad (si aplica) a subsistemas complejos (ver Apéndice A), y la **transición a arquitectura de software o de detalle**, donde cada subsistema lógico se asigna a tecnologías concretas (fuera del alcance de CondensedIS).

---

## Apéndice A: Recursividad CondensedIS

### Propósito

Cuando un subsistema identificado en la **Vista Lógica** (Fase 3) es internamente complejo, con múltiples responsabilidades y potencialmente realizable por varios componentes, el arquitecto junior puede optar por **tratar ese subsistema como un nuevo Sistema de Interés (SoI)** y aplicarle nuevamente la metodología CondensedIS (Fases 0 a 4). Esto produce una arquitectura de sistemas **anidada** o **jerárquica**, sin mezclar niveles de abstracción.

### ¿Cuándo aplicar la recursividad?

El ingeniero junior debe considerar la recursividad si el subsistema cumple al menos dos de estas condiciones:

- **Tamaño funcional:** El subsistema realiza 3 o más capacidades funcionales de alto nivel (de la Fase 2 original).
- **Interacciones densas:** Tiene más de 5 interacciones (flechas) con otros subsistemas en el diagrama de bloques.
- **Complejidad interna evidente:** El ingeniero junior intuye que, si abriera la caja negra de ese subsistema, encontraría varios componentes que interactúan de forma no trivial.
- **Potencial de reutilización:** El subsistema podría ser independiente y usarse en otros contextos.

**Regla de oro:** Si el subsistema puede describirse con una sola responsabilidad clara (ej. "Validador de credenciales"), probablemente no necesita recursividad. Si su descripción requiere varias frases o incluye "y además", es candidato.

### ¿Cómo aplicar la recursividad paso a paso?

1. **Seleccionar el subsistema objetivo:** Elija un subsistema del diagrama de bloques de la Fase 3 original.
2. **Definir su nueva frontera:** Considere que ese subsistema será el **Sistema de Interés (SoI)** para una nueva instancia de CondensedIS. Todo lo que está fuera de él (el resto del sistema original y los *stakeholders* externos originales) se convierte en **entorno** para esta nueva instancia.
3. **Aplicar Fase 0 – Preparación (recursiva):**
    - Nombre: el mismo nombre del subsistema.
    - *Stakeholders*: los otros subsistemas con los que interactúa (según el diagrama de bloques original) más cualquier *stakeholder* externo original que se comunique directamente con él.
    - Frontera: lo que incluye y excluye (puede heredar restricciones del sistema padre).
4. **Aplicar Fase 1 – Vista Operacional (recursiva):**
    - Dibujar el nuevo SoI como rectángulo.
    - Actores: los subsistemas vecinos y *stakeholders* externos que le envían o reciben flujos.
    - Flujos: copiar las flechas del diagrama original que entraban o salían del subsistema. Esos son sus flujos operacionales a nivel interno.
5. **Aplicar Fase 2 – Vista Funcional (recursiva):**
    - Definir las capacidades funcionales internas de ese subsistema. Estas capacidades **no son visibles** en la arquitectura del sistema padre; son de detalle.
    - Cada capacidad funcional debe transformar entradas (procedentes de los actores externos a este subsistema) en salidas (hacia esos mismos actores).
6. **Aplicar Fase 3 – Vista Lógica (recursiva):**
    - Descomponer el subsistema en sub-subsistemas (nivel inferior). Use nombres lógicos.
    - Dibujar flujos internos entre ellos.
7. **Aplicar Fase 4 – Validación de Consistencia (recursiva):**
    - Validar la trazabilidad interna de este nuevo nivel.
    - Asegurar que las capacidades internas cubren los flujos operacionales de este subsistema.

### Relación con el sistema padre

- La recursividad **no reemplaza** el subsistema original. Simplemente añade un nivel de detalle.
- En la documentación final, se recomienda incluir un **árbol de descomposición**:
    
    ```
    Sistema padre (Nivel 0)
    ├── Subsistema A
    │   ├── Sub-subsistema A.1
    │   └── Sub-subsistema A.2
    └── Subsistema B
    ```
    
- Los artefactos del nivel padre (diagramas, tablas) permanecen inalterados. Los artefactos recursivos se guardan como anexos o documentos separados referenciados.

### Recomendaciones para juniors

- **No aplicar recursividad por defecto.** CondensedIS es Lean; la recursividad añade tiempo. Úsela solo cuando el subsistema realmente justifique un diseño separado.
- **Máximo 2 niveles de profundidad** para un proyecto junior (sistema padre → subsistema → sub-subsistema). Más allá, la complejidad se vuelve ingobernable.
- **Mantener la coherencia de nombres:** Si en el nivel padre un flujo se llamaba "solicitud_estado", en el nivel recursivo debe llamarse igual (o documentar la equivalencia).
- **No mezclar niveles:** No dibuje en el diagrama de bloques del padre los sub-subsistemas internos. El padre solo ve la caja negra del subsistema.

### Ejemplo (sistema de control de autobuses)

- **Sistema padre:** Terminal de pasajeros (aplicación completa de CondensedIS).
- **Subsistema grande:** Gestión de gasolina (tiene muchas interacciones y responsabilidades: medir nivel, ordenar compra, alertar escasez, registrar consumo).
- **Decisión recursiva:** El ingeniero junior aplica CondensedIS nuevamente con "Gestión de gasolina" como SoI.
- **Resultado:** Obtiene una arquitectura interna (Vista Operacional: sensores, proveedor de combustible, subsistema de pagos; Vista Funcional: capacidades funcionales como "Calcular necesidad de reabastecimiento", "Solicitar compra"; Vista Lógica: subsistemas como "Medidor", "Gestor de pedidos", "Registro de consumo").
- **Documentación:** En el diagrama de bloques del nivel padre, el subsistema "Gestión de gasolina" permanece como una caja. En un anexo, se incluye su descomposición recursiva.

## Apéndice B: Estructura de Archivos y Carpetas para Proyectos CondensedIS

### Propósito

Este apéndice define una **estructura de directorios y reglas de nombrado** para organizar todos los artefactos generados durante la aplicación de CondensedIS (Fases 0 a 4 y posibles recursividades). La estructura es **independiente del sistema operativo** (Linux, macOS, Windows) y de las herramientas de creación (texto plano, diagramas, hojas de cálculo, documentos). El objetivo es que cualquier ingeniero junior pueda localizar rápidamente cualquier vista, fase o subsistema descompuesto.

### Principios de organización

1. **Un proyecto, una carpeta raíz.**
2. **Separación por fases:** Cada fase tiene su propia subcarpeta.
3. **Artefactos nombrados con prefijo estándar:** `Vx_Tipo_Nombre` (ej. `V1_Diagrama_Contexto`).
4. **Recursividad visible:** Los subsistemas descompuestos recursivamente se almacenan en una subcarpeta `recursivo/` con el nombre del subsistema.
5. **Versiones limitadas:** Solo se conserva la versión final aprobada (a menos que se requiera histórico).

### Estructura de carpetas recomendada

```
proyecto_CondensedIS_nombre_del_sistema/
│
├── 00_preparacion/
│   └── Artefactos (.md, .docx, .csv, .png, etc.)
│
├── 01_vista_operacional/
│   └── Artefactos (.md, .docx, .csv, .png, etc.)
│
├── 02_vista_funcional/
│   └── Artefactos (.md, .docx, .csv, .png, etc.)
│
├── 03_vista_logica/
│   ├── V3_diagrama_bloques.drawio
│   └── Artefactos (.md, .docx, .csv, .png, etc.)
│
├── 04_validacion/
│   └── Artefactos (.md, .docx, .csv, .png, etc.)
│
├── recursivo/                            (carpeta para descomposiciones jerárquicas)
│   ├── subsistema_gestion_gasolina/
│   │   ├── 00_preparacion/
│   │   ├── 01_vista_operacional/
│   │   ├── 02_vista_funcional/
│   │   ├── 03_vista_logica/
│   │   └── 04_validacion/
│   └── subsistema_xxx/                   (otro subsistema si se descompuso)
│
├── anexos/                               (opcional, material de referencia)
│   ├── glosario_CondensedIS.txt
│   ├── plantillas_vacias/                (carpeta con plantillas sin rellenar)
│   └── ejemplos_referencia/
│
└── README.txt                            (breve explicación del proyecto y cómo navegar)
```

### Reglas de nombrado de archivos

| Tipo de artefacto | Formato | Ejemplo |
| --- | --- | --- |
| Preparación | `ficha_preparacion_CondensedIS.ext` | `ficha_preparacion_CondensedIS.md` |
| Diagrama | `VX_tipo_descripcion.ext` | `V1_diagrama_contexto.drawio` |
| Tabla (CSV) | `VX_tabla_descripcion.csv` | `V2_tabla_capacidades.csv` |
| Tabla (Excel) | `VX_tabla_descripcion.xlsx` | `V3_matriz_interaccion.xlsx` |
| Texto simple | `VX_descripcion.txt` | `V4_acta_validacion.txt` |
| Recursividad | `recursivo/nombre_subsistema/` (carpeta) | `recursivo/gestion_gasolina/` |

**Reglas adicionales:**

- Use **minúsculas** y reemplace espacios por guiones bajos `_` (para compatibilidad entre SO).
- No use caracteres especiales (ñ, acentos, espacios, símbolos).
- Fechas en formato `YYYY-MM-DD` solo si hay múltiples versiones (ej. `V1_diagrama_contexto_2025-04-05.drawio`).

### ¿Qué hacer con múltiples versiones?

CondensedIS promueve **una única versión final validada**. No obstante, si el ingeniero junior necesita guardar borradores:

- Cree una subcarpeta `borradores/` dentro de cada fase.
- O use sufijo `_borrador1`, `_borrador2` y mueva a `borradores/` al finalizar.

**Recomendación:** Use un sistema de control de versiones (Git) para histórico completo, y mantenga la carpeta limpia solo con la versión actual.

### Ejemplo de README.txt dentro de la carpeta raíz

```
# Proyecto CondensedIS: Sistema de Control de Autobuses - Terminal Terrestre

Fecha inicio: 2025-04-01
Ingeniero Arquitecto: Ing. Ana Pérez

Este proyecto sigue la metodología CondensedIS (Fases 0 a 4).
No se aplicó recursividad en este caso.

Carpetas:
- 00_preparacion/ → Ficha de preparación
- 01_vista_operacional/ → Diagrama de contexto y necesidades
- 02_vista_funcional/ → Tabla de capacidades
- 03_vista_logica/ → Diagrama de bloques y trazabilidad
- 04_validacion/ → Matriz global y acta de validación

Artefacto principal: 04_validacion/V4_acta_validacion.txt (aprobado el 2025-04-05)

Para cualquier duda, contactar a ing.ana.perez@empresa.com
```

### Recomendaciones finales

- **No mezcle niveles:** Si aplica recursividad, cree una carpeta dentro de `recursivo/` por cada subsistema descompuesto. No ponga artefactos del subsistema en las carpetas de nivel superior.
- **Herramientas:** Use formatos portables (`.csv`, `.txt`, `.drawio` [que es XML], `.png` para compartir). Evite formatos propietarios sin visores libres.
- **Nube y respaldo:** La carpeta raíz puede sincronizarse con servicios como Google Drive, OneDrive o un repositorio Git. La estructura funciona igual.

---

## Apéndice C – Catálogo de Artefactos de CondensedIS

Este apéndice lista todos los artefactos (entregables) definidos en la metodología CondensedIS, organizados por fase. Los artefactos **obligatorios** deben completarse para considerar la fase finalizada. Los **opcionales** se añaden solo si aportan valor al proyecto (por ejemplo, sistemas con modos de operación o con requisitos regulatorios).

---

### Fase 0 – Preparación

| ID | Artefacto | Obligatorio / Opcional | Objetivo |
| --- | --- | --- | --- |
| A0.1 | Ficha de Preparación | **Obligatorio** | Capturar en una sola página el nombre del sistema, *stakeholders* clave, frontera (qué incluye/excluye) y la restricción crítica. Es la hoja de ruta del proyecto. |
| A0.2 | Tabla de stakeholders clave | **Obligatorio** | Listar todos los stakeholders clave relacionados con el sistema. |

---

### Fase 1 – Vista Operacional

| ID | Artefacto | Obligatorio / Opcional | Objetivo |
| --- | --- | --- | --- |
| A1.1 | Diagrama de contexto | **Obligatorio** | Representar gráficamente el Sistema de Interés (SoI) como un rectángulo, los *stakeholders* externos y los flujos de entrada/salida. Define la frontera del sistema y su ecosistema. |
| A1.2 | Tabla de Flujos que cruzan la frontera | Opcional | Listar todos los flujos que cruzan la frontera tanto de manera saliente como entrante |
| A1.3 | Tabla de Necesidades Operacionales | **Obligatorio** | Listar cada necesidad de los *stakeholders* asociada a un flujo, identificando si es crítica para el éxito del sistema. Traduce expectativas en requisitos operacionales. |
| A1.4 | Tabla de restricciones operacionales | Opcional | Documentar restricciones impuestas por el entorno o regulaciones que afectan los flujos (ej. "solo transmisión cifrada"). Útil para sistemas regulados. |

---

### Fase 2 – Vista Funcional

| ID | Artefacto | Obligatorio / Opcional | Objetivo |
| --- | --- | --- | --- |
| A2.1 | Tabla de Capacidades Funcionales | **Obligatorio** | Enumerar las capacidades de alto nivel (verbos) que transforman entradas externas en salidas externas. Cada capacidad incluye entradas requeridas, salidas producidas y restricción de tiempo/calidad. Define el "qué" del sistema. |
| A2.2 | Mapa de flujo funcional de caja negra | Opcional | Diagrama simple que muestra `[entradas] → (capacidad funcional) → [salidas]`. Solo recomendado si el ingeniero tiene dificultades para visualizar la transformación. |
| A2.3 | Tabla de modos y capacidades funcionales activas | Opcional | Describir los diferentes modos (normal, mantenimiento, emergencia) y qué capacidades funcionales están habilitadas o inhibidas en cada uno. Útil para sistemas con comportamientos condicionales. |

---

### Fase 3 – Vista Lógica

| ID | Artefacto | Obligatorio / Opcional | Objetivo |
| --- | --- | --- | --- |
| A3.1 | Tabla de subsistemas | **Obligatorio** | Tabla que asigna cada capacidad funcional a uno o varios subsistemas responsables. Lista todos los subsistemas y garantiza que todas las capacidades funcionales estén cubiertas. |
| A3.2 | Diagrama de bloques lógicos | **Obligatorio** | Representar los subsistemas (cajas) y los flujos direccionales entre ellos (flechas etiquetadas). Muestra la descomposición interna del sistema sin tecnología. |
| A3.3 | Matriz de interacción | Opcional (recomendada si >4 subsistemas) | Matriz cuadrada que indica, para cada par de subsistemas, el tipo de flujo (información, control, energía). Ayuda a detectar acoplamiento excesivo o subsistemas aislados. |
| A3.4 | Lista de bucles de retroalimentación | Opcional | Identificar bucles de realimentación (negativa o positiva) entre subsistemas. Fundamental para sistemas que requieren estabilidad (homeostasis). |

---

### Fase 4 – Validación de Consistencia

| ID | Artefacto | Obligatorio / Opcional | Objetivo |
| --- | --- | --- | --- |
| VAL01 | Matriz de trazabilidad global | **Obligatorio** | Tabla que conecta las tres vistas: necesidad operacional → capacidad funcional → subsistema. Detecta requisitos no cubiertos o elementos huérfanos. |
| VAL02 | Lista de elementos huérfanos | **Obligatorio** | Enumerar capacidades funcionales sin necesidad asociada, subsistemas sin capacidad funcional asignada, o entradas/salidas externas no consumidas/producidas. Guía las correcciones. |
| VAL03 | Acta de validación | **Obligatorio** | Documento breve (fecha, arquitecto, checklist de puerta de calidad, hallazgos y acciones correctivas). Certifica que la arquitectura es consistente. |

---

### Recursividad (Descomposición Jerárquica)

| Artefacto | Obligatorio / Opcional | Objetivo |
| --- | --- | --- |
| Proyecto hijo (carpeta recursiva) | **Obligatorio si se aplica recursividad** | Aplicar CondensedIS nuevamente a un subsistema, tratándolo como un nuevo Sistema de Interés. La carpeta `recursivo/nombre_subsistema/` contiene todas las fases (0 a 4) para ese nivel. |
| Enlace al sistema padre | **Obligatorio si se aplica recursividad** | Documentar (en el README del proyecto padre o en el acta de validación) qué subsistema se descompuso y dónde encontrar su arquitectura interna. |

---

### Resumen visual (tabla rápida)

| Fase | Artefactos obligatorios | Artefactos opcionales |
| --- | --- | --- |
| Fase 0 |   • A0.1 Ficha de preparación
  • A0.2 Tabla de stakeholders clave | — |
| Fase 1 |   • A1.1 Diagrama de contexto
  • A1.2 Tabla de Flujos que cruzan la frontera
  • A1.3 Tabla de necesidades operacionales |   • A1.4 Tabla de restricciones operacionales |
| Fase 2 |   • A2.1 Tabla de capacidades funcionales |   • A2.2 Mapa de flujo funcional de caja negra
  • A2.3 Tabla de modos y capacidades funcionales |
| Fase 3 |   • A3.1 Tabla de subsistemas
  • A3.2 Diagrama de bloques |   • A3.3 Matriz de interacción
  • A3.4 Tabla de bucles de retroalimentación |
| Fase 4 |   • A4.1 Matriz de trazabilidad global
  • A4.2 Lista de huérfanos
  • A4.3 Acta de validación | — |
| Recursividad | Proyecto hijo, Enlace al padre | — |

### Artefactos parciales o temporales

Los entregables o artefactos parciales por pasos de una fase se utilizan para ayudar a “construir” los artefactos finales de salida y no se listan acá, ya que **son insumos de proceso transitorios diseñados para asegurar el rigor sistémico sin generar burocracia innecesaria**",,.

Esta distinción es fundamental dentro de la metodología **CondensedIS** por las siguientes razones:

- **Enfoque Lean y "Artefactos Mínimos":** La metodología está diseñada para ser rápida y eficaz, limitando el número de artefactos obligatorios a solo 5 o 6 para evitar la "parálisis por exceso de métodos". Listar cada pequeño paso (como el nombre del sistema o una lista preliminar de roles) como un artefacto formal iría en contra del objetivo de eliminar actividades que no aportan valor directo a la toma de decisiones.
- **Principio de Condensación:** Este principio establece que cada fase debe producir exactamente lo necesario para la siguiente y nada más. Los "entregables parciales" (como un recuadro en una hoja o una lista de verbos candidata) son simplemente herramientas para que el ingeniero alcance el **artefacto de salida** final, el cual ya contiene y condensa toda esa información de forma estructurada.
- **Guía para el ingeniero junior (Puertas de Calidad):** Los pasos secuenciales y sus productos intermedios sirven como una "hoja de ruta" para reducir la incertidumbre del ingeniero junior. Funcionan como **puertas de calidad internas** que permiten la autocorrección durante el proceso de diseño, pero no se consideran el producto arquitectónico final que se comunica a los stakeholders.
- **Separación de Proceso y Producto:** En el "Catálogo de Artefactos" (Apéndice C), solo se incluyen los documentos que tienen un propósito sistémico de comunicación o validación a largo plazo, Los entregables de cada paso (como se ve en las tablas de las Fases 0 a 3) son puramente metodológicos para llegar a la meta de cada fase.

---

## Apéndice D: Entradas y Salidas de la Vista Funcional

### 1. Flujos que cruzan la frontera (Fases 1 y 2)

Estos flujos representan la interacción del sistema con su ecosistema (el ambiente). En estas fases, el sistema se trata como una **caja negra**.

- **Aplicación en Fase 1 (Vista Operacional):** Se identifican como las flechas que entran o salen del rectángulo del Sistema de Interés (SoI) hacia los stakeholders externos.
- **Aplicación en Fase 2 (Vista Funcional):** Son los **únicos** flujos que deben aparecer en la Tabla de Capacidades Funcionales.
- **Tipos de flujos:**
    - **Entradas:** Información, materia o energía que el sistema recibe del entorno (ej. señal de sensor, solicitud de usuario).
    - **Salidas:** Lo que el sistema entrega a un stakeholder para satisfacer una necesidad (ej. reporte, producto, notificación).

### 2. Flujos internos (Fase 3)

Estos flujos aparecen únicamente cuando se abre la "caja negra" para convertirla en una **caja gris**, revelando la arquitectura interna.

- **Aplicación en Fase 3 (Vista Lógica):** Representan la comunicación, control o transferencia de recursos **entre subsistemas**.
- **Restricción estricta:** Estos flujos **nunca** deben listarse en la Fase 2. Si un flujo no toca a un stakeholder externo, es un detalle de diseño interno que solo pertenece al Diagrama de Bloques Lógicos.

### 3. Cuadro Comparativo de Aplicación

| Característica | Flujos que cruzan la frontera | Flujos internos |
| --- | --- | --- |
| **Vistas asociadas** | Operacional (Fase 1) y Funcional (Fase 2). | Lógica (Fase 3). |
| **Perspectiva** | Caja Negra (Qué hace el sistema). | Caja Gris (Cómo se organiza). |
| **Origen / Destino** | Entre Stakeholder y SoI. | Entre Subsistema A y Subsistema B. |
| **Artefacto Principal** | Tabla de Capacidades Funcionales. | Diagrama de Bloques Lógicos. |

**Importancia sistémica:** Respetar esta división asegura la **trazabilidad**: toda necesidad del stakeholder se traduce en un flujo que cruza la frontera, el cual es procesado por una capacidad funcional y ejecutado mediante la interacción de flujos internos entre subsistemas.

---

## Apéndice E: Regla de "no flechas bidireccionales" en el diagrama de bloques lógicos

En **Teoría General de Sistemas** y en **Arquitectura de Sistemas** (no software), las interacciones entre subsistemas son **direccionales** por naturaleza. Una flecha representa un flujo de **información, control, materia o energía** que va de un emisor a un receptor en un momento dado. La bidireccionalidad simultánea (flecha de dos puntas) es un atajo gráfico que **oscurece tres aspectos críticos**:

1. **Causalidad y dependencia:**
    - Si A ←→ B, no se sabe quién inicia la comunicación ni si hay un orden temporal.
    - En sistemas reales, casi siempre una dirección es la de *solicitud* y la otra la de *respuesta* (flujos asimétricos).
2. **Ocultamiento de bucles de retroalimentación:**
    - Una flecha bidireccional puede enmascarar un bucle de realimentación (A → B → A).
    - Para detectar homeostasis o ciclos viciosos (Fase 3, paso 3.5), necesitamos ver explícitamente el camino cerrado.
3. **Medición de acoplamiento:**
    - Si contamos interacciones (paso 3.6 de la Fase 3), una flecha bidireccional cuenta como una sola interacción cuando en realidad son dos flujos potencialmente independientes.
    - Eso subestima el acoplamiento y puede ocultar un subsistema sobrecargado.

Por estas razones, **CondensedIS prohíbe la flecha bidireccional** y exige dos flechas unidireccionales etiquetadas de forma diferente.

### ¿Qué pasa si un subsistema A envía información a B y B también envía información a A (comunicación bidireccional)?

La solución correcta en CondensedIS es:

**Dibujar dos flechas unidireccionales separadas, con etiquetas distintas.**

### Ejemplo concreto:

Supongamos un subsistema `Validador` y un subsistema `Registro de eventos`:

- `Validador` → `Registro`: envía `evento_intento` (para que quede registrado).
- `Registro` → `Validador`: envía `historial_fallos` (para que el validador decida si bloquea).

En lugar de una flecha doble, dibujamos:

```
Validador  ──evento_intento──>  Registro
Validador  <──historial_fallos── Registro
```

O, si se desea ahorrar espacio, dos flechas paralelas en sentidos opuestos, pero siempre separadas.

### ¿Excepciones a la regla?

En **CondensedIS** aceptamos una única excepción: cuando la comunicación es **simétrica y simultánea** por naturaleza, como en un bus de datos compartido o un par de subsistemas que intercambian continuamente un mismo tipo de flujo (ej. dos subsistemas que se pasan una señal de sincronización mutua). En ese caso:

- Se permite una flecha bidireccional **solo si se etiqueta con un nombre que indique reciprocidad**, por ejemplo: `sincronización_mutua` o `bus_de_datos`.
- Y se debe justificar en una nota al pie: "La bidireccionalidad aquí indica flujo continuo en ambos sentidos sin dirección maestra-esclavo".

Pero la **recomendación fuerte** para un ingeniero junior es: **siempre use dos flechas unidireccionales**. Es más claro, evita ambigüedades y facilita la detección de bucles.

---

## Apéndice F: Tabla Resumen de Fases

A continuación se presenta una tabla resumen con la estructura completa de la metodología **CondensedIS:**

| Fase | Acción | Conceptos Clave | Recomendaciones |
| --- | --- | --- | --- |
| **0. Preparación** | **Alinear el proyecto**, definir el Sistema de Interés (SoI), identificar stakeholders y establecer fronteras. | Alineación, Frontera del Sistema. | **No diseñar**, solo alinear. |
| **1. Vista Operacional** | Definir el ecosistema, identificar flujos de entrada/salida y redactar la teleología. | **Teleología** (propósito), Caja Negra, Ecosistema. | Solo lo que entra/sale y quién interactúa; **nada interno**. |
| **2. Vista Funcional** | Definir **qué hace** el sistema mediante capacidades que transforman entradas en salidas. | **Caja Negra**, Abstracción, Capacidad. | Solo verbos, sin secuencias ni componentes internos. Máximo 3 entradas/salidas por capacidad. |
| **3. Vista Lógica** | Descomponer el sistema en **subsistemas lógicos** y definir sus interacciones internas. | **Homeostasis** (estabilidad), **Entropía** (acoplamiento), Caja Gris. | **Sustantivos sin tecnología**. **Acoplamiento ≤7** por subsistema. **No flechas bidireccionales**. Solo interacciones internas. |
| **4. Validación** | Verificar la consistencia horizontal y la **trazabilidad global** entre todas las vistas. | **Retroalimentación negativa** (corrección), Integridad. | **Validar, no diseñar**. Toda necesidad debe estar cubierta por capacidad y subsistema. No debe haber elementos huérfanos. |

---

## Apéndice G: Glosario de términos básicos

Este glosario define los conceptos fundamentales y términos recurrentes utilizados en la metodología **CondensedIS**:

- **Acoplamiento:** Medida de la interacción de un subsistema calculada mediante la suma de sus flechas entrantes y salientes. La metodología recomienda un **límite de acoplamiento ≤7**; superar este número indica **entropía** y requiere dividir el subsistema.
- **Caja Gris:** Perspectiva aplicada en la **Vista Lógica** donde se conoce la responsabilidad de un subsistema pero no su implementación tecnológica (software, hardware o procesos).
- **Caja Negra:** Concepto central de las Vistas Operacional y Funcional donde se oculta deliberadamente la complejidad interna para enfocarse exclusivamente en las entradas, salidas y el propósito del sistema.
- **Capacidad Funcional:** Verbo de alto nivel, único y medible, que describe **qué hace** el sistema para transformar una entrada en una salida. El sistema debe tener un **máximo de 9 capacidades** (recomendado) para evitar la sobreingeniería.
- **CondensedIS:** Metodología de ingeniería de sistemas de tipo **lean** y rápida, diseñada para que ingenieros junior puedan concebir y validar una arquitectura sistémica en cuestión de horas.
- **Diagrama de Contexto:** Artefacto de la Fase 1 que representa gráficamente al Sistema de Interés (SoI) rodeado de sus stakeholders y los flujos que cruzan la frontera.
- **Elementos Huérfanos:** Inconsistencias detectadas en la validación, como capacidades funcionales que nadie pidió (sobrediseño) o subsistemas que no tienen una función asignada.
- **Entropía:** En el contexto de CondensedIS, se refiere al desorden generado por un **alto acoplamiento** en los subsistemas, lo que compromete la estabilidad del diseño.
- **Frontera del Sistema:** Declaración de límite que define con precisión qué incluye y qué excluye explícitamente el sistema.
- **Homeostasis:** Capacidad del sistema para mantener su estabilidad interna frente a cambios en el entorno, lograda mediante **bucles de retroalimentación negativa**.
- **Puerta de Calidad:** Conjunto de criterios objetivos y checklists que permiten al ingeniero **autocorregirse** y validar la consistencia de su trabajo antes de pasar a la siguiente fase.
- **Recursividad:** Acción de aplicar CondensedIS a un subsistema complejo tratándolo como un nuevo **Sistema de Interés (SoI)** para detallar su arquitectura interna sin mezclar niveles de abstracción.
- **Sistema de Interés (SoI):** El sistema específico que se está diseñando o analizando.
- **Stakeholders:** Roles, sistemas o entidades externas que interactúan con el sistema, enviando o recibiendo información, materia o energía.
- **Teleología:** El propósito o **razón de ser** del sistema; define para qué existe en su entorno desde una perspectiva de valor.
- **Trazabilidad:** Principio que exige demostrar que cada necesidad operacional está cubierta por al menos una capacidad funcional, y que cada capacidad es responsabilidad de al menos un subsistema.
- **Vista Funcional:** Vista de "caja negra" que define las capacidades del sistema (el "qué").
- **Vista Lógica:** Descomposición del sistema en subsistemas y sus interacciones internas, manteniendo un enfoque **agnóstico de la tecnología** (el "cómo" lógico).
- **Vista Operacional:** Representación del ecosistema del sistema, sus límites y los flujos que intercambia con los stakeholders externos.

## Apéndice H: Requisitos funcionales y no funcionales

En la metodología **CondensedIS**, los conceptos tradicionales de requisitos funcionales y no funcionales no se descartan, sino que se integran y simplifican dentro de sus tres vistas principales para asegurar que sean rastreables y accionables sin generar burocracia innecesaria.

A continuación se detalla cómo se traduce cada uno a la metodología:

### 1. Requisitos Funcionales: El "Qué" del Sistema

Los requisitos funcionales (lo que el sistema hace) se distribuyen principalmente entre la **Fase 1** y la **Fase 2**:

- **Necesidades Operacionales (Fase 1):** Se capturan en la **Tabla de Necesidades Operacionales** como expectativas de los stakeholders. Por ejemplo, "el cliente necesita obtener el estado de su pedido" es la base de un requisito funcional.
- **Capacidades Funcionales (Fase 2):** Es la traducción directa de los requisitos funcionales a verbos de alto nivel que transforman entradas en salidas. Se condensan una serie de capacidades funcionales (como "Validar credencial" o "Calcular inventario") para mantener la abstracción de caja negra.

### 2. Requisitos No Funcionales: Atributos de Calidad y Restricciones

En **CondensedIS**, los requisitos no funcionales (cómo debe comportarse el sistema: rendimiento, seguridad, disponibilidad) se tratan bajo el concepto de **Restricciones** y se documentan en varios puntos:

- **Restricciones Críticas (Fase 0):** Desde el inicio, se identifica una restricción fundamental de tiempo o recursos (por ejemplo, "debe operar en <200ms").
- **Restricciones Operacionales (Fase 1):** Existe un artefacto opcional llamado **Tabla de restricciones operacionales** para capturar limitaciones impuestas por el entorno o regulaciones, como la obligatoriedad de usar "transmisión cifrada".
- **Atributos por Capacidad Funcional (Fase 2):** En la **Tabla de Capacidades Funcionales**, hay una columna obligatoria específica para **Restricción (tiempo/calidad)**. Aquí es donde cada función recibe su parámetro no funcional, como "exactitud 99.9%" o "tiempo de respuesta < 5 seg".
- **Atributos Sistémicos (Fase 3):** Los requisitos relacionados con la robustez y estabilidad se gestionan mediante la identificación de **bucles de retroalimentación (homeostasis)** y el control del **acoplamiento** (entropía), limitando las interacciones por subsistema para asegurar un diseño mantenible.

### Resumen de Traducción

| Requisito Tradicional | Traducción en CondensedIS | Ubicación (Fase/Artefacto) |
| --- | --- | --- |
| **Funcional** | Necesidad Operacional / Flujo | Fase 1 / Tabla de Necesidades |
| **Funcional** | Capacidad Funcional (Verbo) | Fase 2 / Tabla de Capacidades Funcionales |
| **No Funcional (Rendimiento/Calidad)** | Restricción de tiempo/calidad | Fase 2 / Tabla de Capacidades Funcionales (Columna específica) |
| **No Funcional (Seguridad/Legal)** | Restricción Operacional | Fase 1 / Tabla de Restricciones |
| **No Funcional (Arquitectónico)** | Homeostasis y Acoplamiento | Fase 3 / Diagrama de Bloques y Lista de Bucles |

Este enfoque permite que el ingeniero no se pierda en listas interminables de documentos y asegure, mediante la **Fase 4 (Validación)**, que cada "qué" (funcional) cumpla con su "cómo" (no funcional/restricción) antes de pasar a la implementación tecnológica.

---

## Apéndice I – Ingeniería Inversa con CondensedIS: Documentación de Sistemas Existentes

### Propósito

La metodología **CondensedIS** fue diseñada originalmente para **construir arquitecturas de sistemas nuevos** (diseño *forward*). Sin embargo, en la práctica profesional es frecuente encontrarse con sistemas **ya existentes** (legacy) que no tienen documentación de arquitectura, o cuya documentación es incorrecta o está desactualizada. Este apéndice extiende CondensedIS para permitir:

- **Documentar la arquitectura real** de un sistema en operación.
- **Identificar errores, incoherencias o desviaciones** respecto a un diseño ideal.
- **Comprender la composición y dinámica** de un sistema sin planos originales.

La extensión respeta las **mismas cuatro fases** y las **tres vistas** de CondensedIS, pero adaptando el origen de la información: en lugar de partir de necesidades y diseño intencional, se parte de la **observación, medición y análisis del sistema existente**.

---

### Regla fundamental del apéndice

> **CondensedIS no puede usarse para documentar un sistema existente como si fuera un diseño nuevo.**
> 
> 
> Para ello se requiere un **proceso de ingeniería inversa** (reverse engineering) que extraiga la arquitectura *as-is* (cómo es) en lugar de la arquitectura *to-be* (cómo debería ser).
> 

La aplicación de este apéndice **no reemplaza** el diseño de un sistema ideal. Si se desea comparar el sistema actual con una versión corregida o mejorada, se deben aplicar **dos instancias de CondensedIS**:

1. **Instancia A (sistema existente):** Siguiendo este apéndice J para documentar el *as-is* (cómo es).
2. **Instancia B (sistema ideal):** Siguiendo la metodología original (Fases 0 a 4) para diseñar el *to-be* (cómo debería ser).

La comparación entre ambas revela errores, omisiones o desviaciones.

---

### Adaptación de las fases para ingeniería inversa

A continuación se describe cómo ejecutar cada fase cuando el objetivo es **documentar un sistema que ya funciona**, sin asumir que su diseño es correcto.

### Fase 0 – Preparación (ingeniería inversa)

**Objetivo:** Definir el alcance del análisis y las fuentes de información disponibles.

| Actividad | Adaptación para sistema existente |
| --- | --- |
| Nombrar el sistema | Usar el nombre real del sistema legacy. |
| Identificar stakeholders | Preguntar a operadores, usuarios, mantenedores. **No asumir** quiénes deberían ser; observar quiénes interactúan realmente. |
| Definir frontera | Observar límites físicos/lógicos del sistema en operación. Si hay duda, incluir componentes dudosos y luego validar. |
| Restricción temporal | Medir tiempos reales de respuesta (si es posible) o estimar. |

**Fuentes de información útiles:**

- Código fuente (si existe).
- Logs de operación.
- Entrevistas a operadores.
- Manuales de usuario (aunque estén desactualizados).
- Monitorización de red o sensores.

**Artefacto de salida:** Ficha de preparación, igual que en Fase 0 original, pero con anotación `(Ingeniería inversa)` en el nombre del proyecto.

---

### Fase 1 – Vista Operacional (ingeniería inversa)

**Objetivo:** Determinar cuál es el **ecosistema real** del sistema: qué actores externos interactúan con él y qué flujos realmente ocurren.

| Paso original | Adaptación |
| --- | --- |
| Dibujar rectángulo del SoI | Igual. |
| Listar stakeholders externos | **Observar** qué entidades envían o reciben datos del sistema. No confiar en documentos; usar sniffing de red, logs, entrevistas. |
| Dibujar flujos de entrada | Registrar toda información que **realmente** ingresa al sistema (por ej. peticiones HTTP, lecturas de sensores). |
| Dibujar flujos de salida | Registrar toda información que **realmente** sale del sistema (respuestas, alertas, comandos a actuadores). |
| Teleología | Preguntar a operadores: "¿Para qué existe este sistema?" Puede haber múltiples respuestas. Anotar todas. |

**Posibles hallazgos:**

- Flujos que existen pero no están documentados.
- *Stakeholders* que ya no usan el sistema (flujos muertos).
- Flujos duplicados o redundantes.

**Artefactos:** Diagrama de contexto *observado* y tabla de necesidades operacionales *reales* (no las ideales).

---

### Fase 2 – Vista Funcional (ingeniería inversa)

**Objetivo:** Identificar las **capacidades reales** que el sistema ejecuta, entendidas como transformaciones de entradas en salidas.

| Paso original | Adaptación |
| --- | --- |
| Extraer entradas/salidas | Usar las del diagrama de contexto observado. |
| Identificar capacidades candidatas | **Rastrear** el código, logs o comportamiento del sistema para determinar qué funciones internas se ejecutan. Preguntar: "Cuando llega la entrada X, ¿qué salida(s) produce el sistema?" |
| Aplicar reglas de condensación | Agrupar funciones observadas en verbos de alto nivel. Si el sistema es muy granular (muchas funciones pequeñas), condensar igual que en diseño. |
| Asignar restricciones | Medir tiempos reales (ej. con profiling). |

**Dificultad común:** Un sistema legacy puede tener capacidades no documentadas o efectos laterales (ej. una misma entrada produce salidas inesperadas). Anotar todo como observado, sin juzgar si es correcto.

**Artefacto:** Tabla de capacidades funcionales *reales* (incluyendo aquellas que parezcan erróneas).

---

### Fase 3 – Vista Lógica (ingeniería inversa)

**Objetivo:** Descomponer el sistema existente en **subsistemas reales** y mapear sus interacciones.

| Paso original | Adaptación |
| --- | --- |
| Agrupar capacidades | Observar qué módulos, procesos o componentes físicos ejecutan cada capacidad. Usar análisis de dependencias (ej. llamadas a funciones, mensajes entre servicios). |
| Nombrar subsistemas | Usar los nombres reales de los componentes (ej. `Módulo de pagos v2`, `Base de datos SQL1`). No se permite renombrar idealmente. |
| Dibujar diagrama de bloques | Representar las comunicaciones **reales** (ej. peticiones HTTP, colas de mensajes, archivos compartidos). Incluir incluso interacciones innecesarias o dañinas. |
| Identificar bucles de retroalimentación | Observar bucles en logs (ej. un componente que consulta a otro que vuelve a consultar al primero). |
| Evaluar acoplamiento | Medir el número real de interacciones por componente. **Alertar** si supera 7 (entropía alta). |

**Artefactos:** Diagrama de bloques del sistema existente (con nombres reales), matriz de interacción real, lista de bucles observados.

**Nota:** Aquí pueden aparecer subsistemas que no tienen correspondencia con capacidades (componentes zombie) o capacidades que ningún subsistema realiza (funciones huérfanas). Ambas son anomalías.

---

### Fase 4 – Validación de Consistencia (ingeniería inversa)

**Objetivo:** Verificar la **coherencia interna** de la documentación extraída y detectar anomalías del sistema real.

| Paso original | Adaptación |
| --- | --- |
| Matriz de trazabilidad global | Construirla con los datos observados. Marcar en rojo las relaciones que faltan o son inconsistentes. |
| Lista de elementos huérfanos | **Enfatizar** estos hallazgos: capacidades sin subsistemas, subsistemas sin capacidades, necesidades sin capacidades, etc. |
| Acta de validación | Incluir una sección de **anomalías detectadas** (ej. "El sistema recibe entrada X pero nunca produce la salida Y esperada por el stakeholder"). |

**Criterio de salida:** No se exige que el sistema sea consistente (pues probablemente no lo es). Solo se exige que la **documentación** sea fiel a lo observado.

---

### Comparación: Sistema actual (as-is) vs Sistema ideal (to-be)

Para identificar errores o áreas de mejora, se deben realizar **dos proyectos CondensedIS** sobre el mismo dominio:

| Proyecto | Método | Resultado |
| --- | --- | --- |
| **Proyecto A – Sistema existente** | Seguir este apéndice J (ingeniería inversa) | Documentación de la arquitectura real (con errores incluidos). |
| **Proyecto B – Sistema ideal** | Seguir la metodología CondensedIS original (Fases 0 a 4) desde cero, considerando las necesidades reales de los stakeholders (sin mirar la implementación actual). | Documentación de la arquitectura deseada (sin errores de diseño). |

**Matriz de Comparación y Diagnóstico (Artefacto J.1)**

Una vez ambos proyectos estén completos, se comparan vista por vista con la siguiente tabla que enumera cada diferencia entre el sistema real y el ideal, con recomendación de corrección.

| Vista | Sistema Real (As-is) | Sistema Ideal (To-be) | Diferencias (Gaps) | Recomendaciones |
| --- | --- | --- | --- | --- |
| **Operacional** (Fase 1) | Flujos y stakeholders actuales detectados en la auditoría. | Ecosistema optimizado basado puramente en la teleología. | Flujos "huérfanos" (entradas/salidas que nadie usa) o stakeholders omitidos. | Eliminar flujos que generan **entropía**; alinear la frontera del sistema con el propósito real. |
| **Funcional** (Fase 2) | Capacidades funcionales que el sistema ejecuta hoy (a menudo > 9 verbos). | Set finito y no redundante de capacidades (recomendado máx. 9 verbos). | Funciones redundantes, pasos intermedios técnicos o falta de abstracción. | Aplicar **reglas de condensación**: fusionar verbos similares y eliminar procesos que no crucen la frontera. |
| **Lógica** (Fase 3) | Subsistemas actuales y sus flujos internos | Subsistemas cohesivos con **acoplamiento ≤ 7**. | Subsistemas con acoplamiento rojo (> 7 interacciones) o falta de bucles de control. | Dividir subsistemas sobrecargados para reducir la entropía; implementar bucles de **homeostasis**. |
| **Consistencia** (Fase 4) | Trazabilidad actual entre lo que se pide y lo que se hace. | Alineación total: Necesidad $\rightarrow$ Capacidad $\rightarrow$ Subsistema. | Elementos huérfanos o necesidades críticas no cubiertas por ninguna función actual. | Reasignar responsabilidades o crear las capacidades faltantes detectadas en la validación. |

### Notas para la aplicación del Artefacto J.1

1. **Diferencias de Entropía:** Si en la columna "Diferencias" de la Vista Lógica se detectan más de 7 interacciones por subsistema, se confirma un diseño inestable que requiere una refactorización inmediata para reducir la carga cognitiva y de mantenimiento.
2. **Diferencias de Teleología:** Si la "Teleología Real" (para qué se usa hoy) difiere de la "Teleología Ideal" (para qué debería existir), el sistema está sufriendo una deriva funcional que debe corregirse desde la Fase 1.
3. **Diferencias de Homeostasis:** Es común encontrar que los sistemas reales son "tubos" (entrada → proceso → salida) sin control. La recomendación ideal siempre debe proponer bucles de retroalimentación negativa para dar estabilidad al diseño.
4. **Criterio de Rechazo:** Si la comparación muestra que más del 50% de las capacidades del sistema real son "huérfanas" (nadie las necesita), se recomienda el desmantelamiento de esos módulos en lugar de su documentación detallada.

### Resumen

| Pregunta | Respuesta |
| --- | --- |
| ¿Puedo usar CondensedIS para documentar un sistema que ya existe? | Sí, mediante este **Apéndice J**. No uses la metodología original directamente, porque asume diseño *forward*. |
| ¿Qué cambia en cada fase? | El origen de la información: en lugar de diseño, usas **observación, logs, entrevistas, código**. |
| ¿Cómo encuentro errores? | Compara la documentación *as-is* (con este apéndice) con un diseño *to-be* (con CondensedIS original). Las diferencias son errores o desviaciones. |
| ¿Necesito hacer dos proyectos? | Sí, uno para el sistema actual (apéndice J) y otro para el sistema ideal (metodología base). Luego comparas. |

**Regla de oro del apéndice J:**

> No intentes "corregir" el sistema mientras lo documentas. Primero obsérvalo fielmente. La corrección viene después, por comparación con un diseño ideal independiente.
> 

---

## Apéndice J: Mapeo de SysML a CondensedIS

### 1. Propósito y Filosofía

Es fundamental entender que SysML (*Systems Modeling Language*) es un lenguaje de modelado estándar diseñado para describir sistemas sin imponer una metodología específica. Por el contrario, **CondensedIS propone una solución dual**: no solo admite un modelado base para representar el sistema, sino que proporciona una **metodología prescriptiva** paso a paso para garantizar que dicha arquitectura sea correcta, lean y consistente.

Mientras que SysML puede volverse abrumador por su flexibilidad, CondensedIS utiliza el modelado como una herramienta para la toma de decisiones rápidas, limitando los artefactos a lo estrictamente necesario para la transición técnica.

### 2. Matriz de Mapeo: De SysML a las Fases de CondensedIS

Para los ingenieros que deseen utilizar diagramas SysML dentro del marco de CondensedIS, se establece la siguiente correspondencia:

| Fase CondensedIS | Elemento/Diagrama SysML Equivalente | Restricción Lean de CondensedIS |
| --- | --- | --- |
| **Fase 1: Vista Operacional** | **Use Case Diagram** (Actores externos) y **Block Definition Diagram** (Contexto). | El "Sistema de Interés" (SoI) debe ser una caja negra. |
| **Fase 2: Vista Funcional** | **Activity Diagram** (Nivel de caja negra) o **Use Cases**. | No se permiten flujos internos. Solo verbos de alto nivel que transformen entradas externas en salidas externas,. |
| **Fase 3: Vista Lógica** | **Internal Block Diagram (IBD)** y **Block Definition Diagram (BDD)**. | Prohibido el uso de nombres tecnológicos. Cada bloque (subsistema) debe tener un acoplamiento ≤7 |
| **Fase 4: Validación** | **Requirement Diagram** y matrices de relación `<<trace>>`. | Se sustituye por la Matriz de Trazabilidad Global para asegurar que cada necesidad sea cubierta por una capacidad y un subsistema,. |

### 3. Diferencias Clave en la Aplicación

Aunque se utilicen herramientas de modelado tipo SysML, la metodología CondensedIS impone reglas que el lenguaje estándar no exige:

- **Agnosticismo Tecnológico:** En SysML es común ver bloques con nombres de componentes físicos prematuros. CondensedIS obliga a que en la Vista Lógica los subsistemas sean puramente lógicos (sustantivos como "Validador" o "Controlador").
- **Control de Entropía:** CondensedIS utiliza el conteo de interacciones en los diagramas de bloques para medir la **entropía** y el acoplamiento, forzando la división de subsistemas si superan las 7 conexiones.
- **Principio de Caja Negra:** SysML permite el modelado jerárquico libre. CondensedIS exige que la Vista Funcional sea estrictamente de caja negra antes de permitir cualquier desglose en la Vista Lógica.

### 4. Ventaja de la Solución Dual

Al integrar SysML con CondensedIS, el ingeniero obtiene lo mejor de ambos mundos:

1. **Modelado Base:** La capacidad descriptiva y estandarizada de SysML.
2. **Metodología:** Un proceso de **retroalimentación negativa** (Fase 4) que estabiliza el diseño y evita la parálisis por análisis o el salto prematuro a la implementación tecnológica.

Este apéndice permite que equipos que ya utilizan herramientas de modelado complejas puedan adoptar el rigor y la velocidad de CondensedIS para acelerar sus etapas tempranas de diseño.