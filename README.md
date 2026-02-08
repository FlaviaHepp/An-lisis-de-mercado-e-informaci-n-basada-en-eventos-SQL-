# 📊Análisis de mercado e información basada en eventos (SQL)

 ## 📌Descripción

Este proyecto contiene una colección de análisis cuantitativos sobre mercados financieros, desarrollados en SQL, enfocados en tendencia, volatilidad y comportamiento del mercado ante eventos relevantes.

El repositorio transforma indicadores técnicos y datos de eventos en clasificaciones e insights interpretables, diseñados para apoyar screening de activos, research financiero y estrategias event-driven.

## 🎯Objetivos

- Identificar tendencias confiables en activos financieros
- Analizar volatilidad antes y después de eventos
- Evaluar impacto sectorial y cobertura de la volatilidad
- Proveer queries SQL reutilizables para análisis de mercado
- Demostrar uso de SQL aplicado a finanzas cuantitativas

## 🧠Enfoque Analítico

El proyecto se basa en:
- Indicadores técnicos clásicos (ADX, volatilidad histórica)
- Análisis pre-evento vs. post-evento
- Clasificaciones semánticas (no solo métricas numéricas)
- Agregaciones a nivel activo y sector
- Queries diseñados para ser integrados en dashboards o pipelines analíticos

Cada análisis responde preguntas como:
- ¿Qué activos muestran una tendencia fuerte y sostenible?
- ¿Cómo cambia la volatilidad tras un evento relevante?
- ¿Qué sectores absorben mejor los shocks de mercado?

## 🗂️Contenido del Repositorio

📁 Insights incluidos

- Clasificación de Tickers por Robustez de la Tendencia (ADX)
- Segmenta activos según la fuerza de su tendencia actual.
- Clasificación de Eventos por Volatilidad Post-Evento
- Evalúa el impacto de eventos sobre la volatilidad posterior del activo.
- Cobertura de la Volatilidad Sectorial por Eventos
- Analiza cómo distintos sectores absorben o amplifican la volatilidad tras eventos de mercado.

Cada insight está implementado como un query SQL independiente, orientado a una pregunta de negocio concreta.

## 🧮Tecnologías Utilizadas

- SQL
- Bases de datos relacionales
- Estructuras compatibles con PostgreSQL / MySQL / BigQuery

## 🗃️Modelo de Datos (conceptual)

- tickers
- ticker_id
- nombre_empresa
- sector
- indicadores_tecnicos
- ticker_id
- fecha
- indicadores técnicos (ADX, volatilidad, etc.)
- eventos
- ticker_id
- fecha_evento
- tipo_evento

## 📈Casos de Uso

- Screening de activos con tendencias fuertes
- Detección de mercados en rango lateral
- Análisis event-driven
- Evaluación de riesgo y volatilidad sectorial
- Research cuantitativo y exploratorio

## ⚠️Consideraciones

- Los indicadores técnicos miden comportamiento, no predicción
- Los umbrales utilizados son ajustables

Se recomienda complementar con:
- gestión de riesgo
- análisis fundamental
- contexto macroeconómico

## 🚀Próximas Extensiones

- Backtesting de estrategias basadas en eventos
- Series temporales de cambios de clasificación
- Integración con Python o herramientas de BI
- Visualización interactiva de resultados

## 👤Autor

Flavia Hepp
SQL · Market Analytics · Event-Driven Research
