<h1 style="font-size: 35px; color:#FEFD99">🗂️ Unidad 5 — Deep Learning</h1>
> **Cátedra:** Ing. **Javier Izetta Riera**, Ing. **Nilda Pérez Otero**
> Fuente base: Mitchell, *Machine Learning* | Russell & Norvig, *AIMA* (4ª ed.)

---

## Mapa de notas

| Nota                                                                      | Contenido                                                                                                                                  |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| [[5.1-dl-&-problema-gradiente\|1. Deep Learning & Problema de gradiente]] | Que es el DL?, ventajas y desventajas del BP, la solucion a este problema.                                                                 |
| [[5.2-autoenconders\|2. Autoenconders]]                                   | Definicion, que problemas resuelven?, fases de un autoencoder, diferencias con un modelo MLP supervidado. Autoencoders apilados, ejemplos. |
| [[5.3-cnn\|3. CNN - Redes Neuronales Convolucionales]]                    | Que es una CNN?, Ventajas, la operacion de convolucion, arquitectura y ventajas, comparativa, CNN vs MLP.                                  |
| [[5.4-implementación-&-entorno\|4. Implementacion y Entorno Tecnologico]] | Importancia del hardware en el DL, pilares del exito del DL.                                                                               |
## 🧠 Mapa conceptual

```
Deep Learning
│
├── ¿Por qué existe? → Limitaciones del BP clásico
│   ├── Desaparición del gradiente en redes profundas
│   └── Sobreajuste al aumentar capas
│
├── Solución 1 → Autoencoders
│   ├── Aprende estructura interna (no supervisado)
│   ├── Encoder → comprime → cuello de botella → Decoder → reconstruye
│   └── Apilados → entrenan capa por capa → evitan el problema del gradiente
│
├── Solución 2 → CNN (Redes Neuronales Convolucionales)
│   ├── Conv Layer → filtros/kernels → Feature Maps → ReLU
│   ├── Pooling Layer → Max Pooling → reduce dimensionalidad
│   └── FC Layer → clasificación final
│
└── Entorno tecnológico
    ├── GPUs → cálculo paralelo masivo
    ├── Cloud → Google, Amazon, Azure
    └── Python → TensorFlow, PyTorch, Keras
```

### ⚡ Conceptos clave para el parcial

**Problema del gradiente:**

- Con sigmoidea y muchas capas, la derivada (≤ 0.25) se multiplica capa a capa → gradiente ≈ 0 en las capas iniciales → no aprenden
- ReLU resuelve esto: derivada = 1 para z > 0 → no atenúa el gradiente

**Autoencoders:**

- Objetivo: reconstruir la entrada, no clasificar
- Capa oculta más pequeña que la entrada → cuello de botella → la red aprende solo lo esencial
- No necesita datos etiquetados (aprendizaje no supervisado)
- Apilados: cada capa se pre-entrena individualmente → inicialización inteligente de pesos → evita la desaparición del gradiente

**CNN:**

- Imagen = matriz de píxeles (valores 0–255)
- Convolución = filtro/kernel que se desliza sobre la imagen → produce Feature Maps
- ReLU en capas convolucionales → no atenúa el gradiente
- Max Pooling → toma el máximo de cada ventana → reduce dimensionalidad + da invarianza a traslaciones
- FC Layer al final → clasificación final (puede usar BP, SVM o Random Forest)

**Entorno:**

- GPU: miles de núcleos simples → ideal para multiplicación de matrices masivas (corazón del DL)
- El diseñador define arquitectura, datos y parámetros — la red solo ajusta los pesos