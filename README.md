# 🎧 Manipulación de Datos — Análisis del Comportamiento Musical

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Pandas-Manipulación%20de%20Datos-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/Análisis-Limpieza%20%26%20EDA-orange" />
  <img src="https://img.shields.io/badge/Dataset-65k%20Registros-success" />
  <img src="https://img.shields.io/badge/Status-Proyecto%20Completado-brightgreen" />
</p>

---

## 📌 Descripción del Proyecto  

Este proyecto explora el comportamiento musical de los usuarios de dos ciudades ficticias:  
**Springfield** y **Shelbyville** 🎵🏙️

A partir del dataset `music_project_en.csv` (65.079 registros), se realiza:

- Limpieza y estandarización de datos  
- Identificación de valores ausentes y duplicados  
- Corrección de géneros musicales mal escritos  
- Análisis comparativo por ciudad y día de la semana  

El objetivo es determinar si el **comportamiento musical varía según la ciudad o el día**, respondiendo preguntas basadas en evidencia y manipulación profesional de datos.

## 🧰 Herramientas Utilizadas

- 🐍 **Python**
- 📚 **Pandas** — manipulación y preprocesamiento  
- 🔍 **EDA básico** — conteos, duplicados, limpieza
- 🗂️ **CSV dataset** modificado para entrenamiento

## 🧹 Limpieza y Preprocesamiento

### 📝 Corrección de encabezados
- Conversión a *lowercase*  
- Eliminación de espacios  
- Estandarización con snake_case (`user_id`)

### ❗ Valores ausentes
Reemplazados por `"unknown"` en:
- `track`
- `artist`
- `genre`

### 🔁 Duplicados
- Se eliminaron **3826 duplicados explícitos**
- Se corrigieron duplicados implícitos en géneros como:
  - `hip`, `hop`, `hip-hop` → `hiphop`

### 🧪 Validaciones
- Columnas como `day` y `time` están en formato textual  
- Se verificaron rangos válidos (horas 0–23, días 0–6 → Monday–Sunday)

## 🎧 Análisis Exploratorio (EDA)

### 🎶 Actividad por Ciudad
- 📍 **Springfield** tiene significativamente más reproducciones que Shelbyville.  
  Esto sugiere mayor cantidad de usuarios o mayor actividad musical.

### 📅 Actividad por Día
- Los **viernes** muestran mayor número de canciones reproducidas que los lunes.  
- Coincide con patrones reales: más actividad al acercarse el fin de semana.

### 🔀 Combinación — Ciudad + Día
Con la función personalizada `number_tracks(day, city)`:

| Ciudad       | Lunes | Viernes |
|--------------|-------|---------|
| Springfield  | 15,740 | 15,945 |
| Shelbyville  | 5,614  | 5,895  |

**Conclusión:** Springfield es más activa en ambos días, pero *en ambas ciudades los viernes hay más reproducción musical*.

## 🧾 Conclusiones Finales

✔️ Los usuarios de Springfield escuchan más música que los de Shelbyville.  
✔️ Se observa mayor actividad los viernes en ambas ciudades.  
✔️ Los datos presentaban problemas de formato, duplicados y valores ausentes, resueltos mediante:
- Normalización de encabezados  
- Reemplazo de nulos  
- Eliminación de duplicados  
- Corrección de valores incorrectos en `genre`

Estas acciones mejoraron significativamente la calidad del dataset y permitieron realizar un análisis confiable.

🎯 **Respuesta a la pregunta central:**  
Sí, **el comportamiento musical cambia según la ciudad y el día de la semana**.  
Springfield es consistentemente más activa y los viernes son el día con mayor reproducción musical.
