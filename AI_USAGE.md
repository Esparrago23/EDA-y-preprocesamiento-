# Declaración de Uso de Inteligencia Artificial Generativa (AI_USAGE.md)

En cumplimiento con los lineamientos académicos establecidos para el proyecto de Exploración y Preparación de Datos (EDA - Telco Customer Churn), se declara de manera transparente el uso de herramientas de Inteligencia Artificial Generativa para asistir en el desarrollo del código, análisis estadístico y estructuración del reporte ejecutivo.

---

## 1. Herramientas Empleadas
* **Modelo de Lenguaje:** Gemini / Asistente de IA Avanzado.
* **Interfaz de interacción:** Chat conversacional en tiempo real.

---

## 2. Fragmentos Asistidos y Justificación Técnica


### A. Ejercicio 2: Análisis Descriptivo y Regla de Han
* **Asistencia:** Interpretación conceptual del sesgo positivo (asimetría a la derecha) y fundamentación de por qué la mediana es una métrica de tendencia central más robusta que la media aritmética para representar al cliente "típico" en presencia de distribuciones sesgadas. Análisis de la distribución bimodal en la variable `tenure`.
* **Justificación:** Conectar las ecuaciones estadísticas con la interpretación del comportamiento real de los suscriptores.

### B. Ejercicio 3: Detección de Outliers con Regla 1.5 IQR
* **Asistencia:** Redacción de la justificación de negocio para conservar el 100% de los datos al arrojar 0% de outliers.
* **Justificación:** Comprender los límites operativos del negocio de telecomunicaciones (topes de tarifas y plazos máximos de antigüedad) que impiden matemáticamente la existencia de anomalías estadísticas.

### C. Ejercicio 4: Asociación de Variables (Pearson y Chi-cuadrado)
* **Asistencia:** 1. Resolución de un error en tiempo de ejecución (`ValueError: could not convert string to float: 'No'`) mediante la creación de un DataFrame temporal (`df_corr`) que mapeó inversamente las etiquetas binarias a variables indicadoras de tipo numérico entero (0 y 1) exclusivamente para el cálculo de la correlación de Pearson.
  2.diseño de la plantilla analítica para evaluar el rechazo de la hipótesis nula de independencia a través del test de Chi-cuadrado de independencia.
* **Justificación:** Permitir el procesamiento matricial de correlaciones lineales sin alterar de manera permanente las transformaciones del *Setup* orientadas al negocio.

---

## 3. Prompts Más Relevantes Utilizados

A continuación se enlistan las instrucciones clave proporcionadas a la IA para guiar la generación de código y análisis:

1. *"estoy en este apartado 3. Ejercicios a realizar Setup... lo modifique asi [código]... que es lo que debo hacer?"* -> Orientado a estructurar la bitácora de dimensiones y nulos.
2. *"checa el ejercicio dos, el pdf tiene ya todo el ejercicio dos que yo he avanzado checalo y dime que falta* -> Auditoría de calidad de las estadísticas descriptivas calculadas a mano.
3. *"explicame mejor esto ¿cual de las tres es mas asimetrica? ¿la media o la mediana describe mejor a un cliente «tipico»?"* -> Conceptualización teórica sobre asimetría matemática y robustez estadística.
4. *"explicame mejor lo de la independencia"* -> Comprensión profunda de la hipótesis nula y el p-value en pruebas no paramétricas de Chi-cuadrado.

---


