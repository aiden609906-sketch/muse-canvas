# 数据模型：board JSON

画布的状态就是一份 board JSON：`nodes` / `edges` / `groups`。服务端每画布存一行，模板存一份节点子集。字段只增不改：新功能只加可选字段，旧画布不做迁移也能打开。

## 顶层

```jsonc
{
  "nodes": [ /* Node */ ],
  "edges": [ /* Edge */ ],
  "groups": [ /* Group */ ]
}
```

服务端另有画布元数据（不放在 board JSON 里）：`id`（整数）、`name`（最长 60 字符）、`created_at` / `updated_at`。

## Node（节点）

```jsonc
{
  "id": "node-abc123",          // 字符串，唯一；种子节点可用短固定 id
  "type": "text",               // text | script | image | audio | video | genImage | merge
  "x": 0, "y": 150,             // 画布坐标
  "w": 340, "h": 390,           // 节点尺寸
  "title": "脚本 · 示例第一集",
  "body": "……",                 // 文本/脚本正文；媒体节点可为空
  "meta": "竖屏 9:16",          // 副标题：时长、说明等，如 "7.9s"、"25.5s · 720×1280 原生"
  "mediaKey": null,             // 种子媒体 key（如 "seed-shot1"），运行时上传的为 null
  "mediaUrl": null,             // 运行时媒体 URL；种子为 null（服务端按 mediaKey 解析）
  "posterKey": null,            // 视频封面 key（如 "poster-shot1"），无则用成片首帧
  "mediaBlobKey": null,         // 上传文件的 blob key（如 "uploads/…png"），服务端重发 URL 用
  // —— 以下只出现在生成类节点（video / genImage / merge）——
  "prompt": "……",               // 可编辑的生成提示词（视频：按上游拼好；生图：指令）
  "durationSec": 10,            // 视频：5 或 10；成片节点不填
  "aspectRatio": "9:16",        // 视频：9:16 / 16:9 / 1:1 / 4:5；生图：auto / 9:16 / 16:9 / 1:1 / 4:5 / 3:4
  "genStatus": "done",          // 待生成 | 已请求 | 生成中 | 已完成 | 生成失败
                                 // 内部值：idle | requested | generating | done | failed
  "genTaskId": "gen-…",         // 任务 ID；视频 gen-…，生图 img-…，拼接与视频共用 gen-…
  "genRequestedAt": "2026-12-09T07:33:15.519Z",
  "genError": null,             // 失败原因（字符串），成功时为 null
  "genRequestText": "……",       // 完整请求文本：任务 ID、画布/节点 ID、提示词、上游输入、写回说明
  "sourceKind": "ai",           // ai（AI 生成）| uploaded（已上传）
  "versions": [                 // 旧版历史：替换成片/成图时旧版推进这里，可恢复
    { "mediaUrl": "…", "mediaBlobKey": "…", "title": "…", "at": "…" }
  ],
  "firstFrameNodeId": "image-…", // 视频节点：首帧来源节点 id（连到首帧锚点的图片/genImage）；无首帧时为 null
  "promptHeight": 435,        // 视频/生图提示词框高度（px），按节点保存；双击恢复默认
  // —— 只出现在成片节点（merge）——
  "mergeOrder": ["video-a", "video-b"]  // 拼接顺序（节点 id 列表）；缺省为连线建立先后
}
```

### 各类型必填/可选

| 字段 | text/script | image/audio | video | genImage | merge |
| --- | --- | --- | --- | --- | --- |
| id/type/x/y/w/h/title | 必填 | 必填 | 必填 | 必填 | 必填 |
| body | 正文 | 可空 | 可空 | 可空 | 可空 |
| meta | 可空 | 时长等 | 时长等 | 可空 | 总时长 |
| mediaKey/mediaUrl/posterKey/mediaBlobKey | — | 媒体用 | 媒体用 | 媒体用 | 媒体用 |
| prompt/durationSec/aspectRatio/genStatus/genTaskId/genRequestedAt/genError/genRequestText/sourceKind/versions | — | — | 必填（生成类） | 必填（生成类） | 生成类字段复用（无 durationSec） |
| mergeOrder | — | — | — | — | 必填 |

### 生成字段的状态机

```
待生成 (idle) → 已请求 (requested) → 生成中 (generating) → 已完成 (done)
                                        ↘ 生成失败 (failed) → 重试 → 已请求
```

- 旧节点没有生成字段时，按有无媒体推断：有媒体 → 已完成 + 来源按种子/上传推断；无媒体 → 待生成。
- 复制节点或盖模板时，重置进行中的生成任务：副本永不共享任务 ID。
- 种子里的镜头/成片节点标记为已完成 + AI 生成。

### 连线规则

- 视频节点接受上游：脚本/文本（台词与指令）、图片/`genImage`（角色参考）、上一个视频（尾帧接续）、音频（配音参考）。
- 视频节点的首帧锚点只接受图片/`genImage`；一条视频节点最多一条首帧边（`targetHandle: "firstFrame"`，节点存 `firstFrameNodeId`）。
- 生图节点只接受：图片/`genImage`（原始参考）、文本/脚本（指令）。
- 成片节点只接受：`video` / `merge`。
- 不合规的连线，客户端拒绝并提示原因；服务端同样校验。

## Edge（边）

```jsonc
{ "id": "e1", "from": "script", "to": "video-shot1", "targetHandle": "firstFrame" }
```

`from` → `to` 表示上游 → 下游。成片节点的拼接顺序默认按边的建立先后。`targetHandle` 为 `"firstFrame"` 时表示这条边是首帧锁定边（`from` 必须是图片/`genImage` 节点，`to` 是视频节点）；其余边不填这个字段。一条视频节点最多一条首帧边。

## Group（分组）

```jsonc
{
  "id": "g-refs",
  "title": "角色资产",
  "x": 405, "y": 25, "w": 470, "h": 835,
  "nodeIds": ["image-sheet", "image-main"]
}
```

分组是画布上的视觉框 + 标题，不改变连线语义；框选多节点可以存为模板。

## 模板（templates 表）

- 一行一个模板：`name` + `data`（一段 board JSON 子集：nodes/edges/groups）。
- 新建画布可以从模板开始；模板里的进行中任务全部重置。
- `listTemplates` 按最新在前；`deleteTemplate` 按 id 删除。

## 种子布局模式

种子画布按流水线从左到右排（示例见 `templates/example-board.json`）：

```
脚本 → 角色资产（分组：三视图 + 主图）→ 镜头 1…n → 音频（音效 + 配音）→ 成片 → 封面
```

- 脚本节点在最左，写清分镜和台词；旁边放一个文本节点记已知瑕疵和待确认项。
- 镜头之间连线表示快照链（上一个镜头的尾帧是下一个镜头的首帧）；音频连进对应的镜头或成片；成片连向封面。
- 种子媒体用 `mediaKey` 引用构建时打进客户端的轻量衍生文件（见 `seed-guide.md`），运行时上传的媒体用 `mediaBlobKey` + `mediaUrl`。
