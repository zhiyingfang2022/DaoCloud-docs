# 模型列表

通过模型列表接口，可以查看当前 API Key 有权访问的模型及其元数据。调用其他接口时，可使用返回的模型 ID 指定目标模型。

| 路径 | 说明 |
|---|---|
| `GET /v1/models` | 列出当前 API Key 可用的模型 |

## 列出模型

`GET /v1/models`

返回当前 API Key 有权访问的模型及其元数据。

### 请求

无请求参数。

### 返回

| 字段 | 类型 | 说明 |
|---|---|---|
| `data` | array | 模型列表 |
| `data[].id` | string | 模型名称，调用其他接口时填入 `model` |
| `data[].object` | string | 固定为 `model` |
| `data[].created` | integer | 模型上架时间（Unix 秒） |
| `data[].name` | string | 展示名称 |
| `data[].description` | string | 模型描述 |
| `data[].context_length` | integer | 上下文长度 |
| `data[].max_output_length` | integer | 最大输出长度 |
| `data[].input_modalities` | array | 输入模态，如 `text`、`image` |
| `data[].output_modalities` | array | 输出模态 |

`name` 及之后的字段都是可选的，只在平台为该模型填写了元数据时返回。

```json
{
  "data": [
    {
      "id": "your-chat-model",
      "object": "model",
      "created": 1759046400,
      "name": "Your Chat Model",
      "context_length": 32768,
      "input_modalities": ["text"],
      "output_modalities": ["text"]
    }
  ]
}
```
