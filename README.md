# Análisis de Consumo y Precios Eléctricos en España

Este proyecto realiza un análisis exploratorio de datos (EDA) sobre el consumo y precios de la electricidad en España, así como la generación por diferentes fuentes energéticas.

## 📊 Descripción del Proyecto

El objetivo principal es identificar patrones, tendencias y relaciones entre las variables del sector eléctrico español mediante el análisis de datos horarios que incluyen:

- Consumo eléctrico real
- Precios de la electricidad
- Generación por fuentes energéticas (renovables y no renovables)
- Previsiones de generación solar y eólica

## 📁 Estructura del Proyecto

```
PROYECTO_ENERGIA/
│
├── data/
│ ├── raw/ # Datos originales descargados
│ │ ├── energy_dataset.csv
│ │ └── final_dataset.csv
│ └── processed/ # Datos limpios y procesados
│ └── energy_spain_final.csv
│
├── notebooks/
│ └── eda_energia.ipynb # Notebook principal de análisis
│
├── informe/
│ ├── informe_final.md # Memoria del proyecto
│ ├── diccionario_variables.md # Descripción de variables
│ ├── README.txt # Información de la carpeta
│ └── figuras/ # Gráficos y visualizaciones
│ ├── evolucion_precio.png
│ ├── patron_horario.png
│ ├── mix_energetico.png
│ └── ...
│
├── dashboard/
│ └── energy_dashboard.pbix # Dashboard interactivo de Power BI
│
├── requirements.txt # Dependencias del proyecto
└── README.md # Este archivo
```

## ⚡ ¿Qué contiene cada carpeta?

- **data/raw/**: Datasets originales descargados (por ejemplo, `energy_dataset.csv`)
- **data/processed/**: Dataset limpio y ampliado (`energy_spain_final.csv`)
- **notebooks/**: Notebook de análisis exploratorio y generación de gráficos
- **informe/**: Memoria del proyecto, diccionario de variables y figuras
- **dashboard/**: Aquí se guardará el archivo de Power BI (.pbix)
- **requirements.txt**: Lista de librerías necesarias para ejecutar el notebook

## 🚀 Reproducibilidad

1. Instala las dependencias con:

```
   pip install -r requirements.txt
```

2. Ejecuta el notebook `notebooks/eda_energia.ipynb` para limpiar, analizar y generar los gráficos.

3. El archivo limpio estará en `data/processed/energy_spain_final.csv`.

4. Los gráficos se guardan en `informe/figuras/`.

5. El dashboard interactivo se realiza en Power BI usando el archivo limpio.

## 📈 Principales Hallazgos

- **Patrón horario**: Mayor consumo en horas punta (19-21h), menor en madrugada (3-6h)
- **Impacto renovables**: Mayor penetración de renovables se asocia con menores precios
- **Mix energético**: España mantiene un mix diversificado con creciente participación renovable
- **Correlación negativa**: Entre porcentaje de renovables y precio de la electricidad

## 🛠️ Tecnologías Utilizadas

- **Python**: Análisis de datos y visualizaciones
- **Pandas**: Manipulación y limpieza de datos
- **Matplotlib/Seaborn**: Generación de gráficos
- **Power BI**: Dashboard interactivo
- **Jupyter Notebook**: Entorno de desarrollo

## 📊 Dataset

- **Fuente**: Kaggle (`energy_dataset.csv`)
- **Período**: 2015-2018 (4 años completos)
- **Granularidad**: Datos horarios
- **Registros**: 50,000 filas × 20 columnas
- **Fuente original**: Red Eléctrica de España (REE)

## 📝 Autor

Proyecto realizado en 2025 para el proyecto de análisis de datos energéticos.
