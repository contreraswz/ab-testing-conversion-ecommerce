# 🧪 Experimentación A/B: Optimización de Conversión y Revenue (E-commerce-s9)

> El objetivo de este proyecto es exhibir la **metodología de inferencia estadística, el diseño de experimentos A/B y el razonamiento analítico** utilizando Python (Pandas, SciPy, Statsmodels) para evaluar una nueva landing page y respaldar la decisión estratégica de negocio mediante datos.

---

## 🎯 Objetivo del Proyecto
Evaluar cuantitativa y estadísticamente el impacto del experimento A/B ejecutado en la página de inicio (Landing Page Versión A vs. Versión B). El análisis abarca la **tasa de conversión (CR)**, el **gasto promedio por usuario convertido (AOV)** y el comportamiento diferencial segmentado por canal de tráfico y tipo de usuario (nuevo vs. recurrente).

---

## 🛠️ Tecnologías y Pruebas Estadísticas
* **Python 3.10+:** Pandas, NumPy, Seaborn, Matplotlib.
* **SciPy (`scipy.stats`) & Statsmodels:** 
  * **Z-Test de Proporciones:** Para evaluar diferencias significativas en la Tasa de Conversión (variable binaria `converted`).
  * **Prueba t de Student / Mann-Whitney U:** Para la comparación del gasto promedio por usuario convertido (`gasto` | `converted = 1`).
  * **Prueba de Chi-Cuadrada ($\chi^2$):** Para evaluar independencia entre canal de tráfico/tipo de usuario y la conversión.
* **Inferencia & Nivel de Significación:** Fijado en $\alpha = 0.05$ (95% de confianza).

---

## 📐 Arquitectura del Flujo de Experimentación
![Diagrama de Flujo del Proceso](docs/assets/flujo_procesop4.png)

## 📊 Principales Preguntas de Negocio e Hipótesis Evaluadas
Tasa de Conversión (CR): ¿La versión B logra un incremento estadísticamente significativo en la proporción de usuarios que compran?

Gasto Promedio por Usuario (AOV): ¿Existe una diferencia significativa en el ticket promedio entre los usuarios convertidos del Grupo A vs. Grupo B?

Efecto de Canal: ¿La efectividad de la versión B se mantiene homogénea a través de tráfico Orgánico, Ads, Email y Referidos?

Comportamiento por Usuario: ¿El rediseño impacta de forma distinta a los usuarios nuevos comparado con los recurrentes?

---
##📈 Resultados Estadísticos e Insights de Negocio
1. Desempeño de Página (Página A vs. Página B)
   Tasa de Conversión (CR): La Página B alcanzó un $15.96\%$ frente al $12.57\%$ de la Página A. La prueba Z-test arrojó un $p\text{-value} < 0.05$, permitiendo rechazar la hipótesis nula y confirmando que la variante B es estadísticamente superior en persuasión y efectividad para guiar al usuario a la compra.
   Gasto Promedio por Usuario Convertido (AOV): Los usuarios convertidos en la Página B registraron un gasto promedio de $\$61.09$. El T-test arrojó un $p\text{-value} < 0.05$, confirmando significancia estadística y demostrando que la Página B maximiza el valor de transacción por usuario.

2. Segmentación por Fuente de Tráfico
   El canal Email obtuvo la mayor efectividad relativa con $14.99\%$ de conversión, seguido muy de cerca por Ads ($14.74\%$).
   El canal Organic, aunque aportó el mayor volumen absoluto ($2,480$ conversiones), presentó la menor conversión relativa ($13.79\%$), demostrando que la intención de compra varía según la fuente de procedencia.
3. Segmentación por Tipo de Usuario
   El comportamiento fue altamente uniforme: Usuarios Nuevos ($14.36\%$) vs Usuarios Recurrentes ($14.09\%$), con una diferencia de apenas $0.27\%$.
   Insight: El historial previo del cliente no influye en la tasa de conversión, indicando que la optimización del diseño beneficia de forma equitativa a todos los segmentos de usuario.

---
💡 Recomendaciones Estratégicas para Stakeholders
🚀 Despliegue Inmediato: Implementar la Página B como la versión oficial en producción, respaldada por un incremento estadísticamente significativo tanto en la tasa de conversión como en el valor del ticket promedio.

🎯 Optimización de Presupuesto: Reasignar presupuesto publicitario hacia campañas de Email y Ads, priorizando canales con mayor calidad de intención y retorno sobre inversión (ROAS).

📐 Diseño Unificado: Mantener una única variante de la landing page para usuarios nuevos y recurrentes, dado que el diseño responde de manera homogénea en ambos perfiles.

---

## 📊 Visualizaciones Clave e Insights

### 1. Calidad y Eficiencia de Tráfico (% de Conversión por Canal)
![Proporción Relativa por Fuente de Tráfico](docs/assets/traffic_source_conversion_relative.png)
*Figura 1: Proporción relativa (%) de conversión. Muestra que Email y Ads son los canales con mayor tasa de conversión efectiva frente a Organic.*

### 2. Distribución de Volúmenes por Tipo de Usuario
![Volumen por Tipo de Usuario](docs/assets/user_type_volume.png)
*Figura 2: Distribución absoluta de usuarios Nuevos vs. Recurrentes, demostrando un comportamiento homogéneo en el flujo de entrada.*

---

##📂 Contenido del Repositorio

/notebooks/: Jupyter Notebook estructurado paso a paso con el EDA, pruebas estadísticas, gráficos explicativos e insights ejecutivos.

/docs/assets/: Recursos visuales y diagramas del flujo analítico.
