# Plan de trabajo: Predicción de alquileres bajo incertidumbre

## 1. Objetivo del proyecto

Desarrollar un sistema de predicción de precios de alquiler de viviendas que permita estimar el importe mensual de un inmueble a partir de sus características.


## 2. Fase 1. Búsqueda y análisis del dataset

### Objetivo
Localizar un conjunto de datos real sobre alquileres de viviendas que contenga al menos 500 registros y cinco variables.

### Tareas

1. Buscar datasets en fuentes como:
   Inside Airbnb
2. Seleccionar un dataset que contenga información suficiente sobre las viviendas.
3. Investigar:
   - Fuente y procedencia.
   - Licencia de uso.
   - Fecha de recopilación.
   - Número de registros.
   - Número de variables.
   - Unidades de medida.
   - Variable objetivo (precio del alquiler).
   - Posibles sesgos.
   - Representatividad geográfica y temporal.

### Análisis con Pandas

Realizar una exploración inicial:

- Número de filas y columnas.
- Tipos de datos.
- Estadísticas descriptivas.
- Valores ausentes.
- Registros duplicados.
- Valores extremos (outliers).
- Distribución del precio del alquiler.
- Distribución de las viviendas por zona.

### Entregable
Diccionario de datos y apartado de análisis exploratorio (EDA).

## 3. Fase 2. Preparación y partición de los datos

### Objetivo
Diseñar dos estrategias de partición para comprobar la capacidad de generalización del modelo.

### Estrategia A: partición aleatoria

Dividir los datos en:

- 70 % entrenamiento.
- 15 % validación.
- 15 % test.

Esta estrategia permite evaluar el comportamiento del modelo cuando los datos futuros tienen una distribución similar a la de entrenamiento.

### Estrategia B: partición por zona geográfica

Separar las viviendas según su ubicación:

- Entrenamiento: determinadas zonas.
- Validación: otras zonas.
- Test: zonas no utilizadas durante el entrenamiento.

Esta estrategia simula el despliegue del modelo en una zona nueva.

### Prevención de fugas de información

- Ajustar imputadores únicamente con entrenamiento.
- Ajustar escaladores únicamente con entrenamiento.
- Codificar variables categóricas mediante pipelines.
- No utilizar información del test para seleccionar modelos.
- Evitar que viviendas duplicadas aparezcan en particiones diferentes.

### Entregable
Tabla comparativa de las dos estrategias y justificación de cuál representa mejor el despliegue real.

## 4. Fase 3. Entrenamiento y comparación de modelos

### Objetivo
Comparar diferentes enfoques de predicción.

Se entrenarán tres modelos:

**Modelo 1. Referencia constante**
- DummyRegressor.
- Utilizará la media o mediana de los precios de alquiler.
- Servirá como referencia mínima.

**Modelo 2. Regresión lineal**
- LinearRegression.
- Permitirá estudiar relaciones lineales entre las características y el alquiler.
- Será un modelo interpretable.

**Modelo 3. Modelo no lineal**
- RandomForestRegressor o HistGradientBoostingRegressor.
- Permitirá detectar relaciones complejas e interacciones entre variables.

### Selección de hiperparámetros

Utilizar validación cruzada o GridSearchCV para seleccionar los mejores parámetros.

Ejemplos:
- Número de árboles.
- Profundidad máxima.
- Número mínimo de muestras por hoja.
- Tasa de aprendizaje, si se utiliza boosting.

El conjunto de test permanecerá intacto hasta la evaluación final.

### Entregable
Tabla comparativa con modelos, parámetros y resultados de validación.

## 5. Fase 4. Evaluación y visualización

### Objetivo
Medir la precisión de las predicciones y comprender los errores.

Se implementarán dos métricas:

**MAE (Mean Absolute Error)**

Medirá el error absoluto medio entre los alquileres reales y los predichos.

Implementar con NumPy y contrastar con scikit-learn.

**RMSE (Root Mean Squared Error)**

Penalizará especialmente los errores de predicción elevados.

También se calculará manualmente con NumPy y se contrastará con scikit-learn.

### Gráficos obligatorios

1. Predicción frente a valor real.
2. Distribución de residuos.
3. Residuos frente a predicciones.
4. Error por zona geográfica.
5. Error por tramo de precio.

### Análisis

Identificar las zonas y los tipos de vivienda donde el modelo funciona peor.

### Entregable
Tabla de métricas y conjunto de gráficos de evaluación.

## 6. Fase 5. Ablación y análisis de sensibilidad

### Objetivo
Comprobar cuánto depende el modelo de determinadas variables y cómo responde ante cambios en los datos.

### Experimento A: ablación de variables

Eliminar dos variables relevantes y volver a entrenar el modelo.

Por ejemplo:
- Superficie.
- Número de habitaciones.

Comparar los resultados con el modelo original.

Calcular el incremento del MAE y RMSE.

### Experimento B: sensibilidad ante datos ausentes

Simular diferentes porcentajes de valores ausentes:

- 5 %.
- 10 %.
- 20 %.

Aplicar una estrategia de imputación y medir cómo cambia el rendimiento.

### Experimento C: cambio de distribución

Simular un escenario en el que las viviendas de test tengan características diferentes a las del entrenamiento.

Por ejemplo:
- Viviendas de mayor superficie.
- Alquileres más elevados.
- Zonas geográficas diferentes.

Cuantificar el deterioro del rendimiento.

### Análisis de errores

Seleccionar diez predicciones con errores relevantes.

Para cada una, analizar:
- Precio real.
- Precio predicho.
- Error absoluto.
- Zona.
- Características de la vivienda.
- Posible explicación del error.

### Entregable
Tabla de ablación, sensibilidad y análisis de diez errores.

## 7. Fase 6. Cuantificación de la incertidumbre

### Objetivo
No limitarse a predecir un precio, sino estimar la incertidumbre asociada.

### Técnica propuesta: regresión conformal

Implementar conformal prediction mediante un conjunto de calibración independiente del entrenamiento.

Procedimiento:

1. Entrenar el mejor modelo.
2. Calcular los residuos absolutos sobre el conjunto de calibración.
3. Obtener un cuantil de esos residuos.
4. Construir intervalos alrededor de las predicciones.
5. Evaluar los intervalos en test.

Ejemplo:

Predicción puntual: 850 €/mes.

Intervalo estimado: [720 €, 980 €].

### Métricas

- Cobertura: porcentaje de alquileres reales incluidos en los intervalos.
- Anchura media: amplitud promedio de los intervalos.

### Limitaciones

Explicar:
- Supuesto de intercambiabilidad de los datos.
- Efectos del cambio de distribución.
- Dificultad de garantizar cobertura en zonas nuevas.
- Posible aumento de la anchura de los intervalos.

### Entregable
Gráfico de intervalos y tabla de cobertura y anchura.

## 8. Fase 7. Recomendación y sistema de abstención

### Objetivo
Seleccionar el modelo más adecuado para su utilización real.

La elección no dependerá únicamente del MAE.

Se tendrán en cuenta:
- Precisión.
- Robustez ante cambios geográficos.
- Interpretabilidad.
- Estabilidad.
- Incertidumbre.
- Rendimiento por zona.

### Sistema de abstención

Definir unas reglas para que el modelo no genere una predicción cuando no tenga suficiente confianza.

Ejemplos:

1. La vivienda presenta características muy diferentes de las observadas durante el entrenamiento.
2. Faltan variables importantes.
3. La incertidumbre del intervalo supera un umbral establecido.
4. La zona geográfica no está representada en los datos.
5. Se detectan valores fuera del rango de entrenamiento.

En estos casos, el sistema devolverá:

**Predicción no fiable: se recomienda una valoración manual.**

### Preguntas que se responderán

- ¿Qué sucedería al utilizar el modelo en otra ciudad?
- ¿Un MAE menor implica un modelo más justo?
- ¿Qué información adicional necesitaríamos?
- ¿Qué riesgos tendría utilizarlo para fijar precios reales?

## 9. Fase 8. Propuesta de modelo híbrido

### Objetivo
Diseñar una arquitectura que combine diferentes modelos para mejorar la precisión y la capacidad de adaptación.

### Modelos propuestos

**1. Regresión lineal**
- Aporta interpretabilidad.
- Permite identificar relaciones generales entre variables.

**2. Random Forest o Gradient Boosting**
- Detecta relaciones no lineales.
- Captura interacciones entre características.
- Puede mejorar la precisión.

**3. Modelo de corrección geográfica**
- Ajusta las predicciones según las diferencias entre barrios o zonas.
- Puede utilizar variables geográficas y estadísticas locales.

### Características propuestas

- Superficie en metros cuadrados.
- Número de habitaciones.
- Número de baños.
- Antigüedad del inmueble.
- Estado de conservación.
- Planta y presencia de ascensor.
- Amueblado o sin amueblar.
- Código postal o barrio.
- Distancia al centro.
- Transporte público cercano.
- Servicios y equipamientos.
- Fecha de publicación.

### Arquitectura propuesta

1. El modelo lineal genera una predicción base.
2. El modelo no lineal captura patrones complejos.
3. El componente geográfico corrige diferencias locales.
4. Un módulo de incertidumbre estima intervalos.
5. Un módulo de decisión determina si se acepta o rechaza la predicción.

Justificar las ventajas y limitaciones de esta arquitectura frente a los modelos individuales.

## 10. Fase 9. Implementación en cloud y estimación de costes

### Objetivo
Proponer cómo desplegar el sistema en una plataforma cloud y estimar el coste económico y temporal.

### Plataformas a estudiar

**AWS**
- Amazon S3: almacenamiento de datos.
- Amazon SageMaker