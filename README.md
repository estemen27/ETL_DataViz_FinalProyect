# Herramientas de visualizacion - Proyecto Final 
  
El objetivo es **mostrar mediante un DashBoard informacion relacionada a futbolistas y el mercado de forma sencilla** mediante un pipeline reproducible basado en técnicas de ETL para ciencia de datos.

---

## Objetivos del Proyecto
- Construir un **pipeline ETL** (Extract, Transform, Load) para integrar datos de mercado y rendimiento.
- Implementar un entorno reproducible en **Docker** con persistencia en **PostgreSQL**.

---

## Estructura del Repositorio
├── data/ # Datos crudos y procesados
├── notebooks/ # Jupyter Notebooks
├── src/ # Código fuente ETL y consultas
├── Dockerfile # Imagen base para entorno reproducible
├── docker-compose.yml # Orquestación de contenedores (app + PostgreSQL)

---

## Instalación y Ejecución
### 1️Clonar el repositorio
```bash
git clone https://github.com/juangomcar/Bigdata-SoccerMarketAnalytics.git
cd Bigdata-SoccerMarketAnalytics
2️Levantar el entorno con Docker
bash
Copiar código
docker-compose up --build
Esto levanta:

JupyterLab en http://localhost:8888/lab

PostgreSQL en localhost:5432

Explorar los notebooks
Explorar archivos .py con la carga y las trasnformaciones
Abrir desde JupyterLab:

notebooks/eda.ipynb → Exploración de datos.



Autores
Juan Gómez – Cód. 286774
Esteban Bernal – Cód. 271930
Felipe Abella – Cód. 291513

Universidad de La Sabana – Facultad de Ingeniería
Noviembre 2025
