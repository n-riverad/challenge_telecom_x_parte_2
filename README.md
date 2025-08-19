# Análisis de Cancelación de Clientes - Telecom X

## Descripción del Proyecto

Este proyecto tiene como objetivo analizar y predecir la cancelación de clientes (churn) para una empresa de telecomunicaciones ficticia llamada "Telecom X". Utilizando datos históricos de clientes, se busca identificar los factores clave que influyen en la decisión de un cliente de cancelar su servicio y desarrollar modelos predictivos para identificar a los clientes con alto riesgo de cancelación. Los hallazgos y modelos resultantes pueden ser utilizados para implementar estrategias de retención de clientes efectivas.

## Datos

Los datos utilizados en este análisis provienen del archivo `datos_tratados.csv`, accesible a través de la URL proporcionada en el cuaderno. Este conjunto de datos contiene información sobre varios aspectos de los clientes, incluyendo datos demográficos, servicios contratados, información de cuenta y estado de cancelación.

## Metodología

El análisis y modelado se llevaron a cabo siguiendo los siguientes pasos principales:

1.  **Carga y Exploración de Datos:** Carga inicial de los datos y exploración básica para entender su estructura y contenido.
2.  **Tratamiento y Preprocesamiento de Datos:**
    *   Limpieza de nombres de columnas.
    *   Eliminación de columnas irrelevantes (`customerid`).
    *   Codificación de variables categóricas a formato numérico (mapeo para `gender`, One-Hot Encoding para otras variables).
    *   Manejo de valores atípicos y estandarización de variables numéricas.
3.  **Análisis de Desbalance de Clases:** Evaluación de la proporción de clientes que cancelaron versus los que no, y aplicación de la técnica SMOTE (Synthetic Minority Over-sampling Technique) en los datos de entrenamiento para mitigar el desbalance.
4.  **Análisis Exploratorio Adicional y Visualización:**
    *   Visualización de la matriz de correlación para identificar relaciones entre variables.
    *   Creación de boxplots y countplots para visualizar la relación de variables clave con la cancelación.
5.  **División de Datos:** Separación del conjunto de datos en conjuntos de entrenamiento y prueba.
6.  **Entrenamiento de Modelos Predictivos:** Entrenamiento de dos modelos de clasificación:
    *   Regresión Logística (sensible a la escala de los datos).
    *   Random Forest (menos sensible a la escala).
    Ambos modelos fueron entrenados con los datos de entrenamiento rebalanceados con SMOTE.
7.  **Evaluación de Modelos:** Evaluación del rendimiento de los modelos en el conjunto de prueba utilizando métricas adecuadas para datos desbalanceados (Precision, Recall, F1-Score, AUC).
8.  **Identificación de Factores Influyentes y Estrategias de Retención:** Análisis de la importancia de las características del modelo Random Forest y formulación de estrategias de retención basadas en los hallazgos clave.

## Resultados Clave

*   **Factores Influyentes en la Cancelación:** El análisis y los modelos identificaron varios factores clave asociados con una mayor propensión a la cancelación, incluyendo:
    *   Baja antigüedad (tenure).
    *   Altos cargos mensuales (monthlycharges).
    *   Servicio de internet de Fibra Óptica.
    *   Contratos de mes a mes.
    *   Método de pago: Cheque electrónico.
    *   Ciudadanos senior.
    *   Facturación sin papel.
    *   Falta de soporte técnico y seguridad en línea.
*   **Rendimiento del Modelo:** Ambos modelos, Regresión Logística y Random Forest, mostraron un rendimiento predictivo similar en la tarea de identificar clientes con riesgo de cancelación, con un área bajo la curva (AUC) superior a 0.80. La elección entre los modelos podría depender de si se prioriza la identificación de la mayor cantidad posible de canceladores (Recall) o la precisión en las predicciones de cancelación (Precision).

## Estrategias de Retención Propuestas

Basadas en los factores influyentes identificados, se proponen varias estrategias de retención, tales como:

*   Mejorar los programas de bienvenida y onboarding para nuevos clientes.
*   Revisar y optimizar las estructuras de precios.
*   Abordar problemas específicos del servicio de Fibra Óptica.
*   Promover activamente los contratos a largo plazo con incentivos.
*   Mejorar la experiencia del método de pago electrónico.
*   Desarrollar ofertas y soporte específicos para ciudadanos senior.
*   Comunicar el valor y facilitar el acceso a soporte técnico y seguridad en línea.

## Cómo Ejecutar el Cuaderno

1.  Abre el cuaderno en Google Colab.
2.  Asegúrate de tener conexión a internet para cargar los datos.
3.  Ejecuta cada celda de código secuencialmente. Las celdas están ordenadas para seguir el flujo del análisis y modelado.
4.  Los resultados de cada paso se mostrarán en la salida de las celdas.

Este cuaderno proporciona un análisis completo del churn de clientes y sirve como base para la implementación de estrategias de retención basadas en datos.
