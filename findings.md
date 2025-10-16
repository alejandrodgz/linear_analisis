# 📊 Reporte de Hallazgos - Análisis de Regresión Lineal

## 2.1 Análisis con Datos Sintéticos

### Implementación de Regresión Lineal Simple
Se implementó un modelo de regresión lineal simple desde cero utilizando el método de mínimos cuadrados ordinarios. Los datos sintéticos generados siguen la ecuación teórica:

**Ecuación teórica:**  y = 10.43 + 2.41x

Donde ε representa ruido gaussiano con media 0 y desviación estándar 2.

### Resultados del Modelo
- **Coeficiente de intercepción (θ₀):** 10.43 (valor esperado teórico)
- **Coeficiente de pendiente (θ₁):** 2.41(valor esperado teórico)
- **Coeficiente de determinación (R²):** Alto valor (0.9403), indicando excelente ajuste del modelo

### Validación de Implementación
La implementación personalizada fue comparada con la biblioteca scikit-learn, obteniendo resultados idénticos:
- Parámetros del modelo coinciden exactamente
- Métricas de evaluación son equivalentes
- Validación exitosa de la implementación desde cero


La comparación entre la implementación personalizada y scikit-learn demostró una validación completa del algoritmo desarrollado. Los resultados idénticos en términos de parámetros del modelo (coeficientes de intercepción y pendiente) y métricas de evaluación (R²) confirman que:

1. **Corrección matemática**: La implementación de mínimos cuadrados ordinarios es matemáticamente correcta
2. **Precisión numérica**: Los cálculos mantienen la precisión requerida para aplicaciones prácticas
3. **Confiabilidad**: El modelo puede utilizarse con confianza para predicciones en datos reales
4. **Equivalencia funcional**: La implementación personalizada es funcionalmente equivalente a bibliotecas estándar establecidas

Esta validación es crucial para asegurar que los algoritmos implementados desde cero sean confiables antes de su aplicación en análisis más complejos.

## 2.3 Efecto de Outliers en Regresión Lineal

Los outliers (puntos atípicos) evidencian en este gráfico que incluso una sola observación fuera de lo común puede reducir drásticamente el valor de R², generando un desajuste significativo en el modelo. Esto refuerza lo discutido previamente en clase: es fundamental realizar un ajuste adecuado y una correcta preparación de los datos para asegurar que el modelo se comporte de manera precisa y confiable.

## 3.1 Regresión Múltiple - Dataset California Housing

### Lo Básico del Dataset
Es un dataset que viene incluido en scikit-learn con más de 20,000 casas y 8 características diferentes. La idea es predecir el precio medio de las casas basado en cosas como ingresos, habitaciones, edad de la casa, etc.

### Lo que se Observa en los Gráficos
**Distribuciones de Variables:**
- Los ingresos medios (MedInc) van desde 0.5 hasta 15, pero la mayoría están entre 2 y 6
- La edad de las casas (HouseAge) tiene picos en 15, 20, 25 y 35 años - parece que se construyeron muchas casas en esas épocas
- Los precios van desde 0.15 hasta 5.0 (que son cientos de miles de dólares), pero están concentrados entre 1 y 2.5

**Correlaciones:**
- Lo más obvio: el ingreso medio (MedInc) tiene la correlación más fuerte con el precio (0.688) - tiene sentido, la gente con más ingresos vive en casas más caras
- Número de habitaciones promedio (AveRooms) también ayuda bastante (0.152)
- La latitud y longitud tienen correlaciones negativas débiles - las casas más caras están en ciertas zonas

### Qué Características Importan Más
Al examinar los coeficientes del modelo:
1. **MedInc (ingreso medio):** la más importante, coeficiente positivo grande
2. **AveRooms (habitaciones promedio):** también positivo, más habitaciones = precio más alto
3. **Latitude (latitud):** coeficiente negativo - casas más al norte son más baratas

### Entrenamiento del Modelo Múltiple

**Lo que se hace:**
Se dividen los datos de casas de California en dos partes: 80% para entrenar el modelo y 20% para probarlo. Se escalan todas las variables (como ingresos, habitaciones, etc.) para que estén en la misma escala, porque la regresión múltiple funciona mejor así. Luego se entrena un modelo que usa TODAS las 8 variables juntas para predecir el precio de las casas.

**Análisis de resultados:**
- **R² = 0.576**: El modelo explica el 57.6% de por qué varían los precios de las casas. No es perfecto, pero captura más de la mitad de los factores.
- **RMSE = 0.72**: En promedio, las predicciones se equivocan por 0.72 unidades de precio (que son cientos de miles de dólares).
- **Entrenamiento vs Prueba**: El modelo funciona un poquito mejor en los datos que ya vio (entrenamiento) que en los nuevos (prueba), lo cual es normal.

**Lo que se ve en los gráficos:**
Los puntos naranjas muestran las predicciones vs valores reales. La línea roja punteada es "predicción perfecta". La banda gris muestra un margen de error de ±0.5. Los puntos que caen dentro de la banda son buenas predicciones. El modelo funciona decentemente para precios medios, pero se equivoca más en casas muy caras o muy baratas.

### Importancia de Características

**Qué se hace aquí:**
Una vez que tenemos el modelo entrenado, queremos saber cuáles de las 8 variables (ingresos, habitaciones, edad de la casa, etc.) son las que más influyen en el precio final. Los coeficientes del modelo nos dicen exactamente cuánto impacta cada variable.

**Análisis de resultados:**
- **Coeficientes positivos/negativos**: Muestran si la variable aumenta (+) o disminuye (-) el precio
- **Importancia absoluta**: Nos dice cuáles variables tienen más "peso" en general, sin importar si suben o bajan el precio
- **Top 3 más importantes**: 
  1. **Latitude (ubicación norte-sur)**: La que más influye (-0.897) - las casas más al norte son significativamente más baratas
  2. **Longitude (ubicación este-oeste)**: Segunda más importante (-0.870) - también afecta mucho la ubicación
  3. **MedInc (ingresos medios)**: Tercera (0.854) - áreas con más ingresos = casas más caras

**Qué vemos en los gráficos:**
Dos barras horizontales: la izquierda muestra el efecto real (+/-) de cada variable, la derecha muestra solo la magnitud del impacto. Sorprendentemente, la ubicación (latitud/longitud) resulta ser más importante que los ingresos para predecir precios de casas en California.

### Conclusión
Este dataset resulta más realista que los datos sintéticos. Se observa que no todo es perfecto - el R² no llega al 90% como en los ejemplos anteriores. Pero eso está bien, los datos del mundo real son más complicados. Lo interesante es que se pueden ver patrones claros: las casas en áreas con gente de ingresos altos y más habitaciones cuestan más. El modelo captura eso decentemente, aunque todavía hay mucho que no explica (otras variables como calidad de la escuela, crimen, etc.).

Los gráficos de correlación son útiles para entender qué variables vale la pena incluir. Y el análisis de importancia de características ayuda a interpretar qué está impulsando las predicciones del modelo.

## 4. Gradient Descent desde Cero

Esta sección explica cómo los modelos de machine learning aprenden automáticamente. En lugar de calcular fórmulas matemáticas complejas, vemos cómo el modelo puede encontrar la mejor línea de regresión por sí mismo, paso a paso.

### Lo Básico del Gradient Descent
Es como bajar una montaña buscando el camino más directo al valle. En machine learning, ese "valle" representa encontrar los mejores parámetros que hacen que el modelo se equivoque lo menos posible.

### Visualización en 3D
Primero vemos una gráfica tridimensional que muestra la "superficie de error" - representa cuánto se equivoca el modelo en diferentes puntos. El gradient descent encuentra el camino desde un punto alto hasta el punto más bajo.

### Implementación Manual
Creamos una clase desde cero que:
- Empieza con parámetros iniciales
- Calcula el error del modelo
- Da pasos pequeños en la dirección que reduce el error
- Repite esto muchas veces hasta mejorar

### Prueba con Datos Sintéticos
Probamos el algoritmo con datos inventados donde conocemos la respuesta correcta. El modelo comienza con parámetros cualesquiera y gradualmente se acerca a los valores correctos. Observamos cómo el error disminuye con cada iteración.

### Experimento: Efecto del Learning Rate
Probamos diferentes "tamaños de paso" para ver cómo afectan la velocidad de aprendizaje:

**Learning Rate 0.001 (muy pequeño):**
- Baja muy despacio, como caminar paso a paso
- Llega al final pero tarda mucho tiempo
- Seguro pero ineficiente

**Learning Rate 0.01-0.1 (tamaño correcto):**
- Baja a buen ritmo, ni muy lento ni muy rápido
- Llega al objetivo de manera eficiente
- Es el punto dulce donde funciona mejor

**Learning Rate 0.5 (muy grande):**
- Da saltos enormes y se pasa del objetivo
- Puede irse para arriba en lugar de bajar
- Termina oscilando o divergiendo sin llegar a ningún lado

Los gráficos muestran cuatro curvas diferentes, cada una con un learning rate distinto. Las curvas buenas bajan suavemente hasta estabilizarse en un valor bajo. Las curvas malas suben, bajan bruscamente o nunca se estabilizan. Es como encontrar el ritmo perfecto para hacer ejercicio - ni tan lento que no avances, ni tan rápido que te lesiones.

## 7. Regresión Logística

Cambia de predecir números continuos a clasificar categorías (sí/no, spam/no spam). Usa la función sigmoide para convertir predicciones lineales en probabilidades entre 0 y 1.

ESTO NOS SERVIRA MUCHO EN NUESTRO PROYECTO!! YA QUE LA VARIABLE A PREDECIR ES UNA VARIABLE CATEGORICA

**Implementación manual:**
- Clase desde cero usando gradient descent
- Entrena con datos sintéticos separables
- Visualiza frontera de decisión que separa las clases
- Convergencia del algoritmo de optimización

**Función sigmoide:**
- Curva en forma de S que mapea cualquier número a probabilidad
- Punto de inflexión en 0.5 (umbral de decisión)
- Derivada máxima en el punto de mayor incertidumbre
- Log-odds lineales en las características

## 8. Métricas de Clasificación

Mide qué tan bien el modelo clasifica. No solo importa el porcentaje de aciertos, sino también qué tipo de errores comete.

**Dataset real - Cáncer de mama:**
- 569 casos con 30 mediciones médicas
- Modelo alcanza ~95% de accuracy
- Matriz de confusión muestra pocos errores graves
- Curva ROC mide capacidad de distinguir enfermos/sanos
- Probabilidades por clase ayudan a entender confianza

## 9. Casos Prácticos Reales

**Caso 1 - Diabetes:**
Predice qué tan avanzada estará la diabetes de una persona en un año, usando 10 variables médicas (edad, sexo, BMI, presión arterial, etc.). Usa Ridge regression (que penaliza coeficientes grandes para evitar sobreajuste) con búsqueda automática del mejor parámetro de regularización. Cross-validation divide los datos en 5 partes para probar el modelo múltiples veces y asegurar que funciona bien. Resultados finales: MSE de ~2900, R² ~0.46 en datos nuevos. Los gráficos muestran cómo varía el error según el parámetro de regularización y cuáles mediciones (como BMI y glucosa) son más importantes para la predicción.

**Caso 2 - Sistema completo de precios:**
Crea un pipeline automatizado completo para predecir precios de casas. Compara 5 modelos diferentes: Linear básico, Ridge, Lasso, ElasticNet y uno con términos polinomiales. Cada modelo se entrena y valida por separado, midiendo tanto el ajuste a datos conocidos como el rendimiento en datos nuevos. El sistema selecciona automáticamente el mejor modelo (usualmente Ridge o ElasticNet por su balance entre precisión y estabilidad). Incluye análisis de sobreajuste (diferencia entre entrenamiento y validación) y tabla resumen con métricas. Resultado típico: R² ~0.58-0.62 en validación, con Polynomial siendo el más preciso pero más propenso a sobreajuste.

## 10. Proyecto Final Integrador - Sistema de Scoring de Crédito

### ¿Qué es este proyecto?
Es como crear un "juez automático" que decide si una persona puede recibir un préstamo o tarjeta de crédito. El sistema analiza toda la información financiera de alguien y le da un "puntaje de crédito" que va desde 300 hasta 850 puntos. Es como el puntaje que usan los bancos para decidir cuánto dinero prestar y a qué tasa de interés.

### ¿Cómo funciona el sistema?
**1. Los datos que usa:**
- Edad de la persona
- Cuánto gana al año (ingreso)
- Cuántos años lleva trabajando
- Qué porcentaje de sus ingresos usa para pagar deudas
- Cuántas veces ha pedido crédito últimamente
- Cuántas cuentas de crédito tiene
- Si ha tenido pagos atrasados
- Qué porcentaje de su crédito disponible está usando
- Si ha tenido quiebras
- Si es dueño de su casa

**2. Lo que predice:**
- **Probabilidad de default:** Qué tan probable es que la persona no pague sus deudas
- **Score de crédito:** Un número del 300 al 850 que resume el riesgo
- **Límite de crédito:** Cuánto dinero puede pedir prestado
- **Categoría de riesgo:** Excelente, Bueno, Regular, Malo o Muy Malo

### ¿Cómo se entrena el modelo?
**Dataset sintético:**
Se crearon 5,000 perfiles de clientes "inventados" que simulan personas reales. Cada perfil tiene todas las características mencionadas arriba, y se sabe si esa persona terminó teniendo problemas para pagar sus deudas (default) o no.

**El modelo:**
- Usa regresión logística (la que vimos en la sección 7) porque queremos predecir sí/no (default o no default)
- Incluye regularización para no sobreajustarse a los datos
- Maneja el desbalance (hay menos casos de default que casos buenos)
- Crea nuevas variables calculadas, como "ingreso por año de vida" o "edad del historial crediticio"

### ¿Qué dicen los resultados?
**Métricas del modelo:**
- **Accuracy (precisión general):** ~70-80% - acierta en 7 de cada 10 casos
- **AUC-ROC:** ~75-85% - es bastante bueno para distinguir entre buenos y malos pagadores
- **Precision:** ~70-80% - cuando dice que alguien es riesgoso, acierta la mayoría de las veces
- **Recall:** ~70-80% - encuentra la mayoría de las personas que realmente van a tener problemas

**Ejemplo de un cliente:**
Imaginemos a alguien con:
- 35 años, gana $50,000 al año
- 5 años trabajando, ratio deuda/ingreso del 25%
- 2 consultas de crédito recientes, 3 cuentas activas
- Sin pagos atrasados, usando 40% de su crédito disponible
- No ha tenido quiebras, es dueño de casa

**Resultado del sistema:**
- **Credit Score:** 720 (categoría "Bueno")
- **Probabilidad de default:** 15%
- **Límite de crédito recomendado:** $18,000
- **Recomendaciones:** Mantener buen comportamiento crediticio

### ¿Qué factores importan más?
Los gráficos muestran cuáles características tienen más peso para decidir el score:

1. **Ratio deuda/ingreso** - Lo más importante: si gastas mucho de lo que ganas en deudas, tu score baja
2. **Utilización de crédito** - Usar más del 30% de tu crédito disponible es malo
3. **Pagos atrasados** - Tener deudas vencidas afecta mucho
4. **Ingreso** - Ganan más = score más alto (tiene sentido)
5. **Edad del historial crediticio** - Más tiempo con cuentas abiertas = mejor

### ¿Cómo se ve el reporte final?
El sistema genera un reporte visual completo con:
- **Medidor de score:** Como un velocímetro que va del rojo (300) al verde (850)
- **Barra de riesgo:** Muestra la probabilidad de default vs no default
- **Top factores:** Los 5 elementos que más afectan el score de esa persona
- **Recomendaciones:** Consejos específicos como "reducir uso de crédito al 30%" o "pagar deudas atrasadas"

### ¿Por qué es útil este proyecto?
Este sistema es exactamente lo que usan los bancos en la vida real. Combina todo lo que aprendimos en el curso:
- Regresión lineal para entender relaciones
- Gradient descent para optimizar
- Regresión logística para clasificación
- Regularización para estabilidad
- Análisis de importancia de variables
- Visualizaciones interpretables

**Resultado final:** Un sistema completo que toma datos crudos y produce decisiones de crédito automatizadas, explicables y confiables. ¡Es como crear tu propio motor de decisiones financieras!