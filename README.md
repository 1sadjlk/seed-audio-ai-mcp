# Seed Audio AI MCP

A lightweight, read-only Streamable HTTP Model Context Protocol server for [Seed Audio AI](https://seedaud.io/) that lets AI assistants search and retrieve public CC0-1.0 sound effect metadata and audio preview URLs.

## Live Browser Tools

- [AI audio generator](https://seedaud.io/) — Create multi-layered scene audio, dialogue, and soundscapes with Seed Audio 1.5.
- [text to speech](https://seedaud.io/text-to-speech/) — Generate multilingual voiceovers and permission-aware voice clones.
- [free sound effects library](https://seedaud.io/sound-effects/) — Browse 153 CC0-1.0 real field recordings and 1,110 synthesized sound effects.

Alongside cloud generation, Seed Audio AI offers 14 free local browser audio tools that process files on your device, including a vocal remover, stem splitter, MP3 cutter, audio converter, MP3 to MIDI, and BPM/key detection.

## MCP Configuration

Connect any Streamable HTTP-compatible MCP client directly to the public endpoint (no API key required):

```json
{
  "mcpServers": {
    "seed-audio-ai": {
      "type": "http",
      "url": "https://seedaud.io/mcp/"
    }
  }
}
```

## Read-Only MCP Tools

| Tool | Parameters | Returns |
| --- | --- | --- |
| `search_sounds` | `query`, `category`, `locale` (`en` \| `zh`), `offset`, `limit` (`1`–`20`) | Paginated CC0-1.0 field recording matches with titles, tags, duration, and `previewUrl` |
| `get_sound` | `id`, `locale` (`en` \| `zh`) | Full CC0-1.0 sound metadata, license information, and direct `previewUrl` |

## Honest Limits

- **Catalog Scope**: Provides read-only metadata and `previewUrl` lookup strictly for the 153 CC0-1.0 real field recordings.
- **Web-Only Generation**: AI audio generation, text to speech, voice cloning, and cloud processing take place in the web studio, not via MCP.
- **Third-Party Status**: Seed Audio AI is an independent third-party service and is not affiliated with any upstream model provider.

## Support & License

- **Support**: [support@seedaud.io](mailto:support@seedaud.io)
- **License**: MIT
