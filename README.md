# **Predicción de Capacidad Útil de Embalses usando Machine Learning**

## Contenido:
1. [Introducción](#introducción)
2. [Estructura del proyecto](#estructura-del-proyecto)
3. [Fuentes de Datos](#fuentes-de-datos)
4. [Instalación y Configuración](#instalación-y-configuración)
5. [Ejecución del Proyecto](#ejecución-del-proyecto)
6. [Modelos Implementados](#modelos-implementados)
7. [Resultados](#resultados)

## Introducción
Este proyecto desarrolla un sistema completo de extracción, transformación, análisis y predicción para la capacidad útil de los embalses del Sistema Interconectado Nacional (SIN) de Colombia. Integra múltiples fuentes de datos climáticas e hidrológicas para entrenar modelos de Machine Learning que permitan predecir el comportamiento de las reservas hídricas.

### Objetivos:
- Extraer y estandarizar datos de múltiples fuentes (ONI, PARATEC, SIMEM)
- Realizar análisis exploratorio de series temporales
- Implementar modelos de predicción (ARIMA, SARIMAX, LSTM)
- Evaluar correlaciones entre fenómenos climáticos (El Niño) y reservas hídricas

## **Estructura del proyecto**

``` bash
├── Data/
│   ├── Cleansed/           # Datos limpios y estandarizados
│   │   ├── ONI/
│   │   │   └── ONI_historico.xlsx
│   │   ├── PARATEC/
│   │   │   └── PARATEC_YYYY-MM-DD.xlsx
│   │   └── SIMEM/
│   │       ├── AportesHidricos.xlsx
│   │       ├── ListadoEmbalses.xlsx
│   │       └── ReservasHidraulicasEnergía.xlsx
│   ├── Raw/                # Datos crudos originales
│   │   ├── ONI/
│   │   ├── PARATEC/
│   │   └── SIMEM/
│   └── Results/            # Resultados procesados para modelos
│       ├── NotStandardized/
│       │   ├── EmbalsesAgregados.xlsx
│       │   └── EmbalsesNoAgregados.xlsx
│       └── Standardized/
│           ├── EmbalsesAgregados.xlsx
│           └── EmbalsesNoAgregados.xlsx
├── src/
│   ├── Analysis/
│   │   ├── ExploratoryAnalysis.ipynb    # Análisis exploratorio completo
│   │   └── TransformData.py             # Clase JoinData para transformación
│   ├── GetData/
│   │   ├── funciones.py                 # Funciones auxiliares y métricas
│   │   ├── ONI.py                       # Extractor de datos ONI
│   │   ├── PARATEC.py                   # Extractor de datos PARATEC
│   │   └── SIMEM.py                     # Extractor de datos SIMEM
│   ├── Models/
│   │   ├── ARIMA.ipynb                  # Modelo ARIMA
│   │   ├── SARIMAX.ipynb                # Modelo SARIMAX
│   │   └── LSTM.ipynb                   # Modelo LSTM
│   └── img/                             # Imágenes y gráficos
├── function_app.py         # Azure Function para automatización
├── host.json              # Configuración Azure Functions
├── local.settings.json    # Configuración local
├── requirements.txt       # Dependencias del proyecto
├── LICENCE
└── README.md
```

### Descripción de Carpetas:

#### **Data/**
Almacena todos los conjuntos de datos del proyecto organizados en tres niveles:
- **Cleansed/**: Datos procesados y estandarizados por fuente (ONI, PARATEC, SIMEM)
- **Raw/**: Datos originales sin procesar
- **Results/**: Datasets finales para entrenamiento de modelos (agregados y no agregados, estandarizados y sin estandarizar)

#### **src/**
Código fuente del proyecto organizado por funcionalidad:

- **GetData/**: Módulos de extracción de datos
  - `ONI.py`: Extrae índice oceánico del Niño desde NOAA
  - `PARATEC.py`: Obtiene parámetros técnicos de embalses desde XM
  - `SIMEM.py`: Descarga datos del Sistema de Información del Mercado Energético
  - `funciones.py`: Funciones de visualización y métricas de evaluación

- **Analysis/**: Análisis y transformación de datos
  - `ExploratoryAnalysis.ipynb`: Análisis exploratorio completo con:
    - Análisis de estacionalidad
    - Correlación lineal, cruzada y dinámica
    - Test de causalidad de Granger
  - `TransformData.py`: Clase `JoinData` para integrar y transformar datasets

- **Models/**: Implementación de modelos predictivos
  - `ARIMA.ipynb`: Modelo autoregresivo integrado de media móvil
  - `SARIMAX.ipynb`: ARIMA estacional con variables exógenas
  - `LSTM.ipynb`: Red neuronal recurrente de memoria a largo plazo

#### **function_app.py**
Azure Function para automatizar la extracción de datos desde SIMEM.

## **Fuentes de Datos**

### 1. **Oceanic Niño Index (ONI)**
- **Fuente**: [NOAA Climate Prediction Center](https://origin.cpc.ncep.noaa.gov/products/analysis_monitoring/ensostuff/ONI_v5.php)
- **URL Datos**: [oni.ascii.txt](https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt)
- **Descripción**: Índice oceánico del Niño - promedio móvil de 3 meses de anomalías de temperatura superficial del mar
- **Variables**:
  - `Date`: Fecha intermedia del promedio móvil
  - `SST`: Temperatura superficial del mar (Sea Surface Temperature)
  - `ANOM`: Anomalía de temperatura (ONI)

### 2. **PARATEC (Parámetros Técnicos del SIN)**
- **Fuente**: [XM S.A. E.S.P.](https://paratecbackend.xm.com.co)
- **API**: `https://paratecbackend.xm.com.co/reportehidrologia/api/Hydrology/ReservoirInfo`
- **Descripción**: Información técnica de embalses del Sistema Interconectado Nacional
- **Variables**:
  - `reservoir`: Nombre del embalse
  - `isReservoirAggregate`: Indica si es dato agregado
  - `latitude`, `longitude`: Coordenadas geográficas

### 3. **SIMEM (Sistema de Información del Mercado Energético Mayorista)**
- **Fuente**: [www.simem.co](https://www.simem.co/)
- **Librería**: `pydataxm`

#### 3.1 Listado de Embalses (Dataset: A0CF2A)
- Código y nombre de embalses del SIN

#### 3.2 Reservas Hidráulicas en Energía (Dataset: B0E933)
- **Variables principales**:
  - `VolumenUtilDiarioEnergia`: Volumen útil diario expresado en energía
  - `CapacidadUtilEnergia`: Capacidad útil del embalse
  - `VolumenTotalEnergia`: Volumen máximo almacenable
  - `VertimientosEnergia`: Vertimientos reportados
  - `RegionHidrologica`: Zona hidrológica

#### 3.3 Aportes Hídricos en Energía (Dataset: BA1C55)
- **Variables principales**:
  - `AportesHidricosEnergia`: Aportes hídricos en energía
  - `PromedioAcumuladoEnergia`: Promedio acumulado del mes
  - `MediaHistoricaEnergia`: Promedio histórico mensual
  - `CodigoSerieHidrologica`: Identificador de serie/río

## **Instalación y Configuración**

### Requisitos Previos
- Python 3.8 o superior
- pip (gestor de paquetes de Python)
- Entorno virtual (recomendado)

### Instalación

1. **Clonar el repositorio**:
```bash
git clone <repository-url>
cd Monografia
```

2. **Crear entorno virtual** (opcional pero recomendado):
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

3. **Instalar dependencias**:
```powershell
pip install -r requirements.txt
```

### Dependencias Principales
```
azure-functions      # Para Azure Functions
pandas              # Manipulación de datos
numpy               # Operaciones numéricas
pydataxm            # SDK para SIMEM
statsmodels         # Modelos estadísticos (ARIMA, SARIMAX)
scikit-learn        # Machine Learning y preprocesamiento
seaborn             # Visualización de datos
matplotlib          # Gráficos
```

## **Ejecución del Proyecto**

### 1. Extracción de Datos

#### Opción A: Usando las clases de extracción (Recomendado para actualizar datos)

```python
from src.GetData.ONI import DataOni
from src.GetData.PARATEC import DataPARATEC
from src.GetData.SIMEM import DataSIMEM
from datetime import date

# Extraer datos de ONI
DataOni().save_oni_data("Data/Cleansed/ONI/ONI_historico.xlsx")

# Extraer datos de PARATEC
DataPARATEC().save_paratec_data(f'Data/Cleansed/PARATEC/PARATEC_{date.today()}.xlsx')

# Extraer datos de SIMEM
simem = DataSIMEM()
simem.save_simem_data('Data')
```

#### Opción B: Usar datos existentes en `Data/Cleansed/`

Los datos ya limpios están disponibles en la carpeta `Data/Cleansed/` organizados por fuente.

### 2. Análisis Exploratorio y Transformación de Datos

Ejecutar el notebook completo en orden:

```powershell
jupyter notebook src/Analysis/ExploratoryAnalysis.ipynb
```

Este notebook realiza:
- Carga de datos limpios
- Análisis descriptivo de variables numéricas y categóricas
- Descomposición de series temporales (tendencia, estacionalidad, residuos)
- Análisis de correlación (lineal, cruzada, dinámica)
- Test de causalidad de Granger entre ONI y capacidad de embalses
- Generación de datasets finales para modelos

**O usar la clase de transformación directamente**:

```python
from src.Analysis.TransformData import JoinData

# Rutas a los archivos limpios
oni_path = 'Data/Cleansed/ONI/ONI_historico.xlsx'
paratec_path = 'Data/Cleansed/PARATEC/PARATEC_2025-05-17.xlsx'
simem_reservas_path = 'Data/Cleansed/SIMEM/ReservasHidraulicasEnergía.xlsx'
simem_aportes_path = 'Data/Cleansed/SIMEM/AportesHidricos.xlsx'
simem_embalses_path = 'Data/Cleansed/SIMEM/ListadoEmbalses.xlsx'

# Crear instancia y procesar datos
join_data = JoinData(oni_path, paratec_path, simem_reservas_path, 
                     simem_aportes_path, simem_embalses_path)

# Guardar datos procesados
join_data.save_data_not_agregate(stale=True)  # Datos sin agregar
join_data.save_data_agregate(stale=True)      # Datos agregados
```

Los archivos generados se guardan en:
- `Data/Results/NotStandardized/EmbalsesAgregados.xlsx`
- `Data/Results/NotStandardized/EmbalsesNoAgregados.xlsx`
- `Data/Results/Standardized/EmbalsesAgregados.xlsx` (normalizados con MinMaxScaler)
- `Data/Results/Standardized/EmbalsesNoAgregados.xlsx` (normalizados con MinMaxScaler)

### 3. Entrenamiento de Modelos

#### ARIMA
```powershell
jupyter notebook src/Models/ARIMA.ipynb
```
- Modelo autoregresivo integrado de media móvil
- Orden: (1,1,1)
- Datos de entrada: `VolumenUtilDiarioEnergia`

#### SARIMAX
```powershell
jupyter notebook src/Models/SARIMAX.ipynb
```
- ARIMA estacional con variables exógenas
- Orden: (1,1,1), Estacional: (1,1,1,12)
- Incluye componente estacional mensual

#### LSTM
```powershell
jupyter notebook src/Models/LSTM.ipynb
```
- Red neuronal recurrente de memoria a largo plazo
- Para patrones temporales complejos y no lineales

### 4. Azure Function (Opcional)

Para ejecutar la función de Azure localmente:

```powershell
func start
```

Esta función automatiza la extracción de datos de SIMEM (Aportes Hídricos).

## **Modelos Implementados**

### 1. ARIMA (AutoRegressive Integrated Moving Average)
- **Tipo**: Modelo estadístico de series temporales
- **Características**:
  - Captura autocorrelación en la serie temporal
  - Parámetros: p (AR)=1, d (I)=1, q (MA)=1
  - División: 80% entrenamiento, 20% validación
- **Variable objetivo**: `VolumenUtilDiarioEnergia`
- **Archivo**: `src/Models/ARIMA.ipynb`

### 2. SARIMAX (Seasonal ARIMA with eXogenous variables)
- **Tipo**: Extensión de ARIMA con componentes estacionales
- **Características**:
  - Incluye estacionalidad mensual (periodo=12)
  - Parámetros: order=(1,1,1), seasonal_order=(1,1,1,12)
  - Captura patrones recurrentes anuales
- **Variable objetivo**: `VolumenUtilDiarioEnergia`
- **Archivo**: `src/Models/SARIMAX.ipynb`

### 3. LSTM (Long Short-Term Memory)
- **Tipo**: Red neuronal recurrente profunda
- **Características**:
  - Captura dependencias temporales de largo plazo
  - Memoria de eventos pasados relevantes
  - Maneja no linealidades complejas
- **Estado**: En desarrollo
- **Archivo**: `src/Models/LSTM.ipynb`

## **Resultados**

### Hallazgos del Análisis Exploratorio

#### Correlaciones Identificadas:
1. **Correlación Lineal**: Matrices de correlación muestran relaciones entre variables climáticas e hidrológicas
2. **Correlación Cruzada**: Se identificaron desfases óptimos entre ONI y capacidad de embalses
3. **Correlación Dinámica**: Análisis con ventanas móviles de 30 días revela variaciones temporales en las relaciones

#### Test de Causalidad de Granger:
- Evalúa si el ONI (índice del Niño) es predictor útil de `VolumenUtilDiarioEnergia`
- Se analizan desfases (lags) de 1 a 5 períodos
- P-valores determinan significancia estadística de la relación causal

#### Estacionalidad:
- **ONI (SST)**: Modelo multiplicativo - variaciones estacionales proporcionales
- **ONI (ANOM)**: Modelo aditivo - incluye valores cercanos a cero
- **Reservas y Aportes**: Patrones estacionales claros identificados mediante descomposición

### Datasets Generados

Los datasets finales están listos para entrenamiento de modelos:

1. **EmbalsesAgregados.xlsx**: Datos agregados por fecha (todos los embalses combinados)
2. **EmbalsesNoAgregados.xlsx**: Datos por embalse individual y fecha
3. Versiones estandarizadas (MinMaxScaler) disponibles en carpeta `Standardized/`

Cada dataset incluye:
- Variables temporales (Año, Mes, Día)
- Variables climáticas (SST, ANOM del ONI)
- Variables hidrológicas (volúmenes, capacidades, aportes, vertimientos)
- Información geográfica (regiones hidrológicas, coordenadas)

## **Documentación Adicional**

- **Análisis detallado**: Ver `src/Analysis/ExploratoryAnalysis.ipynb`
- **Transformaciones**: Consultar `src/README.md` y `src/Analysis/TransformData.py`
- **Funciones auxiliares**: Revisar `src/GetData/funciones.py` (métricas y visualizaciones)

## **Contribuciones**

Este proyecto forma parte de una monografía de investigación sobre predicción de recursos hídricos en Colombia usando técnicas de Machine Learning.

## **Licencia**

Ver archivo `LICENCE` para detalles.

---

**Nota**: Asegúrese de tener acceso a internet para la extracción de datos de las APIs externas (NOAA, XM, SIMEM).
