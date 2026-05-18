# 🚲 Databricks & PySpark 2026 — Bike Data Lakehouse

Proyecto de Data Engineering end-to-end implementado en **Databricks**, siguiendo la **Arquitectura Medallión** (Bronze → Silver → Gold) sobre un dataset real de datos de bicicletas.

---

## 📌 Descripción

Este repositorio contiene notebooks de Databricks organizados en capas de transformación, desde la ingesta raw hasta datos listos para análisis. El proyecto está orientado al aprendizaje práctico de PySpark, Delta Lake y los patrones de diseño habituales en plataformas de datos modernas.

---

## 🏗️ Arquitectura

El proyecto sigue la **Arquitectura Medallión**, dividida en tres capas:

```
bike_lakehouse_2026/
├── Bronze/     → Ingesta de datos crudos y almacenamiento como tablas Delta
├── Silver/     → Limpieza, validación y transformación de datos
└── Gold/       → Modelo dimensional listo para BI y análisis
```

### 🥉 Bronze — Capa de ingesta
- Carga de ficheros fuente (CSV, JSON, etc.)
- Inferencia o aplicación de esquema
- Almacenamiento en tablas Delta sin transformar
- Añade metadatos de ingesta (timestamp, nombre del fichero fuente)

### 🥈 Silver — Capa de limpieza
- Eliminación de duplicados y nulos
- Casting de tipos de datos
- Estandarización y validación de campos
- Orquestación de notebooks mediante `dbutils.notebook.run`

### 🥇 Gold — Capa analítica
- Modelo dimensional (tablas de hechos y dimensiones)
- Transformaciones de negocio
- Tablas listas para su consumo en dashboards o queries SQL

---

## 🛠️ Tecnologías

| Herramienta | Uso |
|---|---|
| **Databricks** | Plataforma de ejecución y orquestación |
| **Apache Spark / PySpark** | Procesamiento distribuido de datos |
| **Spark SQL** | Transformaciones y consultas analíticas |
| **Delta Lake** | Formato de almacenamiento con ACID y versionado |
| **Unity Catalog** | Gobernanza y gestión del catálogo de datos |
| **Python** | Lógica auxiliar y funciones reutilizables |

---

## 📁 Estructura del repositorio

```
databricks-pyspark_2026/
├── bike_lakehouse_2026/
│   ├── Bronze/
│   │   ├── Ingest_*.ipynb              # Notebooks de ingesta por entidad
│   │   └── Orchestration_Bronze.ipynb  # Orquestador de la capa Bronze
│   ├── Silver/
│   │   ├── Transform_*.ipynb           # Notebooks de transformación por entidad
│   │   └── Orchestration_Silver.ipynb  # Orquestador de la capa Silver
│   └── Gold/
│       ├── Model_*.ipynb               # Tablas de hechos y dimensiones
│       └── Orchestration_Gold.ipynb    # Orquestador de la capa Gold
├── LICENSE
└── README.md
```

---

## 🚀 Cómo usar este repositorio

### Prerrequisitos

- Cuenta activa en [Databricks](https://databricks.com) (Community Edition, Azure, AWS o GCP)
- Conocimientos básicos de Python y SQL
- Familiaridad básica con PySpark (recomendado, no obligatorio)

### Pasos

1. **Clona o descarga** el repositorio en tu entorno local o impórtalo directamente en Databricks.

2. **Importa los notebooks** a tu workspace de Databricks:
   - En Databricks: `Workspace` → `Import` → selecciona los archivos `.ipynb`

3. **Configura las rutas base** en los notebooks ajustando la variable `base` con la ruta de tu workspace:
   ```python
   base = "/Workspace/Users/tu_email@dominio.com/databricks-pyspark_2026/bike_lakehouse_2026"
   ```

4. **Ejecuta en orden**:
   - Primero los notebooks de Bronze
   - Luego los de Silver
   - Finalmente los de Gold

   O usa los notebooks de **Orquestación** de cada capa para lanzarlos de forma encadenada.

---

## 📚 Conceptos que se trabajan

- Ingesta incremental y procesamiento batch con PySpark
- Patrones de diseño en Data Lakehouse (Medallion Architecture)
- Gestión de esquemas y evolución de Delta tables
- Reutilización de lógica mediante funciones auxiliares
- Orquestación de pipelines con `dbutils.notebook.run`
- Modelado dimensional para analítica (Star Schema)
- Gobernanza con Unity Catalog

---

## 🎯 Objetivo del proyecto

Este proyecto sirve como:

- 📖 **Material de aprendizaje** para quienes se inician en Databricks y PySpark
- 💼 **Proyecto de portfolio** para mostrar habilidades en Data Engineering
- 🧪 **Base práctica** para preparar certificaciones como *Databricks Certified Data Engineer Associate*

---

## 📄 Licencia

Distribuido bajo la licencia [MIT](./LICENSE). Puedes usar, modificar y compartir este proyecto libremente con la atribución correspondiente.

---

## ✍️ Autora

**Alicia Gil Matute**
[![GitHub](https://img.shields.io/badge/GitHub-aliciagilmatute-181717?style=flat&logo=github)](https://github.com/aliciagilmatute)
