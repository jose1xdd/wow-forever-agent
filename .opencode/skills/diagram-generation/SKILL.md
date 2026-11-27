---
name: diagram-generation
description: Genera diagramas editables Mermaid o D2 basados en la arquitectura comprobada; valida y renderiza SVG cuando existen las CLI.
---

# Diagramas de arquitectura basados en evidencias

## Objetivo

Visualizar fielmente una parte acotada del sistema existente; el diagrama es una síntesis del análisis, no una propuesta inventada.

## Procedimiento

1. Antes de dibujar, inspecciona puntos de entrada, llamadas, configuración y despliegue pertinentes; usa `@architecture-discovery` o `@architecture-analysis` si falta un mapa fiable. Identifica archivos y símbolos que justifiquen cada nodo y conexión.
2. Elige **Mermaid** para arquitectura general (`flowchart`), flujo (`flowchart`), secuencia (`sequenceDiagram`), clases (`classDiagram`), entidad-relación (`erDiagram`) o estados (`stateDiagram-v2`). Elige **D2** para microservicios, cloud, infraestructura, integraciones o diagramas de presentación cuando mejore la legibilidad. Si no hay evidencia suficiente para un tipo, reduce el alcance o pregunta.
3. Diseña un diagrama pequeño por aspecto; agrupa detalles secundarios y etiqueta flechas con su significado. Diferencia relaciones verificadas de hipótesis (y explica estas fuera del diagrama); no inventes servicios, bases de datos, colas ni conexiones.
4. Cuando el usuario solicite generar archivos, guarda fuentes editables en `docs/architecture/<tema>.mmd` o `.d2` (o una carpeta documental existente que indique) y añade el SVG junto a la fuente **solo si se puede renderizar**. No sobrescribas archivos existentes sin permiso; no modifiques código fuente.
5. Si está disponible `mmdc`, valida Mermaid renderizando con `mmdc -i archivo.mmd -o archivo.svg`; para D2 usa `d2 archivo.d2 archivo.svg`. Comprueba el resultado y corrige errores. Si falta la CLI, revisa manualmente la sintaxis, entrega la fuente y señala expresamente que no se pudo validar ni generar SVG automáticamente.

## Herramientas opcionales

- Serena MCP: navegación semántica si está conectado. Context7 MCP: documentación técnica externa solo si hace falta; ninguno es obligatorio.
- Mermaid CLI: comprobar `mmdc --version`; instalación opcional `npm install -g @mermaid-js/mermaid-cli` ([instrucciones](https://github.com/mermaid-js/mermaid-cli)).
- D2 CLI: comprobar `d2 version`; instalación opcional según el sistema en [la guía oficial](https://d2lang.com/tour/install/) o sus binarios publicados. **No instales herramientas sin autorización.**

## Reglas y resultado esperado

Analiza antes de responder; referencia archivos y símbolos que sustentan el diagrama. Separa hechos, inferencias e incertidumbres. No ejecutes cambios no pedidos, no alteres código y evita complejidad innecesaria. Entrega fuente editable, ubicación, tipo elegido, breve leyenda/evidencias y estado de validación/renderizado.

## Ejemplo

`@diagram-generation Crea un diagrama de secuencia Mermaid del flujo de consulta MCP hacia la base de datos; guarda la fuente editable y cita las funciones que respaldan las flechas.`
