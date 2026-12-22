# 文本补全

文本补全接口根据给定的提示文本继续生成内容，适用于文本续写和代码补全等场景。该接口兼容旧版 OpenAI Completions API。

| 路径 | 说明 |
|---|---|
| `POST /v1/completions` | 文本续写，兼容 OpenAI Completions（旧版接口） |

## 创建文本补全

`POST /v1/completions`

给定一段提示文本，模型从提示末尾继续生成。不套用对话模板，适合基座模型、代码补全、自行拼接提示词的场景。

### 请求

`Content-Type: application/json`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `prompt` | string / array | 是 | — | 提示文本。可以是字符串、字符串数组（批量）、token id 数组 |
| `max_tokens` | integer | 否 | `16` | 最多生成的 token 数 |
| `temperature` | number | 否 | 模型默认值，无则 1.0 | 采样温度 |
| `top_p` | number | 否 | 模型默认值，无则 1.0 | 核采样概率阈值 |
| `n` | integer | 否 | `1` | 每条提示生成的结果数 |
| `stop` | string / array | 否 | — | 停止词 |
| `seed` | integer | 否 | — | 随机种子 |
| `stream` | boolean | 否 | `false` | 是否流式返回 |
| `stream_options` | object | 否 | — | 流式选项，`include_usage` 表示在流末尾返回用量 |
| `echo` | boolean | 否 | `false` | 是否在结果前附上提示文本 |
| `logprobs` | integer | 否 | — | 返回每个位置概率最高的若干个 token 的对数概率 |
| `logit_bias` | object | 否 | — | 调整指定 token 的出现概率 |
| `frequency_penalty` | number | 否 | `0` | 频率惩罚 |
| `presence_penalty` | number | 否 | `0` | 存在惩罚 |
| `suffix` | string | 否 | — | 插入文本的后缀 |
| `user` | string | 否 | — | 终端用户标识，不参与推理 |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `top_k` | integer | 只在概率最高的 k 个 token 中采样 |
| `min_p` | number | 相对最高概率的最小概率阈值 |
| `repetition_penalty` | number | 重复惩罚 |
| `min_tokens` | integer | 最少生成的 token 数 |
| `stop_token_ids` | array | 停止 token id 列表 |
| `ignore_eos` | boolean | 忽略结束符 |
| `response_format` | object | 输出格式约束，同对话补全 |
| `structured_outputs` | object | 结构化输出约束 |

### 返回

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 请求 id，以 `cmpl-` 开头 |
| `object` | string | 固定为 `text_completion` |
| `created` | integer | 创建时间（Unix 秒） |
| `model` | string | 模型名称（请求中的模型名称） |
| `choices[].index` | integer | 序号 |
| `choices[].text` | string | 生成的文本 |
| `choices[].logprobs` | object | 对数概率，请求 `logprobs` 时返回 |
| `choices[].finish_reason` | string | 结束原因：`stop`、`length` |
| `usage` | object | 用量，字段同对话补全 |

```json
{
  "id": "cmpl-5a1c7e9b3d2f4a6c",
  "object": "text_completion",
  "created": 1759046400,
  "model": "your-base-model",
  "choices": [
    {"index": 0, "text": " 是中国的首都，也是政治和文化中心。", "logprobs": null, "finish_reason": "stop"}
  ],
  "usage": {"prompt_tokens": 2, "completion_tokens": 14, "total_tokens": 16}
}
```

### 流式

`stream=true` 时返回 `text/event-stream`，格式与对话补全相同，增量文本在 `choices[].text` 中，`object` 为 `text_completion`，以 `data: [DONE]` 结束。
