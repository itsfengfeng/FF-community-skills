# Gemini Nano Banana 3 调用参考

本文为 [`../SKILL.md`](../SKILL.md) 的配套调用手册，完整汉化自 `google-gemini/demolab` 的 `skills/research-visuals/references/nano-banana-3.md`（Apache-2.0），未删减任何参数、契约与示例。只要某张图走 `image`、`code → image`、`image → code` 或 `image + code` 模式，就先查阅本文件。

## 1. 调用优先级

在当前环境里，按顺序选用第一个支持所需字段（如 `background: "transparent"` 或输入参考图）的通道：

1. **内置生图/改图工具**（配置有 `gemini-nano-banana-3`；*本机即 `image-generator` 子代理，支持 `ImagePaths` 传入参考图做 `code → image` 精修*）。
2. **随技能附带的脚本** [`../scripts/nb3.py`](../scripts/nb3.py)（仅依赖 Python 3 标准库，需要环境变量 `GEMINI_API_KEY`；调用时用技能目录绝对路径运行 `python <skill-dir>/scripts/nb3.py --help`）。
3. **`gemini-api` CLI**（若已在 `PATH` 中），必须传入 `-m gemini-nano-banana-3 --output-mime-type image/png`（否则 `gemini-api image` 默认输出 JPEG）。
4. **直接用 `curl` 调 Interactions API**（见下文；适合无生图工具和 SDK、但配有 `GEMINI_API_KEY` 的任意终端）。

如果**既没有内置生图工具，也没有配置 `GEMINI_API_KEY`**，所有图全部回退到 `code` 模式（HTML/SVG + 无头浏览器截图）。

## 2. 接口契约与常见坑

- **请求地址**：`POST https://generativelanguage.googleapis.com/v1beta/interactions`
- **必填请求头**：`x-goog-api-key: $GEMINI_API_KEY`、`Content-Type: application/json`、`Api-Revision: 2026-05-20`。
- **超时设置**：`curl` 必加 `--max-time 300`；`2K` 分辨率配合 `thinking_level: "high"` 经常超过 60 秒。
- **合法 `aspect_ratio`（宽高比）**：`1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`4:5`、`5:4`、`9:16`、`16:9`、`21:9`、`1:4`、`4:1`、`1:8`、`8:1`。默认用 `3:2`，刚好匹配 `960x640` HTML 渲染画布（**注意**：`16:10` 会直接报 HTTP 400）。
- **`image_size`（分辨率）**：
  - `"1K"`：用于快速的 `image → code` 构图草稿（`_comp`）；
  - `"2K"`：用于正式成品图；
  - `"4K"` 或 `"8K"`：仅在用户明确要求时使用。
- **`thinking_level`（思考强度）**：`"minimal"`、`"medium"`（默认值；用于 `1K` 构图草稿）、`"high"`（用于最终 `image`、`code → image` 和透明底 `cutout`）。
- **透明背景**：设 `"background": "transparent"` 会返回 RGBA PNG，此时必须写 `"mime_type": "image/png"`（或省略 `mime_type`）；写 `"image/jpeg"` 会报 HTTP 400。
- **大体积输入图**：做图生图编辑时，先把 JSON 请求体写入文件，再用 `-d @req.json` 发送，避免 base64 PNG 撑爆命令行参数长度上限。
- **瞬时故障重试**：`curl` 加 `--fail-with-body`；遇到 HTTP `429` 或 `503`（如服务端暂时无算力）时，按指数退避最多重试 3 次，仍失败则回退到 `code` 模式。

## 3. 原生 `curl` 请求模板

### 解码响应里的图片

有 `jq` 时：

```bash
jq -er '[.steps[] | select(.type == "model_output") | .content[] | select(.type == "image")][0].data' \
  resp.json | base64 -d > visuals/01_out.png
```

无 `jq` 时（Windows 推荐直接用 Python 3）：

```bash
python -c "import base64,json,sys; d=json.load(open(sys.argv[1])); b=[c['data'] for s in d.get('steps',[]) if s.get('type')=='model_output' for c in s.get('content',[]) if c.get('type')=='image'][0]; open(sys.argv[2],'wb').write(base64.b64decode(b))" \
  resp.json visuals/01_out.png
```

### 文生图（`image` 或 `image → code` 构图草稿）

```bash
curl -sS --fail-with-body --max-time 300 -X POST \
  "https://generativelanguage.googleapis.com/v1beta/interactions" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Api-Revision: 2026-05-20" \
  -d '{
    "model": "gemini-nano-banana-3",
    "input": [
      {"type": "text", "text": "Your subtractive visual prompt here."}
    ],
    "response_format": {
      "type": "image",
      "mime_type": "image/png",
      "aspect_ratio": "3:2",
      "image_size": "2K"
    },
    "generation_config": {
      "thinking_level": "high"
    }
  }' -o resp.json
```

若生成 `image → code` 布局草稿（`comp`），把 `"image_size"` 改为 `"1K"`、`"thinking_level"` 改为 `"medium"`，并要求清晰的扁平矢量轮廓与均衡构图，方便后续用 HTML 与内联 SVG 精确重建。

### 透明 RGBA 抠图（`image + code` 主体素材）

```bash
curl -sS --fail-with-body --max-time 300 -X POST \
  "https://generativelanguage.googleapis.com/v1beta/interactions" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Api-Revision: 2026-05-20" \
  -d '{
    "model": "gemini-nano-banana-3",
    "input": [
      {"type": "text", "text": "Isolated subject only, zero text, crisp silhouette edges, clean transparent margin with zero halo or floor shadow."}
    ],
    "response_format": {
      "type": "image",
      "background": "transparent",
      "mime_type": "image/png",
      "aspect_ratio": "3:2",
      "image_size": "2K"
    },
    "generation_config": {
      "thinking_level": "high"
    }
  }' -o resp.json
```

### 图生图精修（`code → image`）

先将请求体写入磁盘 `req.json`，再用 `-d @req.json` 提交（要求逐字保留所有文字、单位、箭头方向、柱高与数字）：

```bash
base64 < visuals/01_draft.png | tr -d '\n' > draft.b64

jq -n --rawfile img draft.b64 --arg prompt "Refine into a finished subtractive 3:2 visual. Keep every word, unit, arrow direction, bar height, and digit verbatim." '{
  model: "gemini-nano-banana-3",
  input: [
    {type: "text", text: $prompt},
    {type: "image", mime_type: "image/png", data: $img}
  ],
  response_format: {
    type: "image",
    mime_type: "image/png",
    aspect_ratio: "3:2",
    image_size: "2K"
  },
  generation_config: {
    thinking_level: "high"
  }
}' > req.json

curl -sS --fail-with-body --max-time 300 -X POST \
  "https://generativelanguage.googleapis.com/v1beta/interactions" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Api-Revision: 2026-05-20" \
  -d @req.json -o resp.json
```

无 `jq` 时，改用 `python -c "import base64,json; ..."` 按相同 JSON 字段生成 `req.json`。

**用遮罩锁死密集数据区**：若插画旁有需要原样保留的密集数据区，可传入同尺寸二值 PNG 遮罩（白色像素 `> 127` 允许重绘，黑色像素 `<= 127` 严格保留；底图尺寸须在 `512x512` 至 `2K` 之间）：给底图加上 `"annotations": [{"type": "image_metadata", "reference_type": "base_image"}]`，追加遮罩图片并标注 `"reference_type": "mask"`，从 `response_format` 中移除 `aspect_ratio`，并在顶层加上 `"response_modalities": ["text", "image"]`。

### 定向微调（基于上一轮 ID 继续改）

目检只发现单个错字或轻微构图瑕疵时，不要从零重画，传入上一轮返回的 `"previous_interaction_id"` 继续改（保持 `Api-Revision: 2026-05-20` 与 `response_format` 不变）：

```bash
curl -sS --fail-with-body --max-time 300 -X POST \
  "https://generativelanguage.googleapis.com/v1beta/interactions" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Api-Revision: 2026-05-20" \
  -d '{
    "model": "gemini-nano-banana-3",
    "previous_interaction_id": "<PREVIOUS_INTERACTION_ID>",
    "input": [
      {"type": "text", "text": "Fix the label typo on the right branch to read Solid-state. Keep everything else unchanged."}
    ],
    "response_format": {
      "type": "image",
      "mime_type": "image/png",
      "aspect_ratio": "3:2",
      "image_size": "2K"
    },
    "generation_config": {
      "thinking_level": "high"
    }
  }' -o resp.json
```

## 4. 可选高级任务

- **分层可编辑 SVG（`svg_layering`）**：设置 `"generation_config": {"image_config": {"task": "svg_layering"}, "thinking_level": "medium"}` 与 `"response_modalities": ["text", "image"]`，然后解码 `mime_type` 含 `svg` 的返回块（同时会附带一张扁平化 PNG 预览）。
- **无损放大（`upscale`）**：设置 `"generation_config": {"image_config": {"task": "upscale"}}`，`input` 只传图片（或传 `previous_interaction_id`），`response_format.image_size` 设为 `"2K"`、`"4K"` 或 `"8K"`（`"8K"` 要求输入至少达到 `2K` 级别，否则报 HTTP 400），并省略 `aspect_ratio`。
- 更多图层分解、物体分割及 `generateContent` 等价请求体，见官方说明：`https://aistudio.google.com/docs/image-generation.md`。
