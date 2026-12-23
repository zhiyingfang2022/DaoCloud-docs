# API 参考

大模型服务平台提供面向模型调用方的 HTTP 接口。接口支持的参数和具体行为取决于模型、推理后端及部署配置。

文档中的响应 JSON 示例用于说明接口结构，并非实测输出；示例中的模型名称是占位符，不代表特定模型支持所有参数。

## 开始调用

调用前，请在平台中选择可用模型并[创建 API Key](../apikey.md)。从平台获取模型服务的访问地址和模型名称，将以下示例中的占位符替换为实际值。

```bash
export BASE_URL="https://<模型服务访问地址>/v1"
export API_KEY="<API Key>"

curl "$BASE_URL/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<模型名称>","messages":[{"role":"user","content":"你好"}]}'
```

## 接口概览

以下接口是否可用以及支持的参数取决于实际部署和所选模型。

| 参考文档 | 用途 |
| --- | --- |
| [模型列表](models.md) | 查看当前 API Key 有权访问的模型。 |
| [对话补全](chat.md) | 根据消息生成回复，支持单次和批量对话。 |
| [文本补全](completions.md) | 根据提示文本生成后续内容。 |
| [Responses](responses.md) | 使用兼容 OpenAI Responses API 的接口生成回复。 |
| [Anthropic Messages](messages.md) | 使用兼容 Anthropic Messages API 的接口发送消息。 |
| [图像](images.md) | 根据文本生成图像或基于已有图像进行编辑。 |
| [音频](audio.md) | 将文本合成为语音或将音频转写为文本。 |
| [视频](videos.md) | 生成视频，以及查询、删除视频任务和下载结果。 |

下表按请求方法和路径列出了各接口：

| 方法和路径 | 说明 | 参考文档 |
| --- | --- | --- |
| `GET /v1/models` | 列出可用模型 | [模型列表](models.md) |
| `POST /v1/chat/completions` | 对话补全 | [对话补全](chat.md) |
| `POST /v1/chat/completions/batch` | 批量对话补全 | [对话补全](chat.md) |
| `POST /v1/completions` | 文本补全 | [文本补全](completions.md) |
| `POST /v1/responses` | 创建响应 | [Responses](responses.md) |
| `POST /v1/messages` | Anthropic Messages | [Anthropic Messages](messages.md) |
| `POST /v1/images/generations` | 文生图 | [图像](images.md) |
| `POST /v1/images/edits` | 图像编辑 | [图像](images.md) |
| `POST /v1/audio/speech` | 语音合成 | [音频](audio.md) |
| `POST /v1/audio/transcriptions` | 语音识别 | [音频](audio.md) |
| `POST /v1/videos` | 创建视频任务 | [视频](videos.md) |
| `POST /v1/videos/sync` | 同步生成视频 | [视频](videos.md) |
| `GET /v1/videos/{id}` | 查询视频任务 | [视频](videos.md) |
| `DELETE /v1/videos/{id}` | 删除视频任务 | [视频](videos.md) |
| `GET /v1/videos/{id}/content` | 下载视频 | [视频](videos.md) |

## 通用约定

- 使用请求头 `Authorization: Bearer <API Key>` 进行鉴权。`/v1/messages` 也接受 `x-api-key` 请求头。
- 除模型列表和按 ID 操作的视频接口外，请求需要提供 `model`。JSON 请求将其放在请求体中，表单请求将其放在表单字段中。
- 支持流式输出的接口可通过 `stream: true` 开启流式响应，具体事件格式取决于接口协议。
- Chat 和 Completions 使用 `data:` 行，并以 `data: [DONE]` 结束；Responses 和 Anthropic Messages 使用 `event:` 和 `data:` 行，不包含 `[DONE]`。

错误响应体采用 OpenAI 格式，例如：

```json
{
  "error": {
    "message": "The model `foo` does not exist or you do not have access to it.",
    "type": "invalid_request_error",
    "param": null,
    "code": "model_not_found"
  }
}
```
