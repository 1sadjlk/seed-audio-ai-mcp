# Seed Audio AI MCP

远程无状态 Streamable HTTP MCP 服务（https://seedaud.io/mcp/），无需登录即可免鉴权检索 153 条 CC0-1.0 实录音效并获取试听链接。

## 在线网页工具

官网工作台还提供在线创作与音频处理能力：

- [AI audio generator](https://seedaud.io/)：支持场景音频、多角色对话与声音设计。
- [text to speech](https://seedaud.io/text-to-speech/)：提供多语种文本转语音与已获授权的语音克隆。
- [free sound effects library](https://seedaud.io/sound-effects/)：浏览 153 条 CC0-1.0 实录音效与 1,110 条合成音效。

此外，官网内置 14 款本地浏览器免费音频工具（去人声、分轨、裁剪、格式转换、MP3 转 MIDI 等），全部在本地运行，不上传用户音频。

## MCP 配置

```json
{
  "mcpServers": {
    "seed-audio-ai": {
      "type": "streamable-http",
      "url": "https://seedaud.io/mcp/"
    }
  }
}
```

## 只读 MCP 工具

| 工具 | 说明 | 参数 |
| --- | --- | --- |
| `search_sounds` | 检索 CC0-1.0 实录音效 | 关键词、分类、中英文 `locale`、`offset`、`limit` |
| `get_sound` | 获取单条音效详情与 `previewUrl` | `id` |

## 使用边界

- 远程 MCP 仅提供实录音效元数据与试听链接检索。
- AI 音频生成需在官网工作台完成。
- 本服务为独立第三方服务。

支持邮箱：support@seedaud.io ｜ 开源协议：MIT
