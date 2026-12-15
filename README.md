# Predicción de Personas Desaparecidas en Ecuador (2017–2025)

Sistema de aprendizaje profundo e inteligencia computacional que predice el estado de resolución de casos de personas desaparecidas en Ecuador mediante un Perceptrón Multicapa (MLP) optimizado con Algoritmos Genéticos (GA) y Enjambre de Partículas (PSO). Integra un pipeline completo de ETL, selección de características, explicabilidad (SHAP/LIME) y un tablero interactivo en Streamlit para análisis geoespacial y simulación de escenarios.

## Características principales

- **Pipeline ML completo y reproducible:** Ejecución secuencial automatizada de ETL, EDA, selección de variables, entrenamiento, evaluación comparativa e interpretabilidad desde `main.py`.
- **Optimización híbrida de hiperparámetros:** Comparación directa entre un modelo base MLP, un modelo híbrido **MLP + Algoritmo Genético (DEAP)** y un modelo **MLP + PSO**.
- **Explicabilidad (XAI):** Integración de **SHAP** y **LIME** para interpretar el impacto de las variables sociodemográficas y geográficas en cada predicción.
- **Aplicación web interactiva:** Dashboard multipágina en **Streamlit** con mapas geoespaciales (`Folium`), gráficos interactivos (`Plotly`), exportación de reportes (`FPDF2`, `XlsxWriter`) y soporte para aceleración GPU (CUDA).

## Stack tecnológico

- **Lenguaje:** Python 3.10+
- **Deep Learning y Optimización:** TensorFlow / Keras (`tensorflow[and-cuda]`), DEAP (Algoritmos Genéticos), Scikit-learn, Imbalanced-learn
- **Datos y Explicabilidad (XAI):** Pandas, NumPy, Joblib, SHAP, LIME
- **Visualización y Frontend:** Streamlit, Streamlit-Folium, Folium, Plotly, Matplotlib, Seaborn
- **Reportes y Despliegue:** FPDF2, OpenPyXL, XlsxWriter, WSL/Bash (`run_wsl.sh`)

## Estructura del proyecto

```text
Prediccion-de-Personas-Desaparecidas-en-Ecuador-2017-2025/
├── app/
│   ├── app.py                  # Punto de entrada del dashboard en Streamlit
│   └── pages/                  # Vistas multipágina de la aplicación
├── src/
│   ├── config.py               # Rutas y parámetros globales
│   ├── etl.py                  # Limpieza, transformación y balanceo de datos
│   ├── eda.py                  # Análisis exploratorio y generación de gráficos
│   ├── feature_engineering.py  # Selección de características
│   ├── model_base.py           # Entrenamiento del modelo MLP base
│   ├── model_hybrid.py         # Optimización MLP + Algoritmo Genético (GA)
│   ├── model_pso.py            # Optimización MLP + PSO
│   ├── evaluation.py           # Métricas comparativas y curvas de rendimiento
│   └── interpretability.py     # Pipeline de explicabilidad (SHAP / LIME)
├── Documentos/                 # Material técnico y documentación adicional
├── outputs/                    # Logs, figuras, reportes y artefactos generados
├── main.py                     # Orquestador del pipeline completo de entrenamiento
├── requirements.txt            # Dependencias del proyecto
└── run_wsl.sh                  # Script de ejecución en entorno WSL/Linux
```

## Capturas de pantalla

<img width="693" height="363" alt="image" src="https://github.com/user-attachments/assets/8763df9d-c587-4a1b-961b-59d6eac1df70" />
<img width="653" height="354" alt="image" src="https://github.com/user-attachments/assets/a96f4d73-193e-4b79-af5b-2f608b44e56e" />


## Instalación y ejecución local

1. **Clonar el repositorio y acceder al directorio:**
```bash
git clone https://github.com/Ordones18/Prediccion-de-Personas-Desaparecidas-en-Ecuador-2017-2025.git
cd Prediccion-de-Personas-Desaparecidas-en-Ecuador-2017-2025
```

2. **Crear y activar un entorno virtual:**
```bash
python -m venv .venv
# En Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# En Linux / WSL:
source .venv/bin/activate
```

3. **Instalar dependencias:**
```bash
pip install -r requirements.txt
```

4. **Ejecutar el pipeline de entrenamiento y evaluación:**
```bash
python main.py
```

5. **Iniciar la aplicación web en Streamlit:**
```bash
streamlit run app/app.py
```

## Autor

**Luis Gonzalo Ordoñez Yaguana** — Ciencia de Datos e IA (UNACH) | [LinkedIn](https://www.linkedin.com/in/luisordonez25) | [GitHub](https://github.com/Ordones18)
