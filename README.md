# 💧 Calidad del agua en la costa del Río de la Plata

Análisis de la calidad del agua en la franja costera sur del Río de la Plata (Tigre a Berisso), 2018–2023, a partir de datos oficiales de monitoreo.

**Pregunta principal:** ¿Hay algún lugar y alguna época del año donde el agua esté en buen estado para nadar? ¿Mejoró en los últimos años?

## 📂 Datos

- **Fuente:** Subsecretaría de Ambiente, RIIGLO, vía [CIAM](https://ciam.ambiente.gob.ar/)
- **Período:** 2018–2023

**Archivos utilizados:**

| Archivo | Qué contiene | Para qué se usa |
|---------|--------------|-----------------|
| `agc_p_indice_riodelaplata_estac_total_3.csv` | ICA por localidad, estación, año y temporada | Archivo principal |
| `agc_p_indice_ica_promedio_total_2023_2025_1.csv` | Porcentaje de mediciones por categoría, 2023–2025 | Contraste con el resumen oficial |

## 🧪 Índice utilizado

ICA (metodología CCME), de 0 a 100. Un ICA de 95 o más se considera "apto" para nadar. Por debajo de 95, el agua está deteriorada en algún grado.

## 📓 Notebooks

| Orden | Notebook | Contenido |
|-------|----------|-----------|
| 00 | `00_introduccion.ipynb` | Pregunta, fuentes y explicación del ICA |
| 01 | `01_limpieza.ipynb` | Carga y limpieza de los datos originales |
| 02 | `02_alguna_vez_estuvo_bien.ipynb` | Cantidad de mediciones "Aptas" |
| 03 | `03_mejoro.ipynb` | Evolución del ICA entre 2018 y 2023 |
| 04 | `04_donde.ipynb` | Diferencias por localidad y estación |
| 05 | `05_cuando.ipynb` | Diferencias por temporada |
| 06 | `06_conclusiones.ipynb` | Respuesta a la pregunta principal y limitaciones |

## 🛠️ Stack

- Python 3.10+
- Pandas
- Matplotlib
- Power BI

## ▶️ Cómo ejecutarlo

1. Clonar el repositorio: `git clone https://github.com/guillermina-gatti/proyecto-final-analisis-de-datos`
2. Entrar a la carpeta: `cd proyecto-final-analisis-de-datos`
3. Instalar dependencias: `pip install pandas matplotlib jupyter`
4. Ejecutar los notebooks en orden, empezando por `notebooks/01_limpieza.ipynb`.

## 📁 Estructura

```
├── README.md
├── notebooks/       ← análisis en orden
├── data/            ← CSV originales y limpios
├── visuals/         ← gráficos exportados
├── slides/          ← presentación (.pptx y .pdf)
├── powerbi/         ← tablero de Power BI
└── recursos/        ← glosario
```

## 📦 Entregables

- Presentación: [slides/presentacion.pdf](slides/presentacion.pdf)
- Tablero Power BI: [powerbi/calidad_agua.pbix](powerbi/calidad_agua.pbix)
- Glosario: [recursos/glosario.md](recursos/glosario.md)

## ⚠️ Aclaración

Este análisis no es una recomendación sanitaria. "No apta" significa que el ICA está por debajo de 95 ese día, no mide el riesgo para la salud.

---
*Autora: Guillermina Gatti*
