# gbrain — Búsqueda semántica en Obsidian

Prompt para instalar y configurar [gbrain](https://github.com/garrytan/gbrain) como capa de búsqueda semántica sobre tu vault de Obsidian.

## Prompt

```
Quiero montar búsqueda semántica en mi vault de Obsidian. Instala gbrain (https://github.com/garrytan/gbrain), configúralo para indexar mi vault, y haz una prueba con 3 búsquedas de ejemplo para verificar que funciona.
```

## Qué hace el asistente

1. Instala Bun (runtime) y gbrain
2. Inicializa un brain apuntando a tu vault
3. Importa todas las notas
4. Genera embeddings (necesita API key de OpenAI)
5. Ejecuta 3 búsquedas de prueba para verificar

## Requisitos

- Un vault de Obsidian con notas
- API key de OpenAI (para embeddings, ~$0.01 por vault medio)
- Un asistente de código: Claude Code, Cursor, Windsurf, Copilot

## Artículo relacionado

[gbrain: búsqueda semántica real en tu vault de Obsidian](https://soymarketingultra.com/?p=1807)
