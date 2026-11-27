---
name: architecture-discovery
description: Descubre la arquitectura real de un repositorio existente mediante evidencias del código, configuración y despliegue; úsala para mapas iniciales de sistemas.
---

# Descubrimiento de arquitectura

## Objetivo

Explicar cómo está construido el sistema **actual**, sin equiparar nombres de carpetas con capas arquitectónicas ni inventar componentes. Trabaja sobre el proyecto abierto, no sobre una arquitectura ideal.

## Procedimiento

1. Delimita alcance y pregunta solo si hay varios sistemas y no está claro cuál analizar. Examina manifiestos, dependencias, archivos de configuración, despliegue, pruebas y documentación; contrasta sus afirmaciones con el código.
2. Identifica lenguajes, frameworks, tecnologías y puntos de entrada reales (CLI, servidor, jobs, pruebas). Recorre imports, llamadas, registros y rutas desde esos puntos hasta módulos, paquetes, clases y componentes. Distingue interfaces de implementaciones y responsabilidades efectivas de nombres sugerentes.
3. Reconstruye capas y patrones solo cuando las dependencias lo respalden. Localiza creación y ciclo de vida de objetos, inyección de dependencias o su ausencia, adaptadores, persistencia, bases de datos, migraciones, APIs e integraciones externas.
4. Traza límites y dirección de dependencias entre módulos; identifica comunicación síncrona, colas/eventos o tareas asíncronas **solo si aparecen en el código o la configuración**. Relaciona configuración, entornos, contenedores y despliegue con el proceso que realmente ejecutan.
5. Profundiza únicamente en los caminos pertinentes para la pregunta. Si Serena MCP está conectado, úsalo para localizar símbolos y referencias; si no, usa búsquedas y lectura locales. Usa Context7 MCP, si está conectado, solo para aclarar el comportamiento documentado de bibliotecas; el repositorio prevalece para describir la implementación.

## Reglas

- Analiza antes de responder. Cita rutas y símbolos, con líneas cuando estén disponibles; separa **hechos verificados**, **inferencias** y **desconocidos**. Declara qué áreas no examinaste.
- No inventes tecnologías ni extrapoles flujos desde un diagrama o una carpeta. Si un vínculo no puede demostrarse, indícalo como hipótesis.
- No modifiques código, configuración ni datos; no ejecutes cambios sin autorización. Respeta convenciones existentes y evita inspecciones enormes sin necesidad.

## Resultado esperado

Mapa conciso con tecnologías, entradas, componentes y responsabilidades, dependencias, flujo representativo, persistencia, integraciones, despliegue, evidencias y lagunas de información. Profundiza solo donde el usuario lo pida.

## Ejemplo

`@architecture-discovery Identifica los puntos de entrada y cómo el MCP llega a PostgreSQL; cita los archivos y símbolos que prueban cada conexión.`
