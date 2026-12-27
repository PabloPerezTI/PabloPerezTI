<img src="assets/hero-es.svg" width="100%" alt="Pablo Pérez, data engineer en Sevilla, España. Banner animado donde los datos en bruto atraviesan las capas bronce, plata y oro y salen limpios.">

[English](README.md) | **Español**

Soy data engineer con tres años en consultoría. Desarrollo y optimizo pipelines de PySpark para un cliente de banca, donde también trabajé con Databricks: declarative pipelines, Lakeflow Jobs y Unity Catalog sobre AWS. Antes construí un pipeline event-driven en AWS con Lambda, Glue y EventBridge.

Me gusta la parte poco vistosa que hace que los datos sean fiables: reglas de identidad para fuentes que no tienen clave, controles de calidad que ponen en cuarentena las filas malas en lugar de descartarlas sin avisar, y un linaje que se pueda seguir de verdad.

<img src="assets/about-es.svg" width="100%" alt="Sobre mí como consulta SQL. Nombre: Pablo Pérez. Rol: Data Engineer en Accenture. Ubicación: Sevilla, España. Experiencia: 3 años entre NTT Data, Izertis y Accenture. Trabaja con PySpark, Databricks, Delta Lake y AWS. Construyendo el Madrid Real Estate Lakehouse. Aprendiendo RAG, agentes LLM y MLOps en Databricks. Habla español e inglés.">

## Proyectos destacados

<p>
  <a href="https://github.com/PabloPerezTI/real-estate-lakehouse"><img src="assets/project-lakehouse-es.svg" width="49%" alt="Madrid Real Estate Lakehouse: lakehouse batch y streaming en Databricks para un portal inmobiliario tipo Idealista"></a>
  <a href="https://github.com/PabloPerezTI/databricks-lakebase-tickets-app"><img src="assets/project-tickets-es.svg" width="49%" alt="Lakebase Tickets App: prototipo de sistema de tickets de soporte en Databricks Apps y Lakebase"></a>
</p>

**[Madrid Real Estate Lakehouse](https://github.com/PabloPerezTI/real-estate-lakehouse)** es donde practico el trabajo de plataforma de principio a fin. Carga una vez unos 21.000 anuncios reales de Madrid y después ingiere un flujo de eventos simulados del portal (cambios de precio, anuncios nuevos, retiradas y cambios en los pisos) que un simulador con estado deja en S3. La pipeline corre sobre Lakeflow Spark Declarative Pipelines: plata manda las filas malas a tablas de cuarentena en lugar de descartarlas, y oro es un modelo en estrella con una tabla de hechos de cambios de precio y una dimensión de propiedad que guarda su historial (SCD2 con AUTO CDC). Todo está definido como código con Declarative Automation Bundles, con catálogos separados de dev y prod, y un Lakeflow Job lanza la pipeline cuando llegan ficheros nuevos. GitHub Actions pasa los tests unitarios en cada pull request, y nada llega a main si fallan. Oro corre de momento en dev; lo siguiente es el despliegue automático a prod. El README del proyecto explica las principales decisiones de modelado, incluida la clave de propiedad derivada por hash para una fuente que no tiene clave natural.

**[Lakebase Tickets App](https://github.com/PabloPerezTI/databricks-lakebase-tickets-app)** es un prototipo inicial de sistema de tickets de soporte preparado para correr como Databricks App. La capa de datos ya está: un servicio en Flask se conecta a Lakebase (Postgres gestionado) a través de un secret scope y toma la identidad del usuario de las cabeceras que reenvía la app. Lo siguiente son los endpoints de tickets.

## Stack

<img src="assets/stack-es.svg" width="100%" alt="Stack técnico por fase del pipeline. Ingesta: Auto Loader, AWS Glue, AWS Lambda, Amazon EventBridge. Procesado: PySpark, Spark SQL, Declarative Pipelines, Python. Almacén y gobierno: Delta Lake, Unity Catalog, Amazon S3, PostgreSQL. Orquestación: Lakeflow Jobs, Asset Bundles, GitHub Actions, Apache Airflow. Consumo: Amazon Athena, Amazon QuickSight, Databricks Apps, Flask.">

## Certificaciones

<img src="assets/certs-es.svg" width="100%" alt="Certificaciones: AWS Certified Data Engineer Associate, Databricks Certified Data Engineer Associate, Databricks Certified Associate Developer for Apache Spark, Snowflake SnowPro Core.">

## Contribuciones

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PabloPerezTI/PabloPerezTI/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PabloPerezTI/PabloPerezTI/output/snake-light.svg">
  <img alt="Gráfico de contribuciones que se va comiendo una serpiente, coloreado de bronce a oro según la actividad" src="https://raw.githubusercontent.com/PabloPerezTI/PabloPerezTI/output/snake-light.svg">
</picture>

## Contacto

Encantado de hablar de diseño de lakehouses, Databricks o cualquier cosa de data engineering. Escríbeme a [pabloperezorti@gmail.com](mailto:pabloperezorti@gmail.com).
