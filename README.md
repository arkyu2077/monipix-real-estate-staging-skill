# Monipix Real Estate Staging (`monipix-real-estate-staging`)

Virtually furnish, restyle, or declutter property photos with Monipix.

Powered by **Monipix** Remote MCP (`https://real-estate-staging.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-real-estate-staging-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-real-estate-staging-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-real-estate-staging": {
      "url": "https://real-estate-staging.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Furnish this empty living room in a warm modern style`
- `Restyle this bedroom for a real-estate listing`
- `Declutter this property photo without changing the room`

## Links
- Product page: https://monipix.com/
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
