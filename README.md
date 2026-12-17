# Calidad del agua en la costa del RÃ­o de la Plata

AnÃ¡lisis de la calidad del agua en la costa sur del RÃ­o de la Plata, entre Tigre y Berisso, entre 2018 y 2023, a partir de datos oficiales de monitoreo.

**Pregunta principal:** Â¿Hay algÃºn lugar y alguna Ã©poca del aÃ±o donde el agua estÃ© en buen estado para nadar? Â¿MejorÃ³ en los Ãºltimos aÃ±os?

## Datos

- **Fuente:** SubsecretarÃ­a de Ambiente, RIIGLO, vÃ­a [CIAM](https://ciam.ambiente.gob.ar/)
- **PerÃ­odo analizado:** 2018 a 2023

| Archivo | Contenido | Uso |
|---------|-----------|-----|
| `agc_p_indice_riodelaplata_estac_total.csv` | ICA por localidad, estaciÃ³n, aÃ±o y temporada | Archivo original, entrada del notebook 01 |
| `ica_limpio.csv` | Mediciones con valor de ICA, generado por `01_limpieza` | Entrada de los notebooks 02 y 03 y del dashboard |

## Ãndice utilizado

El ICA (metodologÃ­a CCME) va de 0 a 100. Un valor de 95 o mÃ¡s corresponde a la categorÃ­a Apta, es decir, agua apta para nadar. Por debajo de 95, el agua estÃ¡ deteriorada en algÃºn grado.

## Notebooks

| Orden | Notebook | Contenido |
|-------|----------|-----------|
| 1 | `01_limpieza.ipynb` | Carga y limpieza de los datos originales |
| 2 | `02_alguna_vez_estuvo_bien.ipynb` | Mediciones Apta, y diferencias por localidad, estaciÃ³n y temporada |
| 3 | `03_mejoro.ipynb` | EvoluciÃ³n del ICA entre 2018 y 2023 |

## Resultados principales

- Entre 2018 y 2023 ninguna de las 823 mediciones llegÃ³ a 95.
- El ICA promedio bajÃ³ de 49,6 en 2018 a 45,6 en 2023, con subas y bajas en el medio.
- Ensenada tiene el promedio mÃ¡s alto por localidad (55,0) y Vicente LÃ³pez el mÃ¡s bajo (43,9).

## Dashboard en Power BI

El dashboard resume el anÃ¡lisis en una sola pÃ¡gina, con filtros por aÃ±o, localidad y temporada, tarjetas de indicadores y cuatro grÃ¡ficos.

![Dashboard en Power BI](visuals/dashboard_powerbi.png)

Para abrirlo necesitÃ¡s Power BI Desktop (gratuito, solo para Windows): [powerbi/proyecto_final.pbix](powerbi/proyecto_final.pbix).

## CÃ³mo ejecutarlo

1. Clonar el repositorio: `git clone https://github.com/guillermina-gatti/proyecto-final-analisis-de-datos`
2. Entrar a la carpeta: `cd proyecto-final-analisis-de-datos`
3. Instalar las dependencias: `pip install pandas matplotlib jupyter`
4. Ejecutar los notebooks en orden, empezando por `notebooks/01_limpieza.ipynb`.

Los notebooks leen los CSV desde `data/` y guardan los grÃ¡ficos en `visuals/`.

## Estructura

```
â”œâ”€â”€ README.md
â”œâ”€â”€ notebooks/       anÃ¡lisis, en orden
â”œâ”€â”€ data/            CSV originales y ica_limpio.csv
â”œâ”€â”€ visuals/         grÃ¡ficos exportados y captura del dashboard
â”œâ”€â”€ powerbi/         archivo .pbix del dashboard
â”œâ”€â”€ slides/          presentaciÃ³n en PPTX
â””â”€â”€ recursos/        glosario
```

## Entregables

- PresentaciÃ³n: [slides/Presentacion_calidad_del_agua.pptx](slides/Presentacion_calidad_del_agua.pptx)
- Dashboard: [powerbi/proyecto_final.pbix](powerbi/proyecto_final.pbix)
- Glosario: [recursos/glosario.md](recursos/glosario.md)

## AclaraciÃ³n

Este anÃ¡lisis describe el estado del agua en las fechas de muestreo. No es una recomendaciÃ³n sanitaria. Para decisiones de salud, consultar a las autoridades sanitarias.

---
*Autora: Guillermina Gatti*

