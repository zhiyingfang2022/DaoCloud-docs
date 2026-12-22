# 音频

音频接口支持将文本合成为语音，以及将音频转写为文本。可根据业务场景选择语音合成或语音识别接口。

| 路径 | 说明 |
|---|---|
| `POST /v1/audio/speech` | 语音合成（TTS） |
| `POST /v1/audio/transcriptions` | 语音识别（ASR） |

## 语音合成

`POST /v1/audio/speech`

把文本合成为语音，响应体直接是音频文件。

### 请求

`Content-Type: application/json`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `input` | string | 是 | — | 待合成的文本，不能为空 |
| `voice` | string | 否 | 模型默认音色 | 音色名称，也可写作 `speaker`。可用音色由模型决定 |
| `instructions` | string | 否 | — | 对语气、风格的描述。音色设计类模型必填 |
| `response_format` | string | 否 | `wav` | 音频格式：`wav`、`pcm`、`flac`、`mp3` |
| `speed` | number | 否 | `1.0` | 语速，取值 0.25–4.0 |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `language` | string | 合成语言 |
| `ref_audio` | string | 参考音频（URL 或 Base64），用于音色克隆 |
| `ref_text` | string | 参考音频对应的文本 |
| `seed` | integer | 随机种子 |
| `max_new_tokens` | integer | 最多生成的音频 token 数 |

### 返回

响应体是音频二进制，`Content-Type` 随 `response_format` 变化：

| `response_format` | `Content-Type` |
|---|---|
| `wav` | `audio/wav` |
| `pcm` | `audio/pcm`（16 位 PCM，无文件头） |
| `flac` | `audio/flac` |
| `mp3` | `audio/mpeg` |

## 语音识别

`POST /v1/audio/transcriptions`

把音频转写为文本。

### 请求

`Content-Type: multipart/form-data`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `file` | file | 是 | — | 音频文件 |
| `language` | string | 否 | 自动识别 | 音频语言，ISO-639-1 代码，如 `zh`、`en` |
| `prompt` | string | 否 | `""` | 提示文本，用于引导风格或专有名词 |
| `response_format` | string | 否 | `json` | 返回格式：`json`、`text`、`verbose_json`、`diarized_json`。不支持 `srt`、`vtt` |
| `temperature` | number | 否 | `0` | 采样温度 |
| `timestamp_granularities[]` | array | 否 | — | 时间戳粒度，`segment` 或 `word`，需配合 `verbose_json` |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `hotwords` | string | 热词 |
| `to_language` | string | 目标语言，部分模型支持边识别边翻译 |
| `seed` | integer | 随机种子 |

### 返回

`response_format` 为 `json` 或 `text` 时：

| 字段 | 类型 | 说明 |
|---|---|---|
| `text` | string | 转写文本 |
| `usage.type` | string | 固定为 `duration` |
| `usage.seconds` | integer | 输入音频时长（秒，向上取整） |

```json
{
  "text": "欢迎使用语音识别服务。",
  "usage": {"type": "duration", "seconds": 3}
}
```

`verbose_json` 返回 `duration`、`language`、`text`、`segments`、`words`，不含 `usage`。`diarized_json` 返回 `duration`、`text`、带说话人标记的 `segments` 和 `usage`。
