# Calidad del agua en la costa del Río de la Plata

Análisis de la calidad del agua en la costa sur del Río de la Plata, entre Tigre y Berisso, entre 2018 y 2023, a partir de datos oficiales de monitoreo.

**Pregunta principal:** ¿Hay algún lugar y alguna época del año donde el agua esté en buen estado para nadar? ¿Mejoró en los últimos años?

## Datos

- **Fuente:** Subsecretaría de Ambiente, RIIGLO, vía [CIAM](https://ciam.ambiente.gob.ar/)
- **Período analizado:** 2018 a 2023

| Archivo | Contenido | Uso |
|---------|-----------|-----|
| `agc_p_indice_riodelaplata_estac_total.csv` | ICA por localidad, estación, año y temporada | Archivo original, entrada del notebook 01 |
| `ica_limpio.csv` | Mediciones con valor de ICA, generado por `01_limpieza` | Entrada de los notebooks 02 y 03 y del dashboard |

## Índice utilizado

El ICA (metodología CCME) va de 0 a 100. Un valor de 95 o más corresponde a la categoría Apta, es decir, agua apta para nadar. Por debajo de 95, el agua está deteriorada en algún grado.

## Notebooks

| Orden | Notebook | Contenido |
|-------|----------|-----------|
| 1 | `01_limpieza.ipynb` | Carga y limpieza de los datos originales |
| 2 | `02_alguna_vez_estuvo_bien.ipynb` | Mediciones Apta, y diferencias por localidad, estación y temporada |
| 3 | `03_mejoro.ipynb` | Evolución del ICA entre 2018 y 2023 |

## Resultados principales

- Entre 2018 y 2023 ninguna de las 823 mediciones llegó a 95.
- El ICA promedio bajó de 49,6 en 2018 a 45,6 en 2023, con subas y bajas en el medio.
- Ensenada tiene el promedio más alto por localidad (55,0) y Vicente López el más bajo (43,9).

## Dashboard en Power BI

El dashboard resume el análisis en una sola página, con filtros por año, localidad y temporada, tarjetas de indicadores y cuatro gráficos.

![Dashboard en Power BI](visuals/dashboard_powerbi.png)

Para abrirlo necesitás Power BI Desktop (gratuito, solo para Windows): [powerbi/proyecto_final.pbix](powerbi/proyecto_final.pbix).

## Cómo ejecutarlo

1. Clonar el repositorio: `git clone https://github.com/guillermina-gatti/proyecto-final-analisis-de-datos`
2. Entrar a la carpeta: `cd proyecto-final-analisis-de-datos`
3. Instalar las dependencias: `pip install pandas matplotlib jupyter`
4. Ejecutar los notebooks en orden, empezando por `notebooks/01_limpieza.ipynb`.

Los notebooks leen los CSV desde `data/` y guardan los gráficos en `visuals/`.

## Estructura

```
├── README.md
├── notebooks/       análisis, en orden
├── data/            CSV originales y ica_limpio.csv
├── visuals/         gráficos exportados y captura del dashboard
├── powerbi/         archivo .pbix del dashboard
├── slides/          presentación en PPTX
└── recursos/        glosario
```

## Entregables

- Presentación: [slides/Presentacion_calidad_del_agua.pptx](slides/Presentacion_calidad_del_agua.pptx)
- Dashboard: [powerbi/proyecto_final.pbix](powerbi/proyecto_final.pbix)
- Glosario: [recursos/glosario.md](recursos/glosario.md)

## Aclaración

Este análisis describe el estado del agua en las fechas de muestreo. No es una recomendación sanitaria. Para decisiones de salud, consultar a las autoridades sanitarias.

---
*Autora: Guillermina Gatti*
