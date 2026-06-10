<h1 style="font-size: 35px; color:#FEFD99">🗂️ Unidad 6 — Procesamiento de Lenguaje Natural y Embeddings</h1>

> **Cátedra:** Ing. **Javier Izetta Riera**, Ing. **Nilda Pérez Otero**
> Fuente base: Mitchell, *Machine Learning* | Russell & Norvig, *AIMA* (4ª ed.)

---

## Mapa de notas

| Nota | Contenido |
| ---- | --------- |
| [[6.1-pln-fundamentos\|1. PLN — Fundamentos y Evolución]] | Qué es el PLN, enfoque tradicional vs moderno, métodos de tokenización (caracteres, palabras, subpalabras), definiciones clave. |
| [[6.2-one-hot-encoding\|2. One-Hot Encoding]] | Qué es, cómo funciona, interpretación gráfica, limitaciones: equidistancia e inviabilidad computacional. |
| [[6.3-embeddings\|3. Word Embeddings]] | Qué son, analogía de reducción de dimensionalidad, arquitectura de una red de embedding, cómo se entrenan con BP. |
| [[6.4-transfer-learning-word2vec\|4. Transfer Learning y Word2Vec]] | Concepto de transferencia de aprendizaje, tarea de pretexto, fine-tuning, Word2Vec: características, aritmética de vectores, representación distribuida. |
| [[6.5-visualizacion-aplicaciones\|5. Visualización y Aplicaciones]] | PCA para visualizar embeddings, Embedding Projector, Visual Embedding, aplicaciones multimodales. |

---

## 🧠 Mapa conceptual

```
Procesamiento de Lenguaje Natural (PLN)
│
├── Problema central: las RNA solo procesan números → ¿cómo convertir texto?
│
├── Solución 1 (antigua) → One-Hot Encoding
│   ├── Vector de longitud = vocabulario, con un solo 1
│   ├── Problema: equidistancia (no captura relaciones semánticas)
│   └── Problema: vectores dispersos enormes (inviable en diccionarios grandes)
│
├── Solución 2 (moderna) → Embeddings
│   ├── Vectores densos de 50-300 dimensiones
│   ├── Cercanía geométrica = similitud semántica/sintáctica
│   ├── Capa de Embedding = tabla de búsqueda sin activación, pesos entrenables
│   └── Entrenamiento: BP ajusta pesos para agrupar palabras similares
│
├── Transfer Learning
│   ├── Modelo pre-entrenado en corpus masivo (tarea de pretexto)
│   ├── Transfer Learning: reusar pesos aprendidos en nueva tarea
│   └── Fine-Tuning: ajustar o congelar pesos del embedding + entrenar nuevas capas
│
└── Word2Vec (Mikolov, Google, 2013)
    ├── No supervisado, corpus no etiquetado
    ├── Tarea de pretexto: predecir siguiente palabra
    ├── Aritmética vectorial: Rey − Hombre + Mujer ≈ Reina
    └── Representación distribuida: cada dimensión = característica latente
```

---

## ⚡ Conceptos clave para el parcial

**Tokenización:**
- **Token** = unidad mínima de procesamiento (carácter, palabra o subpalabra)
- Caracteres: maneja palabras nuevas, pero más lento
- Palabras: rápido, no reconoce palabras fuera del vocabulario
- Subpalabras: equilibrio entre ambos

**One-Hot Encoding:**
- Vector de longitud = tamaño del diccionario, todo ceros excepto un 1
- Todos los vectores son equidistantes (perpendiculares) → la red no puede inferir que "perro" y "gato" son más similares que "perro" y "ventana"
- Inviable con vocabularios grandes: demasiada memoria

**Embeddings:**
- Vectores densos (50–300 dimensiones) vs vectores dispersos del One-Hot
- Palabras similares → vectores cercanos en el espacio vectorial
- La capa de embedding NO tiene función de activación — actúa como tabla de búsqueda
- Sus pesos se aprenden por BP igual que cualquier otra capa

**Transfer Learning y Word2Vec:**
- Tarea de pretexto = predecir la siguiente palabra (no necesita etiquetas)
- Transfer Learning = reusar pesos de embedding pre-entrenado en nueva tarea
- Fine-Tuning = ajuste fino de esos pesos para la tarea específica
- Representación distribuida = cada dimensión del vector codifica una característica latente
- Aritmética vectorial: vector(Rey) − vector(Hombre) + vector(Mujer) ≈ vector(Reina)

---

## 🔗 Tags

#PLN #NLP #embeddings #word2vec #transfer-learning #one-hot #tokenizacion #u6 #sistemas-inteligentes
