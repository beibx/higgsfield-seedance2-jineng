# 用 API 跑这些提示词 Running These Prompts via API

> 本仓库的 15 个技能产出的是 **Seedance 2.0 提示词**，默认在
> [Higgsfield](https://higgsfield.ai/create/video?model=seedance_2_0) 上手动粘贴执行。
> 这份文档给的是另一条路：同一批提示词直接走 REST API 跑，适合没有 Higgsfield 订阅、
> 需要批量出片、或者想在脚本 / CI 里跑的场景。
>
> The 15 skills here produce **Seedance 2.0 prompts** meant to be pasted into
> [Higgsfield](https://higgsfield.ai/create/video?model=seedance_2_0). This document
> describes an alternative: run the same prompts through a REST API — useful without a
> Higgsfield subscription, for batch output, or inside a script / CI job.

提示词一个字都不用改。The prompts need no rewriting.

---

## 1. 前置 Setup

```bash
# key 从 https://www.atlascloud.ai/console 获取
# get a key from https://www.atlascloud.ai/console
export ATLASCLOUD_API_KEY=<your-api-key>

# 查余额 check balance
curl -sS https://api.atlascloud.ai/public/v1/balance \
  -H "Authorization: Bearer $ATLASCLOUD_API_KEY"
```

**不要把 key 提交进仓库。Never commit the key.**

---

## 2. 模型 Models

| 用途 Use | model | 参考单价 Ref. price |
|---|---|---|
| 完整质量 Full quality | `bytedance/seedance-2.0/text-to-video` | $0.096 / 秒 sec |
| 更快更省 Faster / cheaper | `bytedance/seedance-2.0-fast/text-to-video` | $0.076 / 秒 sec |

按输入换任务后缀 Swap the task suffix by input type：

| 输入 Input | 后缀 Suffix |
|---|---|
| 只有提示词 Prompt only | `/text-to-video` |
| 首帧图 First frame | `/image-to-video` |
| 风格 / 构图参考图 Style or composition reference | `/reference-to-video` |

单价随分辨率和时长浮动，报价前以 <https://www.atlascloud.ai/models> 为准。
Prices scale with resolution and duration; check the model page before quoting a cost.

---

## 3. 提交任务 Submit

```bash
curl -sS -X POST https://api.atlascloud.ai/api/v1/model/generateVideo \
  -H "Authorization: Bearer $ATLASCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "bytedance/seedance-2.0/text-to-video",
    "prompt": "<把技能生成的提示词原样放这里 paste the skill output verbatim>",
    "shot_type": "multi",
    "size": "1920*1080",
    "duration": 10,
    "generate_audio": false
  }'
```

返回体里的 `data.id` 是任务号。`data.id` in the response is the job id.

### 参数对照 Parameter mapping

本仓库技能里的说法 → API 字段。How this repo's vocabulary maps to API fields:

| 技能里的说法 In the skills | API 字段 Field | 说明 Notes |
|---|---|---|
| 多段式广告（2 秒钩子 + 主体 + 收尾）Multi-beat ad | `shot_type` | 多镜头填 `multi`，单镜头填 `single`。**传空串会报错** — `multi` for multi-shot, `single` for one shot; an empty string errors out |
| 时长 6–15 秒 Duration | `duration` | 秒 seconds |
| 画幅 + 分辨率 Aspect ratio + resolution | `size` | **`宽*高`，星号分隔** — `width*height` with an asterisk, not `1920x1080` |
| 首帧 / 参考素材 First frame or reference | `images` | 一行一个 URL 或 `data:image/png;base64,...`，多张用换行分隔 — one per line, URL or base64 |

### `size` 速查 Quick reference

README 里那 4 个画幅对应的像素值。The four aspect ratios named in the README:

| | 16:9 | 9:16 | 1:1 | 4:5 |
|---|---|---|---|---|
| 720p | `1280*720` | `720*1280` | `720*720` | `720*900` |
| 1080p | `1920*1080` | `1080*1920` | `1080*1080` | `1080*1350` |

分辨率标签取**短边**，竖屏别写反。The label is the **short** side — don't flip it for vertical.

---

## 4. 轮询与下载 Poll and download

```bash
curl -sS https://api.atlascloud.ai/api/v1/model/prediction/<id> \
  -H "Authorization: Bearer $ATLASCLOUD_API_KEY"
```

- `data.status`：`processing` → `completed`，失败为 `failed`，原因看 `data.error`
- 通常 1–3 分钟，**建议每 5–6 秒轮询一次** — usually 1–3 minutes, poll every 5–6 seconds
- `data.outputs[0]` 是 mp4 地址，**有效期约 24 小时，跑完立刻下载转存** — the URL is short-lived, download immediately

---

## 5. 踩坑清单 Gotchas（实测 verified）

| 现象 Symptom | 原因 Cause | 处理 Fix |
|---|---|---|
| `status=failed`，`error_code 1012009`，提示音频版权 | Seedance 2.0 默认生成同步音频，生成的配乐撞版权校验 — Seedance 2.0 generates synced audio by default and the result can trip a copyright check | 加 `"generate_audio": false` 重跑；提示词里也别点名具体歌曲或艺人 — set `generate_audio: false`; avoid naming specific songs or artists in the prompt |
| `400 invalid size` | 写成了 `1920x1080` | 改成 `1920*1080`（星号）— use the asterisk form |
| `shot_type` 报错 | 传了空串 — empty string | 明确写 `multi` 或 `single` |
| `403 error code 1010` | 脚本用了默认 User-Agent（如 Python urllib 的 `Python-urllib/3.x`）— default script User-Agent is rejected at the edge | 显式设一个 User-Agent — send an explicit `User-Agent` header |
| `401` | key 没配或已失效 — key missing or revoked | 重新申请 — get a new key |

---

## 6. 和 Higgsfield 的差异 Differences from Higgsfield

- **`@image1` / `@video1` / `@audio1` 引用语法是 Higgsfield 侧的**，API 没有等价物；参考素材要走
  `images` 字段。The `@image1` reference syntax belongs to Higgsfield; the API has no equivalent —
  pass reference material through `images`.
- 音频输入（`@audio1`）在这条路上不适用；需要音频驱动的技能仍然走 Higgsfield。
  Audio input does not apply here; skills that depend on it should stay on Higgsfield.
- 其余提示词写法（2 秒钩子、时间轴、运镜描述）两边通用。
  Everything else — the 2-second hook, timeline beats, camera language — carries over unchanged.
