# Retail Medallion Pipeline

Pipeline incremental en Databricks (arquitectura Medallón: Bronze, Silver y Gold) para procesar datos de clientes y órdenes de retail con Delta Lake y Unity Catalog.

## Qué hace este proyecto

- Genera datos sintéticos reproducibles (carga inicial + lotes incrementales en CSV y JSON) con defectos controlados.
- Ingiere archivos nuevos en **Bronze** sin transformar y con columnas de linaje.
- Limpia, valida y modela en **Silver** aplicando SCD Tipo 1 en órdenes, SCD Tipo 2 en clientes y enviando registros inválidos a tablas de cuarentena.
- Construye tablas analíticas y de calidad en **Gold** (`ventas_diarias_x_pais`, `customer_ltv` y `data_quality_summary`).
- Garantiza idempotencia en cada capa para que reprocesar no duplique ni altere datos.

## Estado

En desarrollo. La documentación completa de configuración, reglas de calidad, pruebas de idempotencia y notas para producción se irá actualizando conforme avance cada capa.
