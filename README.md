# 🌍 World Happiness Analysis (R)

Este repositorio contiene un análisis exhaustivo de los datos del **Informe Mundial de la Felicidad** (World Happiness Report), abarcando el periodo histórico de **2011 a 2024**. Utilizando el lenguaje de programación **R**, el proyecto explora cómo factores económicos, sociales y de salud influyen en la percepción del bienestar global.

🔗 **Repositorio:** [world-happiness-analysis-r](https://github.com/MirandaGomezM/world-happiness-analysis-r/)

**Nota:** Este análisis utiliza datos del repositorio de [PanosChatzi](https://raw.githubusercontent.com/PanosChatzi/world_happiness_report_2025/main/raw_data/world_happiness.xlsx) como fuente primaria.

## 🚀 Descripción del Proyecto

El análisis se centra en transformar datos complejos en visualizaciones e interpretaciones claras, siguiendo un flujo de trabajo de Ciencia de Datos:

1.  **Comprensión y Contexto:** Configuración del entorno y carga de librerías especializadas.
2.  **Data Understanding & Cleaning:** Auditoría de calidad de datos, manejo de valores nulos y normalización de variables.
3.  **Análisis por Clústeres:** Clasificación de países en grupos según sus perfiles de felicidad y factores determinantes.
4.  **Visualización Geográfica y Estadística:** Creación de mapas de calor y gráficos comparativos para identificar tendencias regionales.

## 🛠️ Tecnologías y Librerías

El proyecto ha sido desarrollado íntegramente en **R**, utilizando las siguientes herramientas:

* **Entorno:** Google Colab / Jupyter Notebook.
* **Manipulación de Datos:** `tidyverse` (`dplyr`, `tidyr`), `janitor`, `readxl`.
* **Visualización:** `ggplot2`, `ggcorrplot`.
* **Estadística:** `car`, análisis de correlaciones y agrupamiento (clustering).
* **Conectividad:** `httr` para la descarga automatizada de datasets.

## 📊 Hallazgos Clave

* **Europa del Norte y Occidental:** Concentra los puntajes más altos (superiores a 7), con una correlación directa entre el PIB y el apoyo social.
* **América Latina:** Muestra niveles de felicidad sólidos y resilientes, apoyados en factores de libertad y redes sociales, a pesar de tener un PIB menor al de regiones europeas.
* **África Subsahariana:** Presenta los mayores retos, con vulnerabilidades críticas en salud y economía que se reflejan en los puntajes más bajos del índice.
* **Asia:** Se identifica como la región con mayor heterogeneidad, con contrastes marcados entre potencias y países en situaciones de conflicto.

## 📋 Cómo utilizar este repositorio

1.  **Clonar el proyecto:**
    ```bash
    git clone [https://github.com/MirandaGomezM/world-happiness-analysis-r.git](https://github.com/MirandaGomezM/world-happiness-analysis-r.git)
    ```
2.  **Ejecución:**
    * Abre el archivo `WorldHappinessReport.ipynb` en Google Colab o en tu entorno local de Jupyter con kernel de R.
    * Ejecuta las celdas de forma secuencial. El script descargará automáticamente los datos necesarios desde las fuentes especificadas.

## 📂 Estructura de archivos

* `WorldHappinessReport.ipynb`: Notebook principal con el código, análisis y conclusiones.
* `README.md`: Documentación del proyecto.
