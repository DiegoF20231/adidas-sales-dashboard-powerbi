 # # 📊 Adidas Sales Dashboard

> Dashboard interactivo en Power BI para analizar el rendimiento comercial, la estacionalidad y la rentabilidad de las ventas de Adidas en Estados Unidos durante 2020 y 2021.

[Vista previa del dashboard](images/dashboard_img.png)

## 📌 Resumen

\[2–3 líneas sobre el problema o la pregunta de negocio que resuelve el proyecto y el conjunto de datos que usa.\]

**Preguntas que responde el dashboard:**

- ¿Cuál es la evolución mensual de las ventas y en qué meses se concentran los picos estacionales de demanda?
- ¿Qué regiones y estados de EE. UU. lideran la generación de ingresos y qué participación tiene cada zona?
- ¿Cuáles son las líneas de producto más vendidas y qué socios comerciales (*retailers*) aportan mayor volumen de ventas?
- ¿Cómo se comporta el margen operativo promedio frente al volumen de unidades vendidas al filtrar por año, mes o región?

## 🗂️ Datos

| Fuente | Descripción | Enlace |
 | --- | --- | --- |
 | Adidas Sales Dataset | Contiene registros transaccionales de ventas de Adidas en EE. UU. (9.652 filas y 14 columnas originales). | [Kaggle - Adidas Sales Dataset](https://www.kaggle.com/datasets/heemalichaudhari/adidas-sales-dataset) |

## 🔄 Transformación (Power Query)

- **Limpieza y tipado de datos:** Estandarización de tipos de datos (fechas, decimales y enteros), eliminación de registros duplicados para construir las tablas maestras y deshabilitación de carga de la tabla base (\`Sales Original\`) para optimizar el rendimiento del modelo.

- **Recálculo de métricas y modelado:** Corrección del error de escala en origen recalculando \`Total\_Sales\` (\`Price per Unit \* Units Sold\`) y \`Operating\_Profit\` (\`Total\_Sales \* Operating Margin\`). Además, se unificó la jerarquía geográfica (\`Region\`, \`State\`, \`City\`) en una sola dimensión, se generaron llaves sustitutas (\*Index\*) para resolver IDs duplicados en los \*retailers\* y se cruzaron las dimensiones mediante \*Merge Queries\* con \`Fact\_Sales\`.

- **Tabla calendario:** Generada dinámicamente en DAX (\`Dim\_Calendar\`) cubriendo años completos (2020–2021) con jerarquías temporales (\`Year\`, \`Semestre\`, \`Cuatrimestre\`, \`Trimestre\`, \`Month Number\`, \`Month Name\`, \`Year-Month\`) y ordenación cronológica vinculada por número de mes.



## 🧩 Modelo de datos

Esquema **estrella** con una tabla de hechos y **4** dimensiones.

![Modelo de datos](images/esquema_estrella.png)

| Tabla | Tipo | Descripción | 
| --- | --- | --- |
 | Dim_Product | Dimensión | Catálogo único de las 6 líneas de productos de Adidas con su llave primaria (ProductId). |
  | Dim_Retailer | Dimensión | Listado de los 6 socios comerciales (retailers) identificados mediante llave sustituta única (RetailerId). | 
  | Dim_Geography | Dimensión | Jerarquía geográfica consolidada por combinación única de Región, Estado y Ciudad en EE. UU. (GeographyId). |
   | Dim_Calendar | Dimensión | Tabla de fechas continua (2020–2021) marcada como tabla de fechas oficial, con atributos de año, semestre, cuatrimestre, trimestre y mes. | 
   | Fact_Sales | Hecho | Tabla transaccional con las métricas limpias (Units Sold,Price per Unit, Total_Sales, Operating_Profit, Operating Margin), método de venta (Sales Method) y llaves foráneas. |

**Relaciones:** 
Fact_Sales[Invoice Date] → Dim_Calendar[Date] (muchos a uno), Fact_Sales[ProductId] → Dim_Product[ProductId] (muchos a uno), Fact_Sales[RetailerId] → Dim_Retailer[RetailerId] (muchos a uno) y Fact_Sales[GeographyId] → Dim_Geography[GeographyId] (muchos a uno).

## 🧮 Medidas DAX principales

| Medida          | Descripción                                      |
| --------------- | ------------------------------------------------ |
| Beneficio Total      | Suma del beneficio operativo recalculado (Operating_Profit_)                   |
| Margen Promedio | Promedio del margen operativo (Operating Margin) |
| Unidades Vendidas     | Suma total de unidades vendidas (Units Sold)    |
|                 Ventas Totales|                                                  Suma de las ventas totales recalculadas (Total_Sales)|

```dax
Beneficio Total = SUM(Fact_Sales[Operating_Profit])

Margen Promedio = AVERAGE(Fact_Sales[Operating Margin])

Unidades Vendidas = SUM(Fact_Sales[Units Sold]) 

Ventas Totales = SUM(Fact_Sales[Total_Sales])

```

## 🖼️ Páginas del reporte

| Página | Contenido |
| --- | --- |
| Dashboard | Tarjetas KPI principales, mapa de ventas totales por estado, gráfico de líneas de ventas totales por mes, gráficos de barras de ventas totales por producto y por retailer, y gráfico de anillo de ventas totales por región.    

[Dashboard](images/dashboard_img.png)

## 💡 Hallazgos

- **Desempeño global y estacionalidad:** Tras corregir los valores de origen, las ventas reales alcanzan **120,17 mill.** con un beneficio operativo de **47,22 mill.** y un margen promedio de **42,30 %**. La demanda presenta una marcada estacionalidad con picos en **julio (12,6 mill.)**,  **agosto (12,3 mill.)**  y **diciembre (11,4 mill.)**, frente a un mínimo en **marzo (7,7 mill.)**.

- **Concentración por región, producto y canal:** La región **West** lidera la facturación con **36,44 mill.** (seguida por *Northeast* con 25,08 mill.). En productos, **Men's Street Footwear (27,7 mill.)** y **Women's Apparel (23,9 mill.)** encabezan las ventas, mientras que **West Gear (32,4 mill.)** y **Foot Locker (29,0 mill.)** se consolidan como los principales socios comerciales.

- **Recomendación:** Priorizar el abastecimiento de inventario y campañas promocionales durante el verano (julio–agosto) y cierre de año (diciembre), fortaleciendo acuerdos con los tres *retailers* líderes y diseñando estrategias de expansión en las regiones de menor participación (*Midwest* con $16,67 mill. y *South* con $20,6 mill.).

## 🚀 Cómo usar el proyecto

1. Clona el repositorio: 
   ```bash
   git clone [https://github.com/DiegoF20231/adidas-sales-dashboard.git](https://github.com/DiegoF20231/adidas-sales-dashboard.git)
   ```
2. Abre `[archivo].pbix` con [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. Si Power BI lo pide, actualiza la ruta de los datos en **Transformar datos → Parámetros** (`RutaDatos`).
4. Haz clic en **Actualizar**.

## 📁 Estructura del repositorio

```text
.
├── Adidas US Sales Datasets.xlsx            # Datos en Excel
├── images/                                  # Capturas del dashboard y del modelo
├── Adidas_Sales_Dashboard.pbix              # Reporte de Power BI
├── logo_naranjo.png                         # Logo de Adidas usado en el dashboard
└── README.md


```

## 🛠️ Herramientas

[Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black) [Power Query](https://img.shields.io/badge/Power_Query-217346) [DAX](https://img.shields.io/badge/DAX-0078D4)

## 👤 Autor

Diego Andres Fernández Bustos · [LinkedIn](www.linkedin.com/in/diego-andrés-fernández-bustos-488860395) · [GitHub](https://github.com/DiegoF20231?tab=repositories)