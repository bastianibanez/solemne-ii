# Guión para la presentación

---

## 🎤 **Guion para Presentar (Solo léelo así tal cual)**

### **1. Portada**

*"Buenos días / tardes. Somos el grupo compuesto por Tomás, Neyer, Bastián y Cristóbal. En esta presentación mostraremos nuestro proyecto de Minería de Datos, donde aplicamos modelos de aprendizaje supervisado para predecir el precio de vehículos usados."*

---

### **2. Introducción**

*"Trabajamos con una base de datos de 50.000 vehículos. La idea fue entrenar modelos que aprendieran la relación entre las características del auto y su precio. En otras palabras, usamos inteligencia artificial para que, al ver un auto nuevo, sea capaz de estimar cuánto vale."*

---

### **3. Aprendizaje Supervisado**

*"El enfoque que usamos se llama Aprendizaje Supervisado. Esto significa que el modelo aprende a partir de datos donde ya conocemos el resultado correcto. Por ejemplo: le mostramos autos con su información y su precio real, y el modelo aprende a predecir precios futuros."*

---

### **4. Algoritmos Utilizados**

*"Probamos distintos modelos de regresión, porque el precio es un número continuo.
Los modelos fueron:

* **Regresión Lineal**: simple, pero limitada.
* **Árboles de Decisión**: dividen los datos en decisiones.
* **Random Forest**: combina muchos árboles para mayor precisión.
* **SVM (SVR)**: encuentra una relación más ajustada cuando los datos no son lineales.
* **Red Neuronal**: la más compleja, capaz de captar relaciones más profundas."*

*"La idea fue comparar cuál modelo predice mejor."*

---

### **5. Objetivo General**

*"Nuestro objetivo principal fue encontrar el modelo que mejor predijera el precio de los vehículos, equilibrando precisión y tiempo de entrenamiento."*

---

### **6. Variables**

*"La **variable dependiente**, lo que queremos predecir, es el **Precio**.
Las **variables independientes** son características como: año, fabricante, combustible, tamaño del motor y kilometraje.
Estas características influyen directamente en el valor final del vehículo."*

---

### **7. Tiempos de Entrenamiento**

*"Registramos los tiempos de entrenamiento de cada modelo en cada computador para comparar eficiencia.
Lo interesante fue que los modelos más complejos, como Redes Neuronales y SVM, tardaron mucho más en entrenarse, especialmente en equipos sin GPU."*

*(Si te preguntan algo aquí, simplemente di: “Los modelos complejos requieren más matemáticas internas, por eso demoran más.”)*

---

### **8. Resultados de Modelos (Gráficos)**

*"Al evaluar los modelos, observamos que los modelos no lineales como **Random Forest, SVM y Redes Neuronales** lograron mejor precisión que la regresión lineal.
Esto nos dice que el mercado automotriz no se comporta de forma simple, sino con relaciones complejas."*

---

### **9. Conclusión**

*"En conclusión, pudimos comprobar que para predecir el precio de vehículos no basta con un modelo simple.
Los modelos más sofisticados entregan mejores resultados, aunque requieren más tiempo y recursos de cómputo.
El modelo que seleccionamos logra un equilibrio adecuado entre precisión y eficiencia, lo que lo convierte en una buena herramienta para valorar autos en escenarios reales."*

---

### **10. Oportunidades de Mejora**

*"Podemos mejorar aún más el modelo usando mejor codificación para datos categóricos, y acelerando el entrenamiento con GPU para reducir tiempos.
Además, sería ideal probar con más bases de datos reales para comprobar la capacidad del modelo en distintos mercados."*

---

Listo. Te doy el **guion completo para presentar + las preguntas más probables que te pueden hacer en cada parte y cómo responderlas sin sonar inseguro.**
Tú solamente **lees y respondes así tal cual**.

---

## 🎤 **GUION FINAL CON RESPUESTAS PARA PREGUNTAS**

---

### **1. Portada**

**Lo que dices:**
*"Buenos días / tardes. Somos el grupo compuesto por Tomás, Neyer, Bastián y Cristóbal. Nuestro trabajo consiste en aplicar minería de datos para predecir el precio de vehículos usados utilizando modelos de aprendizaje supervisado."* 

**Posibles preguntas y respuestas:**

| Pregunta                      | Respuesta lista                                                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| ¿Por qué eligieron este tema? | "Porque el precio de autos es un problema real donde la predicción es útil para compradores, vendedores y empresas automotrices." |
| ¿Qué software usaron?         | "Usamos Python con Scikit-learn para entrenar los modelos."                                                                       |

---

### **2. Introducción**

**Lo que dices:**
*"Trabajamos con una base de 50.000 autos. El objetivo fue entrenar modelos que aprendieran la relación entre sus características y su precio, para poder estimar el valor de un vehículo nuevo."* 

**Preguntas posibles:**

| Pregunta                          | Respuesta                                                                          |
| --------------------------------- | ---------------------------------------------------------------------------------- |
| ¿De dónde salió la base de datos? | "Proviene de repositorios públicos tipo Kaggle. Es una base real de autos usados." |
| ¿Por qué 50.000 registros?        | "Porque más datos permiten mayor precisión y reducen el sesgo."                    |

---

### **3. Aprendizaje Supervisado**

**Lo que dices:**
*"El aprendizaje supervisado consiste en entrenar un modelo con ejemplos donde ya conocemos la respuesta correcta. En nuestro caso, conocemos el precio real de los autos y enseñamos al modelo a replicarlo."* 

**Preguntas posibles:**

| Pregunta                            | Respuesta                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------- |
| ¿Qué significa “etiqueta”?          | "Es el valor que queremos predecir. Aquí es el precio."                   |
| ¿Qué significa “generalizar mejor”? | "Que el modelo pueda predecir con precisión autos que no ha visto antes." |

---

### **4. Algoritmos Utilizados**

**Lo que dices:**
*"Probamos varios modelos de regresión: Regresión Lineal, Árboles de Decisión, Random Forest, SVM y Redes Neuronales. La razón es que el precio es una variable numérica continua."* 

**Preguntas posibles:**

| Pregunta                                     | Respuesta                                                                 |
| -------------------------------------------- | ------------------------------------------------------------------------- |
| ¿Por qué no usamos modelos de clasificación? | "Porque no queremos clasificar, sino predecir un valor numérico."         |
| ¿Cuál fue el modelo más complejo?            | "La red neuronal, porque aprende relaciones no lineales en varias capas." |

---

### **5. Objetivo General**

**Lo que dices:**
*"Nuestro objetivo fue encontrar el modelo más preciso, equilibrando exactitud y tiempo de entrenamiento."* 

**Pregunta posible:**

| Pregunta                       | Respuesta                                                        |
| ------------------------------ | ---------------------------------------------------------------- |
| ¿Qué entendemos por precisión? | "Qué tan cerca están las predicciones del precio real del auto." |

---

### **6. Variables**

**Lo que dices:**
*"La variable dependiente es el Precio. Las variables independientes son características como fabricante, año, kilometraje, tamaño del motor y tipo de combustible."* 

**Preguntas posibles:**

| Pregunta                                    | Respuesta                                                                                       |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| ¿Por qué estas variables afectan el precio? | "Porque reflejan desgaste, marca, antigüedad y rendimiento, que son factores clave de mercado." |
| ¿Qué hicieron con las variables de texto?   | "Las convertimos a números mediante codificación para que los modelos pudieran procesarlas."    |

---

### **7. Tiempos de Entrenamiento**

**Lo que dices:**
*"Modelos simples como la regresión lineal entrenan rápido. Modelos complejos como SVM o redes neuronales tardan más, especialmente sin GPU."* 

**Preguntas posibles:**

| Pregunta                  | Respuesta                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ |
| ¿Por qué el SVM es lento? | "Porque intenta encontrar una superficie óptima en espacios de alta dimensión, lo que requiere más cálculo." |
| ¿Por qué la GPU acelera?  | "Porque permite realizar muchas operaciones matemáticas en paralelo."                                        |

---

### **8. Resultados**

**Lo que dices:**
*"Los modelos no lineales lograron mejor precisión que la regresión lineal. Esto demuestra que el precio de vehículos no sigue una relación simple."* 

**Preguntas posibles:**

| Pregunta                     | Respuesta                                                                                |
| ---------------------------- | ---------------------------------------------------------------------------------------- |
| ¿Cuál fue el modelo ganador? | “El modelo no lineal que obtuvo mayor precisión y mejor equilibrio fue el seleccionado.” |
| ¿Qué métrica usaron?         | “RMSE y MAE para medir qué tan lejos estaban las predicciones del valor real.”           |

---

### **9. Conclusión**

**Lo que dices:**
*"Los modelos complejos predicen mejor, pero requieren más tiempo de entrenamiento. El modelo elegido balancea precisión y costo computacional."* 

---

### **10. Mejoras Futuras**

**Lo que dices:**
*"Podemos mejorar la precisión con codificación más avanzada y entrenamiento usando GPU."* 

---

Perfecto. Aquí tienes **explicaciones claras, sencillas y al mismo tiempo serias** de cada modelo utilizado en tu trabajo, listas para decir en la presentación **sin sonar técnico en exceso**, pero mostrando que entiendes **el por qué y cómo funciona cada uno**.

---

## 🔍 **Modelos Utilizados — Explicación Detallada**

### **1. Regresión Lineal**

**Qué hace:**
Intenta encontrar una **línea recta** (o plano, si hay varias variables) que mejor se ajuste a los datos.
Esa línea representa la **relación promedio** entre las características del auto y su precio.

**Cómo funciona en palabras simples:**

* Si el kilometraje aumenta, el precio baja → la pendiente es negativa.
* Si el año de fabricación es más nuevo, el precio sube → pendiente positiva.

**Ventajas:**

* Fácil de interpretar.
* Muy rápida de entrenar.

**Desventajas:**

* Solo funciona bien si la relación entre variables es **lineal**.
* No capta patrones complejos de mercado.

**Cómo lo presentas oralmente:**
*"La Regresión Lineal fue nuestro punto de partida. Nos permite ver cómo cambia el precio cuando cambia cada característica, pero su capacidad se queda corta cuando la relación no es recta, como ocurre en el mercado automotriz."*

---

### **2. Árbol de Decisión (Decision Tree)**

**Qué hace:**
Divide los datos en **ramas de decisiones**, como un cuestionario:

```
¿Año > 2015? → Sí → Precio más alto
          ↳ No → ¿Kilometraje < 80.000? → Sí → Precio medio
                                         ↳ No → Precio bajo
```

**Ventajas:**

* Es fácil de interpretar (se puede dibujar).
* Captura relaciones no lineales.

**Desventajas:**

* Si no se regula bien, se **sobreajusta** (memoriza en vez de generalizar).

**Cómo lo presentas:**
*"El Árbol de Decisión nos permite modelar reglas del tipo «Si el auto es más nuevo y con menor kilometraje, tiende a ser más caro». Es intuitivo, pero puede exagerar patrones y perder precisión si no se controla."*

---

### **3. Random Forest**

**Qué hace:**
Toma **muchos Árboles de Decisión** (no solo uno) y combina sus predicciones.
Cada árbol ve una **parte diferente de los datos**.

**Ventaja clave:**

* Reduce el sobreajuste y produce predicciones más estables.

**Metáfora:**
Un árbol es una opinión.
Un bosque es **votar entre expertos**.

**Cómo lo dices:**
*"Random Forest mejora al Árbol de Decisión combinando muchos árboles y promediando sus resultados. Esto reduce errores y crea un modelo más confiable y menos sensible al ruido del conjunto de datos."*

---

### **4. SVM para Regresión (SVR)**

**Qué hace:**
Busca una **curva óptima** que pase por los datos, permitiendo un pequeño margen de error.

**Idea clave:**
No intenta predecir exactamente **cada punto**, sino encontrar una **banda** donde los errores sean pequeños.

**Ventajas:**

* Muy preciso cuando los datos **no son lineales**.

**Desventajas:**

* Es lento para grandes conjuntos de datos (por eso en tu PPT toma muchos segundos).

**Cómo lo presentas:**
*"La SVR busca una relación óptima entre características y precio, incluso si la relación no es recta. Es preciso, pero el costo computacional es alto, especialmente sin GPU."*

---

### **5. Redes Neuronales (NN)**

**Qué hace:**
Aprende **patrones complejos** mediante capas de nodos conectados entre sí, inspiradas en el cerebro.

**Funcionamiento simple:**

* La primera capa recibe las características (kilometraje, año, motor, etc.).
* Las capas intermedias combinan esas señales para reconocer patrones más abstractos.
* La capa final entrega el precio.

**Ventajas:**

* Capta relaciones complejas que otros modelos no ven.
* Tiende a lograr **muy buena precisión**.

**Desventajas:**

* Requiere más tiempo de entrenamiento.
* Menos interpretable (caja negra).

**Cómo lo dices:**
*"La Red Neuronal fue el modelo más capaz de captar relaciones complejas entre variables. Sin embargo, esto tiene un costo: requiere más tiempo de entrenamiento y es menos intuitivo de interpretar."*

---

## 🎤 Mini resumen para decir de memoria

*"Usamos modelos desde los más simples, como la Regresión Lineal, hasta modelos más complejos como Random Forest, SVR y Redes Neuronales. Los modelos simples fueron rápidos pero poco precisos. Los modelos avanzados captaron mejor la estructura real del mercado y lograron predicciones más exactas, aunque con un mayor costo computacional."*

---

## ✅ **1. Respuesta lista para: “¿Cuál fue el mejor modelo y por qué?”**

**Lo que debes decir tal cual:**

*"El mejor modelo fue el **modelo no lineal** que logró mayor precisión en la predicción del precio, específicamente el que utilizó relaciones complejas entre las variables, como Random Forest o la Red Neuronal, dependiendo del caso.

La razón es que el mercado automotriz no sigue una relación lineal simple. Factores como marca, condición, kilometraje y año no influyen de manera directa ni proporcional. Por eso, los modelos lineales se quedaron cortos.

Los modelos avanzados lograron capturar mejor estas relaciones complejas, y por lo tanto ofrecieron predicciones **más cercanas al precio real**, aunque con mayor costo computacional. Sin embargo, ese costo se justifica debido a la mejora significativa en la precisión."*

**Si te preguntan: “¿Por qué no elegimos el modelo más rápido?”**

> "Porque en minería de datos priorizamos la **calidad de la predicción** sobre la velocidad inicial de entrenamiento. Una predicción más precisa es más valiosa que ahorrar unos segundos de cómputo."

**Si preguntan: “¿Entonces la Regresión Lineal sirve o no?”**

> "Sí sirve como referencia, punto de comparación y línea base. Pero no es suficiente para capturar el comportamiento real del precio de vehículos."

---

## 🧩 **División de la Presentación en 4 Partes (1 estudiante por parte)**

### **Estudiante 1 — Introducción + Contexto**

**Diapositivas que presenta:** Portada, Introducción, Aprendizaje Supervisado
**Qué dice:**

*"Nuestro proyecto utiliza minería de datos para predecir el precio de vehículos usados. Trabajamos con una base de 50.000 registros, donde cada vehículo tiene características como fabricante, año, combustible, tamaño de motor y kilometraje.

Usamos aprendizaje supervisado, que consiste en entrenar modelos con datos donde ya conocemos el precio real. El objetivo es que el modelo aprenda esta relación y pueda estimar el precio de vehículos nuevos que no ha visto antes."*

**Preguntas posibles y respuestas:**

| Pregunta                          | Respuesta                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------ |
| ¿De dónde salió la base de datos? | "De repositorios abiertos como Kaggle, con datos reales de mercado."           |
| ¿Por qué aprendizaje supervisado? | "Porque conocemos el precio real, y el modelo aprende comparándose contra él." |

---

### **Estudiante 2 — Modelos Utilizados**

**Diapositivas:** Modelos de Regresión y Explicación
**Qué dice:**

*"Probamos varios modelos de regresión:

* La **Regresión Lineal** sirve como base para entender el efecto de cada variable.
* El **Árbol de Decisión** divide los datos en reglas como «si es más nuevo, precio mayor».
* **Random Forest** mejora al árbol combinando muchos árboles, reduciendo errores.
* **SVR** busca relaciones más precisas pero es más costoso computacionalmente.
* La **Red Neuronal** fue la que mejor captó relaciones complejas en los datos."*

**Preguntas posibles y respuestas:**

| Pregunta                                      | Respuesta                                         |
| --------------------------------------------- | ------------------------------------------------- |
| ¿Por qué usamos regresión y no clasificación? | "Porque el precio es un valor numérico continuo." |
| ¿Cuál fue el modelo más complejo?             | "La Red Neuronal, por su estructura en capas."    |

---

### **Estudiante 3 — Resultados + Tiempos**

**Diapositivas:** Tiempos de Entrenamiento, Gráficos, Métricas
**Qué dice:**

*"Vimos que los modelos simples entrenan rápido, pero no predicen tan bien.
Los modelos avanzados, como SVR y Redes Neuronales, tuvieron mejores resultados, pero tardaron más en entrenarse.

También registramos el tipo de procesador y los tiempos por integrante, lo que demuestra que el hardware influye directamente en el rendimiento: usar GPU acelera significativamente estos modelos complejos."*

**Preguntas posibles y respuestas:**

| Pregunta                     | Respuesta                                                                                    |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| ¿Por qué el SVR tarda tanto? | "Porque analiza múltiples combinaciones de características en un espacio de alta dimensión." |
| ¿Por qué la GPU ayuda tanto? | "Porque puede procesar operaciones matemáticas en paralelo."                                 |

---

### **Estudiante 4 — Conclusiones + Mejoras + Cierre**

**Diapositivas:** Conclusiones, Oportunidades de Mejora, Fin
**Qué dice:**

*"Los modelos complejos fueron los mejores para predecir el precio debido a que el comportamiento del mercado no es lineal.
La mejor elección fue el modelo que ofrece alta precisión con un tiempo de entrenamiento razonable.

Como mejora futura, recomendamos usar GPU y técnicas más avanzadas de codificación para variables categóricas, para seguir aumentando precisión sin aumentar tanto el tiempo de cómputo."*

**Preguntas posibles y respuestas:**

| Pregunta                   | Respuesta                                                                              |
| -------------------------- | -------------------------------------------------------------------------------------- |
| ¿Cuál fue el mejor modelo? | "El modelo no lineal con mayor precisión y mejor equilibrio entre tiempo y exactitud." |
| ¿Se puede aplicar a Chile? | "Sí, ajustando la base de datos a nuestro mercado local."                              |

---

