# Agent Skills（智能体技能）

![Agent Skills 思维导图：价值、概念、渐进式披露机制与适用场景](AgentSkills/agent-skills-mindmap.png)

- **定义**：将 Agent 能力模块化的“技能包”或“插件”，使 Agent 能力可标准化、复用和组合。
- **组成**：包含名称、描述、输入/输出格式、示例和依赖的结构化定义。
- **价值**：
    - 让通用 Agent 快速获得专业领域能力，形成垂直 Agent。
    - 通过渐进式加载机制、脚本资源调用减少 Token 消耗。
- **影响**：
    - 可作为企业资产，让业务经验第一次可以被复用。
    - 非技术人员也可以沉淀资产 SOP。
    - 技能商店兴起：通用 Skill + 私有 Skill。
- **适用场景**：适合处理可复用的、可移植的、流程明确、边界清晰的任务。
- **类比**：把 Agent 比作手机系统，Skill 是未来的 App。

![通用 Agent 加载专业知识、工具能力、特定任务三类 Skills 扩展包后成为垂直 Agent](AgentSkills/vertical-agent-extensions.png)

## 概念对比

- **与提示词的区别**：跨平台复用组合、一致性/确定性更强、减少 Token 消耗、工程化。
- **与 MCP 的区别**：
    - MCP 负责连接外部或本地工具，包括外部服务器或本地函数。
    - Skill 打包完整任务的方法论，大部分是 Prompt/Agent，加资源、部分代码。
- **与 Workflow 的区别**：Workflow/传统程序需要预设并处理所有情况，Skill 提供知识与方法论，加简单的执行脚本。
- **与 Slash Command 的区别**：Command 被用户显式调用，Skill 被 Agent 自动匹配加载。

## Skill 结构

类似于给新同事的交接文档，让其能快速上手。

- 任务的执行 SOP 与必要背景知识（这件事大致怎么做）。
- 工具的使用说明（用什么软件、怎么操作）。
- 要用到的模板、素材（历史案例、格式规范）。
- 可能遇到的问题、规范、解决方案（细节指引补充）。

```text
my-skill/
├── SKILL.md              # 必需：元数据（触发条件，固定的yaml格式，包含name、description）+任务流程、执行指令
├── reference.md          # 可选：参考文档，技术规范、API文档、专业指南...
├── examples.md           # 可选：使用示例
├── scripts/
│   └── helper.py         # 可选：可执行脚本
└── assets/               # 可选：素材资源，模版、图片等
    └── template.txt
```

```markdown
---
name: code-review
description: >
  Review code for bugs, security issues, and style violations.
  Use when asked to review code, check for bugs, or audit PRs.
---

# Code Review Skill

## Instructions

When reviewing code, follow these steps:

1. First check for security vulnerabilities...
2. Then check for performance issues...
3. Finally check for code style...
```

## Skill 渐进式加载

脚本只需要执行，不需要读取，节省 Token。

元数据 → 使用说明 → 资源

![Skill 渐进式加载示意图：元数据、核心指令、支持文件三层按需加载](AgentSkills/skill-progressive-loading.png)

## 使用技巧

- **从成熟项目中提取 Skill**：帮我把这个开源工具 [yt-dlp](https://github.com/yt-dlp/yt-dlp) 打包成一个 Skill，只要我后续给出视频链接，就可以帮我下载视频。
- **多 Skill 联用形成完整的工作流**：明确各个 Skill Agent 的职责、输入输出。例如：产品经理、需求分析师、系统架构师、设计师、工程师。

## 进阶

### 安全隐患

1. 引入 Skills 时，排查风险，依赖库、外部资源引用。
2. 权限策略（部门、角色、环境、指令白名单）。
3. 审计：调用日志、告警规则、可追溯可归因。

## 网站

- [官方 Skill](https://github.com/anthropics/skills/tree/main)
- [Agent Skills 官方网站](https://agentskills.io/home)
- [Skill 推荐](https://github.com/ComposioHQ/awesome-claude-skills/tree/master)
- [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main)
- [软件开发工作流技能](https://github.com/obra/superpowers)
- [skillsmp.com](https://skillsmp.com/)
- [skills.sh](https://skills.sh/)

## 实现技巧

### 梳理场景与实现范围

- 理解并梳理业务场景、流程、输入输出。
- 分析是否有不合理或存在更简单的方式，考虑各种边界条件、数据校验方式。
- 确定实现方案：哪些能用 AI，哪些用脚本，哪些规则流程需要优化。

### 需求相对模糊：讨论并梳理

1. 先搭框架，提供背景、目标、行动、示例等（参考提示词）。
2. 让 AI 帮忙进行需求分析、整理流程，“如果有不清楚的请向我提问”。
3. 先搭建一套基本的工作流，创建技能，校验最后输出结果，不断调试修改，完善流程。

- 优点：模型能更好地理解前后文意图，尤其是前后相关时。
- 缺点：调试过程较长，一次性可能发现多个问题，一个环节出问题可能会全部推倒重来。

### 已有明确操作流程：执行后让 AI 总结

1. 按步骤一步步提需求。
2. 检查 AI 结果，向 AI 报错，调试修改，有不对的及时回退。
3. 最后让 AI 总结过程，合成一个完整的工作流，转化为技能。

### 已明确输入输出：拆分步骤、单步验证

1. 收集数据
2. 对比上期结论
3. 更新最新订单信息
4. 7 天内齐套默认分配
5. 拆分表格
6. 校验物料是否超分
7. 合并表格
8. 每一步都有充分的说明和验证，最后有必要还可以让 AI 合成一个工作流。

- 缺点：考验人的分析能力、合理的拆分颗粒度（结合步骤是否连贯、AI 上下文长度、可复用粒度等），以及识别边界。
- 优点：每个技能可组合复用、单步执行和检查。
