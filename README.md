# n8n Template - Mi Plantilla Personalizada

## Acerca del Proyecto

Esta es mi plantilla personalizada de n8n para automatización de flujos de trabajo. Basada en n8n-mcp, un servidor MCP (Model Context Protocol) que permite la integración inteligente entre n8n y asistentes de IA.

## Características

- 🤖 Integración con IA mediante MCP
- 📊 Base de datos SQLite optimizada con búsqueda FTS5
- ✅ Validación inteligente de workflows
- 🔧 +40 herramientas MCP disponibles
- 📚 528 nodos de n8n documentados

## Instalación Rápida

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/n8n-template.git
cd n8n-template

# Instalar dependencias
npm install

# Compilar el proyecto
npm run build

# Iniciar en modo desarrollo
npm run dev
```

## Configuración

### Variables de Entorno

Crea un archivo `.env` con:

```bash
NODE_ENV=development
PORT=3000
N8N_API_URL=http://localhost:5678
N8N_API_KEY=tu-api-key
```

### Docker

```bash
# Iniciar con Docker
docker compose up -d

# Ver logs
docker compose logs -f
```

## Comandos Principales

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Modo desarrollo con auto-reload |
| `npm run build` | Compilar TypeScript |
| `npm test` | Ejecutar tests |
| `npm run rebuild` | Reconstruir base de datos |
| `npm start` | Iniciar servidor MCP |

## Estructura del Proyecto

```
src/
├── mcp/          # Servidor MCP y herramientas
├── database/     # Sistema de base de datos
├── services/     # Validación y procesamiento
├── utils/        # Utilidades y helpers
└── types/        # TypeScript definitions
```

## Uso con Claude Desktop

Añade a tu configuración de Claude Desktop:

```json
{
  "mcpServers": {
    "n8n-template": {
      "command": "node",
      "args": ["dist/index.js"],
      "cwd": "/ruta/a/este/proyecto"
    }
  }
}
```

## Personalización

Este template está listo para personalizar:

1. Modifica las herramientas MCP en `src/mcp/tools.ts`
2. Añade tus propios nodos en `src/database/`
3. Personaliza validaciones en `src/services/`

## Recursos

- [Documentación n8n](https://docs.n8n.io)
- [MCP Protocol](https://modelcontextprotocol.io)
- [Proyecto Original](https://github.com/romualdczlonkowski/n8n-mcp)

## Autor

**Daniel Castiblanco**
- GitHub: [@TU_USUARIO](https://github.com/TU_USUARIO)

## Licencia

MIT - Ver archivo LICENSE para más detalles

---

*Template personalizado para proyectos de automatización con n8n y IA*