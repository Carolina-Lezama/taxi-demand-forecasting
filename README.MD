# Descripción del Proyecto

Sweet Lift Taxi ha recopilado datos históricos sobre pedidos de taxis en aeropuertos. El objetivo de este proyecto es desarrollar un modelo de Machine Learning capaz de predecir la cantidad de pedidos de taxis para la próxima hora, con el fin de optimizar la asignación de conductores durante periodos de alta demanda.

# Objetivo

Construir un modelo de regresión que permita predecir la variable num_orders cumpliendo con el siguiente criterio:

RMSE en el conjunto de prueba ≤ 48
Dataset

El conjunto de datos contiene registros históricos de pedidos de taxis por hora.

Variable objetivo: num_orders
Frecuencia temporal: horaria
Metodología

1. Análisis Exploratorio de Datos (EDA)
   Análisis de tendencia temporal
   Identificación de estacionalidad
   Evaluación de varianza y no estacionariedad
2. Preprocesamiento
   Generación de características temporales:
   Lags (valores anteriores)
   Promedios móviles
   Manejo de datos temporales respetando el orden cronológico
   División en entrenamiento, validación y prueba
3. Modelos Evaluados

Se entrenaron y compararon múltiples modelos:

- Regresión Lineal
- Ridge
- Lasso
- ElasticNet
- SGDRegressor
- Random Forest
- Gradient Boosting
- LightGBM
- XGBoost
- Modelo base (Naive con lag_1)

# Resultados

## Ranking por Validación (RMSE)

- ElasticNet: 28.80
- Lasso: 28.98
- Gradient Boosting: 29.32
- SGDRegressor: 29.33
- LightGBM: 30.03
- XGBoost: 31.09
- Random Forest: 31.32

## Ranking por Test (RMSE)

- Lasso: 34.36
- ElasticNet: 35.41
- SGDRegressor: 35.06
- Linear Regression: 35.18
- Ridge: 35.18
- LightGBM: 38.12
- XGBoost: 40.31
- Random Forest: 41.16
- Gradient Boosting: 41.58
- Naive (lag_1): 58.82

Todos los modelos principales cumplen con el objetivo de RMSE ≤ 48.

# Análisis de Resultados

## Comportamiento de los datos

### Tendencia creciente:

- Marzo: ~50–100 pedidos
- Agosto: ~150–300 pedidos

### Incremento en la varianza:

- Picos pasan de ~200 a más de 400
  Los datos no son estacionarios

# Comparación de modelos

## Modelos lineales (Lasso, ElasticNet, SGD)

- Mejor desempeño en test
- Capturan relaciones globales
- Mayor robustez ante cambios en escala y tendencia
- Mejor capacidad de generalización

## Modelos de ensemble (Random Forest, XGBoost, Gradient Boosting)

- Buen rendimiento en validación
- Mayor degradación en test
- Sensibles a cambios en distribución
- Tienden a aprender patrones específicos del entrenamiento

# Interpretación clave

Los modelos de ensemble presentan una mayor caída de rendimiento debido a que:

- Aprenden patrones locales del conjunto de entrenamiento
- No generalizan bien ante datos con mayor varianza
- Se ven afectados por valores fuera del rango observado

En contraste, los modelos lineales:

- Generalizan mejor en presencia de tendencia
- Son más estables ante cambios en la distribución de los datos

# Conclusiones

- El objetivo del proyecto fue cumplido satisfactoriamente
- Los modelos lineales mostraron el mejor balance entre rendimiento y generalización
- La no estacionariedad de los datos impacta significativamente el desempeño de modelos complejos
- Lasso y ElasticNet destacan como las mejores opciones para este problema
