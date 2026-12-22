# 图像

图像接口支持根据文本描述生成图像，也支持基于输入图像进行编辑。可用功能和参数取决于所使用的模型。

| 路径 | 说明 |
|---|---|
| `POST /v1/images/generations` | 文生图 |
| `POST /v1/images/edits` | 图像编辑（图生图） |

## 文生图

`POST /v1/images/generations`

根据文本描述生成一张或多张图像，图像以 Base64 编码返回。

### 请求

`Content-Type: application/json`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `prompt` | string | 是 | — | 图像描述 |
| `n` | integer | 否 | `1` | 生成张数，取值 1–10 |
| `size` | string | 否 | 模型默认尺寸 | 图像尺寸，格式为 `宽x高`，如 `1024x1024`。不支持 `auto` |
| `response_format` | string | 否 | `b64_json` | 只能为 `b64_json` |
| `output_format` | string | 否 | `png` | 图像编码格式：`png`、`jpeg`、`webp` |
| `user` | string | 否 | — | 终端用户标识，不参与推理 |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `negative_prompt` | string | 负向提示词，描述不希望出现的内容 |
| `num_inference_steps` | integer | 扩散采样步数，取值 1–200，不传时用模型默认值 |
| `guidance_scale` | number | 引导系数（CFG），取值 0–20，不传时用模型默认值 |
| `true_cfg_scale` | number | True CFG 系数，取值 0–20，部分模型支持 |
| `seed` | integer | 随机种子，固定后可复现结果；不传时随机 |

### 返回

| 字段 | 类型 | 说明 |
|---|---|---|
| `created` | integer | 生成完成的 Unix 时间戳（秒） |
| `data` | array | 图像列表 |
| `data[].b64_json` | string | Base64 编码的图像 |
| `output_format` | string | 图像编码格式 |
| `size` | string | 请求中指定的尺寸；未指定时为 `null` |

```json
{
  "created": 1759046400,
  "data": [
    {"b64_json": "iVBORw0KGgoAAAANSUhEUgAA..."}
  ],
  "output_format": "png",
  "size": "1024x1024"
}
```

## 图像编辑

`POST /v1/images/edits`

以一张或多张图像为输入，按文本指令生成新图像。

### 请求

`Content-Type: multipart/form-data`

标准参数：

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `model` | string | 是 | — | 模型名称 |
| `image` / `image[]` | file | 是 | — | 输入图像文件，可传多个。单次最多几张由模型决定 |
| `prompt` | string | 是 | — | 编辑指令 |
| `n` | integer | 否 | `1` | 生成张数 |
| `size` | string | 否 | `auto` | 输出尺寸，`宽x高` 格式；`auto` 表示与输入图像相同 |
| `response_format` | string | 否 | `b64_json` | 只能为 `b64_json` |
| `output_format` | string | 否 | `png` | 图像编码格式：`png`、`jpeg`、`webp` |
| `background` | string | 否 | `auto` | 背景处理方式 |
| `output_compression` | integer | 否 | `100` | 输出压缩质量，取值 0–100 |

常用扩展参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `mask_image` | file | 蒙版图像，标出需要编辑的区域 |
| `negative_prompt` | string | 负向提示词 |
| `num_inference_steps` | integer | 扩散采样步数 |
| `guidance_scale` | number | 引导系数 |
| `strength` | number | 编辑强度，越大与原图差异越大 |
| `seed` | integer | 随机种子 |

### 返回

与[文生图](#文生图)相同。`size` 为实际输出尺寸，或 `auto`。带思维链的模型会在 `cot_output` 中返回推理文本。
