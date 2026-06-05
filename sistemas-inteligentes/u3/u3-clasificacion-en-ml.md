<h1 style="font-size: 35px; color:#FEFD99">🗂️ Unidad 3 — Clasificación en el Aprendizaje Automático & Ensembles</h1>
> **Materia:** Sistemas Inteligentes  
> **Unidad:** 3 — Clasificación en ML

---

## 📚 Notas de esta unidad

### Parte 1

| Nota                                                                    | Contenido                                                                                        |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [[3.1-fundamentos-clasif\|1. Fundamentos de Clasificacion]]             | Que es, como funciona la clasificacion de ML, flujo de trabajo, tipo de etiquetas.               |
| [[3.2-estimacion-error\|2. Estimacion del Error]]                       | Por que estimar el error de clasif.?, formula para calcularlo, estrategias de particion de datos |
| [[3.3-arboles-decision\|3. Arboles de Decision]]                        | Que es un Arbol de Decision?, algoritmo ID3, conceptos matematicos (H, IG), ejemplos.            |
| [[3.4-svm\|4. SVM]]                                                     | Maquinas de Vectores de Soporte, conceptos clave, margen. Truco del kernel.                      |
| [[3.5-comparacion-metodos\|5. Comparacion de Modelos de Clasificacion]] | Arbol de Decision vs. SVM, cuando usar uno u otro.                                               |
### Parte 2

| Nota                                                       | Descripcion                                                                                     |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [[3.6-ensembles-predictores\|6. Ensembles de Predictores]] | Que es un Ensemble?, su funcionamiento, taxonomia, Niveles                                      |
| [[3.7-bagging-boosting\|7. Bagging y Boosting]]            | Estrategias de ensembles por dato, comparacion y analogia de ambos.                             |
| [[3.8-random-forest\|8. Random Forest]]                    | Que es un RF?, como se contruye, poda, estimacion del error, comparacion vs. Arbol de Decision. |

---

## 🧠 Mapa conceptual

```
Clasificación en ML (Aprendizaje Supervisado)
│
├── ¿Qué es? → [[U3.1 - Fundamentos de Clasificación]]
│
├── ¿Cómo medir si funciona? → [[U3.2 - Estimación del Error]]
│   ├── Holdout, K-fold, Bootstrap, LOO
│   └── OOB (usado también en ensembles)
│
├── Métodos individuales
│   ├── [[U3.3 - Árboles de Decisión ID3]] → Entropía + Ganancia de información
│   └── [[U3.4 - SVM]] → Hiperplano óptimo + Kernel trick
│
└── Métodos ensemble (combinan múltiples predictores)
    ├── [[U3.6 - Ensembles de Predictores]] → fundamentos y taxonomía
    ├── [[U3.7 - Bagging y Boosting]]
    │   ├── Bagging → Bootstrap + votación (paralelo)
    │   └── Boosting/AdaBoost → corrección iterativa (secuencial)
    └── [[U3.8 - Random Forest]] → Bagging + aleatoriedad de features
```

---

## ⚡ Conceptos clave para el parcial

**Clasificación base:**

- **Clasificación** = función `f̂` que asigna etiquetas a objetos nuevos
- **Error de clasificación** = clasificaciones erróneas / total
- Nunca evaluar con datos de entrenamiento (sesgo optimista)

**ID3:**

- Entropía = 0 → nodo puro; Entropía = 1 → máximo desorden
- Selecciona siempre el atributo con mayor Ganancia de Información

**SVM:**

- Maximiza el **margen geométrico** entre clases
- Solo importan los **vectores soporte**
- **Kernel trick** → proyección implícita a mayor dimensión para datos no lineales

**Ensembles:**

- Premisa: los predictores deben ser **diversos** para que los errores se cancelen
- **Bagging** → Bootstrap + paralelo → reduce varianza
- **Boosting** → secuencial + ponderación de errores → reduce sesgo
- **Random Forest** → Bagging + m features por nodo + sin poda + OOB
- **OOB** → ~37% datos no usados en cada Bootstrap → validación automática gratuita

---

## 🔗 Tags

#ML #clasificacion #supervisado #ID3 #SVM #ensembles #random-forest #sistemas-inteligentes #u3