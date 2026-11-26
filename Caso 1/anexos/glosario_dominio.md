# Glosario del Dominio — SGTH

> Anexo de apoyo · CondensedIS v0.1.0

Términos del dominio hospitalario usados en los artefactos del proyecto. Se incluye para que la Vista Operacional (Fase 1) sea legible por *stakeholders* no técnicos, conforme a la recomendación de la metodología.

| Término | Definición |
| --- | --- |
| **Triaje** | Proceso de evaluación inicial de un paciente en urgencias para determinar la gravedad de su estado y el orden en que debe ser atendido. |
| **Nivel de urgencia** | Clasificación de 1 a 5 que el SGTH asigna a cada paciente. Nivel 1 es el más grave (resucitación, atención inmediata) y el 5 el menos grave. |
| **Protocolo de Triaje** | Norma del Ente Regulador de Salud (S04) que fija los cinco niveles y el tiempo máximo de atención recomendado para cada uno. Llega al sistema como flujo FW03. |
| **Tiempo máximo normativo** | Espera máxima admisible para un nivel de urgencia dado. Ejemplos: Nivel 1 inmediato, Nivel 2 = 15 min, Nivel 3 = 60 min. Es el punto de ajuste del bucle B01. |
| **Constantes vitales** | Mediciones fisiológicas del paciente: presión arterial, frecuencia cardíaca, saturación de O₂ y temperatura. Entran al sistema como flujo FW02. |
| **Escala de dolor** | Valor declarado o estimado de la intensidad del dolor del paciente; forma parte de FW02. |
| **Box de urgencia** | Cubículo físico donde el personal médico atiende a un paciente. Su disponibilidad y liberación llegan como flujo FW04. |
| **Ocupación de la sala** | Proporción de la capacidad instalada de la Sala de Urgencias que está en uso. El umbral de alerta declarado por la Dirección es el 85 %. |
| **Saturación** | Estado en el que la ocupación supera el umbral del 85 %. Corresponde al modo **M2** de la Fase 2. |
| **Episodio de urgencias** | Registro de una visita concreta de un paciente a la Sala de Urgencias. Es el objeto sobre el que trabaja SUB01. |
| **Cola priorizada** | Lista de espera ordenada por gravedad clínica y no por hora de llegada. Es el objeto de SUB04. |
| **FIFO** | *First In, First Out*: orden de atención por estricto orden de llegada. Es la práctica actual del hospital y el problema que el SGTH debe corregir. |
| **HIS** | Sistema de información hospitalaria central. Queda **fuera** de la frontera del SGTH: gestiona la historia clínica detallada y los tratamientos de largo plazo. |
| **Homeostasis** | Propiedad de un sistema de mantener una variable dentro de un rango aceptable mediante retroalimentación negativa. En el SGTH se materializa en los bucles B01 y B02. |
| **Punto de ajuste (*setpoint*)** | Valor de referencia que el sistema intenta mantener. En B01 es el tiempo máximo normativo de cada nivel. |
| **Reevaluación** | Nueva aplicación de la clasificación a un paciente que ya tenía un nivel asignado, cuando cambia su evidencia clínica o su riesgo temporal. |

---

## Términos de la metodología usados en los artefactos

| Término | Definición |
| --- | --- |
| **SoI** | *System of Interest*: el Sistema de Interés, es decir, el SGTH. |
| **Flujo de frontera (FW)** | Intercambio de materia, energía o información que cruza el límite del SoI. |
| **Necesidad operacional (N)** | Expectativa concreta de un *stakeholder* sobre el sistema. |
| **Capacidad funcional (CF)** | Verbo de alto nivel que describe qué hace el sistema como caja negra. |
| **Subsistema lógico (SUB)** | Agrupación cohesiva de capacidades funcionales, sin compromiso tecnológico. |
| **Interacción (I)** | Flujo interno entre dos subsistemas, siempre unidireccional y etiquetado. |
| **Bucle de retroalimentación (B)** | Camino cerrado entre subsistemas que corrige una desviación (negativo) o la amplifica (positivo). |
| **Acoplamiento** | Suma de interacciones entrantes y salientes de un subsistema; la metodología alerta por encima de 7. |
