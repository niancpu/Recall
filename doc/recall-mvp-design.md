# Recall MVP 设计文档

## 1. 产品目标

Recall 是一个面向大学生、考研和考公人群的移动端记忆应用。

用户导入 `Markdown` 或 `txt` 文本后，系统使用 AI 从文本中提取知识点，并将知识点转换为适合间隔重复复习的抽认卡。MVP 阶段优先解决两个问题：

1. 从文本中稳定提取高质量知识点。
2. 用类似 Anki `SM-2` 的调度思路，根据作答结果动态调整复习间隔与题型难度。

当前版本不追求完整的知识管理平台，而是优先验证“高质量卡片生成 + 可持续复习”的核心闭环。

## 2. MVP 范围

### 2.1 必须包含

- 邮箱验证码登录。
- 账号数据同步。
- 导入 `Markdown` / `txt` 文本。
- AI 抽取知识点。
- 用户确认、勾选、编辑知识点。
- 为知识点生成两类卡片：`选择题`、`填空题`。
- 基于 `SM-2` 风格的复习调度。
- 复习队列获取与作答提交。

### 2.2 暂不包含

- PDF、网页、录音等额外知识来源。
- 开放性问答卡片的自动生成。
- 统计面板。
- PC 端产品形态。
- 第三方登录。
- 多模型接入与模型市场。

## 3. 核心产品原则

### 3.1 用户先确认知识点，再生成卡片

AI 抽取并不直接入库为最终复习对象。系统先展示候选知识点列表，用户可以执行以下操作：

- 勾选保留。
- 删除低质量知识点。
- 编辑知识点标题、解释、关键词。
- 调整知识点粒度。

这样做的原因是卡片质量高度依赖知识点质量。先确认知识点，可以显著减少低质量卡片进入长期复习库。

### 3.2 复习状态绑定知识点，而不是绑定单张题目

一个知识点下可能存在多张不同题型卡片，但用户真正掌握的是“知识点本身”，而不是某一道具体题。

因此调度状态应绑定在：

- `user_id + knowledge_point_id`

而不是：

- `user_id + card_id`

题型只是系统当前选择的测验方式，掌握程度才是调度核心。

### 3.3 难度升级同时影响题型与间隔

当系统判断知识点掌握度提升时，会发生两类变化：

- 下次复习间隔变长。
- 当前优先题型从 `mcq` 升级到 `cloze`。

当用户答错时：

- 稳定度下降。
- 间隔缩短。
- 必要时从 `cloze` 降回 `mcq`。

## 4. 技术选型

### 4.1 客户端

- 容器：`Tauri Mobile`
- 前端：`React + Vite + TypeScript`
- 数据请求：`TanStack Query`
- 本地状态：`Zustand`

选择 `Tauri Mobile` 的原因：

- 第一版目标明确是手机 App。
- 前端统一使用 TypeScript，便于快速迭代交互和业务状态。
- 后端 API 与客户端解耦，未来如需 Web/PC 端可复用接口层。

### 4.2 服务端

- 语言：`Go`
- Web 框架：`Gin`
- ORM：`GORM`
- 数据库：`SQLite`
- 认证：`JWT + Refresh Token`

当前选择 `GORM` 的原因：

- MVP 阶段需要快速完成用户、笔记、知识点、卡片、复习状态等标准 CRUD。
- 需求尚在快速收敛阶段，模型迭代频率高，`GORM` 修改成本更低。
- 当前核心复杂度不在报表分析，而在产品闭环和调度逻辑验证。

后续如果复习队列查询、同步冲突处理或统计逻辑明显复杂化，可以将局部查询迁移为手写 SQL。

### 4.3 AI 接入

- 服务端统一调用用户现有 AI API。
- 前端不直接暴露 AI 密钥。
- 服务端负责 Prompt 组织、结构化解析、重试与审计日志。

## 5. 系统边界与职责

### 5.1 客户端职责

- 登录与会话管理。
- 笔记导入与编辑。
- 知识点确认界面。
- 卡片生成触发。
- 复习流程与答题交互。
- 离线缓存最近数据与待同步动作。

### 5.2 服务端职责

- 用户认证。
- 笔记、知识点、卡片、复习状态持久化。
- AI 调用代理。
- 知识点抽取与卡片生成结果校验。
- 复习调度计算。
- 跨设备同步。

## 6. 核心业务流程

### 6.1 笔记导入流程

1. 用户导入 `Markdown` 或 `txt`。
2. 客户端将内容提交到服务端。
3. 服务端保存原始文本与基础元数据。
4. 服务端按标题、段落或长度进行文本切块。
5. 服务端调用 AI 提取候选知识点。
6. 客户端展示知识点列表供用户勾选与编辑。
7. 用户确认后，服务端正式保存知识点。

### 6.2 卡片生成流程

1. 用户确认知识点。
2. 服务端调用 AI 为每个知识点生成两类卡片：
   - `mcq`
   - `cloze`
3. 服务端执行结构化校验。
4. 不合格卡片直接重试或标记失败。
5. 合格卡片写入数据库。
6. 为每个知识点初始化一条复习状态记录。

### 6.3 复习流程

1. 客户端请求当前用户下一条待复习知识点。
2. 服务端从到期知识点中选择优先级最高的一条。
3. 服务端根据该知识点的 `current_card_type` 返回对应卡片。
4. 用户作答。
5. 系统仅根据“答对 / 答错”更新调度状态。
6. 服务端记录复习日志并返回下一次计划时间。

## 7. 领域模型

### 7.1 用户与认证

#### `users`

- `id`
- `email`
- `display_name`
- `created_at`
- `updated_at`

#### `email_verification_codes`

- `id`
- `email`
- `code`
- `purpose`
- `expires_at`
- `consumed_at`
- `created_at`

#### `refresh_tokens`

- `id`
- `user_id`
- `token_hash`
- `expires_at`
- `revoked_at`
- `created_at`

### 7.2 笔记与知识点

#### `notes`

- `id`
- `user_id`
- `title`
- `source_type`：`markdown` / `txt`
- `content`
- `status`：`draft` / `processing` / `ready` / `failed`
- `created_at`
- `updated_at`

#### `note_chunks`

- `id`
- `note_id`
- `sequence`
- `heading`
- `content`
- `token_estimate`
- `created_at`

说明：此表用于记录切块结果，便于后续重新抽取知识点或调试 AI 输出质量。

#### `knowledge_points`

- `id`
- `user_id`
- `note_id`
- `title`
- `summary`
- `source_excerpt`
- `keywords_json`
- `status`：`pending` / `confirmed` / `discarded`
- `created_by`：`ai` / `user`
- `created_at`
- `updated_at`

说明：

- `pending` 表示 AI 候选知识点，尚未进入正式复习库。
- `confirmed` 表示用户确认后的正式知识点。

### 7.3 卡片

#### `cards`

- `id`
- `user_id`
- `knowledge_point_id`
- `card_type`：`mcq` / `cloze`
- `question`
- `answer`
- `explanation`
- `options_json`
- `cloze_text`
- `cloze_answer`
- `quality_status`：`draft` / `ready` / `failed`
- `version`
- `created_at`
- `updated_at`

说明：

- `mcq` 使用 `question + options_json + answer + explanation`。
- `cloze` 使用 `cloze_text + cloze_answer + explanation`。
- 统一放在一张表里，减少早期表结构复杂度。

### 7.4 复习状态与日志

#### `review_states`

- `id`
- `user_id`
- `knowledge_point_id`
- `current_card_type`：`mcq` / `cloze`
- `mastery_level`：`1` / `2`
- `repetitions`
- `consecutive_correct`
- `e_factor`
- `interval_days`
- `last_reviewed_at`
- `next_review_at`
- `lapse_count`
- `created_at`
- `updated_at`

说明：

- `mastery_level=1` 表示优先使用选择题。
- `mastery_level=2` 表示优先使用填空题。
- 当前 MVP 不引入开放问答，因此最高只到 2。

#### `review_logs`

- `id`
- `user_id`
- `knowledge_point_id`
- `card_id`
- `was_correct`
- `card_type`
- `reviewed_at`
- `old_interval_days`
- `new_interval_days`
- `old_e_factor`
- `new_e_factor`
- `old_mastery_level`
- `new_mastery_level`
- `created_at`

## 8. 题型设计

### 8.1 选择题 `mcq`

要求：

- 固定 4 个选项。
- 只有 1 个正确答案。
- 干扰项必须与正确答案处于同一知识域和同一粒度。
- 不允许出现明显荒谬选项。

适用场景：

- 新知识点首次学习。
- 掌握不稳定或发生遗忘后的回退阶段。

### 8.2 填空题 `cloze`

要求：

- 优先采用“定义挖空”和“关键词挖空”。
- 题干应保留足够上下文，避免纯机械背词。
- 遮挡内容应为知识点核心概念，而不是无关修饰词。

适用场景：

- 知识点已有基本识别能力。
- 需要提升主动回忆强度。

## 9. AI 输出约束

### 9.1 知识点抽取要求

AI 应输出结构化 JSON，每个知识点至少包含：

- `title`
- `summary`
- `source_excerpt`
- `keywords`

抽取规则：

- 优先保留文本中真正可复习、可测试的知识。
- 避免抽取过于空泛的章节标题。
- 避免一个知识点同时覆盖多个互不独立的事实。
- 如果文本本身信息密度不高，则减少知识点数量，而不是强行凑满。

### 9.2 卡片生成要求

每个已确认知识点生成：

- 1 张 `mcq`
- 1 张 `cloze`

卡片生成规则：

- 问题必须能由知识点本身支持，不依赖额外未提供背景。
- 解释应简洁说明为什么答案正确。
- 选择题干扰项不能通过表面词形直接排除。
- 填空题答案长度要适中，不生成过长整句填空。

### 9.3 服务端校验

AI 结果入库前，服务端至少要校验：

- JSON 格式合法。
- 必填字段齐全。
- `mcq` 恰好 4 个选项。
- 正确答案必须存在于选项中。
- `cloze` 题干与答案不为空。
- 文本长度在合理区间内。

## 10. 复习调度设计

### 10.1 调度目标

当前调度系统同时控制两件事：

- 何时再次复习。
- 当前应该出什么题型。

MVP 使用 `SM-2` 风格的二值调度版本，只接收：

- `correct`
- `incorrect`

### 10.2 初始状态

新知识点初始化：

- `current_card_type = mcq`
- `mastery_level = 1`
- `repetitions = 0`
- `consecutive_correct = 0`
- `e_factor = 2.3`
- `interval_days = 0`
- `next_review_at = now`

### 10.3 正确作答后的更新规则

- `consecutive_correct += 1`
- `repetitions += 1`
- `e_factor = min(e_factor + 0.05, 2.6)`

间隔计算：

- 第 1 次正确：`interval_days = 1`
- 第 2 次正确：`interval_days = 3`
- 第 3 次及之后：`interval_days = round(interval_days * e_factor)`

更新时间：

- `last_reviewed_at = now`
- `next_review_at = now + interval_days`

### 10.4 错误作答后的更新规则

- `consecutive_correct = 0`
- `repetitions = 0`
- `lapse_count += 1`
- `e_factor = max(e_factor - 0.2, 1.3)`
- `interval_days = 1`
- `last_reviewed_at = now`
- `next_review_at = now + 1 day`

### 10.5 题型升级规则

满足以下条件时，从 `mcq` 升级到 `cloze`：

- `consecutive_correct >= 3`
- `interval_days >= 3`

升级后：

- `current_card_type = cloze`
- `mastery_level = 2`

### 10.6 题型降级规则

当当前题型为 `cloze`，且满足以下任一条件时，降回 `mcq`：

- 本次作答错误。
- `e_factor <= 1.7`
- 连续遗忘明显增多，需要重新回到识别型测试。

降级后：

- `current_card_type = mcq`
- `mastery_level = 1`

说明：MVP 阶段可以采用保守降级策略，优先保证用户不会长期卡在过难题型上。

## 11. 复习队列规则

### 11.1 待复习集合

服务端从满足以下条件的知识点中选择下一题：

- `review_states.next_review_at <= now`
- 该知识点存在与 `current_card_type` 对应且 `quality_status=ready` 的卡片

### 11.2 排序优先级

MVP 阶段建议按以下顺序排序：

1. `next_review_at` 最早。
2. `mastery_level` 更低的优先。
3. `updated_at` 更早的优先。

这样可以优先处理最到期、最不稳定的知识点。

## 12. 认证与同步

### 12.1 登录流程

1. 用户输入邮箱。
2. 服务端发送验证码。
3. 用户提交验证码。
4. 服务端校验成功后签发：
   - `access token`
   - `refresh token`

### 12.2 同步策略

MVP 采用“账号即云端主存”的简化同步方案：

- 所有正式数据存于服务端 `SQLite`。
- 客户端缓存最近使用数据与少量待同步操作。
- 若客户端短时离线，可本地暂存导入文本和编辑操作，联网后补提交流程。

说明：虽然项目长期方向仍可保留 local-first 设计，但当前 MVP 不实现完整冲突解决系统，只实现基础账号同步即可。

## 13. 推荐 API 草案

### 13.1 认证

- `POST /auth/send-code`
- `POST /auth/verify-code`
- `POST /auth/refresh`
- `POST /auth/logout`

### 13.2 笔记与知识点

- `POST /notes/import`
- `GET /notes`
- `GET /notes/:id`
- `POST /notes/:id/extract-knowledge-points`
- `PATCH /knowledge-points/:id`
- `POST /knowledge-points/confirm`

### 13.3 卡片

- `POST /knowledge-points/:id/generate-cards`
- `GET /knowledge-points/:id/cards`
- `PATCH /cards/:id`

### 13.4 复习

- `GET /reviews/next`
- `POST /reviews/:knowledgePointId/submit`
- `GET /reviews/due-count`

## 14. 目录建议

### 14.1 Go 服务端

```text
cmd/server/
internal/
  auth/
  note/
  knowledge/
  card/
  review/
  ai/
  sync/
pkg/
  api/
  model/
  util/
data/
  local/
```

### 14.2 TypeScript 客户端

```text
src/
  api/
  pages/
  components/
  stores/
  hooks/
  features/
    auth/
    notes/
    knowledge/
    review/
```

## 15. 非功能要求

### 15.1 性能

- 笔记导入后，知识点抽取应有明确处理中状态。
- 复习取题接口应保持轻量，避免一次返回过多数据。

### 15.2 可维护性

- AI 输出必须结构化，避免仅存自由文本。
- 复习调度逻辑集中在单独 service 中，不分散在 handler 或前端。
- 卡片与知识点的编辑历史后续可扩展为版本机制。

### 15.3 可演进性

未来可以在当前设计上平滑扩展：

- 增加 `qa` 开放问答卡片。
- 从 `SM-2` 迁移到 `FSRS` 风格调度。
- 接入更多知识来源。
- 引入统计面板与学习画像。
- 支持更多 AI 提供商。

## 16. 当前决策结论

### 已确定

- 产品形态：移动端优先，`Tauri Mobile`。
- 输入来源：`Markdown` / `txt`。
- 认证方式：邮箱验证码登录。
- 数据库：`SQLite`。
- 后端：`Go + Gin + GORM`。
- 前端：`React + TypeScript`。
- 知识点流程：AI 抽取，用户确认后再生成卡片。
- 卡片类型：MVP 只生成 `mcq` 与 `cloze`。
- 调度算法：`SM-2` 风格二值调度。
- 难度切换：系统自动决定，预留后续 Hook 扩展。

### 暂缓决策

- 是否引入完整 local-first 冲突解决。
- 是否支持多 AI 模型切换。
- 是否在客户端本地保留完整数据库副本。
- 是否将复杂查询逐步迁移出 `GORM`。
- 开放问答卡片的生成、评分与升级规则。

