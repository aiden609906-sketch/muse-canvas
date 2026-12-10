# 动作契约：全部 23 个服务端动作

画布是 fullstack Space：React 客户端 + 类型化服务端动作 + 数据库 + blob 存储。下面是全部动作的描述和请求 schema（2026-12-09 生产环境实测）。动作名不区分大小写；文件类参数传 `{"$file": "<path>"}`，不要传 base64。

## 画布管理

### listCanvases — 列出全部画布

```json
{}
→ { "canvases": [{ "id": 1, "name": "示例第一集", "nodeCount": 12, "updatedAt": "…"}]}
```

首次打开且表空时，服务端播种一次种子画布；之后永不重写用户编辑。

### getCanvas — 取一张画布的 board JSON

```json
{ "id": 1}
→ { "id": 1, "name": "示例第一集", "data": "{ \"nodes\": […], \"edges\": […], \"groups\": […]}"}
```

返回的 `data` 是 board JSON 字符串（见 `data-model.md`）。调用时顺带给每个已上传节点重发新的公开媒体 URL。

### saveCanvas — 保存整板

```json
{ "id": 1, "data": "{…board JSON…}"}
```

- `data` 最长 2,000,000 字符。
- **防御合并**：过期客户端的“生成中”不能覆盖同一任务的已完成/失败写回。

### createCanvas — 新建画布

```json
{ "name": "新画布", "mode": "blank" | "copy" | "template",
"sourceId": 1, // mode=copy 时：被复制的画布 id
"templateId": 1} // mode=template 时：模板 id
```

### renameCanvas / deleteCanvas / resetCanvas

```json
{ "id": 1, "name": "新名字"} // renameCanvas
{ "id": 1} // deleteCanvas：最后一张画布不能删
{ "id": 1} // resetCanvas：恢复种子布局，保留画布名字
```

## 模板

### saveTemplate — 框选节点存为模板

```json
{ "name": "模板名", "data": "{…board JSON 子集…}"}
```

`data` 最长 2,000,000 字符；模板里的进行中任务全部重置。

### listTemplates — 列出模板（最新在前）

```json
{}
```

### deleteTemplate — 按 id 删除模板

```json
{ "id": 1}
```

## 媒体

### uploadMedia — 存一个上传文件，返回 URL

```json
{ "dataBase64": "…", "filename": "参考图.png", "mimeType": "image/png"}
```

- `dataBase64` 最长 28,000,000 字符；用 `{"$file": "<path>"}` 传文件。
- **必须存成公开的**：`put(..., {public: true})` + head 校验 + `getUrl(key, {public: true})`。存成私有的，画布外壳会拒绝加载，节点显示破图（真实踩过的坑）。
- 节点存 `mediaBlobKey`；展示时走与动作相同的同源通道取回，转内存 object URL 再显示。

### refreshMediaUrl — 给一个 blob key 重发公开 URL

```json
{ "key": "uploads/…png"}
```

## 媒体副本与预览（动作通道兜底）

有些用户外壳拒绝直接加载 blob 文件（fetch、直连、刷新都失败），所以服务端另存一份媒体副本和小尺寸预览，加载器走动作通道取回。`media_copies` 表存完整副本，`media_previews` 表存预览。

### storeMediaCopy — 给一个 blob key 存完整副本

```json
{ "key": "uploads/…png", "dataBase64": {"$file": "/path/to/file.png"}, "mimeType": "image/png"}
```

同时把 blob 重新存为公开的。给媒体副本不存在的老节点补副本用。

### getMediaData — 按 blob key 取副本（分块）

```json
{ "key": "uploads/…png", "offset": 0, "limit": 1000000}
→ { "dataBase64": "…本块…", "totalLength": 1234567 }
```

没有副本时 `dataBase64` 为 null。调用方按 `offset += chunk` 反复取，直到拼满 `totalLength`。加载器顺序：blob URL → 动作通道副本字节（`getMediaData`）→ 刷新 URL → 直连。

### storeMediaPreview — 给一个 blob key 存小尺寸预览

```json
{ "key": "uploads/…png", "dataBase64": {"$file": "/path/to/preview.jpg"}, "mimeType": "image/jpeg"}
```

预览是下采样 JPEG（约 720px 宽；视频取一帧截图）。节点预览在用户外壳里走动作通道加载这个预览；没有预览时预览加载失败。

### getMediaPreview — 按 blob key 取预览

```json
{ "key": "uploads/…png"}
→ { "dataBase64": "…", "mimeType": "image/jpeg" }
```

没有预览时 `dataBase64` 为 null。

### backfillMediaCopies — 补齐缺失的副本和预览

```json
{}
```

找出缺动作通道副本或小预览的媒体文件，逐个请主聊天的 Muse 从原文件补（完整副本走 `storeMediaCopy`，预览用 ffmpeg 截图 + `storeMediaPreview`）；全部齐了就是空操作。

注意：审计探针能加载不代表用户的壳里能加载——修完必须让用户亲口确认，不要自己宣布修好了。

## 生成：推送

三个推送动作结构相同：把任务交给分离的 agent（`ctx.agent.spawnTask`），每个请求有去重 key；agent 生成后直接调 `complete*` 写回节点。**推送已在真实使用里验证**（2026-12-10：视频、图片推送都实际生成并写回）；每次推送在节点上存收据（任务 handle、时间、尝试次数），画布定期用 `checkGenerationPush` 查生成中节点的推送是否还活着，死了自动重推最多 3 次，节点上有手动「重新推送」；失败时节点回滚到已请求并显示错误，不静默改走轮询。**但生成任务的完成汇报不会回到主聊天**——主聊天的 Muse 只能去读画布才知道结果。

### submitGenerationRequest — 推送视频生成请求

```json
{
"canvasId": 1, "nodeId": "video-…", "genTaskId": "gen-…",
"prompt": "……", "durationSec": 10, "aspectRatio": "9:16",
"requestText": "……完整请求文本……",
"requestedAt": "2026-12-09T07:33:15.519Z",
"references": [
{ "title": "角色三视图", "kind": "image", "blobKey": "uploads/…png", "mediaKey": "seed-sheet"}
]
}
```

- `references[].kind`：`image` | `genImage` | `video` | `audio` | `script` | `text` | `merge`；最多 20 个。
- `durationSec` 1–60；`prompt` 最长 20,000 字符；`requestText` 最长 40,000 字符。
- agent 的 `expectsAction` 是 `completeGenerationRequest`；生成约束写进任务消息：短视频工作流、原生 720p、每条请求最多 6 次生成。
- 如果视频节点设置了首帧（`firstFrameNodeId`），请求文本里单独列「首帧参考图（首帧锁定）」段：首帧图作图生视频主图，第 1 帧必须与首帧图完全一致；提示词开头自动加锁定句；其他参考图只作辅助。另有 `checkGenerationPush` 动作：画布定期用它查生成中节点的推送是否还活着；`dead=true` 表示推送没到或已结束且未写回，客户端重推同一请求，不要无限等。

### submitImageRequest — 推送生图请求

```json
{
"canvasId": 1, "nodeId": "genimage-…", "genTaskId": "img-…",
"prompt": "……", "aspectRatio": "auto",
"requestText": "……", "requestedAt": "…",
"references": [
{ "nodeId": "image-…", "title": "原始参考图", "kind": "image",
"blobKey": "uploads/…png", "mediaKey": null}
]
}
```

- 去重 key 形如 `canvas-img:…`；`expectsAction` 是 `completeImageRequest`。
- 字段限制与视频推送相同；`references` 每项多一个 `nodeId`。

### submitMergeRequest — 推送拼接请求

```json
{
"canvasId": 1, "nodeId": "merge-…", "genTaskId": "gen-…",
"requestText": "……", "requestedAt": "…",
"totalDurationSec": 20.0,
"clips": [
{ "nodeId": "video-a", "title": "片段 A", "durationSec": 10.0,
"blobKey": "uploads/…mp4", "mediaKey": null}
]
}
```

- `clips` 1–20 条；去重 key 形如 `canvas-merge:…`；`expectsAction` 是 `completeGenerationRequest`。
- agent 用 ffmpeg 硬切拼接（无转场、无裁剪，统一为第一条的分辨率/帧率，AAC 48kHz，原生 720p）。

## 生成：写回

三个写回动作是链路的另一头：主聊天的 Muse 生成完成后调它们把成品写进节点。**视频写回已在生产环境验证通过；成片写回沙盒验证通过；生图写回动作已落地。**

### completeGenerationRequest — 写回视频 / 成片

```json
{
"canvasId": 1, "nodeId": "video-…", "genTaskId": "gen-…",
"status": "done", // 或 "failed"
"videoFile": { "$file": "/path/to/film.mp4"},
"videoFilename": "成片.mp4",
"videoMimeType": "video/mp4",
"meta": "共2条·约20s", // 可选，最长 200 字符
"error": "失败原因" // status=failed 时
}
```

- 成功：节点 → 已完成 + AI 生成，旧版进 `versions`。
- 失败：节点 → 生成失败 + 原因，可重试。
- 已取消/被取代的任务 ID 写回会被拒绝。

### completeImageRequest — 写回生图

```json
{
"canvasId": 1, "nodeId": "genimage-…", "genTaskId": "img-…",
"status": "done",
"imageFile": { "$file": "/path/to/image.png"},
"imageFilename": "新图.png",
"imageMimeType": "image/png",
"meta": "…",
"error": "失败原因"
}
```

- 成功：节点 → 已完成 + AI 生成，旧图进 `versions`；失败同上。

## 手动兜底：请求文本格式

推送未验证期间，节点上的「复制生成请求」是正式流程。请求文本必须包含：

1. 任务 ID、画布名、节点名、时长/比例。
2. 生成提示词（全文）。
3. 上游输入清单（参考图标题、脚本全文）。
4. **写回说明**：让 Muse 生成后调 `completeGenerationRequest` / `completeImageRequest` 写回，带上 `canvasId` / `nodeId` / `genTaskId`，而不是只发文件让用户自己上传。

示例（视频生成，`[…]` 为占位）：

```

任务 ID：[gen-…]
画布：[画布名]
视频节点：[节点名]
时长：10 秒 · 比例：9:16

生成提示词：
[提示词全文]

参考图：[参考图节点标题]，保持角色外观、服装与参考图一致。

上游输入：
- 参考图[标题]（画布上的图片节点）
- 脚本[标题]：[脚本全文]

请用视频生成工具按上面的提示词生成这条视频。生成好后调用 completeGenerationRequest
写回节点（canvasId=[…]，nodeId=[…]，genTaskId=[…]），不要只发文件让我自己上传。
```
