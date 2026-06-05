<h1 style="font-size: 35px; color:#FEFD99">Unidad 4 — Calidad del Software</h1>
**Cátedra:** Ingeniería de Software I  
**Fuente:** Sommerville I., Cap. 24

---

## 🗺️ Mapa de la Unidad

```
Calidad del Software
├── 1. Introducción
│   ├── Historia y contexto
│   ├── Gestión de calidad (org. vs proyecto)
│   ├── QA vs Control de Calidad
│   ├── Equipo QA
│   └── Plan de calidad
├── 2. Calidad del Software
│   ├── Diferencia con manufactura
│   ├── 15 atributos de calidad (Boehm)
│   └── Calidad basada en el proceso
├── 3. Estándares de Software
│   ├── Importancia y tipos
│   ├── ISO 9001
│   └── Procesos centrales ISO 9001
├── 4. Revisiones e Inspecciones
│   ├── 4.1 El proceso de revisión
│   └── 4.2 Inspecciones de programa
└── 5. Medición y Métricas
    ├── Definición y tipos (control vs predicción)
    ├── 5.1 Métricas del producto (estáticas y dinámicas)
    ├── 5.2 Análisis de componentes
    └── 5.3 Ambigüedad de mediciones
```

---

## 📂 Mapa de notas

| Nota                                                          | Contenido                                                                      |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [[5.1-introduccion-calidad\|1. Introduccion a la Calidad]]    | Historia, gestión de calidad, QA vs control, equipo QA, plan de calidad        |
| [[5.2-calidad-sw\|2. La Calidad del Software]]                | Diferencia con manufactura, 15 atributos de Boehm, calidad basada en proceso   |
| [[5.3-estandares\|3. Estandares e Importancia]]               | Importancia, tipos, ISO 9000/9001, procesos centrales                          |
| [[5.4-revisiones-inspecciones\|4. Revisiones & Inspecciones]] | Proceso de revisión (3 fases), inspecciones de programa, lista de verificación |
| [[5.5-metricas\|5. Metricas del SW]]                          | Definición, tipos, métricas de producto, análisis de componentes, ambigüedad   |

---

## 🧠 Conceptos Clave (resumen rápido)

| Término | Definición breve |
|---------|-----------------|
| **Gestión de calidad** | Proceso que proporciona comprobación independiente del desarrollo; opera a nivel de organización y de proyecto |
| **QA (Aseguramiento de calidad)** | Definición de procesos y estándares que deben conducir a productos de alta calidad; incluye verificación y validación |
| **Control de calidad** | Aplicación de los procesos de calidad para eliminar productos que no cumplen el nivel requerido |
| **Plan de calidad** | Documento que establece las cualidades deseadas del software y cómo se valorarán |
| **Estándar de software** | Norma que regula el proceso o el producto de software; base objetiva para medir calidad |
| **ISO 9001** | Marco internacional para sistemas de administración de calidad; no es un estándar en sí, sino un marco para elaborar estándares |
| **Revisión** | Un grupo examina el software y documentación buscando problemas y falta de conformidad con estándares |
| **Inspección** | Revisión de pares, línea por línea del código fuente, para encontrar bugs; no requiere ejecutar el programa |
| **Métrica** | Característica de un sistema/documentación/proceso que puede medirse objetivamente |
| **Métricas de control** | Apoyan la gestión del proceso (asociadas al proceso) |
| **Métricas de predicción** | Ayudan a predecir características del software (asociadas al producto) |

---

## 🔄 Flujo general de la Gestión de Calidad

```
Estándares y         Plan de           Reportes de revisión de calidad
procedimientos  →    calidad      →    (en cada entregable D1, D2, D3...)
(nivel org.)         (por proyecto)
       ↑                                         ↓
       └──────────── Retroalimentación ──────────┘
```

---

> 💡 **Tip de estudio:** Los temas más preguntados en parciales son: diferencia QA vs Control de Calidad, los 15 atributos de Boehm, las 3 razones de importancia de los estándares, las 3 fases del proceso de revisión y los 2 tipos de métricas (control vs predicción).
