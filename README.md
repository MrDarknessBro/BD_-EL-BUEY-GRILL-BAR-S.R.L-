# BD - El Buey Grill & Bar S.R.L.

Proyecto académico y aplicado de **Inteligencia de Negocios (BI)**, **modelado de datos** y **evaluación de escalabilidad / Big Data** desarrollado para **El Buey Grill & Bar S.R.L.** (Cajamarca, Perú) en el marco del curso *Base de Datos Avanzadas y Big Data* (NRC 16811 — Universidad Privada del Norte, período 2026-2).

El objetivo central del repositorio es consolidar la base de datos operativa, automatizar los procesos de extracción, transformación y carga (`ETL/ELT`), evaluar el rendimiento ante distintos volúmenes de datos y presentar tableros analíticos que apoyen la toma de decisiones del negocio.

---

## Descripción del proyecto

La operación del restaurante abarca consumo en salón, delivery y recojo, involucrando ventas, pedidos, compras, inventario, productos, proveedores y personal. Este repositorio reúne los componentes técnicos del sistema de información y analítica de **El Buey Grill & Bar S.R.L.**, articulando:

- **Capa transaccional (`OLTP`):** Base de datos relacional en SQL Server (`buey.bak` / scripts DDL y DML) con tablas normalizadas, restricciones de integridad, vistas, funciones, procedimientos almacenados y triggers de control y auditoría.
- **Solución de Inteligencia de Negocios (`BI`):** Modelo dimensional en estrella (`stg` / `dw`) con procesos `ETL/ELT`, registro de ejecuciones y errores, y dashboard interactivo en **Power BI Desktop** (`BIRESTAURANTE.pbix`).
- **Capa de procesamiento escalable y análisis (`Big Data` / `PySpark`):** Escenarios de prueba con volúmenes escalados (`1x`, `2x`, `5x`), tablas particionadas e índices columnstore en SQL Server junto con análisis y visualizaciones en `PySpark_el_buey.ipynb` y Python (`matplotlib`).
- **Documentación y entregables finales:** Informe técnico final, informe de medición completado y presentación de sustentación.

---

## Arquitectura y entregables principales

- **Base de datos y programación SQL (`SQL Server`):** Respaldo de base de datos (`buey.bak`), scripts DDL/DML, procesos `ETL/ELT`, vistas, funciones y triggers orientados a garantizar la integridad de los datos y separar la carga transaccional de la analítica.
- **Business Intelligence y visualización (`BIRESTAURANTE.pbix`):** Modelo semántico y dashboard interactivo en Power BI para analizar ventas, productos y categorías, medios de pago/modalidades, compras y proveedores, e inventario/consumo de insumos *(descarga el archivo mediante **View raw** y ábrelo en **Power BI Desktop** para interactuar con filtros y medidas)*.
- **Procesamiento y análisis con PySpark (`PySpark_el_buey.ipynb`):** Cuaderno interactivo para procesamiento, exploración y visualización de datos.
- **Informe final del proyecto (`2026-2_ISC-Informe_Proyecto_Final_BASAV2_Grupo4.pdf`):** Documento técnico completo con el diseño de ingeniería, diseño experimental, implementación, análisis de resultados, conclusiones y anexos.
- **Informe de medición (`EF_Informe_Medicion_BASAV_Completado.pdf`):** Registro y evaluación de las mediciones y pruebas del proyecto.
- **Presentación final (`Base_de_datos_final_PPT.pdf`):** Material de apoyo para la sustentación del proyecto.

---

## Vista previa del dashboard

<img width="1470" height="826" alt="image" src="https://github.com/user-attachments/assets/903b106c-92a9-4ae9-8e37-c38e624944cc" />
<img width="1470" height="826" alt="image" src="https://github.com/user-attachments/assets/735f4517-9d4b-4d33-98b1-b06ebb8ee950" />
<img width="1471" height="817" alt="image" src="https://github.com/user-attachments/assets/43a71d8f-62f6-429e-bcf7-8f3cf0c31785" />
<img width="1471" height="825" alt="image" src="https://github.com/user-attachments/assets/76458409-1e0c-49e5-a3d1-caa8ef2f3626" />

---

## Guía de ejecución y uso

### 1. Base de datos en SQL Server
1. Abre **SQL Server Management Studio (SSMS)** y conéctate a tu instancia local de **SQL Server**.
2. Restaura el respaldo `buey.bak` (o ejecuta los scripts SQL correspondientes según el entorno).
3. Ejecuta los scripts de esquema, carga (`ETL/ELT`), consultas analíticas o escenarios de prueba según corresponda.

### 2. Tablero en Power BI
1. Descarga `BIRESTAURANTE.pbix` desde el repositorio utilizando **View raw**.
2. Ábrelo en **Power BI Desktop**.
3. Actualiza o verifica la cadena de conexión hacia tu instancia local de SQL Server si fuese necesario y recorre las páginas del informe.

### 3. Notebook con PySpark
1. Abre `PySpark_el_buey.ipynb` en **Google Colab**, **Jupyter** o **Visual Studio Code**.
2. Asegúrate de contar con el entorno de Python y Apache Spark / PySpark configurado.
3. Ejecuta las celdas en orden para reproducir el procesamiento y las gráficas.

### 4. Documentación y sustentación
- Consulta `2026-2_ISC-Informe_Proyecto_Final_BASAV2_Grupo4.pdf` para revisar el informe técnico completo.
- Revisa `EF_Informe_Medicion_BASAV_Completado.pdf` para las mediciones del proyecto y `Base_de_datos_final_PPT.pdf` para la presentación.

---

## Tecnologías y herramientas

- **Base de datos y BI:** Microsoft SQL Server, T-SQL, Power BI Desktop (DAX)
- **Procesamiento y visualización:** Python (`pandas`, `matplotlib`), Apache Spark / PySpark
- **Control de versiones y documentación:** Git, GitHub

---

## Autores (Grupo 4)

- Aquino Romero, Dani Jhoel
- Guevara Julcamoro, Diego Joel
- Navarro Becerra, Jhoel Addison Fidel
- Tasilla Choroco, Richar Edgar
- Tomanguilla Vega, Renato Franchesco
- Vasquez Diaz, Nicolas Neil
