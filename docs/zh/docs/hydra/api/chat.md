# 对话补全

对话补全接口根据输入的消息生成模型回复，适用于聊天和多轮对话等场景。接口兼容 OpenAI Chat Completions，并支持单次或批量提交对话。

| 路径 | 说明 |
|---|---|
| `POST /v1/chat/completions` | 对话补全，兼容 OpenAI Chat Completions |
| `POST /v1/chat/completions/batch` | 一次请求提交多段对话 |

## 创建对话补全

`POST /v1/chat/completions`

输入一组消息，模型返回下一条回复。支持流式、工具调用、结构化输出、多模态输入。

### 请求

`Content-Type: application/json`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `messages` | array | 是 | — | 消息列表，见下方「消息格式」 |
| `max_completion_tokens` | integer | 否 | 上下文剩余长度 | 最多生成的 token 数 |
| `max_tokens` | integer | 否 | — | 已弃用，含义同 `max_completion_tokens` |
| `temperature` | number | 否 | 模型默认值，无则 1.0 | 采样温度，越大越随机 |
| `top_p` | number | 否 | 模型默认值，无则 1.0 | 核采样概率阈值 |
| `n` | integer | 否 | `1` | 每条输入生成的回复数 |
| `stop` | string / array | 否 | — | 停止词，生成到其中任意一个时停止 |
| `seed` | integer | 否 | — | 随机种子 |
| `stream` | boolean | 否 | `false` | 是否流式返回 |
| `stream_options` | object | 否 | — | 流式选项，`include_usage` 表示在流末尾返回用量 |
| `frequency_penalty` | number | 否 | `0` | 频率惩罚 |
| `presence_penalty` | number | 否 | `0` | 存在惩罚 |
| `logit_bias` | object | 否 | — | 调整指定 token 的出现概率 |
| `logprobs` | boolean | 否 | `false` | 是否返回输出 token 的对数概率 |
| `top_logprobs` | integer | 否 | `0` | 每个位置返回概率最高的 token 数，需 `logprobs=true` |
| `response_format` | object | 否 | — | 输出格式：`{"type": "json_object"}` 或 `{"type": "json_schema", "json_schema": {...}}` |
| `tools` | array | 否 | — | 可调用的工具（函数）列表 |
| `tool_choice` | string / object | 否 | 有 `tools` 时 `auto`，否则 `none` | 工具选择：`none`、`auto`、`required`，或指定某个函数 |
| `parallel_tool_calls` | boolean | 否 | `true` | 是否允许一次返回多个工具调用 |
| `reasoning_effort` | string | 否 | — | 推理强度：`none`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`，推理模型支持 |
| `user` | string | 否 | — | 终端用户标识，不参与推理 |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `top_k` | integer | 只在概率最高的 k 个 token 中采样 |
| `min_p` | number | 相对最高概率的最小概率阈值 |
| `repetition_penalty` | number | 重复惩罚，大于 1 抑制重复 |
| `min_tokens` | integer | 最少生成的 token 数 |
| `stop_token_ids` | array | 停止 token id 列表 |
| `ignore_eos` | boolean | 忽略结束符，一直生成到长度上限 |
| `chat_template_kwargs` | object | 传给对话模板的参数，如 `{"enable_thinking": false}` 关闭思考 |
| `include_reasoning` | boolean | 是否返回推理内容，默认 `true` |
| `thinking_token_budget` | integer | 推理内容的 token 上限 |
| `structured_outputs` | object | 结构化输出约束，如 `{"json": {...}}`、`{"regex": "..."}`、`{"choice": [...]}` |

全模态模型额外支持：

| 参数 | 类型 | 说明 |
|---|---|---|
| `modalities` | array | 输出模态，如 `["text"]`、`["text", "audio"]`。不传时输出模型支持的全部模态 |
| `audio` | object | 音频输出格式，如 `{"format": "wav"}` |

#### 消息格式

每条消息包含 `role` 和 `content`：

| 字段 | 说明 |
|---|---|
| `role` | `system`、`developer`、`user`、`assistant`、`tool`（以及已弃用的 `function`） |
| `content` | 字符串，或内容片段数组 |
| `tool_calls` | `assistant` 消息中的工具调用 |
| `tool_call_id` | `tool` 消息对应的工具调用 id |

多模态模型的 `content` 片段类型：

| 类型 | 示例 |
|---|---|
| 文本 | `{"type": "text", "text": "描述这张图"}` |
| 图像 | `{"type": "image_url", "image_url": {"url": "https://... 或 data:image/png;base64,..."}}` |
| 视频 | `{"type": "video_url", "video_url": {"url": "https://..."}}` |
| 音频 | `{"type": "input_audio", "input_audio": {"data": "<Base64>", "format": "wav"}}` |

### 返回

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 请求 id，以 `chatcmpl-` 开头 |
| `object` | string | 固定为 `chat.completion` |
| `created` | integer | 创建时间（Unix 秒） |
| `model` | string | 模型名称（请求中的模型名称） |
| `choices[].index` | integer | 序号 |
| `choices[].message.role` | string | 固定为 `assistant` |
| `choices[].message.content` | string | 回复内容 |
| `choices[].message.reasoning` | string | 推理内容，推理模型返回，非推理模型为 `null` |
| `choices[].message.tool_calls` | array | 工具调用 |
| `choices[].finish_reason` | string | 结束原因：`stop`、`length`、`tool_calls` |
| `choices[].logprobs` | object | 对数概率，请求 `logprobs=true` 时返回 |
| `usage.prompt_tokens` | integer | 输入 token 数 |
| `usage.completion_tokens` | integer | 输出 token 数 |
| `usage.total_tokens` | integer | 总 token 数 |
| `usage.prompt_tokens_details.cached_tokens` | integer | 命中前缀缓存的输入 token 数 |

```json
{
  "id": "chatcmpl-8f3b2c1a9d7e4f6b",
  "object": "chat.completion",
  "created": 1759046400,
  "model": "your-chat-model",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "你好！有什么可以帮你的？",
        "reasoning": null
      },
      "logprobs": null,
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 12,
    "completion_tokens": 9,
    "total_tokens": 21,
    "prompt_tokens_details": {"cached_tokens": 0}
  }
}
```

全模态模型输出音频时，`choices` 中会多出一项，其 `message.audio.data` 是 Base64 编码的音频；输出图像时，`message.content` 为 `image_url` 片段数组。

### 流式

`stream=true` 时返回 `text/event-stream`，每个事件是一行 `data: <JSON>`，以 `data: [DONE]` 结束。每个 JSON 的 `object` 为 `chat.completion.chunk`，增量内容在 `choices[].delta` 中：

```text
data: {"choices":[{"delta":{"content":"","role":"assistant"},"finish_reason":null,"index":0}],"created":1759046400,"id":"chatcmpl-8f3b2c1a9d7e4f6b","model":"your-chat-model","object":"chat.completion.chunk"}

data: {"choices":[{"delta":{"content":"你好"},"finish_reason":null,"index":0}],"created":1759046400,"id":"chatcmpl-8f3b2c1a9d7e4f6b","model":"your-chat-model","object":"chat.completion.chunk"}

data: {"choices":[{"delta":{},"finish_reason":"stop","index":0}],"created":1759046400,"id":"chatcmpl-8f3b2c1a9d7e4f6b","model":"your-chat-model","object":"chat.completion.chunk"}

data: {"choices":[],"created":1759046400,"id":"chatcmpl-8f3b2c1a9d7e4f6b","model":"your-chat-model","object":"chat.completion.chunk","usage":{"completion_tokens":9,"prompt_tokens":12,"prompt_tokens_details":{"cached_tokens":0},"total_tokens":21}}

data: [DONE]
```

## 批量对话补全

`POST /v1/chat/completions/batch`

一次请求提交多段相互独立的对话，每段对话得到一个回复。

### 请求

`Content-Type: application/json`

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `messages` | array | 是 | — | 对话列表，每个元素是一段对话的消息数组，至少一段 |
| `max_completion_tokens` | integer | 否 | 上下文剩余长度 | 每段对话最多生成的 token 数 |
| `temperature` | number | 否 | 模型默认值 | 采样温度 |
| `top_p` | number | 否 | 模型默认值 | 核采样概率阈值 |
| `stop` | string / array | 否 | — | 停止词 |
| `seed` | integer | 否 | — | 随机种子 |
| `response_format` | object | 否 | — | 输出格式 |
| `logprobs` | boolean | 否 | `false` | 是否返回对数概率 |

扩展参数与 `POST /v1/chat/completions` 相同。不支持 `stream`、`tools`；`n` 只能为 1。

### 返回

结构与 `POST /v1/chat/completions` 的非流式返回相同。`choices` 中每一项对应一段对话，`index` 与请求中对话的顺序一致；`usage` 是所有对话的合计，`prompt_tokens_details` 固定为 `null`。

```json
{
  "id": "chatcmpl-2c7d9e1f3a5b4c6d",
  "object": "chat.completion",
  "created": 1759046400,
  "model": "your-chat-model",
  "choices": [
    {"index": 0, "message": {"role": "assistant", "content": "北京。"}, "finish_reason": "stop"},
    {"index": 1, "message": {"role": "assistant", "content": "巴黎。"}, "finish_reason": "stop"}
  ],
  "usage": {"prompt_tokens": 30, "completion_tokens": 6, "total_tokens": 36, "prompt_tokens_details": null}
}
```
