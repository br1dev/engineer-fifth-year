# Unidad 2 — Modelos y Normas

> **Materia:** Calidad del Software & Testing  
> **Docente:** Ing. David Sánchez Rivero  
> **Referencia:** ISO/IEC 25010, ISO/IEC 25012, ISO/IEC 24744, SPEM 2.0

---

## Contenido de esta unidad

La Unidad 2 profundiza en los modelos de calidad introducidos en la U1, desarrollando en detalle las características del producto, el uso y los datos según la familia **SQuaRE (ISO/IEC 25000)**. Además, introduce el concepto de **proceso software** y su gestión.

---

## Archivos

| Archivo                                                | Tema                                                                                             |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| [[2.1-calidad-producto-sw\|Calidad de un Producto SW]] | Características de calidad del producto: Seguridad, Compatibilidad, Mantenibilidad, Portabilidad |
| [[2.2-calidad-en-uso\|Modelo de Calidad en Uso]]       | Modelo de calidad en uso ISO/IEC 25010: efectividad, eficiencia, satisfacción, riesgos           |
| [[2.3-calidad-datos\|Calidad de Datos]]                | Modelo de calidad de datos ISO/IEC 25012: características inherentes y dependientes del sistema  |
| [[2.4-proceso-software\|El Proceso SW]]                | El proceso software: definición, categorías, gestión, metamodelos                                |

---

## Mapa conceptual

```
ISO/IEC 25000 (SQuaRE)
├── Calidad del Producto  →  [[1-calidad-producto-sw]]
│     ├── Seguridad
│     ├── Compatibilidad
│     ├── Mantenibilidad
│     └── Portabilidad
├── Calidad en Uso        →  [[2-calidad-en-uso]]
│     ├── Efectividad / Eficiencia / Satisfacción
│     ├── Libre de riesgos
│     └── Cobertura del contexto
└── Calidad de Datos      →  [[3-calidad-datos]]
      ├── Inherente (precisión, compleción, consistencia…)
      └── Dependiente del sistema (disponibilidad, portabilidad…)

Proceso Software          →  [[4-proceso-software]]
├── Ciclo de vida vs. Proceso
├── Gestión (Definir, Controlar, Medir, Mejorar)
└── Metamodelos (ISO/IEC 24744, SPEM 2.0)
```

---

## Relación con la Unidad 1

| Unidad 1 (introducción)                    | Unidad 2 (profundización)                                      |
| ------------------------------------------ | -------------------------------------------------------------- |
| [[1.3-modelos-calidad\|Modelos de Calidad]]  | Subcaracterísticas detalladas de cada modelo ISO/IEC 25010     |
| [[1.2-normas-calidad\|Normas]] ISO 9000/9001 | Normas ISO/IEC 25010, 25012 para software y datos              |
| Ciclo de Deming (mejora continua)          | Gestión del proceso software (Definir→Controlar→Medir→Mejorar) |
| Factores de calidad (McCall, Boehm)        | Características ISO/IEC 25010 con sus subcaracterísticas       |
