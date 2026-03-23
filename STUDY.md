# Superpowers 设计思路学习笔记

## 概述

Superpowers 是一个 AI 编程助手工作流插件（v5.0.4），为多种 AI 编程代理提供系统化的开发流程和技能集。

支持平台：Claude Code、Cursor、Codex、Gemini CLI、OpenCode

---

## 一、Git Worktrees 设计哲学

### 核心目标：隔离 + 安全

```
原始分支（main）          Worktree（feature/auth）
      │                        │
      │  共享 .git 仓库        │
      │◄──────────────────────►│
      │                        │
 不受影响                  自由开发
```

### 关键设计决策

1. **目录选择优先级**：`现有目录 > CLAUDE.md配置 > 询问用户`
   - 避免假设，尊重项目约定

2. **强制 .gitignore 检查**：防止 worktree 内容被意外提交
   - 发现未忽略就立即修复（"Fix broken things immediately"）

3. **基线测试验证**：确保从干净状态开始
   - 失败时报告并询问，不擅自继续

### 重要澄清：Worktree 隔离的是什么？

**Git Worktrees 是为了隔离整个功能开发与主分支，而不是隔离子任务之间。**

```
┌─────────────────────────────────────────────────────────────┐
│                    Git Worktree 隔离                        │
│                                                             │
│   main 分支（原始目录）    feature/auth 分支（worktree）    │
│   ┌─────────────┐         ┌─────────────┐                  │
│   │ 稳定代码     │         │ 开发中代码   │                  │
│   │ 不受影响     │   ←→    │ 所有子任务   │                  │
│   └─────────────┘  共享    │ 都在这里执行 │                  │
│                   .git     └─────────────┘                  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    子代理上下文隔离                          │
│                                                             │
│   在同一个 worktree 内：                                    │
│                                                             │
│   Task 1 子代理    Task 2 子代理    Task 3 子代理           │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐             │
│   │ 只知道    │    │ 只知道    │    │ 只知道    │             │
│   │ Task 1   │    │ Task 2   │    │ Task 3   │             │
│   │ 的上下文  │    │ 的上下文  │    │ 的上下文  │             │
│   └──────────┘    └──────────┘    └──────────┘             │
│         ↓               ↓               ↓                   │
│        修改同一个 worktree 的文件（顺序执行）                │
└─────────────────────────────────────────────────────────────┘
```

**两种隔离的区别：**

| 隔离机制 | 隔离什么 | 为什么 |
|----------|----------|--------|
| **Git Worktree** | 功能分支 vs 主分支 | 开发失败可以丢弃，不影响 main |
| **子代理上下文** | 任务 vs 任务 | 避免上下文污染，保持专注 |

**子任务在哪里执行？所有子任务都在同一个 worktree 里顺序执行：**

```
worktree: .worktrees/feature-auth/
    │
    ├── Task 1 子代理修改 → commit
    ├── Task 2 子代理修改 → commit  
    ├── Task 3 子代理修改 → commit
    ├── Task 4 子代理修改 → commit
    └── Task 5 子代理修改 → commit
    
最终：5 个 commits 都在这个 worktree 的分支上
```

**子任务之间的隔离是"认知隔离"（上下文），不是"物理隔离"（文件系统）。**

### Worktree vs 直接切分支

**已有 git 仓库时，Worktree 不是必须的，但有其优势：**

```
方式一：直接在当前目录切分支

myproject/
    │
    ├── git checkout -b feature/auth
    │
    └── 开发... → main 的状态"暂时不可见"
```

```
方式二：使用 Worktree（Superpowers 推荐）

myproject/              ← main 分支，保持原样
    │
    └── .worktrees/
            └── auth/   ← feature/auth 分支，独立目录
                        ← 开发在这里进行
```

**什么时候真的需要 Worktree？**

| 场景 | 直接切分支 | Worktree |
|------|-----------|----------|
| 简单功能开发 | ✅ 够用 | 可选 |
| 开发中途要紧急修 main 的 bug | ❌ 要 stash/commit | ✅ 直接切到 main 目录 |
| 想对比两个分支的代码 | ❌ 要来回切 | ✅ 两个目录同时打开 |
| 多个功能并行开发 | ❌ 痛苦 | ✅ 每个功能一个目录 |
| 开发失败想干净放弃 | 要 reset/清理 | ✅ 删目录就完事 |

**Superpowers 推荐 Worktree 的核心理由：安全边界**

AI 长时间自动执行代码修改时，出错的概率不低。Worktree 让你可以：

```
出问题了？
    │
    └─► rm -rf .worktrees/auth/  ← 干净删除，main 完好无损
```

**总结：已有 git 是使用 worktree 的前提，不是替代关系。用不用取决于你对隔离和安全的需求程度。**

---

## 二、Subagent-Driven Development 设计哲学

### 核心目标：隔离上下文 + 质量保证

```
Controller（你）
    │
    ├─► Implementer 子代理（任务1）─► Spec Review ─► Code Review ─► ✅
    │       ↑                              │                │
    │       └──────────────────────────────┴────────────────┘
    │                              修复循环
    │
    ├─► Implementer 子代理（任务2）─► ...
    │
    └─► 最终代码审查 ─► finishing-a-development-branch
```

### 关键设计决策

| 决策 | 原因 |
|------|------|
| **每任务新子代理** | 避免上下文污染，保持专注 |
| **两阶段审查** | 先验规格合规，再查代码质量（顺序不可逆） |
| **不信任报告** | Spec reviewer 必须独立读代码验证 |
| **允许升级** | BLOCKED/NEEDS_CONTEXT 机制，不强迫硬冲 |
| **模型分层** | 简单任务用便宜模型，复杂任务用强模型 |

### 四种状态设计

- `DONE` → 进入审查
- `DONE_WITH_CONCERNS` → 读取顾虑后决定
- `NEEDS_CONTEXT` → 补充上下文后重新派发
- `BLOCKED` → 升级模型/拆分任务/人工介入

---

## 三、两阶段审查设计逻辑

### 顺序不可逆的含义

```
Implementer 完成
      │
      ▼
┌─────────────────┐
│ 1. Spec Review  │  ◄── 必须先通过
│   (规格合规)     │
└────────┬────────┘
         │ ✅ 通过后
         ▼
┌─────────────────┐
│ 2. Code Quality │  ◄── 才能进行
│   (代码质量)     │
└─────────────────┘
```

**"顺序不可逆"** 指的是：
- 必须先做 Spec Review，通过后才能做 Code Quality Review
- 不能跳过第一阶段，也不能颠倒顺序

### 为什么这样设计？

**核心逻辑：先问"做对了没"，再问"做好了没"**

| 阶段 | 问的问题 | 类比 |
|------|----------|------|
| Spec Review | 做的东西对不对？ | 客户验收：你做的是我要的吗？ |
| Code Quality | 做的方式好不好？ | 技术审查：代码质量怎么样？ |

### 错误顺序的后果

```
❌ 错误顺序：先审代码质量

Code Reviewer: "代码写得很漂亮！变量命名好，测试覆盖率高！✅"
Spec Reviewer: "但是...这根本不是我们要的功能 ❌"

结果：浪费了 Code Review 的时间，代码要重写
```

```
✅ 正确顺序：先审规格合规

Spec Reviewer: "缺少进度报告功能，多了一个没要求的 --json 参数 ❌"
Implementer: 修复后重新提交
Spec Reviewer: "现在功能对了 ✅"
Code Reviewer: "代码质量检查..."（现在审查的是正确的代码）
```

### 设计原理总结

| 原则 | 解释 |
|------|------|
| **避免无效工作** | 如果功能都做错了，审查代码质量毫无意义 |
| **成本最小化** | Spec Review 发现问题比 Code Review 后发现便宜 |
| **关注点分离** | 每个审查者只关心一件事，不混淆 |
| **快速反馈** | 先过最可能失败的检查点 |

---

## 四、子代理上下文精确构造策略

### 核心原则

> "You delegate tasks to specialized agents with **isolated context**. By **precisely crafting their instructions and context**, you ensure they stay focused and succeed. They should **never inherit your session's context or history** — you construct exactly what they need."

```
Controller 会话（你）
┌────────────────────────────────────┐
│ 完整历史：                          │
│ - 与用户的所有对话                  │
│ - 读过的所有文件                    │
│ - 之前的设计讨论                    │
│ - 之前任务的实现细节                │
│ - 各种探索和失败尝试                │
└────────────────────────────────────┘
          │
          │ ❌ 不是直接传递
          │ ✅ 而是精确提取
          ▼
┌────────────────────────────────────┐
│ 子代理收到的（精确构造）：           │
│ - 任务完整文本                      │
│ - 必要的场景上下文                  │
│ - 工作目录                          │
│ - 仅此而已                          │
└────────────────────────────────────┘
```

### 为什么不继承完整上下文？

| 问题 | 后果 |
|------|------|
| **上下文污染** | 子代理被无关信息干扰，做出错误决策 |
| **注意力分散** | 在噪音中找不到真正重要的信息 |
| **旧信息误导** | 之前的讨论可能已过时或被推翻 |
| **成本浪费** | 传递大量无用 token |
| **跨任务干扰** | 任务 1 的实现细节影响任务 2 的判断 |

### 上下文构造的三个组成部分

```markdown
## 1. Task Description（任务描述）
[FULL TEXT of task from plan - paste it here, don't make subagent read file]
                                 ↑
                    关键：直接粘贴，不让子代理自己读

## 2. Context（场景上下文）  
[Scene-setting: where this fits, dependencies, architectural context]
                 ↑
    回答：这个任务在整体中的位置是什么？

## 3. Working Directory（工作目录）
Work from: [directory]
```

### 构造策略详解

#### 任务描述：直接粘贴全文

```
❌ 错误做法：
"请阅读 docs/plans/feature.md 中的 Task 3 并实现"

问题：
- 子代理需要额外读文件（浪费时间和 token）
- 可能读错位置或理解偏差
- 增加失败点
```

```
✅ 正确做法：
"Task 3: 实现用户认证中间件

要求：
1. 创建 middleware/auth.ts
2. 验证 JWT token
3. 从 token 提取 userId 并注入 request
4. 无效 token 返回 401

验收标准：
- 有效 token：请求继续，req.userId 可用
- 无效/过期 token：返回 401
- 无 token：返回 401"

好处：
- 子代理立即开始工作
- 没有歧义
- Controller 控制信息源
```

#### 场景上下文：精确定位

```markdown
## Context

这是用户认证系统的第 3 个任务。

前置任务已完成：
- Task 1: 已有 User 模型 (models/user.ts)
- Task 2: 已有 JWT 工具函数 (utils/jwt.ts)，提供 verifyToken()

你的中间件将被用于：
- routes/api/profile.ts（下一个任务会实现）

架构约定：
- 所有中间件放在 middleware/ 目录
- 使用项目现有的 Express 风格
```

**注意：只提供相关信息，不提供：**
- ❌ 整个项目的历史
- ❌ 用户为什么要做这个功能
- ❌ 之前讨论过的被否定的方案
- ❌ 其他不相关模块的细节

#### 信息边界控制

```
Controller 知道的                    子代理需要知道的
─────────────────────────────────────────────────────
用户最初想做社交平台        ──►    （不需要）
设计讨论了3种认证方案       ──►    （不需要）
最终选择了 JWT             ──►    使用 JWT
JWT 库选择了 jose          ──►    utils/jwt.ts 有 verifyToken()
Task 1-2 的实现细节        ──►    models/user.ts 和 utils/jwt.ts 存在
Task 4-5 的计划            ──►    （不需要）
```

### 不同角色的上下文差异

| 角色 | 需要的上下文 |
|------|--------------|
| **Implementer** | 任务全文 + 依赖关系 + 架构约定 + 工作目录 |
| **Spec Reviewer** | 任务要求 + Implementer 的报告 + **实际代码**（必须读） |
| **Code Reviewer** | 实现摘要 + BASE_SHA/HEAD_SHA（diff 范围） |

### 设计哲学总结

```
┌─────────────────────────────────────────────────────────┐
│              Controller 是信息策展人                     │
│                                                         │
│  • 读取全局计划，提取单任务                              │
│  • 了解所有上下文，筛选相关部分                          │
│  • 知道前后依赖，只传递必要信息                          │
│  • 保持自己的上下文用于协调                              │
│                                                         │
│  目标：让子代理拥有"刚好够用"的信息                      │
│        不多（避免干扰）也不少（避免困惑）                │
└─────────────────────────────────────────────────────────┘
```

---

## 五、什么任务需要独立子代理运行？

### 决策流程

```
有实现计划吗？
    │
    ├─► 没有 ──► 先用 brainstorming 生成设计和计划
    │
    └─► 有
         │
         ▼
    任务大多独立吗？
         │
         ├─► 否（紧耦合）──► 手动执行或重新拆分
         │
         └─► 是
              │
              ▼
    要在当前会话执行吗？
              │
              ├─► 是 ──► subagent-driven-development（子代理）
              │
              └─► 否 ──► executing-plans（另开会话）
```

### 适合子代理的任务特征

| 特征 | 说明 |
|------|------|
| **独立性** | 任务之间不需要紧密协调 |
| **明确边界** | 清楚的输入/输出/验收标准 |
| **可验证** | 完成后能明确判断对错 |
| **适当粒度** | 2-5 分钟可完成（来自 writing-plans） |

### 例子对比

```
✅ 适合子代理：

Task 1: 创建 User 模型
Task 2: 创建 JWT 工具函数  
Task 3: 创建认证中间件
Task 4: 创建登录接口
Task 5: 创建注册接口

特点：每个任务产出独立文件，接口清晰
```

```
❌ 不适合子代理（紧耦合）：

"重构整个认证系统，需要同时修改：
 - 数据库 schema
 - 所有 API 接口
 - 前端状态管理
 - 测试用例"

特点：改一处会影响其他处，需要全局视野
```

### 模型选择策略（成本优化）

```
简单机械任务（1-2 文件，明确规格）──► 便宜快速模型
    例：创建单个工具函数、添加简单接口

集成判断任务（多文件协调）──► 标准模型
    例：跨模块联调、模式匹配

架构设计任务 ──► 最强模型
    例：设计决策、全局审查
```

---

## 六、审查循环流程

### 每任务完整流程

**是的，每个子任务都要走完整的审查循环。**

```
Plan: 5 个任务
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Task 1 ──► Implement ──► Spec Review ──► Code Review ──► ✅ Complete
                              │               │
                              └─── 修复循环 ───┘

Task 2 ──► Implement ──► Spec Review ──► Code Review ──► ✅ Complete
                              │               │
                              └─── 修复循环 ───┘

Task 3 ──► Implement ──► Spec Review ──► Code Review ──► ✅ Complete
                              │               │
                              └─── 修复循环 ───┘

Task 4 ──► Implement ──► Spec Review ──► Code Review ──► ✅ Complete
                              │               │
                              └─── 修复循环 ───┘

Task 5 ──► Implement ──► Spec Review ──► Code Review ──► ✅ Complete
                              │               │
                              └─── 修复循环 ───┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

所有任务完成后 ──► Final Code Review（整体审查）──► 完成
```

### SKILL.md 中的明确规定

```markdown
Red Flags - Never:

❌ Skip reviews (spec compliance OR code quality)
   不跳过任何审查

❌ Move to next task while either review has open issues
   任一审查有未解决问题时不进入下个任务

❌ Start code quality review before spec compliance is ✅
   规格审查没过不开始代码质量审查
```

### 为什么每个任务都要？

| 原因 | 解释 |
|------|------|
| **问题早发现** | Task 1 的问题在 Task 1 就修，不累积到最后 |
| **依赖安全** | Task 2 可能依赖 Task 1，必须确保 Task 1 正确 |
| **上下文新鲜** | Implementer 刚写完，修复成本最低 |
| **防止雪崩** | 错误不会传播到后续任务 |

### 成本考量

```
每个任务的子代理调用：
├── 1x Implementer
├── 1x Spec Reviewer（可能多轮）
└── 1x Code Reviewer（可能多轮）

5 个任务 = 最少 15 次子代理调用
         + 修复循环的额外调用
         + 1 次最终整体审查
```

**设计理念：**

> "catches issues early (cheaper than debugging later)"
> 
> 早抓问题（比后期调试便宜）

### 最终审查的作用

最后还有一次**整体代码审查**，检查：
- 任务之间的集成是否正确
- 整体架构是否一致
- 有无遗漏的边界情况

```
所有任务完成
      │
      ▼
Final Code Reviewer（审查全部改动）
      │
      ▼
finishing-a-development-branch（合并/PR）
```

---

## 七、两者如何协作

```
brainstorming ──► using-git-worktrees ──► writing-plans ──► subagent-driven-development
     │                    │                     │                      │
  生成规格            创建隔离分支          生成任务计划           在隔离分支中执行
                                                                        │
                                                              finishing-a-development-branch
```

### 设计原则的一致性

1. **隔离性**：Worktree 隔离文件系统，子代理隔离上下文
2. **验证优先**：Worktree 验证基线测试，子代理有两阶段审查
3. **不假设**：目录位置要确认，任务完成也要审查确认

---

## 八、核心设计哲学

- **Test-First**：永远先写测试
- **Evidence over Claims**：验证后再宣布成功
- **YAGNI**：不做不需要的功能
- **Systematic over Ad-hoc**：流程优于猜测
