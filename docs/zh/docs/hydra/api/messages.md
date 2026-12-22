# Anthropic Messages

Messages 接口兼容 Anthropic Messages API，支持使用 Anthropic SDK 等客户端调用模型。通过该接口，可以发送消息并获取模型生成的回复。

| 路径 | 说明 |
|---|---|
| `POST /v1/messages` | 创建消息，兼容 Anthropic Messages API |

## 创建消息

`POST /v1/messages`

用于让 Anthropic SDK 等按 Anthropic 协议调用的客户端直接接入。

### 请求

`Content-Type: application/json`

鉴权可以用 `x-api-key: <API Key>`（Anthropic SDK 的默认方式），也可以用 `Authorization: Bearer <API Key>`。`anthropic-version` 等请求头可以照常发送，不影响结果。

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `messages` | array | 是 | — | 消息列表，`role` 为 `user` 或 `assistant`，`content` 为字符串或内容块数组 |
| `max_tokens` | integer | 是 | — | 最多生成的 token 数，必须大于 0 |
| `system` | string / array | 否 | — | 系统提示 |
| `stop_sequences` | array | 否 | — | 停止序列 |
| `stream` | boolean | 否 | `false` | 是否流式返回 |
| `temperature` | number | 否 | 模型默认值 | 采样温度 |
| `top_p` | number | 否 | 模型默认值 | 核采样概率阈值 |
| `top_k` | integer | 否 | 模型默认值 | 只在概率最高的 k 个 token 中采样 |
| `tools` | array | 否 | — | 工具列表，每个工具含 `name`、`description`、`input_schema` |
| `tool_choice` | object | 否 | — | 工具选择：`{"type": "auto" \| "any" \| "none"}` 或 `{"type": "tool", "name": "..."}` |
| `metadata` | object | 否 | — | 元数据 |
| `output_config` | object | 否 | — | 输出设置，含 `effort`（推理强度）、`format`（结构化输出格式） |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `chat_template_kwargs` | object | 传给对话模板的参数，如 `{"enable_thinking": false}` |

内容块类型：`text`、`image`、`tool_use`、`tool_result`、`tool_reference`、`thinking`、`redacted_thinking`。

### 返回

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 消息 id |
| `type` | string | 固定为 `message` |
| `role` | string | 固定为 `assistant` |
| `model` | string | 模型名称（请求中的模型名称） |
| `content` | array | 内容块：`text`、`thinking`（推理内容）、`tool_use`（工具调用） |
| `stop_reason` | string | 结束原因：`end_turn`、`max_tokens`、`stop_sequence`、`tool_use` |
| `stop_sequence` | string | 命中的停止序列 |
| `usage.input_tokens` | integer | 输入 token 数 |
| `usage.output_tokens` | integer | 输出 token 数 |
| `usage.cache_read_input_tokens` | integer | 命中前缀缓存的输入 token 数 |

```json
{
  "id": "msg_9e1b3d5f7a2c4e6b",
  "type": "message",
  "role": "assistant",
  "model": "your-chat-model",
  "content": [{"type": "text", "text": "你好！有什么可以帮你的？"}],
  "stop_reason": "end_turn",
  "usage": {"input_tokens": 12, "output_tokens": 9}
}
```

### 流式

`stream=true` 时返回 `text/event-stream`，事件格式与 Anthropic 一致：`message_start` → `content_block_start` → `content_block_delta`（多次）→ `content_block_stop` → `message_delta`（含 `stop_reason` 和累计 `output_tokens`）→ `message_stop`。期间可能出现 `ping` 事件。没有 `[DONE]`。

```text
event: message_start
data: {"type":"message_start","message":{"id":"msg_9e1b3d5f7a2c4e6b","type":"message","role":"assistant","model":"your-chat-model","content":[],"usage":{"input_tokens":12,"output_tokens":0}}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"你好"}}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":9}}

event: message_stop
data: {"type":"message_stop"}
```
