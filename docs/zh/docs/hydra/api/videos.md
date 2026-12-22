# 视频

视频接口支持同步或异步生成视频，并提供任务查询、删除和视频下载接口。可根据业务需要选择等待生成结果或通过任务 ID 查询进度。

| 路径 | 说明 |
|---|---|
| `POST /v1/videos` | 创建视频生成任务（异步） |
| `POST /v1/videos/sync` | 同步生成视频 |
| `GET /v1/videos/{id}` | 查询任务 |
| `DELETE /v1/videos/{id}` | 删除任务 |
| `GET /v1/videos/{id}/content` | 下载视频文件 |

视频生成有两种用法：

- 异步：`POST /v1/videos` 立即返回任务，轮询 `GET /v1/videos/{id}` 直到 `status` 为 `completed`，再用 `GET /v1/videos/{id}/content` 下载。
- 同步：`POST /v1/videos/sync` 等生成完成后直接返回视频文件。

## 创建视频任务

`POST /v1/videos`

提交一个视频生成任务，立即返回任务对象。

### 请求

`Content-Type: multipart/form-data`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `prompt` | string | 是 | — | 视频描述 |
| `seconds` | string | 否 | 模型默认 | 视频时长（秒），正整数字符串，如 `"5"` |
| `size` | string | 否 | 模型默认 | 分辨率，`宽x高` 格式，如 `832x480` |
| `input_reference` | file | 否 | — | 参考图像，用于图生视频 |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `width` / `height` | integer | 分辨率，未传 `size` 时使用 |
| `num_frames` | integer | 帧数。传了 `num_frames` 时忽略 `seconds` |
| `fps` | integer | 帧率，默认 24。时长 = `num_frames` / `fps` |
| `negative_prompt` | string | 负向提示词 |
| `num_inference_steps` | integer | 扩散采样步数，取值 1–200 |
| `guidance_scale` | number | 引导系数，取值 0–20 |
| `seed` | integer | 随机种子 |

### 返回

任务对象：

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 任务 id，后续查询、下载、删除都用它 |
| `object` | string | 固定为 `video` |
| `status` | string | `queued`、`in_progress`、`completed`、`failed` |
| `model` | string | 模型名称 |
| `prompt` | string | 请求的描述 |
| `progress` | integer | 进度，0–100 |
| `seconds` | string | 请求的时长 |
| `size` | string | 请求的分辨率 |
| `created_at` | integer | 创建时间（Unix 秒） |
| `completed_at` | integer | 完成时间，未完成时为 `null` |
| `expires_at` | integer | 文件过期时间（Unix 秒），为 `null` 表示没有设置过期时间 |
| `error` | object | 失败时的错误，含 `code`、`message` |
| `media_type` | string | 视频格式，`video/mp4` |

```json
{
  "id": "video_gen_3f2a9c1d8e7b4a6f9c0d1e2f3a4b5c6d",
  "object": "video",
  "status": "queued",
  "model": "your-video-model",
  "prompt": "海浪拍打礁石，镜头缓慢推进",
  "progress": 0,
  "seconds": "5",
  "size": "832x480",
  "created_at": 1759046400,
  "completed_at": null,
  "expires_at": null,
  "error": null,
  "media_type": "video/mp4"
}
```

## 同步生成视频

`POST /v1/videos/sync`

提交生成请求并等待完成，响应体直接是 MP4 文件。

### 请求

与[创建视频任务](#创建视频任务)相同。

### 返回

响应体是视频二进制，`Content-Type: video/mp4`。

## 查询视频任务

`GET /v1/videos/{id}`

查询任务状态和进度。

### 请求

| 参数 | 位置 | 必填 | 说明 |
|---|---|---|---|
| `id` | 路径 | 是 | 创建任务时返回的 `id` |

不需要请求体，不需要 `model`。

### 返回

任务对象，字段同[创建视频任务](#创建视频任务)。

## 删除视频任务

`DELETE /v1/videos/{id}`

删除任务及其视频文件。任务仍在排队或生成中时会先取消。

### 请求

同[查询视频任务](#查询视频任务)。

### 返回

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 任务 id |
| `object` | string | 固定为 `video.deleted` |
| `deleted` | boolean | 固定为 `true` |

```json
{
  "id": "video_gen_3f2a9c1d8e7b4a6f9c0d1e2f3a4b5c6d",
  "object": "video.deleted",
  "deleted": true
}
```

## 下载视频

`GET /v1/videos/{id}/content`

下载已完成任务的视频文件。

### 请求

同[查询视频任务](#查询视频任务)。

### 返回

响应体是视频二进制，`Content-Type: video/mp4`，`Content-Disposition` 中带文件名。
