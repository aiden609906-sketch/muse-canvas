# 数据模型：表与画布 JSON

规格更新到 2026-12-14.9 版行为。媒体文件只存 blob 存储，数据库与画布 JSON 里只存 blobKey 与元数据，绝不存媒体字节、直连地址或账号信息；服务端备文件只登记状态与校验信息，不把本地路径写进画布 JSON。

## 数据库表（Drizzle / SQLite）

### projects

| 列 | 类型 | 说明 |
| --- | --- | --- |
| `id` | integer PK autoincrement | 项目 id |
| `name` | text, default `未命名项目` | 项目名 |
| `canvas_json` | text, default `{}` | 整包画布状态 JSON（见下） |
| `version` | integer, default 1 | 画布版本号，每次保存递增；客户端用它判断服务端是否有更新，避免本地未保存编辑被生成回写覆盖或反之 |
| `active` | integer 0/1 | 当前激活项目 |
| `updated_at` | timestamp_ms | 更新时间 |

### chat_messages

| 列 | 类型 | 说明 |
| --- | --- | --- |
| `id` | integer PK | |
| `role` | `user` / `assistant` | |
| `content` | text | 消息全文（文本成果默认只在这里，不落画布节点） |
| `session_id` | text, default `default` | Agent 多会话隔离；历史查询必须按 session 精确取，不要先截断再跨会话过滤 |
| `created_at` | timestamp_ms | |

### usage_log

| 列 | 类型 | 说明 |
| --- | --- | --- |
| `id` | integer PK | |
| `kind` | text | 用量类型（image / video / agent / merge 等） |
| `label` | text | 人读标签（如「生图：<提示词摘要>」） |
| `cost` | integer | 本画布计价单位（估算口径，如生图 10、生视频 60） |
| `created_at` | timestamp_ms | |

### balance_snapshot

周额度已用百分比、重置时间标签、额外额度标签/百分比、是否有订阅、更新时间。账号真实余额无接口时，这里只存可得的快照信息；顶部显示必须标注估算，不折算伪造单一总数。

### file_deliveries（14.8 新增）

记录「让主聊天 agent 取文件」所需的备文件状态：来源节点/媒体引用、文件名、字节数、状态（已备好/失败等）、失败原因与时间。字段命名以实现为准，但语义必须分清：**已备好不等于已发送到聊天**，状态记录不能冒充聊天送达证据；Space 没有直达主聊天的投递通道。不要把服务端本地绝对路径、账号信息或媒体字节写进画布 JSON 或公开示例。

## 画布 JSON（projects.canvas_json）

顶层字段（缺省时客户端补默认值，导入旧 JSON 时同样补齐）：

```json
{
  "nodes": [],
  "edges": [],
  "presets": [],
  "skills": [],
  "background": "dots",
  "materialCandidates": [],
  "materialQuery": "",
  "sessionStates": [],
  "longVideoProject": null
}
```

- `background`：`dots` / 网格 / 空白。
- `presets`：提示词库预设。
- `skills`：用户自建 Skill（`{id, name, content}`），与内置 15 个合并呈现；服务端与客户端内置文案保持同步。
- `materialCandidates` / `materialQuery`：找素材候选（来源、类型、缩略图 blobKey、出处标注），在 Agent 面板以卡片呈现，点选插入画布。
- `sessionStates`：按 sessionId 的项目状态（主题、主体类型、已选方案、剧本/分镜全文、角色名单含名/物种/设定/资产节点 id、场景、阶段），新会话/新项目才重置，随项目走。
- `longVideoProject`：长视频进度（脚本/分镜表/资产/分段节点 id、批次、状态、sessionId），「继续」续推与查重都靠它；同画布多片并存时按分镜表连通分量过滤分段。

## Node（节点）

6 类：`text` / `image` / `video` / `audio` / `config`（生成配置）/ `group`（分组）。旧类型节点打开时自动过滤，不报错、不丢其他节点。

通用字段（命名以实现为准，语义必须齐全）：

| 字段 | 说明 |
| --- | --- |
| `id` | 节点唯一 id（生成型 id；标题可重复，引用一律按 id，禁止按标题匹配） |
| `type` | 节点类型 |
| `title` | 显示标题（可重复、自动生成如「图片1」——注意与 @编号命名撞车，见 lessons） |
| `x`, `y`, `w`, `h` | 画布坐标与尺寸；节点按 z 序渲染 |
| `prompt` | 生成提示词（图片/视频节点）；最终实际传入的提示词要写回这里可核对 |
| `blobKey` / `posterKey` | 媒体与海报的 blob key；渲染地址由服务端按 key 发放，不存死直连 URL |
| `status` | 生成状态：idle / generating / failed 等；生成中覆盖层与失败角标在常态也显示 |
| `genInfo` | 最近一次生成记录：实际带入的参考图、首尾帧、清晰度口径、接力来源、模板注入说明 |
| `refFirst` / `refLast` | 首帧/尾帧选定的**节点 id**（不是标题、不是 @编号）；与参考行解耦存储 |
| `camera` | 运镜选择，默认「无」；为「无」时生成不注入运镜句 |

要点：

- **引用按 id、显示按标题**：@编号（图片1/图片2…）是按连线顺序临时编的显示编号，与节点标题无关；任何存储与生成映射都用节点 id。把编号当标题或把标题当编号都会选错图。
- **参考行**：某节点的参考行 = 连入它的上游节点按连线顺序的序列；@候选、角标编号、生成映射共用同一序列（`buildMentionRefs` 一类函数单一数据源）。
- **分组**：成员 id 列表；移动与整理时分组+成员为整体单元，内部相对位置不变。
- **生成配置节点**：汇总上游文本与图片参数，批量生图/生文本；上游图片经视觉分析并入批量提示词是该节点的既定语义（与图生图节点「真实图片输入」不同，不要混淆）。

## Edge（边）

`{id, from, to}`，方向为上游 → 下游。连线可点选删除；断开连线只断参考关系，不清除已选定的首帧/尾帧（`refFirst`/`refLast` 独立存储）。整理布局按边做分层：连通分量分块、最长路径定列、列内重心排序减交叉、孤立单元排在工作流下方。

## 状态与一致性规则

- 画布保存带 `version`；服务端生成回写与客户端本地编辑并发时，以版本号判定新旧，生成完成回写不得被本地未保存状态覆盖丢失（「生成完不显示」的根因之一）。
- 生成状态机：发起 → generating（节点显示进度/等待秒数）→ 成功落媒体 + genInfo + 用量流水 / 失败置错误可重试；成败都落对话回执（Agent 链路）。
- 长视频分段状态随 `longVideoProject` 持久化；失败段 blocked 并说明，不静默跳过；本批齐后自动合成，多批先合本批再合总片。
- 用量流水在生成/合成成功时记账；重复合成同组片段命中已有节点时不重复记账、不重复合成。

## 导入导出

项目可导出/导入 JSON（画布 JSON + 项目名）。导出走无导航下载弹窗并保留复制 JSON；导入同时支持文件选择与粘贴 JSON。导入时补齐缺省字段、容错修复旧版/轻微格式问题、过滤旧类型节点与坏节点/坏连线、媒体 blobKey 若在目标空间不存在则节点显示缺失态而不是整包导入失败；成功后提示节点/连线数量。示例见 `templates/example-board.json`（虚构内容，mediaKey 为占位）。
