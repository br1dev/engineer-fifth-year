<h1 style="font-size: 35px; color:#FEFD99">🗂️ Unidad 4 — Redes Neuronales Artificiales (RNA)</h1>
> **Cátedra:** Ing. **Javier Izetta Riera**, Ing. **Nilda Pérez Otero**
> Fuente base: Mitchell, *Machine Learning* | Russell & Norvig, *AIMA* (4ª ed.)

---

## Mapa de notas

| Nota                                                            | Contenido                                                                                            |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [[4.1-conexionismo-fundamentos\|1. Conexionismo y Fundamentos]] | Que es, principios basicos, procesamiento distribuido en paralelo. Perspectivas de la RNA, historia. |
| [[4.2-neurona-artificial\|2. La Neurona Artificial]]            | Que es una neurona artificial?, sus elementos, el BIAS (sesgo), flujo completo de una NA.            |
| [[4.3-funciones-activacion\|3. Funciones de Activacion]]        | Funciones de activacion (signo, sigmoide, identidad), comparacion.                                   |
| [[4.4-arq-multicapa-mlp\|4. Arquitectura Multicapa MLP]]        | Conexion de neuronas a traves de capas, reglas, naturaleza del aprendizaje.                          |
| [[4.5-backpropagation\|5. Backpropagation]]                     | Definicion, ciclo de entrenamiento, parametros criticos, resumen visual.                             |

---

## 🧠 Mapa conceptual

```
Conexionismo
│
├── Idea central: la inteligencia emerge de redes de unidades simples
│
└── RNA (Redes Neuronales Artificiales)
    │
    ├── Unidad base → [[U4.2 - La Neurona Artificial]]
    │   ├── Entradas × Pesos → Suma ponderada
    │   ├── + Bias (sesgo)
    │   └── → Función de activación → Salida
    │
    ├── Funciones de activación → [[U4.3 - Funciones de Activación]]
    │   ├── Umbral (escalón)
    │   ├── Sigmoidea
    │   └── Identidad
    │
    ├── Arquitectura → [[U4.4 - Arquitectura Multicapa MLP]]
    │   ├── Capa de entrada
    │   ├── Capas ocultas (procesamiento profundo)
    │   └── Capa de salida
    │
    └── Aprendizaje → [[U4.5 - Backpropagation]]
        ├── Forward pass → calcula salida
        ├── Cálculo del error (delta)
        ├── Backward pass → propaga error
        └── Actualización de pesos (α, momentum)
```

---

## ⚡ Conceptos clave para el parcial

- **Conexionismo** = la inteligencia emerge de redes de unidades simples interconectadas
- **Neurona artificial** = suma ponderada de entradas + función de activación
- **Bias** = ajusta el umbral de activación de la neurona (corrección del valor medio)
- **Pesos excitadores** (+) vs **inhibidores** (−) → determinan el comportamiento
- **Backpropagation (1986)** = algoritmo que ajusta los pesos propagando el error hacia atrás
- **Learning rate (α)** → alto: diverge; bajo: aprende lento
- **Momentum (η)** → evita quedar atrapado en mínimos locales
- **Batch** = actualizar pesos tras todo el lote; **Online** = tras cada ejemplo
- Las funciones de activación **deben ser derivables** para que BP funcione

---

## 🔗 Tags

#RNA #deep-learning #backpropagation #conexionismo #neurona-artificial #u4 #sistemas-inteligentes
