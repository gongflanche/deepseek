# Skills 使用指南

按**实际工作流**组织，不是按字母表。直接从下表找对应场景。

---

## 一、完整开发流程（从想法到提交）

```
$brainstorming → $writing-plans → $subagent-driven-development / $executing-plans → $finishing-a-development-branch
```

| 阶段 | 技能 | 触发条件 |
|------|------|---------|
| 1. 想方案 | `$brainstorming` | 要新功能、改设计、做架构决策之前 |
| 2. 写计划 | `$writing-plans` | 方案定了，拆成可执行的任务列表 |
| 3. 写代码 | `$test-driven-development` | 所有写代码环节自动遵循 |
| 4. 执行任务 | `$subagent-driven-development` | 任务独立可并行（推荐） |
| 5. 执行任务 | `$executing-plans` | 任务耦合紧，需顺序执行 |
| 6. 交付 | `$finishing-a-development-branch` | 任务全部完成，决定合并/PR/丢弃 |

---

## 二、按场景速查

### 场景 A：我要做新技术方案

```
$brainstorming → $writing-plans → $subagent-driven-development
```

- **第一步** `$brainstorming` — 探索代码库、问澄清问题、提案 2-3 个方案、写设计文档
- **第二步** `$writing-plans` — 把设计图拆成 bite-size 任务，每个任务 2-5 分钟
- **第三步** `$subagent-driven-development` — 每个任务派一个 agent 做，自动 TDD + code review

### 场景 B：代码写完了，怎么交付

```
$finishing-a-development-branch
```

四个选项供你选：
1. 合并到主分支（本地）
2. Push + 创建 Pull Request
3. 保留不动（以后处理）
4. 丢弃

### 场景 C：遇到 Bug 或测试挂了

```
$systematic-debugging
```

四阶段：
1. **Root Cause** — 读错误、复现、查变更、追踪数据流，不修症状只找根因
2. **Pattern** — 找能正常工作的相似代码，对比差异
3. **Hypothesis** — 单假设最小测试，一个一个试
4. **Implementation** — 先写失败测试，再修根因

**绝对禁止**: 找不到根因就改代码。

### 场景 D：Claim 做完了，要交差

```
$verification-before-completion
```

**铁律**: 没有跑验证命令就没有证据。提交/PR/说"Done"之前必须：

1. 确定验证命令
2. 跑完整的命令
3. 读完整输出
4. 用输出证明结论

禁止说"应该可以了"、"大概率没问题"、"看起来对了"。

### 场景 E：写代码过程中

```
$test-driven-development (自动遵循)
```

**铁律**: 没有失败测试就没有生产代码。

写测试 → 看它失败 → 写最少代码让它过 → 重构。跳过任何一步 = 重做。

### 场景 F：代码审查

| 审查方向 | 技能 |
|---------|------|
| 我请求审查我的代码 | `$requesting-code-review` |
| 别人审查我的代码，我需要响应 | `$receiving-code-review` |

### 场景 G：多人并行任务

```
$dispatching-parallel-agents
```

适用于 2 个以上独立任务，没有共享状态。不用 agent 一个个串行等。

### 场景 H：用 Git worktree 隔离工作

```
$using-git-worktrees
```

在独立工作目录做开发，不影响当前工作区。

### 场景 I：写 / 改 Skill 本身

```
$skill-creator / $writing-skills
```

创建新 skill、优化现有 skill、跑 benchmark。

---

## 三、工具类技能

| 技能 | 用在哪 |
|------|--------|
| `$humanizer-zh` | 润色中文文本，去除 AI 味道 |
| `$ui-ux-pro-max` | UI/UX 设计（67 种风格、96 种调色板、React/Vue/Flutter 等） |
| `$frontend-design` | 前端设计和页面可视化 |
| `$video-transcript` | YouTube/哔哩哔哩 → 双语讲稿 |
| `$notebooklm` | 查询 Google NotebookLM |
| `$follow-builders` | AI 行业动态、开发者信息 |
| `$bb-browser` | Browserbase 浏览器自动化 |
| `$agent-reach` | Agent 可达性相关 |

---

## 四、技能调用方式

直接对我说技能名即可，例如：

```
$systematic-debugging  这个端点为什么返回 404
$writing-plans          把这三个接口改成异步
$brainstorming          用户登录系统怎么设计
$humanizer-zh           帮我改写这段文档
```

一次可以调用多个不冲突的技能。
