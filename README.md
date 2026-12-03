# ¿Qué tan seguro es Chile?

**Análisis integrado de delincuencia y siniestros viales en Chile**

Proyecto del *Taller de Obtención y Preparación de Datos* · Ingeniería Civil en Informática · Universidad del Desarrollo · Semestre 2026-1

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow)

---

## Descripción

La seguridad es una de las principales preocupaciones ciudadanas en Chile. Este proyecto cruza dos fuentes oficiales para estudiar dos caras de la inseguridad, la **delincuencia** y la **accidentabilidad vial**, y comparar a nivel comunal y regional dónde se concentran, cómo han evolucionado y si están relacionadas.

Todo el trabajo se hace en un notebook de Jupyter con `pandas`, `matplotlib` y `seaborn`: exploración, limpieza, análisis univariado, bivariado y multivariado, y construcción de KPIs propios.

## Preguntas de investigación

1. **Distribución territorial:** ¿la inseguridad delictual y la vial se concentran en las mismas comunas y regiones?
2. **La pandemia como experimento natural:** ¿qué efecto tuvo el COVID-19 (2020–2021) sobre los distintos tipos de delito?
3. **Perfil del siniestro grave:** ¿existe un perfil típico (momento, causa y tipo) del siniestro vial grave o fatal en zonas urbanas?
4. **Delincuencia y accidentabilidad:** ¿las comunas con más delitos violentos también tienen más siniestros graves?
5. **Proyección 2025:** ¿se puede estimar el total de delitos de 2025 con un método simple, sin modelos de machine learning?

## Datos

| Archivo | Fuente | Período | Registros | Unidad de observación |
|:---|:---|:---|---:|:---|
| `cead_delincuencia_chile.parquet` | CEAD, Ministerio del Interior | ene 2018 – jun 2025 | 931.580 | Casos policiales de un tipo de delito, en una comuna y un mes |
| `siniestro_urbano_2024.csv` | CONASET, Ministerio de Transportes | ene – dic 2024 | 55.663 | Un siniestro vial en zona urbana |
| `Diccionarios_TOPD2026-1_Proyecto.xlsx` | Curso | — | — | Diccionario de variables de ambos datasets y de su cruce |

Ambos datasets se pueden cruzar con los **códigos únicos territoriales** (`cut_comuna`/`CUT_COM` y `cut_region`/`CUT_REG`), que son más confiables que los nombres porque estos vienen escritos con distinto formato en cada fuente.

## Hallazgos de la exploración inicial

- **CEAD:** abarca 345 comunas, 16 regiones y 30 tipos de delito. Los más registrados son *amenazas*, *violencia intrafamiliar* y *consumo de alcohol y drogas en la vía pública*.
- **2025 está incompleto** (solo hasta junio), así que para compararlo con otros años hay que usar los mismos meses (enero a junio).
- **Siniestros 2024:** 312 comunas, 7 tipos y 13 causas. Predominan las colisiones, y la causa más frecuente es la *imprudencia del conductor*. La Región Metropolitana concentra cerca del 36 % de los casos.
- **Calidad de datos:** la columna `Hora` no sirve (todos sus valores son `1899/12/30 00:00:00`), por lo que los análisis horarios usan `Hora_aprox`, que tiene alrededor de 0,5 % de nulos.
- **Limitaciones de las fuentes:** el CEAD registra solo casos policiales, de modo que la "cifra negra" de delitos no denunciados queda fuera, y el dataset de CONASET incluye solo siniestros en zona urbana.

## Estructura del repositorio

```text
.
├── TOPD2026-01_Proyecto_Seguridad_Chile.ipynb   # Notebook principal del análisis
├── cead_delincuencia_chile.parquet              # Delitos (CEAD)
├── siniestro_urbano_2024.csv                    # Siniestros viales urbanos (CONASET)
├── Diccionarios_TOPD2026-1_Proyecto.xlsx        # Diccionario de datos
├── requirements.txt                             # Dependencias de Python
└── README.md
```

## Cómo ejecutarlo

Requiere **Python 3.12 o superior**, porque el notebook usa f-strings con comillas anidadas.

```bash
git clone https://github.com/FeliRow196/proyecto_obtencion_datos.git
cd proyecto_obtencion_datos

python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook TOPD2026-01_Proyecto_Seguridad_Chile.ipynb
```

Los datos ya vienen en el repositorio, así que no hace falta descargar nada más.

## Estado del proyecto

| Etapa | Contenido | Estado |
|:---|:---|:---|
| **Entrega 1** · Exploración inicial | Carga de datos, exploración técnica (preguntas 1 a 8), hipótesis y reflexión crítica | ✅ Completa |
| | Primeras visualizaciones (preguntas 13 y 14) | ✅ Completa |
| | Comparación regional e interpretaciones (preguntas 15 y 16) | 🚧 En progreso |
| **Entrega 2** · Análisis en profundidad | Limpieza, análisis univariado, bivariado y multivariado, KPIs y proyección 2025 | ⏳ Pendiente |
| **Presentación oral** | Exposición de resultados | ⏳ Pendiente |

## Autores

- **Felipe Rubilar Quiroz** · [@FeliRow196](https://github.com/FeliRow196)
- **Francisco Araya Neira** · [@franaraynei-del](https://github.com/franaraynei-del)

---

<sub>El enunciado y la plantilla del notebook fueron entregados por el curso. Los datos provienen de fuentes públicas del Estado de Chile (CEAD y CONASET).</sub>
