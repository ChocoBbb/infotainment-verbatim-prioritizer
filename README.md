# Infotainment Verbatim Prioritizer

Pipeline de datos y aprendizaje automático diseñado para analizar quejas de clientes ( *verbatims* ) relacionadas con sistemas de *infotainment* automotriz, clasificarlas en categorías y subcategorías, y **priorizar el repertorio de *test cases*** para enfocar el esfuerzo de validación en las funcionalidades con mayor impacto y fricción.

> **Nota de alcance y privacidad:** Este repositorio es una réplica y evolución técnica con fines de portafolio basada en aprendizajes de un proyecto previo en el dominio de *infotainment* automotriz. Todos los datos utilizados son **100 % sintéticos/ficticios** y no contienen información propietaria ni confidencial.

## Objetivo del Proyecto

- Transformar comentarios/quejas de clientes sobre funciones de *infotainment* (*Android Auto*, *CarPlay*, *Driver Notification*, *Phone Calling*, *Phone Projection*, entre otras) en señales accionables de validación.
- Priorizar *test cases* de forma periódica (con enfoque en cortes mensuales, como el día 1 de cada mes) para optimizar horas de ejecución de pruebas.
- Operar bajo restricciones reales de un entorno gratuito de **Databricks** y visualizar los resultados mediante un dashboard interactivo gratuito en **Streamlit**.

## Arquitectura Propuesta

1. **Capa Bronze:** Ingesta de lotes de *verbatims* sintéticos y metadatos de ejecución con trazabilidad básica.
2. **Capa Silver:** Limpieza, normalización de texto, estandarización de campos y reglas de calidad de datos.
3. **Capa Gold & ML:** Generación de *embeddings* multilingües (`paraphrase-multilingual-mpnet-base-v2`), clasificación jerárquica (*Gradient Boosting* para Categoría y *Random Forest* para Subcategoría), monitoreo de confianza/ambigüedad para reentrenamiento y cálculo de prioridad de *test cases*.
4. **Visualización (Streamlit):** Exploración interactiva de *verbatims*, categorías/subcategorías, ranking de *test cases* y estimación de horas ahorradas.

## Estructura del Repositorio

- `config/`: Taxonomía del dominio, *features*, catálogo base de *test cases* y parámetros del *pipeline*.
- `databricks/`: Scripts/*notebooks* de orquestación por etapas para ejecución en Databricks.
- `src/`: Lógica modular en Python (generación sintética, preprocesamiento, clasificación y priorización).
- `dashboard/`: Aplicación interactiva en Streamlit.
- `tests/`: Pruebas unitarias para validar transformaciones y reglas de negocio.
- `docs/`: Documentación técnica adicional y decisiones de arquitectura.

## Estado del Desarrollo

En construcción paso a paso:
- [x] Fase 1: Estructura inicial del repositorio y documentación base.
- [ ] Fase 2: Entorno virtual, dependencias y configuración preliminar.
- [ ] Fase 3: Arquitectura Medallion y generador de datos sintéticos.
- [ ] Fase 4: Modelo de *embeddings* y clasificación en dos niveles.
- [ ] Fase 5: Motor de priorización de *test cases* y simulación mensual.
- [ ] Fase 6: Dashboard en Streamlit y refinamiento final.
