# AI 能力扩展设计 —— 配图相关性、笔记生成、编辑辅助与 MCP 出口

> **文档定位**：V1 交付与三条主线扩展（页面上下文问答、对话持久化、LangChain4j + Redis 记忆）之后的**第二轮扩展设计**。覆盖四项议题：回答配图的相关性、AI 生成笔记并发布、编辑期 AI 辅助、对外 MCP 出口。
>
> **读者**：迭代开发者、课程评审。文中"现状"一律以仓库源码为据并标注位置；"待改"给出可执行的改动清单。**未决项集中列在第 10 节，不做臆断。**
>
> **配套文档**：`项目架构与核心功能.md`（架构总览）、`扩展设计与亮点思路.md`（第一轮主线扩展）、`数据库实体关系图.html`（ER 图）。

---

## 1. 结论摘要

四项议题都不是从零开始。仓库里已经存在可复用的地基：`ChatTool` 工具抽象 + `ChatToolRegistry` 自动注册、`AiService.completeText/completeJson` 两个 LLM 出口、`ResourceService` 的草稿/审核状态机、`ContentRevisionService` 的增量改写套路。因此四条的本质都是**接线**，不是**造轮子**。

| 议题 | 真正的问题 | 成本 | 判断 |
|---|---|---|---|
| 一、配图不准 | 取图查询词的**来源**错了（来自提问而非答案），不是图源质量差 | 中 | 先修根因，别加图源 |
| 二、AI 生成笔记 | 发布边界与额度闸门要先定死，否则会绕开审核或烧穿额度 | 高 | 分两期，先落草稿 |
| 三、编辑期 AI 辅助 | 交互粒度选错（整篇润色 vs 选区）会导致功能没人敢用 | 低 | 性价比最高，先做 |
| 四、MCP 出口 | 不该是新功能，而是现有工具层的第二个出口 | 中 | 只读先上 |

**推荐顺序**：三 → 一 → 二 → 四。

---

## 2. 现状基线

先把"现在是什么样"钉死，避免设计与代码脱节。

| 能力 | 现状（源码事实） |
|---|---|
| 工作流编排 | `ChatWorkflowService` 用 LangGraph4j 编排 8 个节点：`route → search → generate → imageCollect → moderate → revise/regen → moderated`。图按请求编译，运行期对象经 `RunContext` 闭包传入 |
| 取图时机 | `run()` 第 158 行在**生成开始前**点火：`imageCollector.start(extractImageQuery(selectedText, message))` |
| 取图查询词 | `extractImageQuery` 为纯规则实现：剥 40 余个疑问/客套词，剥不出 ≤14 字就返回空串 → 本次不配图 |
| 图源 | 三源并发（`WanxImageTool` / `PexelsImageTool` / `UndrawImageTool`），`ImageCollector` 按 `SOURCE_ORDER` 优先级收集，总预算 30s、尾等 8s，上限 4 张 |
| 万相 prompt | `WanxImageTool` 第 92-93 行硬编码：`"简洁明快的扁平风格学习主题插画：" + query` |
| Pexels 语言 | **已有**中译英：`toSearchQuery()` 检测 CJK 后调模型翻译，失败回退原文 |
| Undraw 匹配 | 关键词查表（`query.contains(entry.getKey())`），表外词落空 |
| 图片转存 | `AiImageStorage.persist()` 下载外链落平台存储，失败保留原 URL |
| 图片事件 | SSE `event: images` 下发 JSON 数组；前端 `useAiChat.ts:435` 为**覆盖赋值**（`assistantMessage.images = parsed`），且要求 `Array.isArray && length` |
| 发布状态机 | `ResourceService.create()` 第 152 行：`isDraft ? "DRAFT" : "PENDING"`——作者端**已经**到不了 `PUBLISHED` |
| 状态回退保护 | `update()` 第 237 行：作者把 `PUBLISHED` 置回会降级为 `PENDING` |
| AI 摘要 | 创建时先写 `generateLocalSummary` 本地摘要，再由 `ResourceSummaryAsyncService` 异步刷新为 LLM 摘要 |
| 工具抽象 | `ChatTool` 统一 `name/description/parameters/execute`，`ChatToolRegistry` 自动收集所有 `@Component` 子类 |
| 依赖 | `spring-ai-bom 1.1.6` 已在 `pom.xml` 中 |

两个**已成型的既有约束**，设计时直接复用，不要重复实现：

1. **状态钳制已存在**。上一轮讨论中提到的"AI 不能直接 PUBLISHED"，在 `create()` 里已经由 `isDraft ? DRAFT : PENDING` 保证了。AI 生成入口只需走同一条 `ResourceService.create()`，无需新增逻辑。
2. **Pexels 语言问题已解决**。所以"图不对"不是翻译缺失，而是语义层面不匹配——下一节展开。

`ResourceCreateRequest.status` 的字段注释写的是 `null or "PUBLISHED" = publish`，与实际行为（非草稿落 `PENDING`）不一致，属文档债，顺手改正。

---

## 3. 议题一：回答配图的相关性

### 3.1 根因

问题不在"工作流节点写得不好"。`route/search/generate/moderate` 这条链是干净的，错的是**信息流顺序**：

```
用户提问 ──[规则剥词]──> 取图词 ──> 三源并发取图 ──┐
                                                    ├──> 与正文并行完成
用户提问 ──> LLM 生成 ──> 答案正文 ─────────────────┘
```

取图词代表的是"用户问了什么"，而答案的实际重点往往不等于提问的字面。三个具体后果：

- 问"什么是 happens-before"，取图词 = `happens-before`。Pexels 翻译成英文后能搜到，但搜到的是**泛化的技术/代码类图**，与"内存可见性"这个真正重点无关。
- 万相 prompt 只有 `"扁平风格学习主题插画：" + query`，**没有任何答案语境**。模型只能按一个名词画泛化插画，这是"画得像但不对题"的直接来源。
- `AnswerImage` 的第三个字段是 `alt`，万相把它填成了查询词（`new AnswerImage(source(), url, query)`），所以无障碍替代文本实际是搜索词，配错时用户也无从判断。

`extractImageQuery` 剥不出 ≤14 字就返回空串、整次不配图，这个"宁缺毋滥"的设计是对的（注释里也写了整句透传给 Pexels 是搜出无关图的根因），要保留。

### 3.2 三条候选路线

| 方案 | 做法 | 速度 | 代价 |
|---|---|---|---|
| A 提前锚点 | 让模型在流式开头先吐一个 `{"imageQuery": "..."}`，拿到后点火 | 快 | 要改流式协议，首字延迟增加，模型输出格式不稳 |
| B 事后补齐 | 生成完从答案提炼取图词，二次取图并覆盖 | 慢 6-8s | 逻辑简单，但 `done` 之前必须等完 |
| C 分场景图源 | 问答用知识图、笔记用梗图，各走各的通道 | 不变 | 解决"用错库"，不解决"取词错" |

三者不互斥。**C 是必须做的分类**（现在 meme 图和知识图混在一个 `ImageCollector` 里，"不像"有一部分来自这里），**A 和 B 是二选一**。

A 的风险在于：改流式协议会让 `generate` 节点同时承担"输出结构化头"和"流式正文"两个职责，而且模型的 JSON 头一旦格式飘移，整条图链路崩掉。收益（省 6-8s）不值这个复杂度。

### 3.3 推荐：条件触发的 B + 万相 prompt 带答案语境

分两步，成本可以从低到高分别落地：

**第一步（必做，改动小）**：修正 `WanxImageTool` 的 prompt，把答案语境注入。

```java
// 现状：只有查询词
"简洁明快的扁平风格学习主题插画：" + query

// 改为：查询词 + 答案首句（截断 200 字）作为画面意图
"简洁明快的扁平风格学习主题插画，主题：%s。画面需体现：%s"
    .formatted(query, answerExcerpt)
```

同时把 `alt` 从查询词改为模型给出的画面描述（或至少是"关于 X 的示意图"这种可读文本）。这一条几乎零成本，直接减少"画得像但不对题"。

**第二步（推荐）**：加一个 `refineImages` 节点，插在 `imageCollect` 与 `moderate` 之间。

```
generate → imageCollect → refineImages → moderate → ...
```

节点内逻辑：

1. 用 `completeJson` 从答案正文提炼两个取图词——英文短语（喂 Pexels）与中文短语（喂万相），预算 200 token / 2s；
2. 用该词重新 `imageCollector.start()`，收尾预算收紧到 6s；
3. 成功 → `emitter.images(newJson)` 覆盖占位图；失败或超时 → **保留占位图，不退化**。

**为什么前端零改动**：`useAiChat.ts` 对 `images` 事件是覆盖赋值，二次下发天然替换。**但有一个坑**：该分支要求 `Array.isArray(parsed) && parsed.length`，**空数组不会清空已有图**。所以"精准图取不到时想撤掉占位图"这条路走不通，只能保留。

**触发条件（关键取舍）**：refine 无条件跑会让每次问答多 6-8s。建议只在这些情况触发：

- 占位图数量 < 2（说明多源落空，质量存疑）；
- 告示占位查询词是从长句剥出来的（`extractImageQuery` 走了 `IMAGE_QUERY_FILLERS` 兜底分支）；
- 答案长度 > 400 字（有足够阅读时间折抵延迟，且长答案更需要贴题的图）。

这样常见短问答零额外延迟，长答案才付这 6-8s。

**关于延迟的硬约束**：SSE 的 `done` 事件由 `streamEvents` 在 `concatWith` 末尾发出，**`done` 之后无法再发任何事件**。所以 refine 必须在图内、在 `done` 前完成，"done 之后再补图"这条路不存在。这是为什么 refine 只能做成节点而不是异步收尾。

### 3.4 改动清单

| 文件 | 改动 |
|---|---|
| `WanxImageTool.java` | prompt 注入答案摘要；`alt` 改为可读描述 |
| `ChatWorkflowService.java` | 新增 `refineImages` 节点与条件边；`generate` 后传答案给 refine |
| `ImageCollector.java` | 新增带独立预算的 `start(query, budgetMs)` 重载，避免 refine 沿用 30s 总预算 |
| 新增 `ImageQueryRefiner.java` | 从答案提炼中英双词，走 `completeJson`，失败返回 null（refine 节点据此跳过） |
| `ChatWorkflowState.java` | 新增 `imageQuery`（可选，供抓问题排查） |

**不做的事**：不在 `ImageCollector` 里继续加图源。三源已经覆盖"生成 / 实拍 / 插画"，缺的是对题，不是数量。

---

## 4. 议题二：AI 生成笔记并发布

### 4.1 已确认的发布边界

**默认落草稿（`DRAFT`），用户显式要求"发布"时才提交待审核（`PENDING`）。**

`PENDING` 是 AI 的天花板。`PUBLISHED` 只能由管理员审核动作产生——这条线由 `create()` 的状态钳制天然守住，AI 入口不要绕开 `ResourceService.create()` 自己写 mapper。

落地建议走**双通道**，比让模型猜自然语言可靠：

| 通道 | 触发 | 状态 |
|---|---|---|
| 显式入口（主路径） | 前端"AI 帮我写笔记"面板，两个按钮：「保存草稿」/「提交审核」 | 用户点哪个就是哪个 |
| 对话式 | 工具参数 `publish: boolean`，模型填 | `publish=true` → PENDING，缺失或 false → DRAFT |

对话式**默认 false**（参数缺失即草稿）。同时服务端做一层钳制：模型返回的任何 status 值，凡不在 `{DRAFT, PENDING}` 内一律降级为 `DRAFT`，不报错、不抛异常。

### 4.2 生成链路

复用现有 LLM 出口，不新造调用方式：

```
用户输入主题/一句话想法
  → 取分类树（category 表，is_active=1）
  → completeJson：一次产出结构化草稿
  → 校验分类 id 是否在树内（不在则降级 DRAFT 并留空分类）
  → （可选）memecub /match 配图
  → ResourceService.create(status = DRAFT | PENDING)
  → 返回 resourceId，前端跳编辑器预填
```

结构化产出建议：

```json
{
  "title": "≤200 字，具体不含糊",
  "summary": "≤150 字，用于 ai_summary",
  "tags": ["≤10 个，优先复用已有 tag"],
  "categoryId": 0,
  "markdown": "正文，Markdown，含小标题与代码块"
}
```

三个必须的校验：

1. **`categoryId` 强校验**。非草稿路径 `create()` 强制分类必填。模型必须从**喂进去的枚举列表里选 id**，不许自由生成。返回的 id 不在集合内 → 清空分类并降级 `DRAFT`，不报错。
2. **`ai_summary` 直接写入**。`create()` 会先写本地摘要再异步刷新；AI 生成路径把 `summary` 直接塞进实体，可跳过 `ResourceSummaryAsyncService` 那趟异步调用，省一次 token 也避免"发布后摘要还空着"的空窗。
3. **`markdown` 长度上限**。`description` 是 `TEXT`（64KB），但全文进 `FULLTEXT INDEX ft_resource_title_desc`，建议限制 20000 字，超长截断并提示分段。

### 4.3 memecub 接入

**定位先说清楚**：memecub 是**表情包 / 梗图 / reaction GIF** 库（熊猫头、奶龙那类），不是知识插图库。所以它只适合**笔记正文配图**，不适合聊天问答配图。技术笔记通篇熊猫头会跑调，社区、科普、经验分享型笔记才合适。这一点决定了图源必须按场景分流（即议题一的方案 C）。

可用的 REST 接口（Base `https://memecub.com/api/v1`，`Authorization: Bearer mb_xxx`）：

| 端点 | 用途 | 计费 |
|---|---|---|
| `POST /match` | 传整篇 Markdown / 纯文本，返回**已插好图的可发布 Markdown**（图插在点睛句后） | 20 credits / 张实际插入 |
| `GET /search` | 按词搜梗图，支持 `kind/category/commercial/no_credit/strict/min_size` | 1 credit / 次 |
| `POST /generate` | 图库没有时用 AI 现画，字段 `caption/action/style/ref` | 500 credits / 张，失败退款 |
| `GET /memes/{id}` | 单条详情，含 license、attribution、Markdown 片段 | — |

请求体（`/match`）：`{"text": "...", "count": 3, "commercial": false}`。

**⚠️ 契约缺口**：官方 `llms-full.txt` 只公开了**请求**参数，**响应 JSON 的字段名未公开**（`id`/`url`/`markdown`/`license`/`attribution` 是否就是这些键名，无从确认）。因此设计上必须：

1. 新增 `MemecubClient` 独立封装，**解析逻辑与业务逻辑隔离**，字段变化只改一处；
2. 联调第一步是拿真实响应探明结构（`GET /memes/{id}` 最省额度），再补 DTO；
3. 解析失败按"配图不可用"降级，绝不让配图失败阻断笔记生成。

**`/match` 返回的是成品 Markdown**，不是图片数组。所以处理链是：

```
AI 生成的 markdown → /match → 带图 markdown（图片为 memecub 外链）
  → 正则提取图片 URL → AiImageStorage 转存 OSS → 替换 URL → 入库
```

外链必须转存：memecub 的 CDN 不是我们的存储，URL 失效就变成死图。

**合规要求**：每条结果带 `license`（`CC0 1.0` / `Public Domain` / `MIT` / `Apache 2.0` / `CC BY` / `CC BY-SA` 等）与 `attribution`。CC0 / PD 无需署名，其余需要。所以**授权信息必须落库**，不能只存图 URL——否则未来商用或投诉时无从追溯。

### 4.4 额度闸门

memecub 的 1000 credits/月是**你注册的单个账号**的额度，全站共享。这意味着：

- 单篇笔记配图上限必须压死（建议 2-3 张）。按 3 张 × 20 credits = 60 credits/篇，**16 篇就能烧光全月额度**；
- 必须有站长级预算闸门，落在已有 `system_config` 表；
- 402（insufficient credits）要显式捕获，转成"配图功能暂不可用"的降级，而不是让整条生成链失败。

### 4.5 改动清单

| 层 | 改动 |
|---|---|
| 接口 | 新增 `POST /api/v1/ai/note/draft`（生成草稿，返回结构化内容供前端预填）、`POST /api/v1/ai/note/generate`（生成并落库） |
| 服务 | 新增 `NoteGenerationService`：摘分类树 → `completeJson` → 校验 → 配图 → 调 `ResourceService.create()` |
| 客户端 | 新增 `MemecubClient` + DTO + 降级逻辑 |
| 提示词 | 新增 `NotePromptBuilder`，把分类树、可用 tag、字数约束写进系统提示 |
| 前端 | `Publish.vue` 顶部加"AI 帮我写"面板；生成后以 `editId` 打开编辑器预填 |
| 配置 | `system_config` 加 4 个键（见第 7 节） |

---

## 5. 议题三：编辑期 AI 辅助

### 5.1 交互设计：必须是选区级

**不要做"一键润色整篇"。** 整篇改写有三个致命问题：用户看不出哪变了、无法部分采纳、代码块/引用块容易被模型顺手改坏。做了也没人敢用。

正确形态是**选中一段 → 选一个动作 → 就地替换**：

| 动作 | 行为 |
|---|---|
| 润色 | 通顺化、去口语，不改结构与事实 |
| 扩写 | 补例子/细节，长度 1.5-2 倍 |
| 精简 | 压缩冗余，保留全部要点 |
| 换语气 | 更正式 / 更轻松（二选一子项） |
| 生成小标题 | 给选区起 3 个候选标题 |

前端落点很顺：`Publish.vue` 第 126-142 行已有"在光标处插入"的 selection 处理逻辑（插图工具在用），AI 优化直接复用同一套 `selectionStart/selectionEnd` 取值与回填。

**交互必须满足**：替换后支持撤销（`textarea` 原生 undo 即可，但要保证是一次连续赋值而不是逐字 set）、结果与原选区长度差异大时不能丢焦点、失败时保留原文。

### 5.2 接口

```
POST /api/v1/ai/polish
{ "content": "选中的原文", "action": "POLISH|EXPAND|SHORTEN|TONE_FORMAL|TONE_CASUAL|OUTLINE", "context": "文章标题，可选" }
→ { "content": "改写结果" }
```

实现要点：

- 走 `AiService.completeText`，**不走 `completeJson`**。`ContentRevisionService` 的注释已经踩过这个坑：正文含代码块时，大括号会被误当 JSON 边界截取。
- 单次选区 ≤ 2000 字，超长前端拦截并提示"选中更短的一段"。
- 超时 20s（与 `ContentRevisionService` 一致），失败返回原文并提示，不弹错误弹窗。
- 需要登录（`Authentication`），接口加限流（Redis 计数，按 userId 每分钟 N 次），防刷 token。

### 5.3 提示词约束（照抄 `ContentRevisionService` 的纪律）

```
你是文字编辑。只改写用户选中的片段，遵守：
1. 保留原意的全部事实与结论，不新增未提及的信息；
2. 代码块、链接、行内代码原样保留，不改动其中任何字符；
3. Markdown 结构（列表、引用、强调）保持不变；
4. 直接输出改写后的文本，不要任何解释、前后缀或代码围栏。
```

第 2 条是关键。没有它，模型会"顺手"把代码里的变量名改掉。

模型原样退回（`revised.equals(original)`）视为失败，与 `ContentRevisionService` 一致——避免"润色了但什么都没变"却消耗一次额度。

### 5.4 改动清单

| 层 | 改动 |
|---|---|
| 接口 | 新增 `POST /api/v1/ai/polish` |
| 服务 | 新增 `TextPolishService`，复用 `completeText`；动作到提示词片段映射 |
| 前端 | `Publish.vue` 编辑区加选区浮动工具条；`api/ai.ts` 加方法 |
| 安全 | 接口需登录 + Redis 限流 |

---

## 6. 议题四：MCP 出口

### 6.1 架构定位

MCP 不该被当作"第四个独立功能"来做。仓库里的工具层已经统一了：

```java
ChatTool            // name() / description() / parameters() / execute(args, ctx)
ChatToolRegistry    // 自动收集所有 @Component ChatTool 子类
```

所以 MCP Server 的定位是：**同一批工具，第二个出口**。

```
                    ┌──> 站内聊天（LangChain4j function calling）
ChatToolRegistry ───┤
                    └──> 对外 MCP Server（Streamable HTTP）
```

收益是**业务逻辑只写一次**：`search_resources`、`get_resource_detail` 的实现仍在 `ChatTool.doExecute` 里，MCP 侧只是一个薄门面转发（见 6.2）。参数声明不可避免地重复一份，但逻辑不会分叉。

### 6.2 技术选型

`pom.xml` 已在 `spring-ai-bom 1.1.6` 上，直接引 Servlet 栈的 MCP Server starter：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

项目是 `spring-boot-starter-web`（Servlet），所以用 `webmvc` 而非 `webflux` 版本。

```yaml
spring:
  ai:
    mcp:
      server:
        name: learning-platform
        version: 1.0.0
        protocol: STREAMABLE   # Streamable HTTP；SSE 已废弃，不选
        type: SYNC
```

**不能用 stdio**：服务端是常驻 Spring Boot，stdio 是给本地进程用的。

**工具注册走注解，不用写适配器。** `spring-ai-bom 1.1.6` 属于 1.1.x 补丁线，而 `@McpTool` / `@McpToolParam` 注解是 **Spring AI 1.1.0-M1 引入、1.1 GA 正式包含**的注解式服务端模型。所以不需要实现 `ToolCallbackProvider` 去桥接 `ChatTool`，也不需要处理 LangChain4j `JsonObjectSchema` → JSON Schema 的转换——那个转换问题不存在，因为注解框架自己根据方法签名生成 `inputSchema`。

写法是一个薄门面，内部转发到既有实现：

```java
@Component
public class PlatformMcpTools {

    private final ChatToolRegistry registry;

    @McpTool(name = "search_resources", description = "按关键词检索平台内的学习资源")
    public String searchResources(
            @McpToolParam(description = "检索关键词", required = true) String keyword,
            @McpToolParam(description = "返回条数，默认 5") Integer limit,
            McpSyncRequestContext ctx) {          // 取认证上下文用
        String args = """{"keyword":"%s","limit":%d}"""
                .formatted(keyword, limit == null ? 5 : limit);
        return registry.execute("search_resources", args, contextOf(ctx));
    }
}
```

**代价要诚实说**：参数 schema 声明了两次（`ChatTool.parameters()` 一份、`@McpToolParam` 一份），无法自动复用。但 MCP 只暴露 2-3 个只读工具，门面类总共不到 40 行，漂移风险可接受——比维护一个适配器 + 打版本兼容补丁便宜得多。对应的「逻辑只写一次」仍然成立：业务实现只有 `ChatTool.doExecute` 一处。

**版本注意**：Spring AI 1.1 内置的 MCP Java SDK 是 v0.12.1，支持规范 2025-03-26（Streamable HTTP）并**部分**支持 2025-06-18。完整的 OAuth 授权发现（RFC 9728 / RFC 8707）在 1.1.x 上未必齐全，详见 6.4。

### 6.3 工具暴露面

分两期，**只读先上**：

| 工具 | 类型 | 何时暴露 |
|---|---|---|
| `search_resources` | 读 | 一期 |
| `get_resource_detail` | 读 | 一期 |
| `web_search` | 读（外部） | 一期，受 `ai.web-search.enabled` 开关约束 |
| `generate_note`（新增） | 写 | 二期，需 scope |
| `publish_note`（新增） | 写 | 二期，需 scope + 单独授权 |

写工具**绝不复用 `ChatToolContext.NONE`**。看 `ChatToolContext` 的类注释：`NONE` 是跨请求共享的空实例，`webSources` 是可变槽，注释明确写了"工具不得向其写入（防串扰）"。MCP Server 是并发入口，若把 `NONE` 传进写工具，`webSources` 会串数据。每个 MCP 请求必须构造独立的 `ChatToolContext`。

### 6.4 鉴权：先看业界怎么做的

MCP 授权在规范里是 **OPTIONAL**（`Authorization is OPTIONAL for MCP implementations`）。这个前提很重要——**匿名只读是合规的**，不是偷工减料。主流产品的做法高度一致：OAuth 主路 + 静态 token 兜底 + 只读/受限模式。

| 产品 | 远程端点 | 认证方式 | 值得借鉴的点 |
|---|---|---|---|
| GitHub | `api.githubcopilot.com/mcp/` | OAuth 或 PAT | 最小 scope（`repo` / `read:org`），组织策略可禁用某种方式 |
| Supabase | `mcp.supabase.com/mcp` | OAuth 或 PAT | **scope 编码进 URL**：`?project_ref=<x>&read_only=true` |
| Linear | 远程 | OAuth 2.1 或 API key | **提供独立只读端点** |
| Stripe | `mcp.stripe.com` | OAuth 或受限 API key | 明确建议先用 sandbox |
| Cloudflare | Workers 托管 | OAuth 或 API token | — |
| Context7 | `mcp.context7.com/mcp` | 静态 header | **无 key 也能用**，仅限流差异 |

规律很清楚：**没有一家只做 OAuth，也没有一家只做静态 token**；而且都把「只读」做成一等公民（Supabase 的 `read_only=true`、Linear 的只读端点）。

我们的三个选项，按落地成本排：

| 方案 | 客户端兼容性 | 追踪能力 | 成本 | 评价 |
|---|---|---|---|---|
| ① 匿名只读 + 限流 | 最好（零配置） | 无用户身份 | 极低 | 一期够用，资源本来就是公开的 |
| ② 静态 API Key（Bearer） | 中：**部分客户端不支持自定义 header** | 能定位到用户 | 低（一张表 + 过滤器） | 二期过渡 |
| ③ OAuth 2.1 + PRM | 好（标准发现流程），但 1.1.x 支持不全 | 完整 | 高（要做授权服务器或对接） | 三期，写工具再上 |

**② 的兼容性坑必须知道**：Cursor 这类客户端不支持远程 OAuth，需要 `npx mcp-remote` 包一层 STDIO；反过来，一些轻量客户端**不支持自定义 `Authorization` header**。这意味着 API Key 方案会让一部分用户根本连不上。Supabase 用「scope 编码进 URL」绕开了这个问题（URL 查询参数所有客户端都支持），是成本最低的变通。

**建议的演进路径**：

1. **一期**：只读工具 + 匿名访问 + 按 IP 限流。资源数据本身就是 `PUBLISHED` 公开内容，不新增攻击面。这与 `/api/v1/ai/chat/stream` 现有的 `permitAll` 一致。
2. **二期**（写工具前）：上 `user_api_key` 表 + `ApiKeyAuthenticationFilter`，同时支持 `Authorization: Bearer lpk_xxx` 与 URL 参数 `?key=lpk_xxx` 两种传递方式（后者兼容性兜底）。意在可追溯、可吊销，不是为了更安全。
3. **三期**（真要做多用户按权限访问）：OAuth 2.1 + `/.well-known/oauth-protected-resource`。此时大概率已升到 Spring AI 2.x，1.1.x 的 SDK 只部分支持 2025-06-18 规范。

身份传递的技术细节：Spring AI 提供了 `TransportContextExtractor`，可以在 transport 层从 HTTP header 提取认证信息塞进 `McpTransportContext`，工具方法通过 `McpSyncRequestContext` 读出来。

```java
@Bean
public McpServerCustomizer<WebMvcStreamableServerTransportProvider.Builder> transportCustomizer() {
    return builder -> builder.contextExtractor(request -> {
        String auth = request.headers().firstHeader("Authorization");
        return auth == null ? McpTransportContext.EMPTY
                : McpTransportContext.create(Map.of("authorization", auth));
    });
}
```

**绝对不要**把 MCP 请求的 `ChatToolContext` 复用成 `ChatToolContext.NONE`。该类注释写明了 `NONE` 是跨请求共享的空实例、`webSources` 是可变槽、"工具不得向其写入（防串扰）"。MCP 是并发入口，复用 `NONE` 会让 `webSources` 在不同用户之间串数据。每个请求独立构造。

### 6.5 改动清单

| 层 | 改动 |
|---|---|
| 依赖 | `pom.xml` 加 `spring-ai-starter-mcp-server-webmvc` |
| 配置 | `application.yml` 加 `spring.ai.mcp.server.*`（`protocol=STREAMABLE`、`type=SYNC`） |
| 新增 | `PlatformMcpTools`（`@McpTool` 门面类，3 个只读方法，内部转发 `ChatToolRegistry`） |
| 安全 | `SecurityConfig` 放行 `/mcp/**`；一期匿名 + 按 IP 限流 |
| 延期 | `ApiKeyAuthenticationFilter` + `user_api_key` 表 + 设置页——**写工具上线时再做**（见 10.4） |

---

## 7. 数据模型变更

汇总为一份可重复执行的升级脚本，建议命名 `sql/upgrade-20261202-ai-extensions.sql`（与 `upgrade-20261018-extensions.sql` 惯例一致）。

```sql
-- 1. 资源表：AI 生成标记（后台可筛、可对 AI 稿加严审查）
ALTER TABLE `resource`
  ADD COLUMN `is_ai_generated` TINYINT NOT NULL DEFAULT 0
  COMMENT '是否由 AI 生成: 0-否, 1-是' AFTER `status`;

-- 2. 标题唯一约束：单列 → 复合（见 8.1 / 10.2）
--    主方案：新增 deleted_at（NULL = 未删除），唯一键容纳"多次删建同名"
ALTER TABLE `resource`
  ADD COLUMN `deleted_at` DATETIME DEFAULT NULL COMMENT '删除时间，NULL 表示未删除' AFTER `is_deleted`;
ALTER TABLE `resource` DROP INDEX `idx_resource_title`;
ALTER TABLE `resource`
  ADD UNIQUE KEY `uk_resource_publisher_title` (`publisher_id`, `title`, `deleted_at`);
--    备选（改动更小，但同一作者第三次删建同名会撞车）：
--    ADD UNIQUE KEY `uk_resource_publisher_title` (`publisher_id`, `title`, `is_deleted`);

-- 3. 资源文件表：图片来源与授权
ALTER TABLE `resource_file`
  ADD COLUMN `source` VARCHAR(20) DEFAULT NULL COMMENT '来源: memecub/wanx/pexels/undraw/upload' AFTER `file_type`,
  ADD COLUMN `license` VARCHAR(50) DEFAULT NULL COMMENT '许可标识（如 CC BY / CC0 1.0）' AFTER `source`,
  ADD COLUMN `attribution` VARCHAR(255) DEFAULT NULL COMMENT '署名要求文本' AFTER `license`,
  ADD COLUMN `display_order` INT NOT NULL DEFAULT 0 COMMENT '正文内展示顺序' AFTER `attribution`;

-- 4. 系统配置：AI 笔记与配图闸门
INSERT IGNORE INTO `system_config` (`config_key`, `config_value`, `remark`) VALUES
('ai_note_enabled', 'true', '是否开放 AI 生成笔记'),
('ai_note_polish_enabled', 'true', '是否开放编辑期 AI 优化'),
('ai_image_note_provider_memecub', 'true', '笔记配图是否调用 memecub'),
('ai_image_memecub_monthly_budget', '1000', 'memecub 月度额度上限（全站共享）'),
('ai_image_memecub_month_used', '0', '本月已用额度（月初重置）'),
('ai_image_memecub_per_note_limit', '3', '单篇笔记最多配图数');

-- 5. MCP 鉴权
CREATE TABLE IF NOT EXISTS `user_api_key` (
  `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键',
  `user_id` BIGINT NOT NULL COMMENT '所属用户',
  `name` VARCHAR(50) NOT NULL DEFAULT '' COMMENT '用途备注',
  `key_hash` CHAR(64) NOT NULL COMMENT 'Key 的 SHA-256 哈希（不存明文）',
  `key_prefix` VARCHAR(12) NOT NULL COMMENT '明文前缀，供界面展示识别',
  `scope` VARCHAR(200) NOT NULL DEFAULT 'read' COMMENT '授权范围，逗号分隔',
  `last_used_at` DATETIME DEFAULT NULL COMMENT '最近使用时间',
  `revoked_at` DATETIME DEFAULT NULL COMMENT '吊销时间，非空即失效',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_api_key_hash` (`key_hash`),
  KEY `idx_api_key_user` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='MCP/API 访问密钥';
```

---

## 8. 风险清单

### 8.1 标题唯一约束与逻辑删除冲突（存量 bug，必须一起修）

`resource` 表现在有 `UNIQUE KEY idx_resource_title (title)`，而删除是**逻辑删除**（`is_deleted`），行还在表里。结果是：**用户删掉某条资源后，再也无法发布同名资源**（唯一键仍被占用，报 500）。这是已存在的缺陷，AI 批量生成会把它放大成高频故障。

三个选项：

| 方案 | 说明 | 评价 |
|---|---|---|
| A 加后缀 | `标题(2)`、`标题(3)` | 土，且污染用户可见标题 |
| B 复合唯一 | `(publisher_id, title, deleted_at)`，NULL 表示未删除 | 同名不同作者合法，同作者删后可重建；MySQL 唯一索引允许多行 NULL，正好对应"未删除只能有一条同名" |
| C 去唯一 | 改普通索引 + 应用层查重 | 最灵活，但并发下可重复，需额外事务保护 |

**推荐 B，用 `deleted_at` 而不是 `is_deleted` 进唯一键**。原因：`is_deleted` 只有 0/1 两个值，同一作者**第二次**删除同名资源时，该行会与第一次删除的行撞车。`deleted_at` 是时间戳，每次删除取值不同，天然容纳"删了再建、再删再建"。代价是删除逻辑要同时写时间戳（`is_deleted` 可保留给 MyBatis-Plus 的 `@TableLogic` 用，两列并存）。取舍详见 10.2。

### 8.2 异步摘要整行回写会把状态打回草稿

`ResourceSummaryAsyncService` 的注释记录了一次真实事故：该任务在事务提交前后执行，`selectById` 读到的快照可能过期，整行 `updateById` 会把旧 `status` 写回，**"曾导致刚发布（PENDING）的资源被静默回退成草稿状态"**。现在它只更新 `ai_summary` 单列。

AI 生成笔记如果也走异步摘要，必须沿用这个纪律。按 4.2 的建议直接在生成阶段写入摘要，就可以完全绕开这个坑。

### 8.3 memecub 的三重不确定性

1. **契约未公开**：响应字段名未文档化，必须联调探明，解析层隔离。
2. **额度全站共享**：1000/月，16 篇 × 3 张就烧光。必须有闸门与单篇上限。
3. **外链失效**：必须转存 OSS。同时 `license`/`attribution` 必须落库，否则合规无据。

另外它明确排除色情、自残、政治人物、极端主义图像，脏话默认过滤——这块不需要我们再审查，但 `ModerationService` 仍应在入库前跑一遍（成本低，且平台已有此纪律）。

### 8.4 AI 稿淹没审核队列

AI 生成 + 待审核 = 管理员要读大量机器稿。`is_ai_generated` 标记让后台可分流；进一步可对 AI 稿自动预审（`ModerationService.review()` 已在），把明显问题的挡在人工之前。

### 8.5 万相生成时间与 `done` 的硬关系

万相实测 15-25s，轮询预算 24s。议题一的 refine 节点若触发，必须在 `done` 之前完成，因此只能靠收紧预算（6s）+ 条件触发，不能靠"后台慢慢补图"。

### 8.6 配图场景混用

梗图与知识图混在同一 `ImageCollector` 里，是"图不像"的一部分成因。两个通道必须分开：聊天问答只走 `wanx/pexels/undraw`，笔记正文只走 `memecub`。

---

## 9. 分期路线图

| 期 | 内容 | 产出 | 可独立回滚 |
|---|---|---|---|
| P0 | 议题三：编辑期 AI 辅助（选区级） | `/ai/polish` + `Publish.vue` 工具条 | 是（关 `ai_note_polish_enabled`） |
| P0 | 议题一：万相 prompt 注入答案语境 + `alt` 修正 | `WanxImageTool` 改动 | 是 |
| P1 | 议题一：`refineImages` 节点（条件触发） | 图相关性质变 | 是（配置开关） |
| P1 | 议题二：AI 生成笔记（草稿版，无配图） | `/ai/note/*` + 编辑器预填 | 是（`ai_note_enabled`） |
| P1 | 议题四：只读 MCP（`@McpTool` 门面，匿名 + 限流） | MCP 端点可用，可被 Claude/Cursor 接入 | 是（依赖可摘） |
| P2 | 议题二：memecub 配图 + 额度闸门 + 授权落库 | 笔记带图 | 是（`ai_image_note_provider_memecub`） |
| P2 | 议题四：写工具 + `user_api_key` 表 + scope | AI 可代用户发笔记 | 是 |

顺序理由：P0 两项都是"改一个文件就能见效"，先拿到正反馈；P1 的三项互不依赖，可并行；P2 涉及外部额度和写权限，风险最高，最后做。

---

## 10. 待决项

实施前需要拍板的问题。每条给出"问题在哪、选项的代价、我的建议"，动力来自业务判断而非技术细节。

### 10.1 配图 refine 的触发条件

**问题**：`refineImages` 节点要在 `done` 之前跑完，每次触发都会让用户多等 6-8 秒。是否每次问答都跑？

**代价对比**：无条件跑 → 所有问答都变慢 6-8s，却只有一部分真的需要补图；完全不跑 → 保持现状，配图问题不解决；条件触发 → 常见短问答零延迟，但条件写不好会漏掉该补的场景。

**建议**：按 3.3 的三条条件触发（占位图 < 2 张 / 取词走了兜底分支 / 答案 > 400 字）。理由：这三个信号都能在 `refine` 前廉价拿到，且"答案长"本身就是"用户有阅读时间、延迟不敏感"的代理指标。先上线观察一周，把 `imageQuery` 和是否触发记进日志，再决定要不要放宽。

### 10.2 标题唯一约束的最终形态

**问题**：`title` 全局唯一 + 逻辑删除，导致**删掉的标题永久不可复用**。改成 `(publisher_id, title, is_deleted)` 后，`is_deleted` 只有 0/1 两个值——同一作者删过两次同名资源时，第二行与第一行仍然撞车。

**代价对比**：用 `is_deleted` → 改动最小，但"删了再建、再删再建"的第三次会失败；用 `deleted_at`（删除时写时间戳，未删除为 NULL）→ 彻底解决，但 MySQL 唯一索引对 NULL 的处理是"多行 NULL 允许"，正好符合"未删除的同名只能有一条"；改成应用层查重 → 最灵活但有并发窗口。

**建议**：`deleted_at`。改动只是把 `is_deleted` 换成时间戳列（或两者并存），语义更准且天然容纳多次删建。如果不想动删除逻辑，退一步用 `(publisher_id, title, is_deleted)` 也能覆盖 99% 的场景——毕竟同一作者反复删建同一标题属于极端情况。

### 10.3 MCP 工具注册方式

**已消解**，不需要再决。《Spring AI 1.1 GA 发布说明》确认 `@McpTool` / `@McpToolParam` 注解自 1.1.0-M1 引入、1.1 GA 正式提供，项目用的 `spring-ai-bom 1.1.6` 完整具备。原方案里"实现 `ToolCallbackProvider` 桥接 `ChatTool`、处理 `JsonObjectSchema` → JSON Schema 转换、先写 spike 验证"这套顾虑全部作废——注解框架自己按方法签名生成 `inputSchema`。写法见 6.2，代价是参数声明重复一份（可接受）。

### 10.4 MCP 鉴权分几期

**问题**：现在就要不要建 `user_api_key` 表和设置页？

**代价对比**：只做匿名 → 一期最快，但无法追溯谁在调、无法按用户限流；只做 API Key → 对外部客户端兼容性有损（部分客户端不支持自定义 header）；直接上 OAuth 2.1 → 规范完备，但 Spring AI 1.1.x 的 MCP SDK v0.12.1 只部分支持 2025-06-18 规范，且要自建授权服务器。

**建议**：**匿名只读起步，不做认证**。理由：一期暴露的 `search_resources` / `get_resource_detail` 读的都是 `PUBLISHED` 公开资源，与现有 `permitAll` 的聊天接口同一暴露面；MCP 规范本身也把授权列为 OPTIONAL；业界的 Context7 同样提供无 key 可用（仅在限流上有差别）。等写工具（`publish_note`）要上线时再建表——那时候身份是刚需，不是可选。

### 10.5 memecub 是否要商用授权过滤

**问题**：`/match` 的 `commercial` 参数是否置 true。

**代价对比**：`commercial=false` → 备选图更多、匹配更容易，但部分图不可商用；`commercial=true` → 图少但授权干净。

**建议**：默认 `false`，同时在接口里把每张图的 `license` / `attribution` 存进库。判断依据不是"现在会不会商用"，而是**授权信息有没有留痕**——留了痕，将来要转商用只需按 license 过滤存量；没留痕，就只能全量换图。cost 上两者相同（都要转存 OSS），差别只在有没有多存两列。
