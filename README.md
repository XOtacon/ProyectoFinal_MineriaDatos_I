# Proyecto Final — MBD-305 Minería de Datos 1

**Solución de Minería de Datos con Integración, Soporte a Largo Plazo y Prueba de Concepto (POC): Proyección Poblacional Mundial (2050) y Transición de la Natalidad según Desarrollo Económico (2030)**

- **Universidad:** Universidad Cenfotec — Maestría en Base de Datos y Analítica / Minería de Datos 1 (III Cuatrimestre 2026)
- **Estudiantes:** Kimberly Mata Cruz · Alex Solano Miranda · Limberth Vasquez Quesada
- **Profesor:** Freth Jesus Arguedas Quiros
- **Plataforma:** Databricks Lakehouse (Delta Lake + Python `statsmodels` / `scikit-learn`)

---

## Estructura del Repositorio

| Archivo / Carpeta | Descripción |
|---|---|
| `Documento_Tecnico_Final_Mineria_de_Datos.docx` | Documento técnico completo (Fases 1 a 5 CRISP-DM, evaluación de la POC, Anexo E7 Manual de Usuario y *Runbook* de Soporte, 17 tablas y 13 figuras en formato APA 7). |
| `Presentacion_Proyecto_Final.html` | Presentación interactiva en formato HTML (10 diapositivas) con introducción, modelos, variables, competencias, proyecciones, conclusiones y visor integrado de demostración hacia los otros HTML. |
| `POC_E5_Modelos_Entrenados_y_Proyecciones.html` | Evidencia interactiva del entregable E5 (POC): especificación de los 3 modelos entrenados, tablas Delta, métricas de backtesting y proyecciones completas de los 236 países (Población 2050) y 201 países (TBN 2030). |
| `proyeccion_poblacion_2050_paises.csv` | Exportación completa de Databricks (`unpd_proyeccion_metricas`) con la proyección de población a 2050 y métricas MAPE de los 236 países. |
| `proyeccion_tbn_2030_paises.csv` | Exportación completa de Databricks (`unpd_tbn_proyeccion_2030`) con cluster K-Means y proyección TBN a 2030 de los 201 países. |
| `Proyección poblacional Mundial (1).ipynb` | Notebook reproducible ejecutado en Databricks: ingesta vía APIs públicas (ONU WPP 2024 + Banco Mundial WDI), almacenamiento en tablas Delta (`unpd_*`), modelado, *backtesting* y visualizaciones. |
| `Informe_Analisis_Modelos_Poblacion.html` | Reporte ejecutivo autocontenido con los 6 KPIs principales del proyecto, hallazgos de análisis exploratorio y comparativa de modelos. |
| `Portada.docx` | Portada oficial institucional del documento. |
| `Proyecto_Final_Mineria_de_Datos_Cenfotec Final.docx` | Enunciado y lineamientos académicos del proyecto final. |
| `graficos/` | Gráficos extraídos del notebook y diagramas técnicos generados en alta resolución (arquitectura *Lakehouse*, ficha *User Persona*, Gantt, mapa de riesgos, importancia de variables, silueta y comparativas de modelos). |

---

## Modelos Evaluados y Resultados Principales

| Modelo | Uso en el estudio | Resultado principal |
|---|---|---|
| **Holt amortiguado** *(univariado sobre log-población / serie TBN, IC 95%)* | Población 2050 y TBN 2030 | **Ganador en Población 2050** (MAPE mediano `1,56%` en 236 países y `1,31%` pareado; `46,6%` de países dentro de ±10% de ONU-2050). **Comparado en TBN 2030** (MAPE mediano `12,29%`). |
| **ARIMAX(1,1,1)** *(log-PIB per cápita como exógena; PIB futuro con Holt amortiguado)* | Población 2050 | **Comparado en Población 2050** (MAPE mediano `1,94%` en 194 países; `16,5%` dentro de ±10% de ONU-2050; $\beta_{\text{PIB}}$ mediano $= -0,001$). |
| **K-Means** *($k = 2$, silueta $0,298$; TBN proyectada según caída anual mediana del cluster)* | Segmentación y TBN 2030 | **Ganador en TBN 2030** (MAPE mediano `7,34%` en backtest `2013 → 2023`; `62,7%` de países con error $< 10\%$). |

---

## Instrucciones de Reproducción (POC en Databricks)

1. Importar `Proyección poblacional Mundial (1).ipynb` en un workspace de **Databricks** (compatible con *Databricks Free Edition* o Runtime 14.3+ LTS).
2. Ejecutar la celda inicial de dependencias (`%pip install statsmodels` + `dbutils.library.restartPython()`).
3. Verificar los widgets superiores (`start_year = 1950`, `end_year = 2023`, `projection_end_year = 2050`; `api_token` opcional).
4. Ejecutar secuencialmente las secciones 1 a 7 para poblar las tablas Delta (`unpd_*`), entrenar y validar los modelos y generar las visualizaciones.
