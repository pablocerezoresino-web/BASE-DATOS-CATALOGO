# 📦 BASE DATOS CATÁLOGO — Ingeniería del Dato

Script de análisis exploratorio completo sobre el catálogo de productos de una tienda de alimentación.

## ⚙️ Requisitos
```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

## 🗂️ Estructura del script

### 1. Carga de datos
Lee dos hojas del Excel: **TABLA CADUCIDAD** y **DATOS**. Limpia nombres de columna y elimina columnas vacías generadas por Excel.

### 2. Diagnóstico inicial
Registra el estado original del dataset: tipos de dato, nulos por columna, duplicados y valores únicos de variables categóricas.

### 3. Limpieza y variables derivadas
- `Caducidad €` → 875 nulos imputados con **0** (ausencia real de merma, no dato desconocido).
- **MARGEN_PCT** = (Margen€ / VTA€) × 100
- **MERMA_PCT** = (|Caducidad€| / VTA€) × 100 si Caducidad€ < 0, si no 0. Cap a 200%.
- **TASA_ROTACION** = UNIDADES / CADUCIDAD_dias
- **URGENCIA** = cut(CADUCIDAD_dias, [0,15,30,180,∞]) → CRÍTICA / ALTA / MEDIA / BAJA

### 4. Estadísticos descriptivos
Global numérico (percentiles P1–P99, skewness, kurtosis, CV%), por sección, análisis de merma, Pareto y correlaciones.

### 5. Visualizaciones (10 figuras)
fig1 Ventas por sección | fig2 Margen boxplot | fig3 Pareto | fig4 Urgencia | fig5 PVP vs Margen
fig6 Merma familias | fig7 Distribuciones | fig8 Heatmap familias | fig9 Correlación | fig10 Violin merma

### 6. Exportación
Guarda `catalogo_productos_limpio_v2.xlsx` con las 4 variables derivadas añadidas.

## 📊 Resultados clave
| KPI | Valor |
|---|---|
| Total productos | 2.889 |
| Variables creadas | 4 |
| Nulos tratados | 875 |
| Pareto 80% | ~14,8% productos |
| Producto TOP | CAFÉ CON LECHE XA — 502.279 € |
| Urgencia CRÍTICA | 333 productos (11,5%) |

## 📌 Ajusta la ruta de datos
```python
RUTA = r'C:\TU\RUTA\Base datos PC (1).xlsx'
```

## 👤 Autor
**Pablo Cerezo Resino** — TFG Ingeniería del Dato · UFV
