# CASO DE PRUEBA 1: Sistema de Gestión de Triaje y Turnos Hospitalarios (SGTH)

## 1. Contexto Operativo y Problemática
El **Hospital Metropolitano del Sur** enfrenta serios problemas de congestión y quejas en la Sala de Urgencias. Actualmente, los pacientes ingresan y son atendidos por estricto orden de llegada (*FIFO*). Esto ha provocado incidentes graves: pacientes con síntomas críticos (como infartos o accidentes cerebrovasculares) esperan en la misma fila y durante el mismo tiempo que personas con dolencias menores. 

Además, el hospital ha recibido sanciones por parte del **Ente Regulador de Salud** al no cumplir con las normativas de tiempos máximos de espera según la gravedad. La **Dirección del Hospital** tampoco tiene visibilidad cuando la sala está a punto de colapsar. Se requiere diseñar un sistema enfocado exclusivamente en **clasificar, priorizar y gestionar el flujo de atención de urgencias**.

---

## 2. Ecosistema de Stakeholders e Interacciones
Para construir tu modelo, considera los siguientes actores y sus expectativas:

*   **S01 – Paciente:** Llega a urgencias buscando atención médica. Proporciona su identificación y motivo de consulta. Necesita recibir un ticket claro con su turno y saber que su estado de salud será atendido a tiempo.
*   **S02 – Personal de Enfermería de Triaje:** Evalúa físicamente al paciente e ingresa sus constantes vitales (presión arterial, frecuencia cardíaca, saturación de O₂, temperatura y escala de dolor). Necesita que el sistema le devuelva o calcule la prioridad clínica según el protocolo oficial.
*   **S03 – Personal Médico de Consultorios:** Médicos que atienden en los boxes de urgencia. Necesitan recibir automáticamente la llamada del siguiente paciente, ordenado estrictamente por **gravedad médica**, no por orden de llegada.
*   **S04 – Ente Regulador de Salud:** Entidad externa que exige el cumplimiento obligatorio del **Protocolo de Triaje** (clasificación en 5 niveles de urgencia con tiempos máximos de atención recomendados: *Nivel 1 Resucitación/Inmediato*, *Nivel 2 Emergencia/15 min*, *Nivel 3 Urgencia/60 min*, etc.).
*   **S05 – Dirección del Hospital:** Gestión ejecutiva del hospital. Exige ser notificada de forma automática e inmediata si el nivel de ocupación de la sala de urgencias supera el **85% de su capacidad** o si hay pacientes en riesgo de sobrepasar el tiempo límite normativo.

---

## 3. Restricciones y Delimitación del Alcance (Frontera)
Para evitar que el alcance se desborde durante tu ejercicio, ten en cuenta las siguientes fronteras:

*   **Lo que SÍ debe hacer el sistema:** 
    *   Capturar datos preliminares e identificación al ingreso.
    *   Procesar constantes vitales y evaluar la gravedad clínica.
    *   Gestionar y reordenar dinámicamente la cola de espera por prioridad.
    *   Emitir turnos al paciente, llamados a médicos y alertas de saturación a la dirección.
*   **Lo que NO debe hacer el sistema (Exclusiones explícitas):**
    *   No maneja la historia clínica detallada ni tratamientos de largo plazo (de eso se encarga el sistema HIS central).
    *   No gestiona la caja, cobros ni facturación médica.
    *   No gestiona la farmacia ni la entrega física de medicamentos.
*   **Restricción de Desempeño:** El tiempo total de procesamiento en la estación de triaje (desde que la enfermera toma los datos hasta que se emite el nivel de urgencia) no debe superar los **3 minutos por paciente**.

---

## 4. Instrucciones para tu Ejercicio Práctico

Debes aplicar **CondensedIS** paso a paso y construir los siguientes artefactos:

1.  **FASE 0 – Preparación:**
    *   **Artefacto A0.1:** Ficha de Preparación (Nombre del SoI, Frontera explicita: Incluye / Excluye, Restricciones).
    *   **Artefacto A0.2:** Tabla de Stakeholders (ID S01 a S05).
2.  **FASE 1 – Vista Operacional (Caja Negra):**
    *   **Declaración de Teleología:** Redactar usando la fórmula oficial (*"El sistema [SoI] existe para [verbo] a [beneficiario] mediante [mecanismo], a cambio de [costo/recurso]"*).
    *   **Artefacto A1.1:** Diagrama de Contexto.
    *   **Artefacto A1.2:** Tabla de Flujos de Frontera (Entradas y Salidas FW-XX).
    *   **Artefacto A1.3:** Tabla de Necesidades Operacionales (N-XX).
3.  **FASE 2 – Vista Funcional (Capacidades):**
    *   **Artefacto A2.1:** Tabla de Capacidades Funcionales (CF-XX). *Recordar:* Verbos en infinitivo, máximo 3 entradas y 3 salidas por capacidad, mapeadas a las Necesidades (N-XX). Aplicar la regla de condensación (\\(\le 9\\) capacidades recomendadas).
4.  **FASE 3 – Vista Lógica (Arquitectura):**
    *   **Artefacto A3.1:** Tabla de Subsistemas Lógicos (SUB-XX). *Recordar:* Usar solo **sustantivos lógicos** (sin nombrar tecnologías como SQL, React, Node, etc.).
    *   **Artefacto A3.2:** Diagrama de Bloques Lógicos (usar flechas unidireccionales etiquetadas, prohibido flechas bidireccionales).
    *   **Artefacto A3.4:** Tabla de Bucles de Retroalimentación (Homeostasis/Reevaluación de colas).
    *   **Auditoría de Acoplamiento:** Calcular interacciones por subsistema (\\(\le 7\\) interacciones).
5.  **FASE 4 – Auditoría de Consistencia:**
    *   **Artefacto A4.1:** Matriz de Trazabilidad Global (\\(N \rightarrow CF \rightarrow SUB\\)).
    *   **Artefacto A4.2:** Chequeo de Elementos Huérfanos.
    *   **Artefacto A4.3:** Acta de Validación firmada.
