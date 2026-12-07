# Predicción de la anemia en niños peruanos de 6 a 59 meses con aprendizaje automático: validación temporal con la ENDES 2024–2025

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24947944.svg)](https://doi.org/10.5281/zenodo.24947944)

**¿Qué factores individuales, maternos, del hogar y del entorno predicen la anemia en niños peruanos de 6 a 59 meses, y en qué medida el modelo entrenado con la ENDES 2024 mantiene su desempeño al validarse con la ENDES 2025?**

**Autores:** Lourdes Yosli Barturen Sánchez, Ivonne Musayón Oblitas y Luis Rueda Milachay
**Curso:** Ciencia de Datos e IA Aplicada – Escuela de Posgrado, Universidad Peruana Unión

## Resultados en línea

| Recurso | Enlace |
|---|---|
| Tablero de resultados | https://yosly89ba-star.github.io/Proyecto_grupo1CCI/analysis/dashboard.html |
| Informe reproducible (Quarto) | https://yosly89ba-star.github.io/Proyecto_grupo1CCI/analysis/exploraci%C3%B3n%20inicial.html |
| Versión archivada en Zenodo (v2.0.0, artículo final) | https://doi.org/10.5281/zenodo.24947944 |
| Todas las versiones en Zenodo | https://doi.org/10.5281/zenodo.24696128 |

**Hallazgos principales:** los siete modelos comparados tuvieron una discriminación moderada y similar (AUC ≈ 0,75); se eligió Elastic Net por parsimonia (AUC 0,755 en la prueba final; IC 95 %: 0,744 a 0,766). Con un umbral de 0,26, detectó al 80 % de los niños con anemia (especificidad 55 %). Entrenado con la ENDES 2024, mantuvo su desempeño en la ENDES 2025 (AUC 0,752). La edad del niño, la altitud de residencia y la anemia materna fueron las variables más influyentes. La auditoría de equidad mostró menor detección en niños de hogares menos pobres, urbanos, de baja altitud y de 24 a 59 meses.

## Datos

### Fuente principal: ENDES 2024 y 2025

| Campo | Detalle |
|---|---|
| Fuente | Encuesta Demográfica y de Salud Familiar (ENDES), INEI |
| Portal | https://proyectos.inei.gob.pe/microdatos/ (Consulta por encuestas → ENDES → anual) |
| Años | 2024 (código 968) y 2025 (código 1036) |
| Módulos | 1638 Peso y talla – Anemia · 1629 Características del hogar · 1630 Características de la vivienda · 1634 Inmunización y salud |
| Diseño | Muestreo probabilístico, bietápico y equilibrado |

### Archivos usados (7 por año)

| Archivo | Contenido | Llave | 2024 | 2025 |
|---|---|---|---|---|
| RECH6 | Niño < 5 años: hemoglobina, anemia, antropometría | HHID + HC0 | 20 290 | 19 298 |
| RECH5 | Mujer 12–49 años: anemia, IMC, embarazo | HHID + HA0 | 38 488 | 37 679 |
| REC44 | Puente entre el niño y su madre entrevistada | CASEID + HWIDX | 19 751 | 18 841 |
| REC43 | Diarrea y fiebre | CASEID + HIDX | 19 751 | 18 841 |
| REC95 | Hierro y control CRED | CASEID + IDX95 | 19 751 | 18 841 |
| RECH0 | Hogar: ponderación, área, altitud, UBIGEO | HHID | 37 390 | 37 331 |
| RECH23 | Vivienda: riqueza, agua, desagüe, combustible | HHID | 37 390 | 37 331 |

### Fuente complementaria: pobreza monetaria distrital

*Mapa de pobreza monetaria provincial y distrital 2018* del INEI (1 874 distritos), obtenido de forma reproducible con el paquete de R `perupobreza2018`. Se une a la ENDES por el código UBIGEO del hogar. Al ejecutar el reporte se guarda una copia en `data/raw/pobreza_distrital_2018.csv`.

> **Los microdatos no se incluyen en este repositorio.** Son del INEI, no tienen una licencia abierta declarada, contienen datos de salud de menores de edad (Ley N.° 29733) y RECH0 incluye coordenadas de los conglomerados. Para reproducir el trabajo, descárgalos del portal y colócalos sin modificar en `data/raw/2024/` y `data/raw/2025/`. El tablero y los informes muestran solo resultados agregados.

Los diccionarios de variables del INEI están en `docs/diccionarios_inei/`, solo como referencia.

## Estructura

```
Proyecto_grupo1CCI/
├── R/
│   ├── 00_paquetes.R                  # paquetes del proyecto
│   ├── union_2024.R                   # une los 7 archivos de 2024 → datos_2024.csv
│   ├── union_2025.R                   # une los 7 archivos de 2025 → datos_2025.csv
│   └── union_2024_2025.R              # apila los dos años → datos_2024_2025.csv
├── analysis/
│   ├── exploración inicial.qmd        # informe: limpieza, EDA, modelado e interpretación
│   ├── exploración inicial.html       # informe renderizado
│   ├── dashboard.qmd                  # tablero de resultados
│   ├── dashboard.html                 # tablero renderizado
│   └── estilo_congreso.scss           # estilo visual del tablero
├── notebooks/
│   ├── S3S4_parte2.ipynb              # comparación de modelos (árbol, Elastic Net, RF, XGBoost, LightGBM, stacking)
│   ├── S56_red_con_mis_datos.ipynb    # red neuronal densa frente a Elastic Net y Random Forest
│   └── S78_interpretacion_RF.ipynb    # umbral, SHAP, LIME y contrafactual
├── outputs/
│   └── figures/                       # figuras de interpretación (SHAP, curva ROC, matriz, red neuronal)
├── data/
│   ├── raw/                           # microdatos del INEI y pobreza distrital (no se versionan)
│   └── processed/                     # bases generadas por el código (no se versionan)
├── docs/
│   ├── diccionario_datos.csv          # diccionario del dataset curado
│   └── diccionarios_inei/             # diccionarios PDF del INEI, 2024 y 2025
├── renv.lock                          # versiones exactas de R y paquetes
├── requirements.txt                   # versiones de las librerías de Python
├── CITATION.cff                       # cómo citar este repositorio
├── LICENSE                            # licencia MIT (código)
└── README.md
```

## Cómo reproducir

### 1. Preparación de datos (R)

1. Clonar el repositorio y abrir `Proyecto_grupo1CCI.Rproj` en RStudio.
2. Ejecutar `renv::restore()` para instalar las versiones de `renv.lock`.
3. Descargar los 7 archivos de cada año y colocarlos en `data/raw/2024/` y `data/raw/2025/`.
4. Unir las bases, en orden:
   ```r
   source("R/union_2024.R")       # 20 290 filas, 48 columnas
   source("R/union_2025.R")       # 19 298 filas, 48 columnas
   source("R/union_2024_2025.R")  # 39 588 filas
   ```
5. Abrir `analysis/exploración inicial.qmd` y presionar **Render**. El reporte limpia los datos y documenta cada decisión (D01–D09), une la pobreza distrital por UBIGEO, verifica 5 reglas de validación, guarda el dataset curado en `data/processed/anemia_curado.rds` (35 974 niños de 6 a 59 meses) y genera el análisis exploratorio de las hipótesis H1 a H7.

### 2. Modelado e interpretación (Python, Google Colab)

1. Crear la versión anonimizada para el modelado, en la consola de R:
   ```r
   library(dplyr); library(readr)
   datos <- readRDS("data/processed/anemia_curado.rds")
   datos |>
     select(-id_nino, -conglomerado, -estrato, -peso, -UBIGEO) |>
     mutate(altitud_cat = recode(altitud_cat,
                                 "<1000" = "0-999 m", "1000-2499" = "1000-2499 m",
                                 "2500-3499" = "2500-3499 m", ">=3500" = "3500 m o mas")) |>
     write_csv("data/processed/anemia_modelo.csv", na = "")
   ```
2. Subir `anemia_modelo.csv` a Google Drive (de forma privada) y abrir los cuadernos de `notebooks/` en Colab.
3. Variable respuesta: `anemia`. Columnas excluidas: `anio`, `hb_ajustada`, `anemia_oms`, `hierro_7d` y `z_implausible`. Partición 75 % entrenamiento / 25 % prueba, validación cruzada estratificada de 5 pliegues. Semilla: **2026**.

### 3. Tablero

Abrir `analysis/dashboard.qmd` y presionar **Render** (requiere las figuras de `outputs/figures/`).

**Entorno:** R 4.5.2 (readr, dplyr, tidyr, ggplot2, knitr y perupobreza2018; versiones en `renv.lock`) y Python 3.13.18 en Google Colab (scikit-learn 1.6.1, shap 0.54.1, lime 0.2.0.1, XGBoost, LightGBM y Keras; versiones en `requirements.txt`).

## Estado

- [x] Entorno reproducible con renv
- [x] Integración de los 7 archivos por año y unión de 2024 y 2025
- [x] Limpieza: valores centinela, faltantes, atípicos y duplicados
- [x] Integración de la pobreza distrital (por UBIGEO)
- [x] Diccionario de datos y registro de decisiones
- [x] Análisis exploratorio orientado a hipótesis (H1–H7)
- [x] Modelado: comparación de siete modelos y red neuronal (validación cruzada y prueba final)
- [x] Interpretación: umbral, SHAP, LIME y contrafactual
- [x] Comunicación: informe Quarto y tablero de resultados
- [x] Archivo en Zenodo con DOI
- [x] Validación temporal: entrenamiento con 2024 y validación con 2025 (AUC 0,752; `notebooks/S910_auditoria_equidad.ipynb`)
- [x] Desempeño por área y altitud (equidad): auditoría por quintil, área, altitud, edad y sexo (`notebooks/S910_auditoria_equidad.ipynb`)

**Versiones:** `v1.0-unidad1` (cierre de la Unidad I) · `v1.0.0` (modelado e interpretación, archivada en Zenodo) · `v2.0.0` (artículo final: modelo Elastic Net, auditoría de equidad y validación temporal; DOI 10.5281/zenodo.24947944).

## Cómo citar

Barturen Sánchez, L. Y., Musayón Oblitas, I., & Rueda Milachay, L. (2026). *Predicción de la anemia en niños peruanos de 6 a 59 meses con aprendizaje automático: validación temporal con la ENDES 2024–2025* (v2.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.24947944

## Cita de los datos

Instituto Nacional de Estadística e Informática. (2020). *Mapa de pobreza monetaria provincial y distrital 2018*. INEI.

Instituto Nacional de Estadística e Informática. (2025). *Encuesta Demográfica y de Salud Familiar – ENDES 2024* [Conjunto de datos]. https://proyectos.inei.gob.pe/microdatos/

Instituto Nacional de Estadística e Informática. (2026). *Encuesta Demográfica y de Salud Familiar – ENDES 2025* [Conjunto de datos]. https://proyectos.inei.gob.pe/microdatos/

## Licencia

Código bajo licencia MIT. Los microdatos de la ENDES pertenecen al INEI y no se incluyen en este repositorio.
