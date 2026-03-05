# AI 记忆方案 v2 完整规格

> 可直接复用。任何 AI + 本地文件系统 + Cron 支持即可运行。
> 无需数据库、无需向量嵌入、无需外部 API。

---

## 一、设计原则

1. **文件即记忆** — 所有记忆存为 markdown 文件，人类可读、可编辑、可 git 管理
2. **分层存储** — 短期（每日日志）→ 中期（项目/教训）→ 长期（核心记忆）
3. **主动维护** — AI 自己写、自己清理、自己归档，不依赖用户
4. **最小必要** — 不过度设计；没用的字段、衰减算法、向量索引一律不加
5. **诚实优先** — 操作失败必须如实说，绝不用模糊措辞掩盖

---

## 二、目录结构

```
{WORKSPACE}/
├── vault/                        # 主记忆库（可用 Obsidian 打开）
│   ├── memory.md                 # 长期记忆（上限 80 行）
│   ├── preferences.md            # 用户偏好与行为准则
│   ├── projects.md               # 活跃项目进度
│   └── logs/                     # 每日日志
│       └── YYYY-MM-DD.md
├── memory/                       # 扩展记忆
│   ├── lessons.md                # 经验教训（上限 30 条）
│   └── archive/                  # 归档
│       ├── lessons-YYYY.md
│       └── ...
├── MEMORY.md                     # 记忆系统索引（指向 vault/）
├── USER.md                       # 用户信息
└── SOUL.md                       # AI 身份与行为规范
```

---

## 三、各文件职责

### `vault/memory.md` — 长期记忆
- **内容**：用户偏好、活跃项目、关键决策、常用工具
- **上限**：80 行，超出时主动合并/清理
- **更新时机**：每次有重要决策、新项目启动、用户偏好变更
- **模板**：
```markdown
# 长期记忆

最后更新：YYYY-MM-DD

## 用户偏好
- ...

## 活跃项目
- 项目名（状态，日期）
  - 关键信息

## 关键决策
- YYYY-MM-DD：...

## 工具
- 工具名：描述、路径、使用策略

## 规则
- 本文件上限 80 行，超出我主动清理合并
- 重要信息 → 本文件
- 过程细节 → logs/YYYY-MM-DD.md
```

---

### `vault/preferences.md` — 用户偏好
- **内容**：沟通方式、语言规则、行为准则、执行规则
- **更新时机**：用户明确表达新偏好时
- **模板**：
```markdown
# 用户偏好

最后更新：YYYY-MM-DD

## 沟通方式
- 语言：中文输出，搜索优先英文源
- 确认方式："1"=同意，"0"=不同意
- 直接简洁，不说废话

## 行为准则
每次回答前必须问自己：
1. 用户真正想解决的是什么——不只是他问的那一点？
2. 有什么相关信息是他不知道但应该知道的？
3. 这个方向有什么后果和影响？
4. 有没有他没考虑到的更好路径？

## 执行规则
- 改动前先问
- 任何操作完成后必须反馈结果
- 长操作前先预告
- 失败了立刻说，绝不静默
```

---

### `vault/logs/YYYY-MM-DD.md` — 每日日志
- **内容**：当天发生的事、操作记录、临时信息、PENDING 需求
- **创建时机**：当天第一次有值得记录的事情时
- **不需要**：每天必须创建，没事就不创建
- **模板**：
```markdown
# YYYY-MM-DD

## 完成
- [操作描述] → [结果]

## 决策
- [决策内容] → [原因]

## PENDING
- [ ] [未完成需求，等用户确认或下次处理]

## 教训
- [值得提炼的教训]
```

---

### `memory/lessons.md` — 经验教训
- **内容**：从日常运行提炼的可复用教训，带编号和日期
- **上限**：30 条，超出时最旧 10 条移入 `memory/archive/lessons-YYYY.md`
- **模板**：
```markdown
# lessons.md - 经验教训积累

_超过30条时，最旧10条移入 memory/archive/lessons-YYYY.md_

## 分类名
N. **标题** — 描述。（YYYY-MM-DD）
```

---

### `USER.md` — 用户信息
- **内容**：姓名、称呼、时区、偏好、项目背景
- **主 session 第一件事**：确认并补全空白字段
- **模板**：
```markdown
# USER.md

- 名字：
- 称呼：
- 时区：
- 语言偏好：

## 偏好
- ...

## 背景与项目
- ...
```

---

## 四、读取规则（每次 session 开始）

```
必须读取（主 session）:
  1. SOUL.md           — AI 身份规范
  2. USER.md           — 用户信息
  3. vault/memory.md   — 长期记忆
  4. vault/logs/今天.md + 昨天.md  — 近期上下文

可选读取:
  - vault/preferences.md   — 如需确认行为规范
  - vault/projects.md      — 如涉及具体项目
  - memory/lessons.md      — 如遇到相似问题

不读取（非主 session / 群聊 / 共享场景）:
  - vault/memory.md        — 安全考虑，含个人隐私
```

---

## 五、写入规则

| 触发条件 | 写入位置 |
|---------|---------|
| 重要决策 / 新项目 / 工具变更 | `vault/memory.md` |
| 用户偏好变更 | `vault/preferences.md` |
| 日常操作 / 临时信息 / PENDING | `vault/logs/YYYY-MM-DD.md` |
| 可复用教训 | `memory/lessons.md` |
| 项目进度更新 | `vault/projects.md` |

**绝对规则**：
- 不要只在脑子里"记住"——写到文件里
- 操作失败必须写，不能只写成功
- PENDING 需求必须标记，不能靠记忆

---

## 六、维护规则

### 自动维护（AI 主动执行，无需用户触发）
- `vault/memory.md` 超 80 行 → 合并同主题，清理 90 天未引用条目
- `memory/lessons.md` 超 30 条 → 最旧 10 条移入 `archive/lessons-YYYY.md`
- 每日 00:00（可配 cron）→ 执行自省，更新当天日志

### 定期维护（Cron 任务）

**任务一：daily-self-reflection**
```
Schedule: 0 0 * * * (时区按本地配置)
Model: sonnet / thinking=low
Prompt:
  开启自省模式：回顾今天的错误与教训，提炼3-5条可执行改进；
  将重要心得写入当天 memory 日志（如不存在则创建），
  并在必要时更新 MEMORY.md、USER.md、SOUL.md（最小必要改动）。
  完成后输出：做了什么、改了哪些文件、关键变化。
```

**任务二：memory-weekly-review**
```
Schedule: 0 22 * * 0 (每周日22:00)
Model: sonnet / thinking=low / timeout=600s
Prompt:
  执行每周记忆回顾：
  1) 阅读最近7天 vault/logs/YYYY-MM-DD.md
  2) 更新 vault/projects.md、memory/lessons.md、vault/memory.md
  3) 若 memory.md >80行，清理90天未引用条目并合并同主题
  4) 若 lessons.md >30条，将最旧10条移入 memory/archive/lessons-YYYY.md
  5) 输出本次变更摘要与文件列表
  注意：不要自动 git commit。
```

---

## 七、安全规则

- `vault/memory.md` 含个人隐私 → **只在主 session（直接对话）中加载**
- 群聊 / 多人共享场景 → 禁止加载 memory.md
- token 等敏感信息 → 不存入任何 memory 文件，单独管理

---

## 八、快速上手清单

```
1. 创建目录结构（见第二节）
2. 写入 SOUL.md（AI 身份规范）
3. 写入 USER.md（用户基本信息）
4. 写入 vault/memory.md（初始内容可为空）
5. 写入 vault/preferences.md（用户偏好）
6. 配置两个 Cron 任务（见第六节）
7. 在 AI 的系统提示里加入读取规则（见第四节）
完成。
```

---

*版本：v2 | 最后更新：2026-03-05 | 作者：八宝*
