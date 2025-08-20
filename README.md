TelecomX #2 – Customer Churn Analysis


📌 Descripción

Proyecto de análisis de abandono de clientes en TelecomX. El objetivo es entender los factores que influyen en el churn y proponer estrategias para reducirlo usando análisis de datos, visualizaciones y modelos de Machine Learning.

🎯 Objetivos

Explorar y limpiar los datos de clientes.

Identificar patrones de abandono.

Evaluar impacto económico del churn.

Entrenar modelos predictivos de ML.

Proponer recomendaciones accionables.


📊 Dataset

Tamaño: 7,267 clientes

Formato: JSON

Variables: demográficas, servicios, contratos, finanzas

Target: Churn (Yes/No)

🔄 Flujo del Proyecto

Exploración de Datos: limpieza, EDA, visualizaciones.

Modelado Predictivo: regresión logística, Random Forest, Gradient Boosting, SVM, etc.

Evaluación: métricas y factores de riesgo.

Recomendaciones: acciones inmediatas, medianas y a largo plazo.

📈 Resultados

Tasa de churn global: 26.5%

Impacto anual estimado: ~$2.8M

Clientes en riesgo: 1,927

Ahorro potencial: ~$700K con 25% menos churn

🔑 Factores críticos

Contratos mes a mes → 42.7% churn

Pago con cheque electrónico → 45.3%

Clientes ≤12 meses → 47.4%

Fiber Optic → 30.9%

🎯 Recomendaciones

Corto plazo: migrar métodos de pago, campañas de retención, descuentos focalizados.

Medio plazo: sistema de alertas tempranas, onboarding mejorado, optimización de precios.

Largo plazo: modelo predictivo robusto, programa de lealtad, segmentación avanzada.

📊 Visualizaciones

Distribución de churn por demografía.

Heatmaps de correlación.

Supervivencia por tenure.

Gráficos de riesgo financiero.

Dashboard con métricas clave.

🔧 Técnicas

Procesamiento ETL, limpieza y validación.

Funciones: calculate_churn_metrics(), generate_risk_segments().

Modelos: Logistic Regression, Random Forest, Gradient Boosting, SVM, Naive Bayes, etc.
