# A2.2 — Mapa de Flujo Funcional de Caja Negra

> **Artefacto A2.2 (opcional)** · Fase 2 – Vista Funcional · CondensedIS v0.1.0

Representación visual de la transformación `[entradas] → (capacidad funcional) → [salidas]`. Las capacidades funcionales **no se conectan entre sí**: su interconexión es materia de la Vista Lógica (Fase 3).

```mermaid
flowchart LR
    FW01["FW01 · Identificación y<br/>motivo de consulta"]
    FW02["FW02 · Constantes vitales<br/>y escala de dolor"]
    FW03["FW03 · Protocolo de triaje<br/>y tiempos máximos"]
    FW04["FW04 · Disponibilidad de box<br/>y cierre de atención"]
    FW05["FW05 · Capacidad de sala<br/>y umbral de saturación"]

    CF01("CF01 · Registrar<br/>ingreso e identificación")
    CF02("CF02 · Clasificar<br/>urgencia clínica")
    CF03("CF03 · Emitir<br/>turno priorizado")
    CF04("CF04 · Gestionar cola<br/>ordenada por gravedad")
    CF05("CF05 · Vigilar tiempos<br/>máximos normativos")
    CF06("CF06 · Detectar saturación<br/>y riesgo")

    FW06["FW06 · Comprobante<br/>de ingreso"]
    FW08["FW08 · Nivel de<br/>urgencia calculado"]
    FW07["FW07 · Turno<br/>priorizado"]
    FW09["FW09 · Llamado del siguiente<br/>paciente priorizado"]
    FW10["FW10 · Reporte de cumplimiento<br/>de tiempos normativos"]
    FW11["FW11 · Alerta de saturación<br/>y riesgo"]

    FW01 --> CF01 --> FW06
    FW02 --> CF02
    FW03 --> CF02
    CF02 --> FW08
    FW01 --> CF03 --> FW07
    FW04 --> CF04 --> FW09
    FW03 --> CF05 --> FW10
    FW05 --> CF06 --> FW11
```

---

## Lectura del mapa

1. **FW01 se ramifica** hacia CF01 (registro) y CF03 (emisión del turno): la identificación del paciente es necesaria tanto para dejarlo registrado como para darle un ticket nominal.
2. **FW03 se ramifica** hacia CF02 (clasificación) y CF05 (vigilancia): el protocolo es a la vez regla de clasificación y regla de medición del tiempo máximo.
3. **Cada capacidad tiene su propia salida exclusiva** (FW06, FW08, FW07, FW09, FW10, FW11), lo que confirma que las seis capacidades no son redundantes.
4. **Ninguna flecha une dos capacidades funcionales.** Si se trazara una flecha de CF02 hacia CF03 se estaría filtrando el diseño lógico en la vista funcional.

---

## Advertencia de uso

Este artefacto es opcional en CondensedIS. Se incluye porque el Caso 1 pide todos los artefactos del catálogo, pero la fuente de verdad de la Vista Funcional sigue siendo la tabla A2.1.
