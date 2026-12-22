# Responses

Responses 接口根据文本或消息列表生成回复，支持工具调用、推理和流式输出。接口兼容 OpenAI Responses API，多轮对话需要在请求中提供完整历史。

| 路径 | 说明 |
|---|---|
| `POST /v1/responses` | 创建响应，兼容 OpenAI Responses API |

## 创建响应

`POST /v1/responses`

输入文本或消息列表，模型生成回复。支持工具调用、推理和流式。响应不在服务端保存，多轮对话需在 `input` 中带上完整历史。

### 请求

`Content-Type: application/json`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `input` | string / array | 是 | — | 输入。字符串，或消息 / 输入项数组 |
| `instructions` | string | 否 | — | 系统指令 |
| `max_output_tokens` | integer | 否 | 上下文剩余长度 | 最多生成的 token 数 |
| `temperature` | number | 否 | 模型默认值 | 采样温度 |
| `top_p` | number | 否 | 模型默认值 | 核采样概率阈值 |
| `tools` | array | 否 | `[]` | 可调用的工具 |
| `tool_choice` | string / object | 否 | `auto` | 工具选择 |
| `parallel_tool_calls` | boolean | 否 | `true` | 是否允许并行工具调用 |
| `max_tool_calls` | integer | 否 | — | 最多工具调用次数 |
| `reasoning` | object | 否 | — | 推理设置，如 `{"effort": "low"}` |
| `text` | object | 否 | — | 文本输出格式，如 `{"format": {"type": "json_schema", ...}}` |
| `include` | array | 否 | — | 额外返回的内容 |
| `stream` | boolean | 否 | `false` | 是否流式返回 |
| `truncation` | string | 否 | `disabled` | 上下文超长时的截断策略 |
| `top_logprobs` | integer | 否 | `0` | 返回概率最高的 token 数 |
| `metadata` | object | 否 | — | 自定义键值对，原样返回 |
| `user` | string | 否 | — | 终端用户标识 |

不支持 `prompt`（提示词模板），传入非空值返回 400。

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `top_k` | integer | 只在概率最高的 k 个 token 中采样 |
| `repetition_penalty` | number | 重复惩罚 |
| `seed` | integer | 随机种子 |
| `stop` | string / array | 停止词 |
| `chat_template_kwargs` | object | 传给对话模板的参数，如 `{"enable_thinking": false}` |
| `include_reasoning` | boolean | 是否返回推理内容 |

### 返回

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 响应 id，以 `resp_` 开头 |
| `object` | string | 固定为 `response` |
| `created_at` | integer | 创建时间（Unix 秒） |
| `model` | string | 模型名称（请求中的模型名称） |
| `status` | string | `completed`、`in_progress`、`incomplete`、`cancelled` |
| `output` | array | 输出项：`message`（文本回复）、`reasoning`（推理内容）、`function_call`（工具调用）等 |
| `usage.input_tokens` | integer | 输入 token 数 |
| `usage.input_tokens_details.cached_tokens` | integer | 命中前缀缓存的输入 token 数 |
| `usage.output_tokens` | integer | 输出 token 数 |
| `usage.output_tokens_details.reasoning_tokens` | integer | 推理 token 数 |
| `usage.total_tokens` | integer | 总 token 数 |
| `error` | object | 失败时的错误 |

返回中还会回显请求的 `instructions`、`tools`、`tool_choice`、`temperature`、`top_p`、`max_output_tokens`、`reasoning`、`text`、`truncation`、`metadata` 等字段。

```json
{
  "id": "resp_7c2e9f1a3b5d4e6f",
  "object": "response",
  "created_at": 1759046400,
  "model": "your-chat-model",
  "status": "completed",
  "output": [
    {
      "id": "msg_4b6d8f0a2c4e",
      "type": "message",
      "role": "assistant",
      "status": "completed",
      "content": [{"type": "output_text", "text": "你好！有什么可以帮你的？", "annotations": []}]
    }
  ],
  "usage": {
    "input_tokens": 12,
    "input_tokens_details": {"cached_tokens": 0},
    "output_tokens": 9,
    "output_tokens_details": {"reasoning_tokens": 0},
    "total_tokens": 21
  }
}
```

### 流式

`stream=true` 时返回 `text/event-stream`，每个事件由 `event:` 行和 `data:` 行组成，没有 `[DONE]`，收到 `response.completed` 即结束。常见事件：

| 事件 | 说明 |
|---|---|
| `response.created` | 响应已创建，`data.response` 是响应对象 |
| `response.in_progress` | 开始生成 |
| `response.output_item.added` | 新增输出项 |
| `response.output_text.delta` | 文本增量，`data.delta` 为新增文本 |
| `response.reasoning_text.delta` | 推理内容增量 |
| `response.output_item.done` | 输出项完成 |
| `response.completed` | 生成完成，`data.response` 含完整输出和 `usage` |

```text
event: response.created
data: {"type":"response.created","response":{"id":"resp_7c2e9f1a3b5d4e6f","status":"in_progress",...}}

event: response.output_text.delta
data: {"type":"response.output_text.delta","delta":"你好",...}

event: response.completed
data: {"type":"response.completed","response":{"id":"resp_7c2e9f1a3b5d4e6f","status":"completed","usage":{...},...}}
```
