# Arquitectura de Azeroth Companion

Mapa del **sistema implementado** en este repositorio. Los diagramas Mermaid de esta página se pueden ver directamente en GitHub y editar como texto; sus fuentes independientes están junto al documento. No representan una arquitectura futura ni implican que el agente juegue por el usuario.

## 1. Componentes y despliegue

El cliente es OpenCode, con el agente `azeroth-companion`. Su configuración inicia un MCP local mediante `docker compose run --rm -T mcp`; el transporte es **STDIO, no HTTP**. El servicio `mcp` se ejecuta bajo demanda, mientras `postgres` permanece activo. Los comandos de indexación y migraciones abren **otros contenedores temporales** con la misma imagen Python: no llaman al servidor MCP. PostgreSQL y el modelo local tienen volúmenes separados.

Evidencia: [`opencode.jsonc`](../../opencode.jsonc), [`docker-compose.yml`](../../docker-compose.yml), [`Dockerfile`](../../Dockerfile), [`mcp_server.main`](../../src/wow_knowledge/mcp_server.py#L136-L141), [`cli.main`](../../src/wow_knowledge/cli.py#L13-L51).

```mermaid
flowchart LR
    User["Jugador"] --> OC["OpenCode: agente azeroth-companion"]
    OC -->|"MCP por STDIO: docker compose run --rm -T mcp"| MCP
    OC -->|"busqueda web nativa, si hace falta"| Web["Paginas publicas"]

    subgraph Docker["Docker Compose"]
        MCP["MCP: proceso temporal Python"]
        CLI["Indexador / migraciones: procesos temporales Python"]
        PG["PostgreSQL + pgvector: servicio persistente"]
        Data["Volumen azeroth_pgdata"]
        Cache["Volumen azeroth_model_cache"]
        MCP -->|"SQLAlchemy / psycopg"| PG
        CLI -->|"SQLAlchemy / Alembic"| PG
        MCP -->|"modelo E5 local, CPU"| Cache
        CLI -->|"modelo E5 local, CPU"| Cache
        PG -->|"datos de la base"| Data
    end

    Operator["Operador: docker compose run"] --> CLI
    MCP -->|"ingesta HTTPS autorizada"| Web
    CLI -->|"ingesta HTTPS autorizada"| Web
```

[Fuente Mermaid editable](system-overview.mmd). La búsqueda web es propia de OpenCode cuando el agente necesita evidencia adicional; **no** es un servicio web expuesto por el MCP. Las descargas del indexador son peticiones HTTPS limitadas a dominios permitidos.

## 2. Responsabilidades y dependencias

| Componente | Responsabilidad comprobada | Evidencia |
| --- | --- | --- |
| Agente OpenCode | Decide cuándo consultar la biblioteca, investigar en la web y guardar datos aportados por el jugador. | [Instrucciones del agente](../../.opencode/agents/azeroth-companion.md) |
| `mcp_server.py` | Publica herramientas MCP por STDIO y abre una sesión de base por llamada. | [`mcp_server.py`](../../src/wow_knowledge/mcp_server.py) |
| `retrieval.py` + `embeddings.py` | Búsqueda léxica, vectorial opcional, fusión de rangos y evaluación de vigencia; E5 se carga localmente en CPU. | [`retrieval.py`](../../src/wow_knowledge/retrieval.py), [`embeddings.py`](../../src/wow_knowledge/embeddings.py) |
| `ingestion.py` | Registro de fuentes, validación y extracción de HTML/PDF local, clasificación, versiones y fragmentación. | [`ingestion.py`](../../src/wow_knowledge/ingestion.py), [`sources.yaml`](../../config/sources.yaml) |
| `profiles.py` | Preferencias, personajes y memorias explícitas, separados de documentos públicos. | [`profiles.py`](../../src/wow_knowledge/profiles.py) |
| `cli.py` | Comandos manuales `init-sources`, `ingest`, `ingest-pdf-folder`, `search` y `refresh` que reutilizan ingesta y búsqueda. | [`cli.py`](../../src/wow_knowledge/cli.py) |
| `database/` | Modelos SQLAlchemy, sesiones y migraciones Alembic para PostgreSQL/pgvector. | [`database/__init__.py`](../../src/wow_knowledge/database/__init__.py), [`models.py`](../../src/wow_knowledge/database/models.py), [`migrations/`](../../src/wow_knowledge/database/migrations/) |

Las sesiones SQLAlchemy se crean mediante `SessionLocal`, que utiliza `DATABASE_URL`. Las opciones del indexador y el modelo proceden del entorno o de `.env`; los archivos `config/sources.yaml` y `config/freshness.yaml` fijan fuentes iniciales y umbrales de vigencia. No hay una cola, un proceso trabajador permanente ni una API HTTP MCP en esta configuración. Véase [`config.py`](../../src/wow_knowledge/config.py), [`database/__init__.py`](../../src/wow_knowledge/database/__init__.py) y [`docker-compose.yml`](../../docker-compose.yml).

## 3. Cómo responde a una pregunta

`wow_search_knowledge` delega en `search_knowledge`: filtra documentos, recupera fragmentos con `tsvector` y, si E5 funciona, codifica la consulta y recupera vecinos por distancia coseno de los fragmentos con embeddings del mismo modelo. Fusiona ambos rankings y devuelve texto breve, URL, fuente, build y marcas de vigencia. Si falla el modelo, mantiene la búsqueda textual; un build ausente no se presenta como verificado. La decisión posterior de buscar en la web pertenece al **agente**, no a `search_knowledge`.

Evidencia: [`wow_search_knowledge`](../../src/wow_knowledge/mcp_server.py#L21-L28), [`search_knowledge`](../../src/wow_knowledge/retrieval.py#L17-L74), [`E5Encoder`](../../src/wow_knowledge/embeddings.py#L11-L43), [`freshness.yaml`](../../config/freshness.yaml).

```mermaid
sequenceDiagram
    actor Jugador
    participant OpenCode
    participant MCP as MCP STDIO
    participant Retrieval as search_knowledge
    participant Encoder as E5Encoder local
    participant DB as PostgreSQL + pgvector

    Jugador->>OpenCode: Pregunta sobre WoW Forever
    OpenCode->>MCP: wow_search_knowledge(query, filtros)
    MCP->>Retrieval: search_knowledge(db, query, filtros)
    Retrieval->>DB: Consulta textual (tsvector / tsquery)
    DB-->>Retrieval: Fragmentos ordenados por rango textual
    Retrieval->>Encoder: encode(query, query=True)
    alt Modelo disponible
        Encoder-->>Retrieval: Vector normalizado
        Retrieval->>DB: Vecinos por distancia coseno (modelo coincidente)
        DB-->>Retrieval: Fragmentos semanticos
    else Modelo deshabilitado o fallo
        Encoder-->>Retrieval: None (solo busqueda textual)
    end
    Retrieval->>Retrieval: Fusion de rangos, filtros y vigencia
    Retrieval-->>MCP: Resultados con fuente, build y advertencias
    MCP-->>OpenCode: Respuesta de la herramienta
    OpenCode-->>Jugador: Respuesta con evidencia o incertidumbre
```

[Fuente Mermaid editable](search-sequence.mmd). Un filtro por `game_build` puede consultar también revisiones históricas; sin él se seleccionan documentos `current`. La búsqueda semántica requiere que los fragmentos ya tengan embedding, además de que el codificador de consultas esté disponible.

## 4. Cómo se incorpora una página

Tanto `wow_ingest_url` como `cli ingest` reutilizan `sync_sources` e `ingest_url`. La descarga exige HTTPS, host público, dominio registrado, `robots.txt` permitido, HTML y límites de redirecciones y tamaño. Después se extrae texto, se clasifica y se compara el hash: una página sin cambios actualiza metadatos; una versión nueva genera fragmentos y, si está disponible, embeddings. Una versión anterior puede restaurarse si reaparece su hash. Los cambios de documentos **no verifican automáticamente mecánicas del juego**.

Evidencia: [`wow_ingest_url`](../../src/wow_knowledge/mcp_server.py#L31-L50), [`cli.main`](../../src/wow_knowledge/cli.py#L25-L46), [`fetch_public`](../../src/wow_knowledge/ingestion.py#L75-L113), [`ingest_html` e `ingest_url`](../../src/wow_knowledge/ingestion.py#L209-L273).

```mermaid
sequenceDiagram
    actor Solicitante as OpenCode o CLI
    participant MCP as MCP / CLI Python
    participant Ingestion as ingestion.py
    participant Web as Sitio publico HTTPS
    participant Encoder as E5Encoder local
    participant DB as PostgreSQL + pgvector

    Solicitante->>MCP: wow_ingest_url(url) o cli ingest URL
    MCP->>Ingestion: sync_sources(db), luego ingest_url(db, url)
    Ingestion->>DB: Sincronizar fuentes configuradas
    Ingestion->>Ingestion: Normalizar URL; comprobar dominio y host publico
    Ingestion->>Web: GET robots.txt
    Web-->>Ingestion: Politica de acceso
    alt URL no permitida o descarga invalida
        Ingestion-->>MCP: Error (pagina no indexada)
        MCP-->>Solicitante: Error de ingesta
    else HTML permitido
        Ingestion->>Web: GET HTML (redirigidos revalidados y limite de bytes)
        Web-->>Ingestion: HTML publico
        Ingestion->>Ingestion: Extraer texto, clasificar, verificar hash y build
        alt Contenido sin cambios
            Ingestion->>DB: Actualizar metadatos y fecha de extraccion
        else Documento nuevo o revision
            Ingestion->>Encoder: encode(fragmentos) si disponible
            Encoder-->>Ingestion: Vectores o None
            Ingestion->>DB: Guardar documento, fragmentos y version
        end
        Ingestion-->>MCP: Estado de indexacion
        MCP-->>Solicitante: Resultado
    end
```

[Fuente Mermaid editable](ingestion-sequence.mmd). El diagrama resume el camino normal; no detalla todas las salidas tempranas, la restauración de revisiones o el registro de errores por fuente.

## 5. Datos persistentes

`sources` registra procedencia y dominios; `documents` conserva URL, cuerpo, hash, estado y build opcional; `document_chunks` guarda texto, índice léxico y vector opcional. `game_changes` describe candidatos de cambio entre builds, no hechos confirmados. Preferencias, personajes y memorias están en **tablas distintas** y no son fragmentos públicos. Este diagrama muestra relaciones de claves foráneas, no la totalidad de las columnas.

Evidencia: [`database/models.py`](../../src/wow_knowledge/database/models.py), [`database/migrations/`](../../src/wow_knowledge/database/migrations/), [`profiles.py`](../../src/wow_knowledge/profiles.py).

```mermaid
erDiagram
    SOURCES ||--o{ DOCUMENTS : publica
    GAME_BUILDS o|--o{ DOCUMENTS : build_opcional
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : contiene
    DOCUMENTS ||--o{ GAME_CHANGES : evidencia
    GAME_BUILDS ||--o{ GAME_CHANGES : build_destino
    GAME_BUILDS o|--o{ GAME_CHANGES : build_origen_opcional

    PLAYER_PROFILES ||--o{ CHARACTERS : agrupa
    PLAYER_PROFILES ||--o{ PLAYER_MEMORIES : conserva
    CHARACTERS o|--o{ PLAYER_MEMORIES : personaje_opcional

    SOURCES {
        int id PK
        string domain
        string trust
    }
    GAME_BUILDS {
        int id PK
        string version
    }
    DOCUMENTS {
        int id PK
        int source_id FK
        int game_build_id FK
        string canonical_url
        string content_hash
        string status
    }
    DOCUMENT_CHUNKS {
        int id PK
        int document_id FK
        string text
        vector embedding
    }
    GAME_CHANGES {
        int id PK
        int document_id FK
        int from_build_id FK
        int to_build_id FK
    }
    PLAYER_PROFILES {
        int id PK
        json preferences
    }
    CHARACTERS {
        int id PK
        int profile_id FK
        string name
        string realm
    }
    PLAYER_MEMORIES {
        int id PK
        int profile_id FK
        int character_id FK
        string kind
    }
```

[Fuente Mermaid editable](data-model.mmd). `game_build_id`, `from_build_id` y `character_id` pueden ser nulos en sus respectivas tablas; `to_build_id` no. Los vectores son opcionales cuando el modelo no está disponible.

## Límites y actualización de los diagramas

- Estos diagramas describen el código y la configuración de esta copia; **no** prueban que una fuente externa siga accesible ni que un build sea el actual.
- Si cambian herramientas MCP, relaciones de datos o servicios Compose, vuelve a contrastar los enlaces de evidencia y actualiza tanto este Markdown como su archivo `.mmd` correspondiente.
- Los SVG son opcionales. En este entorno no están instalados `mmdc` ni `d2`: las fuentes se revisan como texto, **sin afirmar validación automática de sintaxis o renderizado**. Con Mermaid CLI disponible, puedes ejecutar `mmdc -i docs/architecture/system-overview.mmd -o docs/architecture/system-overview.svg` y repetirlo con los otros `.mmd`.
