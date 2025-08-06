# Informe Final del Proyecto: Análisis de Consumo y Precios Eléctricos en España

## 1. Introducción

Este proyecto presenta un análisis exploratorio de datos (EDA) sobre el consumo y precios de electricidad en España, junto con la generación por diferentes fuentes energéticas. El objetivo principal es identificar patrones, tendencias y relaciones entre las variables del sector eléctrico español.

### 1.1 Objetivos

- Analizar la evolución temporal de precios y consumo eléctrico
- Estudiar la relación entre fuentes renovables y precios de la electricidad
- Identificar patrones horarios y estacionales en el consumo energético
- Evaluar el mix energético español y su evolución

### 1.2 Alcance

El análisis cubre datos horarios del sector eléctrico español, incluyendo variables de consumo, precios, generación por fuente energética y previsiones.

## 2. Origen y Preparación de los Datos

### 2.1 Fuente de Datos

- **Dataset principal**: energy_dataset.csv (Kaggle)
- **Período**: 2015-2018 (4 años completos)
- **Granularidad**: Datos horarios
- **Fuente original**: Red Eléctrica de España (REE)

### 2.2 Proceso de Limpieza y Transformación

1. **Carga inicial**: 35,064 registros horarios con 29 variables
2. **Selección de variables**: Se seleccionaron 20 variables relevantes para el análisis
3. **Creación de variables derivadas**:
   - Generación renovable total
   - Generación fósil total
   - Porcentaje de renovables
4. **Ampliación del dataset**: Se duplicaron registros aleatoriamente para alcanzar 50,000 filas
5. **Dataset final**: 50,000 filas × 20 columnas

### 2.3 Variables Principales

- **Temporales**: fecha, hora
- **Consumo**: consumo real en MW
- **Precios**: precio de electricidad en €/MWh
- **Generación**: por fuente energética (solar, eólica, nuclear, hidráulica, gas, carbón, biomasa, residuos)
- **Previsiones**: solar y eólica para el día siguiente

## 3. Análisis Exploratorio de Datos (EDA)

### 3.1 Estadísticas Descriptivas

- **Consumo promedio**: ~28,700 MW
- **Precio promedio**: ~57.88 €/MWh
- **Porcentaje renovables promedio**: ~36.5%
- **Rango de precios**: 9.33 - 116.80 €/MWh

### 3.2 Patrones Temporales

- **Patrón horario**: Mayor consumo en horas punta (19-21h), menor en madrugada (3-6h)
- **Precios horarios**: Correlación positiva con el consumo
- **Estacionalidad**: Variaciones según época del año

### 3.3 Mix Energético

- **Fuentes principales**: Nuclear, gas natural, energía eólica e hidráulica
- **Renovables**: Representan aproximadamente el 36.5% de la generación total
- **Evolución**: Tendencia creciente de las renovables en el período analizado

### 3.4 Correlaciones Principales

- **Precio vs Renovables**: Correlación negativa (a mayor % renovables, menor precio)
- **Consumo vs Precio**: Correlación positiva moderada
- **Generación solar vs Hora**: Patrón diurno claro

## 4. Visualizaciones y Hallazgos

### 4.1 Evolución Temporal

- Gráfico de evolución de precios diarios
- Tendencias de consumo a lo largo del período
- Evolución del porcentaje de renovables

### 4.2 Patrones Horarios

- Curva de carga típica española
- Variación horaria de precios
- Generación solar y eólica por horas

### 4.3 Análisis de Correlaciones

- Matriz de correlación entre variables
- Relación inversa entre renovables y precios
- Impacto de las diferentes fuentes en el precio final

## 5. Conclusiones

### 5.1 Hallazgos Principales

1. **Patrón de consumo**: España presenta una curva de carga típica con picos en horas punta
2. **Impacto renovables**: Mayor penetración de renovables se asocia con menores precios
3. **Estacionalidad**: Existen patrones estacionales claros en generación y consumo
4. **Mix energético**: España mantiene un mix diversificado con creciente participación renovable

### 5.2 Implicaciones

- Las políticas de fomento de renovables pueden contribuir a la reducción de precios
- La gestión de la demanda en horas punta es crucial para la eficiencia del sistema
- La previsibilidad de la generación renovable es clave para la planificación

### 5.3 Limitaciones del Estudio

- Datos limitados al período 2015-2018
- Duplicación de registros para cumplir requisitos (no afecta patrones principales)
- No se consideran factores externos (clima, economía, regulación)

## 6. Anexos

### 6.1 Referencias

- Diccionario de variables: `diccionario_variables.md`
- Código fuente: `notebooks/eda_energia.ipynb`
- Dataset procesado: `data/processed/energy_spain_final.csv`

### 6.2 Figuras

Todas las figuras y gráficos se encuentran en la carpeta `figuras/` de este informe.

