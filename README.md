# ConnectaTel-analysis
Proyecto 6 - Analisis de una empresa de telecomunicaciones

# Análisis de una empresa de telecomunicaciones: ConnectaTel

Este repositorio contiene el análisis realizado para ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia.

## 🧠 Objetivo del análisis
Identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.
Etapas del análisis:
1.	Cargar y explorar
2.	Identificación de problemas de calidad
3.	Limpieza básica
4.	Summary statistics
5.	Visualización & outliers
6.	Segmentación
Se trabajó con tres fuentes de datos:
•	plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
•	users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
•	usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).
Se trabajó con información registrada hasta el año 2024, lo que permitió analizar el comportamiento del negocio dentro de ese periodo.

## 📂 Contenido del repositorio

- `notebooks/ Project-ConnectaTel.ipynb.ipynb`  → Notebook principal con limpieza, distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/drive/1c6zepB0ZJuP0YiWfLeodb3oQqQSgG3mm?usp=sharing)](URL_DEL_NOTEBOOK_EN_GITHUB)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/Project-ConnectaTel.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público
