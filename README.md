# Inteligencia Artificial: ejercicios resueltos

Lo que hice en la materia **Inteligencia Artificial** (Ingeniería en Informática, Instituto
Universitario Aeronáutico, 2026): los ejercicios y actividades que fui resolviendo clase por
clase, desde el análisis de datos hasta la búsqueda, la optimización y la clasificación.

El trabajo final de la materia está en su propio repositorio:
[Inspector Cinemático AIB](https://github.com/BrunoGaribaldi/Inspector-Cinematico-AIB).

## Temario de la materia

1. Introducción a Python
2. Introducción al análisis de datos
3. Análisis exploratorio de datos (EDA)
4. Medidas de asociación, datos faltantes y outliers
5. Procesamiento y limpieza de datos
6. Feature engineering y EDA avanzado
7. Agentes y resolución de problemas mediante búsqueda
8. Optimización: búsqueda local y espacios continuos
9. Aprendizaje automático
10. Regresión
11. Clasificación

## Ejercicios resueltos

| Clase | Trabajo | Qué se hace |
|---|---|---|
| 2 | [Primera inspección de un dataset](02_introduccion_analisis_datos/ejercicios/01_ejercicio_exploracion_dataset.ipynb) | Carga de un dataset censal con Pandas, tipos de datos, valores faltantes y primeras distribuciones |
| 3 | [TP: EDA de Palmer Penguins](03_analisis_exploratorio_datos_eda/tp_eda_palmer_penguins.ipynb) | Análisis exploratorio completo: limpieza, faltantes, distribuciones, asimetría, cuartiles y relaciones entre variables |
| 4 | [Actividad 4: SMN, región pampeana](04_asociacion_faltantes_outliers/actividad_4_smn_region_pampeana.ipynb) | Datos del Servicio Meteorológico Nacional: precipitación por mes, temperatura por provincia, outliers, correlación de Spearman y eta cuadrado |
| 6 | [Actividad 6: hits de los 80](06_feature_engineering_avanzado/actividad_6_transformaciones_hits_80s.ipynb) | Perfilado con ydata-profiling de un dataset de canciones con datos de Spotify, para decidir transformaciones, codificación y discretización |
| 7 | [Torre de Hanoi con A*](07_agentes_y_busqueda/ejercicios/01_ejercicio_torre_de_hanoi.ipynb) | Búsqueda informada con heurística propia: resuelve 5 discos en 31 movimientos (el óptimo) explorando 169 nodos |
| 8 | [N reinas con simulated annealing](08_optimizacion/ejercicios/01_ejercicio_n_reinas.ipynb) | Búsqueda local para 8 reinas: con la temperatura y el enfriamiento elegidos encontró la solución en 4 de 5 corridas |
| 11 | [Detección de spam](11_clasificacion/ejercicios/01_ejercicio_deteccion_spam.ipynb) | Regresión logística (pipeline con estandarización) contra Naive Bayes multinomial, con matriz de confusión, precisión, recall y AUC |

Resultados de la clase 11, sobre el conjunto de evaluación:

| Modelo | Precisión | Recall | AUC |
|---|---|---|---|
| Regresión logística | 0,938 | 0,870 | 0,973 |
| Naive Bayes multinomial | 0,783 | 0,962 | 0,888 |

Los notebooks guardan sus resultados, así que se pueden leer en GitHub sin ejecutarlos.

## Cómo ejecutarlos

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

- Los datos están en `datasets/` y junto a cada ejercicio que los usa.
- La actividad 6 descarga el dataset de Kaggle con `kagglehub`.
- El TP de pingüinos lo lee directo desde internet.

## Créditos y licencia

Las consignas, los datasets y `aima_libs` son material de la cátedra de Inteligencia
Artificial del IUA. Lo publica bajo la licencia
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es), y
`aima_libs` está basada en el código del libro *Artificial Intelligence: A Modern
Approach*. Las soluciones son mías y se publican bajo la misma licencia.
