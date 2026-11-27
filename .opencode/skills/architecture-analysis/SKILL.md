---
name: architecture-analysis
description: Analiza flujos, dependencias, acoplamiento e impacto de cambios en la arquitectura existente; distingue defectos demostrados, riesgos y recomendaciones.
---

# Análisis de arquitectura

## Objetivo

Explicar el comportamiento y los compromisos técnicos de una implementación existente, con propuestas proporcionadas y verificables.

## Procedimiento

1. Acota el caso de uso, petición o cambio. Si falta contexto, aplica primero `@architecture-discovery` o recorre los puntos de entrada relevantes; no supongas que una carpeta refleja una capa.
2. Sigue al menos un flujo real desde su entrada hasta efectos externos o persistencia: llamada, datos, transformaciones, validaciones, errores, transacciones y respuesta. Traza llamadas entre clases, servicios y módulos; examina configuración y pruebas que confirmen el flujo.
3. Evalúa cohesión, acoplamiento, dirección de dependencias, separación de responsabilidades, patrones de diseño e inyección de dependencias. Busca ciclos concretos en imports o relaciones de ejecución; no declares un ciclo sin su ruta. Considera escalabilidad, mantenibilidad y extensibilidad según cargas y límites conocidos, sin inventar métricas.
4. Para un cambio propuesto, identifica archivos/símbolos afectados, contratos, pruebas, migraciones y compatibilidad; explica dónde implementarlo y compara alternativas simples con ventajas, costes y condiciones de uso.
5. Usa Serena MCP para referencias semánticas cuando esté conectado, o búsqueda/lectura local si no. Consulta Context7 MCP solo cuando sea necesaria documentación de terceros, diferenciándola del comportamiento comprobado en este repositorio.

## Reglas

- Clasifica cada hallazgo como **problema comprobado**, **riesgo potencial** o **recomendación**. Incluye evidencia de archivos y símbolos (líneas si es posible), impacto e incertidumbre; no presentes una posibilidad como defecto observado.
- Prioriza el código y las pruebas sobre nombres y documentación desactualizada. Evita rediseños innecesarios y propuestas no respaldadas por el objetivo del usuario.
- No modifiques código fuente, configuración ni datos durante el análisis; no ejecutes cambios sin autorización. Respeta la arquitectura y convenciones existentes.

## Resultado esperado

Flujo de ejecución verificable; mapa de dependencias y límites; hallazgos clasificados por evidencia e impacto; ubicación del cambio solicitado, pruebas necesarias y alternativas justificadas. Indica lo no verificado.

## Ejemplo

`@architecture-analysis Sigue una búsqueda desde la herramienta MCP hasta PostgreSQL. ¿Qué cambiaría al añadir un filtro nuevo y dónde habría que probarlo?`
