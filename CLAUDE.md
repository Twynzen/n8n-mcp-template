# CLAUDE.md - Documentación Completa del Proyecto n8n-mcp

## Información del Proyecto

**n8n-mcp** es un servidor MCP (Model Context Protocol) que funciona como un puente inteligente entre n8n y asistentes de IA como Claude. Su propósito principal es permitir a los asistentes de IA construir, validar y gestionar workflows de automatización de forma eficiente y precisa.

## Arquitectura del Sistema

### Componentes Principales

```
src/
├── mcp/                 # Núcleo del servidor MCP
│   ├── server.ts        # Servidor principal con 40+ herramientas
│   ├── tools.ts         # Definiciones de herramientas MCP
│   └── index.ts         # Punto de entrada con selección de modo
├── database/           # Sistema de base de datos
│   ├── database-adapter.ts    # Adaptador universal SQLite
│   ├── node-repository.ts     # Repositorio de nodos
│   └── schema.sql            # Esquema de base de datos
├── services/           # Servicios de validación y procesamiento
│   ├── config-validator.ts    # Validador de configuraciones
│   ├── workflow-validator.ts  # Validador de workflows
│   ├── property-filter.ts     # Filtro de propiedades esenciales
│   └── example-generator.ts   # Generador de ejemplos
├── utils/              # Utilidades y helpers
│   ├── n8n-api-client.ts     # Cliente API de n8n
│   ├── logger.ts             # Sistema de logging
│   └── console-manager.ts    # Gestor de consola
└── types/              # Definiciones de tipos TypeScript
```

### Flujo de Datos

1. **Carga de Nodos**: Sistema carga 528 nodos de n8n con propiedades y documentación
2. **Servidor MCP**: Expone herramientas para consultar y gestionar nodos
3. **Base de Datos**: SQLite con FTS5 para búsqueda rápida
4. **Validación**: Sistema multicapa para validar configuraciones
5. **API n8n**: Integración para gestionar workflows reales

## Herramientas MCP Disponibles

### Herramientas de Documentación (40 herramientas)

#### Principales
- `list_nodes` - Lista nodos con filtros
- `search_nodes` - Búsqueda con FTS5 (OR/AND/FUZZY)
- `get_node_essentials` - Propiedades esenciales (5KB vs 100KB+)
- `get_node_info` - Información completa del nodo
- `validate_node_operation` - Validación de configuración
- `validate_workflow` - Validación completa de workflows

#### Plantillas
- `list_node_templates` - 399 plantillas de la comunidad
- `search_templates` - Búsqueda por palabras clave
- `get_template` - Obtener JSON completo de workflow

#### Validación
- `validate_node_minimal` - Validación rápida
- `validate_workflow_connections` - Validación de conexiones
- `validate_workflow_expressions` - Validación de expresiones n8n

### Herramientas de Gestión n8n (17 herramientas)

#### Gestión de Workflows
- `n8n_create_workflow` - Crear workflows
- `n8n_update_partial_workflow` - Actualizaciones incrementales
- `n8n_list_workflows` - Listar con filtros
- `n8n_validate_workflow` - Validar workflows por ID

#### Ejecuciones
- `n8n_trigger_webhook_workflow` - Disparar workflows
- `n8n_list_executions` - Monitorear ejecuciones
- `n8n_get_execution` - Detalles de ejecución

## Comandos Principales

### Desarrollo
```bash
npm install          # Instalar dependencias
npm run build        # Compilar TypeScript
npm run dev          # Modo desarrollo con auto-reload
npm test             # Ejecutar tests
npm run typecheck    # Verificar tipos
```

### Core
```bash
npm run rebuild      # Reconstruir base de datos
npm run validate     # Validar nodos críticos
npm run test-nodes   # Probar nodos críticos
```

### Servidor
```bash
npm start            # Modo stdio (Claude Desktop)
npm run start:http   # Modo HTTP (servidor remoto)
npm run dev:http     # HTTP con auto-reload
```

### Docker
```bash
docker compose up -d        # Iniciar con Docker
docker compose logs -f      # Ver logs
docker compose down         # Detener
```

## Configuración del Entorno

### Variables de Entorno
```bash
# Configuración del servidor
NODE_ENV=development
PORT=3000
AUTH_TOKEN=your-secure-token

# API de n8n (opcional)
N8N_API_URL=http://localhost:5678
N8N_API_KEY=your-api-key

# MCP
MCP_SERVER_NAME=n8n-documentation-mcp
MCP_SERVER_VERSION=1.0.0
LOG_LEVEL=info
```

### Configuración Claude Desktop
```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "node",
      "args": ["dist/index.js"],
      "cwd": "/ruta/al/proyecto"
    }
  }
}
```

## Patrones de Desarrollo

### Estructura de Herramientas MCP
```typescript
export const toolDefinitions = {
  tool_name: {
    name: "tool_name",
    description: "Descripción clara",
    inputSchema: {
      type: "object",
      properties: {
        parameter: {
          type: "string",
          description: "Descripción del parámetro"
        }
      },
      required: ["parameter"]
    }
  }
};
```

### Manejo de Errores
```typescript
try {
  // Operación
} catch (error) {
  logger.error('Error en operación:', error);
  throw new Error(`Error específico: ${error.message}`);
}
```

### Validación de Datos
```typescript
const validator = new ConfigValidator();
const result = validator.validate(config, 'standard');
if (!result.isValid) {
  throw new Error(`Configuración inválida: ${result.errors.join(', ')}`);
}
```

## Casos de Uso Principales

### 1. Descubrimiento de Nodos
```typescript
// Buscar nodos relacionados con email
const nodes = await searchNodes("email", "OR");
// Obtener información esencial
const essentials = await getNodeEssentials("nodes-base.gmail");
```

### 2. Validación de Workflows
```typescript
// Validar workflow completo
const validation = await validateWorkflow(workflowJson);
// Validar solo configuración de nodo
const nodeValidation = await validateNodeOperation(nodeConfig);
```

### 3. Gestión de Workflows
```typescript
// Crear workflow
const workflow = await createWorkflow(workflowData);
// Actualizar parcialmente
const updated = await updatePartialWorkflow(id, diffOperations);
```

## Optimizaciones para IA

### Respuestas Optimizadas
- `get_node_essentials`: 95% menos datos que `get_node_info`
- Búsqueda FTS5 con relevancia inteligente
- Validación proactiva antes de construcción
- Ejemplos de configuración listos para usar

### Herramientas Específicas para IA
- `get_node_as_tool_info`: Guía para usar nodos como herramientas IA
- `list_ai_tools`: Lista nodos capaces de IA
- `validate_workflow`: Validación específica para workflows de IA

## Sistema de Base de Datos

### Esquema Principal
```sql
CREATE TABLE nodes (
    node_type TEXT PRIMARY KEY,
    display_name TEXT,
    description TEXT,
    category TEXT,
    is_ai_tool INTEGER,
    properties_schema TEXT,
    operations TEXT,
    documentation TEXT
);
```

### Características
- SQLite con FTS5 para búsqueda rápida
- Adaptador dual: better-sqlite3 / sql.js
- Fallback automático por compatibilidad
- Migración automática de esquemas

## Cobertura de Nodos

### Estadísticas Actuales
- **528/528 nodos** cargados (100%)
- **520 nodos** con propiedades (98.5%)
- **470 nodos** con documentación (90%)
- **263 nodos** capaces de IA (50%)

### Categorías Principales
- **Core**: Nodos fundamentales (HTTP, IF, Function)
- **Communication**: Email, Slack, Discord
- **Data**: Bases de datos, APIs, transformaciones
- **AI**: OpenAI, Anthropic, Google AI
- **Triggers**: Webhooks, schedules, file watchers

## Métricas de Rendimiento

### Tiempos de Respuesta
- Búsqueda de nodos: ~12ms
- Validación de nodo: ~50ms
- Validación de workflow: ~200ms
- Consulta de base de datos: ~5ms

### Tamaños de Respuesta
- `get_node_info`: 100KB+ (completo)
- `get_node_essentials`: 5KB (optimizado)
- `search_nodes`: 2-10KB (lista)
- `validate_workflow`: 1-5KB (resultado)

## Resolución de Problemas

### Errores Comunes
1. **Node module version mismatch**: Fallback automático a sql.js
2. **API n8n no disponible**: Herramientas de gestión se desactivan
3. **Memoria insuficiente**: Usar `get_node_essentials` en lugar de `get_node_info`

### Diagnóstico
```bash
# Verificar estado de la base de datos
npm run validate

# Probar conexión API n8n
npm run test:n8n-manager

# Verificar herramientas MCP
npm run test:mcp-tools
```

## Licencia y Contribución

- **Licencia**: MIT
- **Autor**: Romuald Czlonkowski
- **Contribuciones**: Bienvenidas via GitHub PRs
- **Documentación**: Mantener actualizada con cambios

## Próximos Pasos

### Funcionalidades Planeadas
- Tracking de versiones históricas
- Generación automática de plantillas
- Métricas de performance
- Integración con n8n Cloud
- Soporte WebSocket para actualizaciones en tiempo real

### Mejoras de IA
- Sugerencias inteligentes de nodos
- Autocompletado de configuraciones
- Análisis de workflows existentes
- Recomendaciones de optimización