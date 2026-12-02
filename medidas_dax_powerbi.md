# Guía y Medidas DAX para Power BI — `set_avocado_powerbi.csv`

> **Tabla esperada en Power BI:** `set_avocado_powerbi` (nombre automático al importar `set_avocado_powerbi.csv`).

---

## 1. Pasos rápidos al importar en Power BI Desktop

1. **Obtener datos → Texto/CSV** → selecciona `set_avocado_powerbi.csv`.
2. **Importante (decimales con punto `.`):** Si tu Power BI está en español, haz clic en **Transformar datos** → en Power Query revisa que las columnas numéricas (`PrecioPromedio`, `VolumenTotal`, `IngresosEstimados`, etc.) tengan tipo **Número decimal** usando **Cambiar tipo → Con configuración regional → Inglés (Estados Unidos)**.
3. **Ordenar meses correctamente:** En la vista de datos, selecciona la columna `MesNombre` → pestaña *Herramientas de columnas* → **Ordenar por columna → `MesNum`**.
4. **Regla de oro contra el doble conteo:** Filtra **siempre** cada visual o página a un solo valor de `NivelGeografico`:
   - `Nacional` → para tarjetas KPI totales, evolución histórica, estacionalidad y mix de producto.
   - `Macro-región` → para comparar las 8 zonas de EE. UU. (suman exactamente el 100% de `Nacional`).
   - `Ciudad/Metro` → para rankings Top/Bottom de plazas comerciales (45 mercados).

---

## 2. Medidas DAX listas para copiar y pegar

> Recomendación: crea una tabla vacía llamada `_Medidas` (en *Inicio → Especificar datos*) para mantener todas tus fórmulas organizadas.

### A. KPIs Principales

```dax
Volumen Total =
SUM ( set_avocado_powerbi[VolumenTotal] )
```

```dax
Ingresos Estimados =
SUM ( set_avocado_powerbi[IngresosEstimados] )
```

```dax
Precio Ponderado =
DIVIDE ( [Ingresos Estimados], [Volumen Total] )
```

```dax
Semanas Activas =
DISTINCTCOUNT ( set_avocado_powerbi[Fecha] )
```

```dax
Volumen Promedio Semanal =
DIVIDE ( [Volumen Total], [Semanas Activas] )
```

```dax
Ingresos Promedio Semanal =
DIVIDE ( [Ingresos Estimados], [Semanas Activas] )
```

---

### B. Segmento Orgánico vs. Convencional

```dax
Ingresos Organico =
CALCULATE (
    [Ingresos Estimados],
    set_avocado_powerbi[Tipo] = "Orgánico"
)
```

```dax
% Ingresos Organico =
DIVIDE ( [Ingresos Organico], [Ingresos Estimados] )
```

```dax
% Volumen Organico =
DIVIDE (
    CALCULATE ( [Volumen Total], set_avocado_powerbi[Tipo] = "Orgánico" ),
    [Volumen Total]
)
```

```dax
Precio Ponderado Organico =
CALCULATE (
    [Precio Ponderado],
    set_avocado_powerbi[Tipo] = "Orgánico"
)
```

```dax
Precio Ponderado Convencional =
CALCULATE (
    [Precio Ponderado],
    set_avocado_powerbi[Tipo] = "Convencional"
)
```

```dax
Prima Precio Organico % =
DIVIDE (
    [Precio Ponderado Organico] - [Precio Ponderado Convencional],
    [Precio Ponderado Convencional]
)
```

---

### C. Mix de Formato (Bolsas vs. Granel)

```dax
Volumen Bolsas =
SUM ( set_avocado_powerbi[VolumenBolsas] )
```

```dax
Volumen Granel =
SUM ( set_avocado_powerbi[VolumenGranel] )
```

```dax
% Volumen Bolsas =
DIVIDE ( [Volumen Bolsas], [Volumen Total] )
```

```dax
% Bolsas Pequenas =
DIVIDE (
    SUM ( set_avocado_powerbi[BolsasPequenas] ),
    [Volumen Bolsas]
)
```

---

### D. Crecimiento Año contra Año (sin distorsión por 2018 incompleto)

```dax
Ingresos Anio Anterior =
VAR AnioActual = SELECTEDVALUE ( set_avocado_powerbi[Anio] )
RETURN
    CALCULATE (
        [Ingresos Estimados],
        REMOVEFILTERS ( set_avocado_powerbi[Anio] ),
        set_avocado_powerbi[Anio] = AnioActual - 1
    )
```

```dax
Crecimiento Ingresos YoY % =
DIVIDE (
    [Ingresos Estimados] - [Ingresos Anio Anterior],
    [Ingresos Anio Anterior]
)
```

```dax
Ingresos Q1 Comparable =
CALCULATE (
    [Ingresos Estimados],
    set_avocado_powerbi[ComparableQ1_12Sem] = "Sí"
)
```

```dax
Crecimiento Q1 Comparable YoY % =
VAR AnioActual = SELECTEDVALUE ( set_avocado_powerbi[Anio] )
VAR IngActual = [Ingresos Q1 Comparable]
VAR IngPrevio =
    CALCULATE (
        [Ingresos Q1 Comparable],
        REMOVEFILTERS ( set_avocado_powerbi[Anio] ),
        set_avocado_powerbi[Anio] = AnioActual - 1
    )
RETURN
    DIVIDE ( IngActual - IngPrevio, IngPrevio )
```

---

### E. Formatos recomendados en Power BI
- `Ingresos Estimados`, `Ingresos Promedio Semanal`, `Ingresos Organico`, `Ingresos Q1 Comparable` → **Moneda (`$#,0`)**
- `Precio Ponderado`, `Precio Ponderado Organico`, `Precio Ponderado Convencional` → **Moneda (`$0.00`)**
- `Volumen Total`, `Volumen Promedio Semanal`, `Volumen Bolsas`, `Volumen Granel` → **Número entero (`#,0`)**
- Todas las medidas con `%` → **Porcentaje (`0.0%`)**

---

## 3. Mapa rápido de visuales para la junta

| Visual | Filtro obligatorio | Ejes / Valores | Qué demuestra a la junta |
|---|---|---|---|
| **5 Tarjetas KPI** | `NivelGeografico = "Nacional"` | `Ingresos Estimados`, `Volumen Total`, `Precio Ponderado`, `% Ingresos Organico`, `% Volumen Bolsas` | Foto ejecutiva inmediata del negocio sin doble conteo. |
| **Gráfico combinado (Línea + Columnas)** | `NivelGeografico = "Nacional"`, `AnioCompleto = "Sí"` | Eje X: `MesNombre` · Columnas: `Volumen Promedio Semanal` · Línea: `Precio Ponderado` | Picos de demanda (Super Bowl en feb, Cinco de Mayo en may) y alza de precios por escasez en sep–oct. |
| **Columnas agrupadas Q1 YoY** | `NivelGeografico = "Nacional"` | Eje X: `Anio` · Valores: `Ingresos Q1 Comparable` · Etiqueta/Tooltip: `Crecimiento Q1 Comparable YoY %` | Demuestra el arranque récord de 2018 (+17,4% YoY) comparando exactamente 12 semanas por año. |
| **Áreas apiladas 100%** | `NivelGeografico = "Nacional"` | Eje X: `Anio` · Valores: `Volumen Granel` y `Volumen Bolsas` | El cambio estructural hacia bolsas (17,5% en 2015 → 35,6% en 2018). |
| **Dispersión (Scatter)** | `NivelGeografico = "Macro-región"` *(o `"Ciudad/Metro"`)* | Detalles: `Region` · Eje X: `Volumen Total` · Eje Y: `Precio Ponderado` · Tamaño: `Ingresos Estimados` | Separa plazas de volumen/precio bajo (`SouthCentral`, `West`) de plazas premium (`Northeast`, `NewYork`). |
