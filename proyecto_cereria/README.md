# 🕯️ Análisis de Catálogo y Estrategia de Precios - Cerería Mollà

## 📌 Contexto del proyecto

Análisis del catálogo de productos de una cerería real (272 productos) para optimizar la estrategia de precios y composición del inventario.

**Objetivos**:
- Analizar la distribución actual del catálogo
- Identificar la estructura de precios por categoría y formato
- Detectar desequilibrios en la oferta por familias olfativas
- Proporcionar recomendaciones accionables

---

## 🔄 Proceso de desarrollo

### Fase 1: Limpieza de datos (Power Query)
- Estandarización de nombres de productos y formatos
- Conversión de unidades (gramos, mililitros)
- Creación de columna `Familia Olfativa` (Amaderada, Florales, Frutal/Cítricas)
- Eliminación de duplicados y valores atípicos

### Fase 2: Análisis con tablas dinámicas
- Cálculo de KPIs del catálogo
- Análisis por categoría de producto
- Análisis por formato de vela
- Análisis por familia olfativa

### Fase 3: Dashboard en Excel
- 4 tarjetas KPI
- 4 gráficos interactivos
- Segmentaciones para filtrar datos

---

## 📊 KPIs del catálogo

| KPI | Valor |
|-----|-------|
| Productos totales | 272 |
| Precio medio | 102 € |
| Producto más caro | 450 € (Vela 3XL) |
| Producto más barato | 4,50 € (Base decorativa) |

---

## 📈 Análisis por categoría

| Categoría | Productos | Precio medio |
|-----------|-----------|--------------|
| Velas | 91 | 174,68 € |
| Mikados | 72 | 133,96 € |
| Body Mists | 26 | 24,03 € |
| Otras | 83 | 15,95 € |

**Insight**: Velas y Mikados concentran el 60% del catálogo y son los productos premium.

---

## 📊 Análisis por formato de vela

| Formato | Precio | Insight |
|---------|--------|---------|
| 3XL | 450 € | Producto aspiracional |
| Gigante | 325 € | Buen equilibrio |
| Grande | 66,95 € | Óptimo para regalo |
| Mediana | 25,95 € | Mejor relación calidad-precio |
| Mini | 13,50 € | Punto de entrada |

---

## 🎯 Análisis por familia olfativa

| Familia | Productos | Porcentaje |
|---------|-----------|------------|
| Frutal/Cítricas | 101 | 37% |
| Amaderada | 97 | 36% |
| Florales | 74 | 27% |

**Insight**: La familia Florales está infrarrepresentada (27%). Oportunidad de ampliar oferta.

---

## 🖼️ Visualizaciones del dashboard

| # | Gráfico | Tipo | Insight |
|---|---------|------|---------|
| 1 | Productos por tipo | Barras horizontales | Velas y Mikados = 60% del catálogo |
| 2 | Precio medio por categoría | Barras verticales | Velas y Mikados son premium |
| 3 | Precio por formato de vela | Barras horizontales | Relación lineal tamaño-precio |
| 4 | Distribución por familia olfativa | Circular | Florales infrarrepresentada |

---

## 💡 Recomendaciones de negocio

1. **Diversificar catálogo**: Reducir dependencia de Velas y Mikados (60%)
2. **Ampliar familia Florales**: Lanzar 5-10 productos nuevos (solo 27%)
3. **Crear gama media-alta**: Productos entre 100-200€ (gap actual)
4. **Mantener estrategia de precios**: Relación tamaño-precio es eficiente

---

## 🛠️ Tecnologías utilizadas

- Excel Avanzado (dashboard, gráficos, KPIs)
- Power Query (limpieza de datos)
- Tablas Dinámicas (agregación y análisis)
- Segmentaciones (filtros interactivos)

---

## 📂 Estructura del repositorio
proyecto_cereria/
│
├── Datos_Cereria_Molla_tablas_dinamicas.xlsx # Dashboard final
├── README.md # Este archivo

---

## 🚀 Cómo usar

1. Descargar el archivo Excel
2. Abrir con Excel 2019 o superior
3. Ir a la hoja `DASHBOARD`
4. Usar las segmentaciones para filtrar

---

## 📅 Estado del proyecto

✅ **COMPLETADO**

---

## 👤 Autor

**David Perez Ruiz**

- GitHub: [github.com/davidperezruiz10-droid](https://github.com/davidperezruiz10-droid)