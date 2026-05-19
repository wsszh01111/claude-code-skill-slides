---
theme: seriph
title: 揭开 Skill 面纱 — Claude Code 中 Skill 实现机制简析
info: |
  ## Claude Code Skill 机制深度解析
  三层架构 + 整体流程 + 调试方法
class: text-center
transition: fade
duration: 45min
background: https://cover.sli.dev
lineNumbers: true
---

# 揭开 Skill 面纱

## Claude Code 中 Skill 实现机制简析
<div class="abs-br m-6 flex gap-2">
  <span class="text-sm opacity-50">孙自浩 2026.05</span>
</div>

---
layout: default
---

# 0.1 前言

<v-clicks depth=2>

- 将以 **三层架构** 作为基本框架对源码进行分析，针对具体源码，使用【步骤拆分->步骤调用链路->具体步骤源码】的流程进行理解
  - Skill 数据与加载 - Skill 数据是如何被加载的？
  - Skill 信息组装 - Skill 信息是如何被组装进上下文并发送给模型的？
  - Skill 的使用 - Skill 是如何被使用的？
- 使用 [claude-code-best](https://github.com/claude-code-best/claude-code) 项目配合调试断点和 [claude-tap](https://github.com/liaohch3/claude-tap/blob/main/README_zh.md) 瞅瞅实际运行行为与运行产物
- 叠个甲，Claude Code 是个复杂系统，对我的表达能力也是个挑战，我尽量讲，希望大家都有收获
  - 建议：忽略代码细节，把握整体脉络

</v-clicks>


---
layout: default
---

# 0.2 Claude Code 源码概览

建立对源码的基本认知

<v-clicks>

- 泄露代码并不完整，[claude-code-best](https://github.com/claude-code-best/claude-code) 项目对泄露源码进行了补全。源码中利用[bun feature tag](https://bun.com/docs/bundler#features)和[DCE](https://baike.baidu.com/item/DCE/3441594)作为特性开关

```ts {hide|3,13|3-7|8-10|all}{at:1}
// Dead code elimination: conditional imports for feature-gated modules
/* eslint-disable @typescript-eslint/no-require-imports */
const getCachedMCConfigForFRC = feature('CACHED_MICROCOMPACT')
  ? (
      require('../services/compact/cachedMCConfig.js') as typeof import('../services/compact/cachedMCConfig.js')
    ).getCachedMCConfig
  : null
// 编译时经过 feature tag 替换后： const getCachedMCConfigForFRC = false ? require... : null
// 经过 DCE 之后：const getCachedMCConfigForFRC = null
// 清除了部分特性功能源码文件的引用（没有 require ） -> 有些文件没有进入后续构建流程 -> sourcemap 中没有相关信息

function getFunctionResultClearingSection(model: string): string | null {
  if (!feature('CACHED_MICROCOMPACT') || !getCachedMCConfigForFRC) {
    return null
  }
  // ...
}
```
</v-clicks>
<v-clicks at="5">

- 使用 [lodash memorize](https://www.lodashjs.com/docs/lodash.memoize) 对昂贵操作进行了缓存

- 借用下腾讯技术工程的公众号文章看看概览： https://mp.weixin.qq.com/s/MKWckXraK1irNvMgCIJXZw
</v-clicks>


---
layout: default
---

# 1. 三层架构总览

用三层架构来辅助理解 skill 完整生命周期：

<div class='text-center'>

```mermaid {scale: 0.5, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph L1["Skill 数据与加载 - Skill 数据是如何被加载的？（加载）"]
        direction TB
        A1[".claude/skills/skill-name/SKILL.md 文件"] --> B1["加载文件系统中不同层级的 SKILL.md 及其引用文件"]
        A2["其他几种 skill 来源"] --> B2["不同加载流程，加载不同来源 skill"]
        B1 -- 汇总 --> C["所有 skill"]
        B2 -- 汇总 --> C
        P["其他命令..."]
        C -- 汇总 --> M["所有命令 （ /xxx ）"]
        P -- 汇总 --> M
    end

    subgraph L2["Skill 信息组装 - Skill 信息是如何被组装进上下文并发送给模型的？（教模型怎么用）"]
        direction TB
        N["所有命令 （ /xxx ）"] -- 筛选 --> D
        D["模型可用的 skill"]
        E["组装系统提示词时<br/>注入 Skill 使用指导"]
        F["组装用户上下文时<br/>注入可用 Skill 列表<br/>"]
        G["通过 API 参数发送给模型"]
        D --> E
        D --> F
        E -- 系统提示词 --> G
        F -- 用户上下文 --> G
    end

    subgraph L3["Skill 的使用 - Skill 是如何被使用的？（实际使用）"]
        direction TB
        I["用户调用 skill <br>/skill-name"]
        J["模型通过 Skill 工具调用 skill <br>Skill({ skill: 'review-pr', 'args'})"]
        K["展开 Skill 具体内容<br/>追加到对话消息中"]
        L["通过 API 参数发送给模型"]
        I --> K
        J --> K
        K --> L
    end

    L1 --> L2 --> L3
```

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
我们先从最底层的 skill 来源开始，看看除了我们平常常见的 skill 形式，还有哪些 skill
</div>

---
layout: default
---

# 2.1 多种 Skill 来源

<div class="grid grid-cols-2 gap-2 mt-6">

<v-clicks>

- **文件系统中的 Skill** — 最常见 `.claude/skills/*`
- **Bundled Skill** — 硬编码在源码中的内置 Skill
- **插件中的 Skill** — 插件 `skills/` 目录下的 SKILL.md
- **内置插件中的 Skill** 
- **MCP 定义返回 Skill**

</v-clicks>

<v-switch at=0>

<template #1>

```markdown
---
name: review-pr
description: 审查 GitHub Pull Request
when_to_use: 当用户要求审查 PR 或检查代码变更时
allowed-tools: [Bash, Read, Grep]
context: fork
paths:
  - src/**/*.ts
---

# PR Review 指南

请按以下步骤审查 Pull Request：

1. 用 `gh pr view` 查看 PR 详情
2. 用 `gh pr diff` 查看代码变更
3. 检查：代码逻辑、安全漏洞、测试覆盖
4. 输出审查报告
```

</template>

<template #2>

https://code.claude.com/docs/zh-CN/skills#%E6%8D%86%E7%BB%91-skills

```typescript
// src/skills/bundled/loop.ts:74-91
registerBundledSkill({
  name: 'loop',
  description: 'Run a prompt or slash command on a recurring interval...',
  argumentHint: '[interval] <prompt>',
  userInvocable: true,
  isEnabled: isKairosCronEnabled,
  async getPromptForCommand(args) {
    const trimmed = args.trim()
    if (!trimmed) {
      return [{ type: 'text', text: USAGE_MESSAGE }]
    }
    return [{ type: 'text', text: buildPrompt(trimmed) }]
  },
})
```

</template>

<template #3>

```
/skills

🔒 on         chrome-devtools-mcp:a11y-debugging · plugin · ~62 tok · locked by plugin
🔒 on         chrome-devtools-mcp:chrome-devtools · plugin · ~78 tok · locked by plugin
🔒 on         chrome-devtools-mcp:chrome-devtools-cli · plugin · ~44 tok · locked by plugin
🔒 on         chrome-devtools-mcp:debug-optimize-lcp · plugin · ~120 tok · locked by plugin
🔒 on         andrej-karpathy-skills:karpathy-guidelines · plugin · ~66 tok · locked by plugin
🔒 on         chrome-devtools-mcp:memory-leak-debugging · plugin · ~63 tok · locked by plugin
🔒 on         chrome-devtools-mcp:troubleshooting · plugin · ~59 tok · locked by plugin
```

</template>

<template #4>

```ts
//  src/types/plugin.ts:26
export interface BuiltinPluginDefinition {
  skills?: BundledSkillDefinition[]  // ← 插件可以声明 skill
  ...
}
```

</template>

<template #5>

```
MCP 服务器通过暴露 skill:// URI 前缀的 resource 来定义 skill。整个流程在 src/skills/mcpSkills.ts 中实现：

连接 MCP 服务器后，调用 resources/list 获取所有资源
过滤出 URI 以 skill:// 开头的资源
逐个调用 resources/read 读取内容（Markdown + frontmatter）
```

</template>

</v-switch>


</div>

<div v-click class="mt-8 py-4 px-8 bg-gray-100 rounded text-sm">

多种来源就意味着多种加载方式，本次我们主要关心最常见的文件系统中的 skill 是如何被加载的。
<br>
在此之前，我们先看一下 Claude Code 内部 skill 的数据结构是怎么样的

</div>



---
layout: default
---

# 2.2 Skill 的统一类型：CommandBase & PromptCommand

殊途同归。在 Claude code 内部， skill 被收敛为 `Command` 类型。具体来说，不同来源的 skill，最终都会被加载成 `CommandBase & PromptCommand` 类型的数据

<div class="grid grid-cols-3 gap-4 mt-6">

<div class="col-span-2">

```typescript {hide|all|1-3|5-17|14-17|20-52|all}{maxHeight:'330px'}
// 所有以 / 开头的指令类型，用交叉类型和联合类型进行组装 src/types/command.ts:217
export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand)

// src/types/command.ts:25
type PromptCommand = {
  type: 'prompt'
  name: string                       // Skill 名称
  description: string                // 简短描述
  whenToUse?: string                 // 告诉模型"什么情况下应该用这个 Skill"
  allowedTools?: string[]            // 工具白名单，Skill 执行期间额外放行
  context?: 'inline' | 'fork'        // inline 直接展开 / fork 隔离子 Agent 执行
  paths?: string[]                   // glob 模式，声明"我对哪些文件感兴趣"（条件化 Skill）
  getPromptForCommand(               // 返回 Skill 的"主体"
    args: string,                    //   文件系统 Skill → SKILL.md 中的文件内容
    ctx: ToolUseContext              //   Bundled Skill → 代码函数动态生成
  ): Promise<ContentBlockParam[]>    //   ...
}

// src/types/command.ts:175
// 瞅一眼就行
export type CommandBase = {
  availability?: CommandAvailability[]
  bridgeSafe?: boolean
  getBridgeInvocationError?: (args: string) => string | undefined
  description: string
  hasUserSpecifiedDescription?: boolean
  /** Defaults to true. Only set when the command has conditional enablement (feature flags, env checks, etc). */
  isEnabled?: () => boolean
  /** Defaults to false. Only set when the command should be hidden from typeahead/help. */
  isHidden?: boolean
  name: string
  aliases?: string[]
  isMcp?: boolean
  argumentHint?: string // Hint text for command arguments (displayed in gray after command)
  whenToUse?: string // From the "Skill" spec. Detailed usage scenarios for when to use this command
  version?: string // Version of the command/skill
  disableModelInvocation?: boolean // Whether to disable this command from being invoked by models
  userInvocable?: boolean // Whether users can invoke this skill by typing /skill-name
  loadedFrom?:
    | 'commands_DEPRECATED'
    | 'skills'
    | 'plugin'
    | 'managed'
    | 'bundled'
    | 'mcp' // Where the command was loaded from
  kind?: 'workflow' // Distinguishes workflow-backed commands (badged in autocomplete)
  immediate?: boolean // If true, command executes immediately without waiting for a stop point (bypasses queue)
  isSensitive?: boolean // If true, args are redacted from the conversation history
  /** Defaults to `name`. Only override when the displayed name differs (e.g. plugin prefix stripping). */
  userFacingName?: () => string
}

```

</div>

<div class="col-span-1" v-click="1">

```markdown
---
name: review-pr
description: 审查 GitHub PR
when_to_use: 审查 PR 时
allowed-tools: [Bash, Read]
context: fork
paths:
  - src/**/*.ts
---

# PR Review

1. gh pr view
2. gh pr diff
3. 检查逻辑/安全/测试
4. 输出审查报告
```

</div>

</div>

<div v-click class="py-4 px-8 bg-gray-100 rounded text-sm">
接下来，我们正式看看文件系统中的 skill 是如何被加载的
</div>


---
layout: default
---

# 2.3.1 铺垫：磁盘上的 Skill 文件如何变成内存中的数据？

之前我们了解了有不同来源的 skill 以及 skill 统一的类型定义。 文件系统中 skill 的加载，大致可以分成三个步骤


<div class="grid grid-cols-3 gap-4 mt-12 text-center">

<div v-click>
<div class="text-3xl mb-4">① 定位</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

确定要扫描哪些目录：托管策略目录、用户目录、项目目录、额外指定目录（ https://code.claude.com/docs/zh-CN/skills#%E6%9D%A5%E8%87%AA%E5%85%B6%E4%BB%96%E7%9B%AE%E5%BD%95%E7%9A%84-skills ）、旧版兼容目录（ https://code.claude.com/docs/zh-CN/skills ）

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">② 读取</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

获取要扫描的目录后，并行遍历每个目录，找到 `SKILL.md` 文件，解析 YAML frontmatter 提取 name、description、paths 等元信息，和正文一起构建为`Command(CommandBase & PromptCommand)`数据

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">③ 整理</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

整理数据
- 按物理路径去重（同一文件不重复加载）
- 分离"条件 Skill"（定义了 paths ），只返回无条件部分

</div>
</div>

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
本质就是个加载文件，解析文件内容并进行后续处理的过程。整个过程核心入口是 getSkillDirCommands 函数
</div>

---
layout: default
---

# 2.3.2 getSkillDirCommands 调用链路

在看具体源码前，先看看 getSkillDirCommands 的调用链路辅助理解

``` {hide|1|3-6|8-11|13-16|all}
getSkillDirCommands(cwd):Promise<Command[]> ← src/skills/loadSkillsDir.ts:630
  │
  ├── 确定 5 个扫描目录                                    ───────── ▶ ① 定位
  │     userSkillsDir / managedSkillsDir / projectSkillsDirs
  │     additionalDirs / legacyCommandsDir
  │
  ├── 前置检查（--bare 跳过 / skills 锁定 / setting source 过滤）
  │
  ├── Promise.all 并行遍历每个目录                          ───────── ▶ ② 读取
  │     每个目录：readdir → 读 SKILL.md → parseFrontmatter()
  │     → createSkillCommand() → Command
  │
  ├── realpath 去重（同一物理文件只保留首次出现）            ───────── ▶ ③ 整理
  │
  ├── 分类：有 paths 字段且未激活 → conditionalSkills Map
  │         无 paths 或已激活 → 无条件 Skill
  │
  └── 返回 Command[]（仅无条件 Skill）
```

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
接下来，我们实际看一下 getSkillDirCommands 源码
</div>

---
layout: default
---

# 2.3.3 getSkillDirCommands 源码

`src/skills/loadSkillsDir.ts:630` — memoize 包裹，磁盘加载对于大型 cli 应用是昂贵的

```typescript {hide|1-3|4-8|22-36|38-54|all}{maxHeight:'360px'}
// src/skills/loadSkillsDir.ts:630
export const getSkillDirCommands = memoize(
  async (cwd: string): Promise<Command[]> => {
    // ① 定位。确定各加载目录 
    const userSkillsDir = join(getClaudeConfigHomeDir(), 'skills')
    const managedSkillsDir = join(getManagedFilePath(), '.claude', 'skills')
    const projectSkillsDirs = getProjectDirsUpToHome('skills', cwd) // current working directory
    const additionalDirs = getAdditionalDirectoriesForClaudeMd()

    // 最小启动模式 --bare 模式 + 权限检查
    if (isBareMode()) {
      // 只从 --add-dir 加载，跳过自动发现
      if (additionalDirs.length === 0 || !projectSettingsEnabled) return []
      const additionalSkillsNested = await Promise.all(
        additionalDirs.map(dir =>
          loadSkillsFromSkillsDir(join(dir, '.claude', 'skills'), 'projectSettings'),
        ),
      )
      return additionalSkillsNested.flat().map(s => s.skill)
    }

    // ② 读取。并行加载 5 个目录 ★ 核心
    const [managedSkills, userSkills, projectSkillsNested,
           additionalSkillsNested, legacyCommands] = await Promise.all([
      isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_POLICY_SKILLS)
        ? [] : loadSkillsFromSkillsDir(managedSkillsDir, 'policySettings'),
      isSettingSourceEnabled('userSettings') && !skillsLocked
        ? loadSkillsFromSkillsDir(userSkillsDir, 'userSettings') : [],
      projectSettingsEnabled
        ? Promise.all(projectSkillsDirs.map(dir =>
            loadSkillsFromSkillsDir(dir, 'projectSettings'))) : [],
      projectSettingsEnabled
        ? Promise.all(additionalDirs.map(dir =>
            loadSkillsFromSkillsDir(join(dir, '.claude', 'skills'), 'projectSettings'))) : [],
      skillsLocked ? [] : loadSkillsFromCommandsDir(cwd),
    ])

    // ③ 整理。合并 + realpath 去重
    const allSkillsWithPaths = [
      ...managedSkills, ...userSkills,
      ...projectSkillsNested.flat(), ...additionalSkillsNested.flat(),
      ...legacyCommands,
    ]
    // 去重：同一物理文件只保留首次出现的
    // ...

    // ③ 分离无条件 vs 条件 Skill
    for (const skill of deduplicatedSkills) {
      if (skill.paths?.length > 0 && !activatedConditionalSkillNames.has(skill.name)) {
        conditionalSkills.set(skill.name, skill)  // ← 条件 Skill 存起来
      } else {
        unconditionalSkills.push(skill)            // ← 无条件直接返回
      }
    }
    return unconditionalSkills
  },
)
```

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
通过 getSkillDirCommands 获取了文件系统中的 skill 之后，将与其他来源的 skill 一起汇入到所有命令中。我们先调试 getSkillDirCommands 源码看一下，然后大致了解一下汇入过程是怎么样。
</div>


---
layout: default
---

# 2.4.1 铺垫：所有 Skill 如何汇入统一的 Command 列表？

文件系统 Skill 加载完成后，还需与其他来源的 Skill 合并汇总成 Command 列表。上层通过三层封装完成这一工作：

<div class="grid grid-cols-3 gap-4 mt-12 text-center">

<div v-click>
<div class="text-3xl mb-4">① 加载 Skill</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

**加载多来源 Skill**。从文件系统( `getSkillDirCommands` )、插件、内置等所有 Skill 来源收集 Skill，具体实现在 `getSkills`

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">② 加载 Command</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

**加载多来源 Command**。同时从 Skill 系统( `getSkills` )等拉取所有类型的 Command，排序合并成 Command列表，具体实现在 `loadAllCommands`

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">③ Command获取入口</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

**所有 Command 查询的统一入口**。触发全量 Command 的加载（ `loadAllCommands` ），筛选，去重后输出最终结果，具体实现在 getCommands

</div>
</div>

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
在了解了大致过程之后，我们看一下代码的调用链路。getSkillDirCommands -> getSkills -> loadAllCommands -> getCommands
</div>

---
layout: default
---

# 2.4.2 所有 Command 汇总链路

`getCommands` -> `loadAllCommands` -> `getSkillDirCommands` 逐层调用

``` {hide|all|7|6-10|5-12|3-14|18|all}
getCommands(cwd):Promise<Command[]>          ← src/commands.ts:533 ───────── ▶ ③ Command获取入口
  │                                                         
  ├── loadAllCommands(cwd)                  ← :505 (memoize) ───────── ▶ ② 加载全量 Command
  │     │
  │     ├── Promise.all 并行调用                            
  │     │     ├── getSkills(cwd)            ← :413  ───────── ▶ ① 加载 Skill
  │     │     │     ├── getSkillDirCommands(cwd)  ← loadSkillsDir.ts:630 ★
  │     │     │     ├── getPluginSkills()                  // 加载第三方插件 skill
  │     │     │     ├── getBundledSkills()                 // 加载内置 skill
  │     │     │     └── getBuiltinPluginSkillCommands()    // 加载内置插件 skill
  │     │     ├── getPluginCommands()                      // 加载插件命令
  │     │     └── getWorkflowCommands(cwd)                 // 加载工作流命令，由 feature('WORKFLOW_SCRIPTS') 控制
  │     │
  │     └── 按优先级合并为统一列表（bundled > builtin-plugin > skills > ...）
  │
  ├── meetsAvailabilityRequirement()        ← 过滤 disabled        
  ├── isCommandEnabled()                    ← 过滤 disabled
  ├── getDynamicSkills()                    ← 实时变更检测 Skill https://code.claude.com/docs/zh-CN/skills#%E5%AE%9E%E6%97%B6%E5%8F%98%E6%9B%B4%E6%A3%80%E6%B5%8B
  │
  └── 返回 Command[]
```
<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
接下来我们调试代码，看一下整体调用链路，然后再进行总结回顾
</div>


---
layout: default
hide: true
---

# 2.4.3 源码：getCommands / loadAllCommands / getSkills

三个关键函数，逐层下钻到 `getSkillDirCommands`

<div class="text-xs">

<div v-click="1">

**src/commands.ts:533 — getCommands** 统一入口，merge + filter

```typescript {maxHeight:'180px'}
// src/commands.ts:533
export async function getCommands(cwd: string): Promise<Command[]> {
  const allCommands = await loadAllCommands(cwd)     // ← :505 memoize

  const dynamicSkills = getDynamicSkills()            // 文件操作期间发现的 Skill

  const baseCommands = allCommands.filter(            // 两层过滤
    _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
  )

  if (dynamicSkills.length === 0) return baseCommands

  // 去重 dynamicSkills，插入到 plugin skills 之后、built-in commands 之前
  const baseCommandNames = new Set(baseCommands.map(c => c.name))
  const uniqueDynamicSkills = dynamicSkills.filter(
    s => !baseCommandNames.has(s.name)
      && meetsAvailabilityRequirement(s) && isCommandEnabled(s),
  )
  return [...baseCommands, ...uniqueDynamicSkills]    // ← 最终返回
}
```

</div>

<div v-click="2" class="mt-4">

**src/commands.ts:505 — loadAllCommands** memoize 缓存层，并行加载各来源

```typescript {maxHeight:'140px'}
// src/commands.ts:505
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [
    { skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills },
    pluginCommands, workflowCommands,
  ] = await Promise.all([
    getSkills(cwd),                                    // ← :413 调用 getSkills
    getPluginCommands(),
    getWorkflowCommands ? getWorkflowCommands(cwd) : Promise.resolve([]),
  ])

  return [                                             // 按优先级合并
    ...bundledSkills,                                   // 1. 编译内置
    ...builtinPluginSkills,                             // 2. 内置插件
    ...skillDirCommands,                                // 3. 文件系统 Skill
    ...(workflowCommands as Command[]),                 // 4. Workflow
    ...(pluginCommands as Command[]),                   // 5. Plugin Commands
    ...pluginSkills,                                    // 6. Plugin Skills
    ...COMMANDS(),                                      // 7. Built-in Commands
  ]
})
```

</div>

<div v-click="3" class="mt-4">

**src/commands.ts:413 — getSkills** 聚合器，错误隔离

```typescript {maxHeight:'180px'}
// src/commands.ts:413
async function getSkills(cwd: string): Promise<{
  skillDirCommands: Command[]; pluginSkills: Command[]
  bundledSkills: Command[]; builtinPluginSkills: Command[]
}> {
  try {
    const [skillDirCommands, pluginSkills] = await Promise.all([
      getSkillDirCommands(cwd).catch(err => {           // ★ 调用到文件系统加载
        logError(toError(err))
        return []                                       // 失败不阻塞，降级为空
      }),
      getPluginSkills().catch(err => {
        logError(toError(err))
        return []
      }),
    ])
    const bundledSkills = getBundledSkills()             // 同步获取
    const builtinPluginSkills = getBuiltinPluginSkillCommands()

    return { skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills }
  } catch (err) {
    logError(toError(err))
    return { skillDirCommands: [], pluginSkills: [],     // 防御性兜底
             bundledSkills: [], builtinPluginSkills: [] }
  }
}
```

</div>

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
在大致了解了 skill 的加载流程之后，接下来我们看看 skill 是如何组装进上下文并发送给模型的
</div>

---
layout: default
---

# 2.5 总结

Skill 数据是如何被加载的？

<div class="grid grid-cols-2 gap-4">

<div>

**架构总览**

```mermaid {scale: 0.57, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph L1["Skill 数据与加载（加载）"]
        direction TB
        A1[".claude/skills/skill-name/SKILL.md 文件"] --> B1["加载文件系统中不同层级的 SKILL.md 及其引用文件"]
        A2["其他几种 skill 来源"] --> B2["不同加载流程，加载不同来源 skill"]
        B1 -- 汇总 --> C["所有 skill"]
        B2 -- 汇总 --> C
        P["其他命令..."]
        C -- 汇总 --> M["所有命令 （ /xxx ）"]
        P -- 汇总 --> M
    end
```

</div>

<div>

**细节展开**

```mermaid {scale: 0.36, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph detail["Skill 数据与加载 — 细节补充"]
        direction TB
        A1d["文件系统 SKILL.md"] --> B1d["getSkillDirCommands()"]
        A2d["Bundled · Plugin · MCP · 内置插件"] --> B2d["getBundledSkills()<br>getPluginSkills()<br>getBuiltinPluginSkillCommands()"]
        B1d --> Cd["getSkills()<br>CommandBase & PromptCommand
        统一类型"]
        B2d --> Cd
        P2d["Plugin / Workflow / Built-in 命令"]
        Cd --> M2d["loadAllCommands() memoize
        7来源按优先级合并"]
        P2d --> M2d
        M2d --> N2d["getCommands()"]
        N2d --> O2d["Command[] 列表"]
    end
```

</div>

</div>

<div class="p-1 bg-gray-100 rounded text-sm">
一句话总结：加载不同来源的 skill 并汇总成 Command 列表。
</div>

---
layout: default
---

# 3. Skill 信息组装 - Skill 是如何被组装进上下文并发送给模型的？

第一层加载 skill 之后通过`getCommands`产出的 `Command[]`列表还是 Claude code 的内部维护的数据，可以想象，需要让模型知道什么是 skill 以及有哪些可用的 skill ，要将这些信息转化成字符串作为上下文的一部分发送给模型。

<div class="grid grid-cols-2 gap-6 mt-2">
<div>
  <v-click>
    什么是 skill ，我们会可能会有这么一个描述：<br>"/skill-name 代表一个 skill ，其中包含可复用的工作流或者特定领域信息，它可能会被用户或模型调用....."
  </v-click>
</div>
<div>
  <v-click>
    有哪些可用 skill ，我们会可能会有这么一个描述：<br>
    "以下是你可以调用的 skill 列表：<br>
    /aaaa : xxxx(/aaaa 的 description)<br>
    /bbbb : xxxx(/bbbb 的 description)"
  </v-click>
</div>

<div class=" text-lg opacity-60">
  <v-click>▼ 这可以看作是一段指导信息，在 CC 中会作为系统提示词的一部分发送给模型</v-click>
</div>
<div class=" text-lg opacity-60">
  <v-click>▼ 这一段可用模型列表，在 CC 中会作为用户上下文信息的一部分发送给模型</v-click>
</div>

<div>
  <v-click>

  **在组装系统提示词时，注入 skill 指导信息**<br>
  静态的，所有用户一样的<br>
  教模型"**怎么用** Skill"

  </v-click>
</div>
<div>
  <v-click>

  **在组装用户上下文信息时，注入可用 skill 列表**<br>
  动态的，每轮增量收集，每个用户/每个会话（因为工作目录不同）都可能不同<br>
  告诉模型"有哪些 Skill 可用"

  </v-click>
</div>
</div>

<div class="mt-6">

</div>

<div v-click class="p-1 bg-gray-100 rounded text-sm">
为了更好的理解 Skill 是如何被组装的，我们先了解一些背景知识
</div>


---
layout: default
---

# 3.1.1 背景知识： Anthropic Claude API

为了更好地理解数据流的最终产物，先看一眼 Claude API 参数格式——不管内部数据流多复杂，最终都会构建成接口入参结构发送给模型。 https://platform.claude.com/docs/en/api/messages/create

<div class='hidden'>`MessageParam` 和 `ContentBlockParam` 定义在 `@anthropic-ai/sdk` 中</div>

<div class="text-xs overflow-y-auto max-h-80" v-click>

```js
//  带有 skill 信息的接口入参示例，模型推理至少是结合了 system messages tools 字段里面所有信息进行的
{
  "model": "claude-sonnet-4-6",
  "system": [
    {
      "type": "text",
      "text": "You are Claude Code...\n\n/<skill-name> (e.g., /commit) is shorthand for users to invoke a user-invocable skill. When executed, the skill gets expanded to a full prompt. Use the Skill tool to execute them. IMPORTANT: Only use Skill for skills listed in its user-invocable skills section..."
    }
  ],
  "messages": [
    {
      "role": "user",
      "content": [{
        "type": "text",
        // Anthropic API 中所有用户上下文也是作为用户说的话的一部分发送给模型
        "text": "<system-reminder>\nThe following skills are available:\n- update-config: Configure Claude Code...\n- review-pr: Review GitHub PRs\n- loop: Run a recurring prompt\n</system-reminder>\n\n帮我审查 PR #123"
      }]
    },
    {
      "role": "assistant",
      "content": [{
        "type": "text",
        "text": "好的，我来审查 PR #123。"
      }, {
        "type": "tool_use",
        "name": "Skill",
        "input": { "skill": "review-pr", "args": "123" }
      }]
    },
    {
      "role": "user",
      "content": [{
        "type": "text",
        // 增量发送 skill 可用列表，Claude Code 有动态发现 Skill 能力（新增/monorepo），但不过多展开了
        "text": "<system-reminder>\nThe following skills are available:\n- simplify: Review changed code...\n</system-reminder>\n"
      }]
    }
  ]
}
```

</div>

<div v-after class="mt-2 grid grid-cols-3 gap-3 text-xs">
<div class="p-2 bg-gray-100 rounded">
<b>① system 字段</b>：系统提示词（含 Skill 使用指导）<br/>
→ 对应 3.2 节流程
</div>
<div class="p-2 bg-gray-100 rounded">
<b>② 首条 user message</b>：全量 Skill 列表<br/>
（首次收集，3 个 Skill）→ 对应 3.3 节
</div>
<div class="p-2 bg-blue-50 rounded">
<b>③ 末条 user message</b>：增量 Skill 列表<br/>
</div>
</div>

---
layout: default
---

# 3.1.2 背景知识：Attachment 和 \<system-reminder\>

Attachment 是 Claude Code **内部定义的数据结构**，携带一些元信息，有点像 HTTP 中的 header ，在发送给模型时作为用户上下文的一部分头部追加（prepend）在用户对话内容（messages[x]{role:'user', content: '...'}）中发送给模型

<div class="grid grid-cols-2 gap-4">

```ts {hide|all|7}{at:0}
// Attachment 类型定义
// src/utils/attachments.ts:440
type Attachment =
  | { type: 'file', path, content }
  | { type: 'edited_text_file', filename }
  | { type: 'directory', path, content }
  | { type: 'skill_listing', content, skillCount, isInitial }
  | { type: 'skill_discovery', skills[] }
  | { type: 'output_style', style }
  // ... 20+ 种变体
```

```ts {hide|all}{at:3}
// 直观感受 Attachment 实际数据
{
  type: "skill_listing",
  content: "- update-config: .... \n- loop: ...."
  skillCount: 26,
  isInitial: true
}
```

</div>

---

# 3.1.3 背景知识：Attachment 和 \<system-reminder\>

\<system-reminder\> 标签包裹由系统添加到用户上下文的有用信息和提醒，是 skill_listing Attachment 的后续产物

```ts {hide|all}{at:0}
// <system-reminder> 描述
// src/constants/prompts.ts:145
function getSystemRemindersSection(): string {
  return `- Tool results and user messages may include <system-reminder> tags. <system-reminder> tags contain useful information and reminders. They are automatically added by the system, and bear no direct relation to the specific tool results or user messages in which they appear.
- The conversation has unlimited context through automatic summarization.`
}
```

``` {hide|all}{at:2}
// 实际 <system-reminder> 数据
<system-reminder>

The following skills are available for use with the Skill tool:
- update-config: Use this skill to......

</system-reminder>
```
<div v-click.at="3" class="mt-4 p-1 bg-gray-100 rounded text-sm">
还剩最后一个背景知识了，加油！
</div>

---
layout: default
---

# 3.1.4 背景知识：Skill 工具与 getSkillToolCommands

<div class="text-l">
  <span v-click>1. 模型是如何通知 Claude Code 它要调用 Skill 呢？</span>
  <span v-click>跟 Read Edit Bash 等能力类似， Claude Code 提供了名为 Skill 工具。 <a href="https://code.claude.com/docs/zh-CN/tools-reference" target="_blank">https://code.claude.com/docs/zh-CN/tools-reference</a></span><br>
  <span v-click class="my-2">2. 有些 skill 不希望被模型调用，怎么办？</span>
  <span v-click>Claude Code 提供了 disable-model-invocation 配置(同时还有 user-invocable userInvocable 配置禁止用户直接调用)（ <a href="https://code.claude.com/docs/zh-CN/skills#frontmatter-%E5%8F%82%E8%80%83" target="_blank">https://code.claude.com/docs/zh-CN/skills#frontmatter-%E5%8F%82%E8%80%83</a> ），同时在代码层面提供了 getSkillToolCommands 进行过滤。
  </span>
</div>
<div class='max-h-70 overflow-y-auto'>

```ts {hide|1-4|5|8-9|all}{at:5}
// 直接上源码，从命名上很好理解该函数的功能：获取 Skill 工具可用的命令，也就是模型可用的 Skill
// `src/commands.ts:622`
export const getSkillToolCommands = memoize(
  async (cwd: string): Promise<Command[]> => {
    const allCommands = await getCommands(cwd)
    return allCommands.filter(
      cmd =>
        cmd.type === 'prompt' &&
        !cmd.disableModelInvocation &&
        cmd.source !== 'builtin' &&
        (cmd.loadedFrom === 'bundled' ||
          cmd.loadedFrom === 'skills' ||
          cmd.loadedFrom === 'commands_DEPRECATED' ||
          cmd.hasUserSpecifiedDescription ||
          cmd.whenToUse),
    )
  },
)
```
</div>
<div v-click.at="9" class="mt-4 p-1 bg-gray-100 rounded text-sm">
getSkillToolCommands 是桥梁，衔接了第一层的加载与第二层的组装。接下来我们终于可以正式了解一下 skill 是如何组装的啦
</div>


---
layout: default
---

# 3.2.1 铺垫：Skill 信息如何进入系统提示词？

教模型怎么用，可以被拆分为三个步骤

<div class="grid grid-cols-3 gap-4 mt-12 text-center">

<div v-click>
<div class="text-3xl mb-4">① 收集</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

从第一层拿到所有可用 Skill，通过 `getSkillToolCommands` 筛出"模型可以调用"的那些

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">② 生成</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

用这些 Skill 信息，写一段**使用说明**——告诉模型：`/skill-name` 是 Skill，用 Skill 工具调用它

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">③ 放入</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

把这段说明放入系统提示词

</div>
</div>

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
Claude Code 中通过 `getSystemPrompt()` 构建系统提示词，接下来，我们通过调用链路看一下其中是如何完成 skill 相关提示词的构建的
</div>

---
layout: default
---

# 3.2.2 `getSystemPrompt()` 调用链路

教模型怎么用


<div class="text-sm max-h-85 overflow-y-auto">

``` {hide|1|3-4|6-17|19-22}
getSystemPrompt():Promise<string[]>       ← src/constants/prompts.ts:678
  │
  ├── getSkillToolCommands(cwd)            ← :691 获取模型可调用的 Skill
  │                                          ───────── ▶ ① 收集
  │
  ├── getSessionSpecificGuidanceSection(   ← :727 Skill 指导文本核心生成逻辑 src/constants/prompts.ts:545
  │     enabledTools,
  │     skillToolCommands
  │   )
  │     │
  │     └── 生成指导文本：                  ───────── ▶ ② 生成
  │         "/<skill-name> (e.g., /commit) is shorthand for users
  │          to invoke a user-invocable skill. When executed,
  │          the skill gets expanded to a full prompt. Use the
  │          Skill tool to execute them. IMPORTANT: Only use
  │          Skill for skills listed in its user-invocable
  │          skills section..."
  │
  └── 组装返回值（分成静态段与动态段，涉及缓存方式不同）：   ───────── ▶ ③ 放入
      ├── 静态段：intro / doing tasks / tools / tone
      ├── SYSTEM_PROMPT_DYNAMIC_BOUNDARY  ← 缓存分界线
      └── 动态段：session_guidance / memory / env_info / ...
```

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
再看一眼 getSystemPrompt() 和 getSessionSpecificGuidanceSection() 的关键代码
</div>

---
layout: default
---

# 3.2.3 `getSystemPrompt()` 关键代码

教模型怎么用

```ts {hide|all|1-2|5-7|14-31|36-44}{maxHeight:'360px'}
// src/constants/prompts.ts:678
export async function getSystemPrompt(...): Promise<string[]> {
  // ...省略 SIMPLE 模式分支...

  // ★ 1. 启动时获取 Skill 工具可用命令列表
  const [skillToolCommands, outputStyleConfig, envInfo] = await Promise.all([
    getSkillToolCommands(cwd),          // ← :691
    getOutputStyleConfig(),
    computeSimpleEnvInfo(...),
  ])

  // ...省略 proactive/kairos 分支...

  /**
   * Create a memoized system prompt section.
   * Computed once, cached until /clear or /compact.
   */
  // export function systemPromptSection(
  //   name: string,
  //   compute: ComputeFn,
  // ): SystemPromptSection {
  //   return { name, compute, cacheBreak: false }
  // }

  // ★ 2. 动态段：将 skillToolCommands 传入指导段生成函数
  const dynamicSections = [
    systemPromptSection('session_guidance', () =>
      getSessionSpecificGuidanceSection(   // ← :727
        enabledTools, skillToolCommands
      ),
    ),
    systemPromptSection('memory', () => loadMemoryPrompt()),
    // ... 其他动态段 ...
  ]

  // ★ 3. 组装：静态段（可缓存）+ 动态分界线 + 动态段
  return [
    getSimpleIntroSection(...),      // 静态
    getSimpleSystemSection(),        // 静态
    getActionsSection(),             // 静态
    getUsingYourToolsSection(...),   // 静态
    SYSTEM_PROMPT_DYNAMIC_BOUNDARY,  // ← 缓存分界线
    ...resolvedDynamicSections,      // 动态（含 skill 指导）
  ].filter(s => s !== null)
}
```

---
layout: default
---

# 3.2.4 `getSessionSpecificGuidanceSection()` 关键代码

教模型怎么用

```ts {hide|1-4|5-8|12-21|27|all}{maxHeight:'360px'}
// src/constants/prompts.ts:545
function getSessionSpecificGuidanceSection(
  enabledTools: Set<string>,
  skillToolCommands: Command[],
): string | null {
  const hasSkills =
    skillToolCommands.length > 0
    && enabledTools.has(SKILL_TOOL_NAME)

  const items = [
    // ... 其他指导项（AskUserQuestion、Agent 工具等）...

    // ★ Skill 指导 —— 教模型如何调用 Skill
    hasSkills
      ? `/<skill-name> (e.g., /commit) is shorthand for users
to invoke a user-invocable skill. When executed, the skill
gets expanded to a full prompt. Use the Skill tool to execute
them. IMPORTANT: Only use Skill for skills listed in its
user-invocable skills section - do not guess or use built-in
CLI commands.`
      : null,

    // ... DiscoverSkills 指导 ...
  ].filter(item => item !== null)

  if (items.length === 0) return null
  return ['# Session-specific guidance', ...items].join('\n')
}
```

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
小结一下
</div>

---
layout: default
---

# 3.2.5 小结

教模型怎么用

<div class="text-sm">

```
getSystemPrompt()
  │
  ├── getSkillToolCommands(cwd)            ← 获取模型可调用的 Skill
  │                                          ───────── ▶ ① 收集
  │
  ├── getSessionSpecificGuidanceSection(   ← 生成 Skill 使用指导
  │     enabledTools,                        ───────── ▶ ② 生成
  │     skillToolCommands
  │   )
  │
  └── 组装 system prompt：                  ───────── ▶ ③ 放入
      ├── 静态段（可全局缓存）
      ├── SYSTEM_PROMPT_DYNAMIC_BOUNDARY
      └── 动态段 ← skill 指导在此
```

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">

**一句话总结**：组装系统提示词时，生成 Skill 用法指导一并发送给模型

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
先调试一下看看，然后我们看看可用 skill 列表是如何被组装进用户上下文的？
</div>


---
layout: default
---

# 3.3.1 铺垫：Skill 列表如何发送给模型？

告诉模型"有哪些 Skill 可用"，可以被拆分为三个步骤。

<div class="grid grid-cols-3 gap-4 mt-12 text-center">

<div v-click>
<div class="text-3xl mb-4">① 收集</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

每轮对话前，从第一层拿到可用 Skill 列表——与 3.2 节共享同一个 `getSkillToolCommands` 缓存

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">② 构建Attachment</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

只挑"之前没发送过的"（避免每轮重复发送全量列表浪费 token），构建 skill_listing Attachment。

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">③ 包装</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

格式化为 `<system-reminder>` 标签，作为 user message 注入对话——告诉模型"以下 Skill 可供调用"

</div>
</div>

</div>
<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
在看具体源码之前，我们先看一下上面三个步骤调用链路来辅助理解
</div>


---
layout: default
---

# 3.3.2 getAttachments 调用链路

告诉模型"有哪些 Skill 可用"

<div class="text-sm overflow-y-auto max-h-100">

``` {1|3-5|7-8|9-18|21-28|31-35}
getAttachments()                              ← attachments.ts:762（每轮对话前触发）
  │
  └── maybe('skill_listing', () =>
        getSkillListingAttachments(context)    ← attachments.ts:2724
      )
        │
        ├── getSkillToolCommands(cwd)          ← 获取模型可调用的 Skill（memoize）
        │                                        ───────── ▶ ① 收集
        ├── sentSkillNames 增量检查            ← 只取新出现的 Skill
        │                                        ───────── ▶ ② 构建Attachment
        │
        └── 返回 Attachment 对象：
            {
              type: 'skill_listing',
              content: "- update-config: ...\n- loop: ...",
              skillCount: 26,
              isInitial: true
            }
              │
              ▼
normalizeMessagesForAPI()                      ← messages.ts:2280
  │  case 'attachment': normalizeAttachmentForAPI()
  │
  │───── normalizeAttachmentForAPI()
  └─────────── case 'skill_listing':
                wrapMessagesInSystemReminder([         ───────── ▶ ③ 包装
                  "The following skills are available...\n{content}"
                ])
                      │
                      ▼
            <system-reminder>
            The following skills are available for use with the Skill tool:
            - update-config: Use this skill to...
            - loop: Run a prompt on a recurring interval...
            </system-reminder>
```

</div>
<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
我们先看看 getSkillListingAttachments() 实现
</div>

---
layout: default
---

# 3.3.3 `getSkillListingAttachments()` 实现

告诉模型"有哪些 Skill 可用"

```ts {hide|1-4|5-8|10-13|15-22|24-27|28-33|all}{maxHeight:'360px'}
// src/utils/attachments.ts:2724
async function getSkillListingAttachments(
  toolUseContext: ToolUseContext,
): Promise<Attachment[]> {
  // 检查 Skill 工具是否可用
  if (!toolUseContext.options.tools.some(
    t => toolMatchesName(t, SKILL_TOOL_NAME) // export const SKILL_TOOL_NAME = 'Skill' packages/builtin-tools/src/tools/SkillTool/constants.ts
  )) return []

  // ★ 1. 获取模型可调用的 Skill 列表
  const localCommands = await getSkillToolCommands(cwd)    // memoize 缓存
  const mcpSkills = getMcpSkillCommands(...)               // MCP 单独提取
  let allCommands = uniqBy([...localCommands, ...mcpSkills], 'name')

  // ★ 2. 增量发送：sentSkillNames 按 agentId 隔离（我理解是隔离子 Agent）
  // const sentSkillNames = new Map<string, Set<string>>()
  const agentKey = toolUseContext.agentId ?? ''
  let sent = sentSkillNames.get(agentKey)
  if (!sent) { sent = new Set(); sentSkillNames.set(agentKey, sent) }
  const newSkills = allCommands.filter(cmd => !sent.has(cmd.name))
  if (newSkills.length === 0) return []                     // 无新 Skill，跳过
  for (const cmd of newSkills) sent.add(cmd.name)           // 标记已发送

  // ★ 3. 控制 token 预算
  const content = formatCommandsWithinBudget(
    newSkills, getContextWindowForModel(...)
  )
  return [{
    type: 'skill_listing',
    content,                                  // "- name: description\n..."
    skillCount: newSkills.length,
    isInitial: sent.size === newSkills.length,
  }]
}
```

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
再看看 normalizeMessagesForAPI() 实现
</div>

---
layout: default
---

# 3.3.4 `normalizeMessagesForAPI()` Attachment 转换

告诉模型"有哪些 Skill 可用"

```ts {hide|1-4|10-16|22-24|28-44|48-55|57-64|66-69|all}{maxHeight:'360px'}
// src/utils/messages.ts:2280
export function normalizeMessagesForAPI(
  messages: Message[], tools: Tools,
): (UserMessage | AssistantMessage)[] {
  // 过滤 virtual message、重排 attachments...
  reorderedMessages.forEach(message => {
    switch (message.type) {
      // ... user / assistant / system 处理 ...

      case 'attachment': {                               // ← Attachment 转换入口
        const msg = normalizeAttachmentForAPI(           // ← :3823
          message.attachment as Attachment
        )
        // 合并到前一条 user message 或追加
        ...
      }
    }
  })
}

// src/utils/messages.ts:3823
export function normalizeAttachmentForAPI(
  attachment: Attachment,
): UserMessage[] {
  switch (attachment.type) {
    // ... 其他 attachment 类型 ...

    case 'skill_listing': {                              // ← :4122 ★ 核心
      if (!attachment.content) return []

      // 转换结果示例：
      // <system-reminder>
      // The following skills are available for use with the Skill tool:
      // - update-config: Use this skill to...
      // - loop: Run a prompt on a recurring interval...
      // </system-reminder>
      
      return wrapMessagesInSystemReminder([              // ← 包裹 <system-reminder>
        createUserMessage({                              // ← User message 会塞到接口的 messages 数据中（role=user）
          content: `The following skills are available...\n\n${attachment.content}`,
          isMeta: true,
        }),
      ])
    }
  }
}

// src/utils/messages.ts:3471
// 遍历 messages 数组，将每条 message 的 content 包裹 <system-reminder>
// - content 为 string → 直接 wrapInSystemReminder()
// - content 为 array (多 block) → 对每个 text block 调用 wrapInSystemReminder()
export function wrapMessagesInSystemReminder(
  messages: UserMessage[],
): UserMessage[] {
  return messages.map(msg => {
    if (typeof msg.message.content === 'string') {
      return { ...msg, message: { ...msg.message,
        content: wrapInSystemReminder(msg.message.content) } }
    }
    // array content: 遍历 block，对 text 类型逐个包裹
    // ... 类似逻辑，对每个 text block 调用 wrapInSystemReminder()
    return msg
  })
}

// src/utils/messages.ts:3467
export function wrapInSystemReminder(content: string): string {
  return `<system-reminder>\n${content}\n</system-reminder>`
}
```
<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
小结一下
</div>

---
layout: default
---

# 3.3.5 小结

告诉模型"有哪些 Skill 可用"

<div class="text-sm overflow-y-auto max-h-70">

```
getAttachments()                            ← 每轮对话前触发
  │
  └── getSkillListingAttachments(context)
        ├── getSkillToolCommands(cwd)       ← memoize 缓存
        ├── MCP Skill 合并去重               ───────── ▶ ① 收集
        ├── sentSkillNames 增量检查         ← 已发送的不重复
        │                                     ───────── ▶ ② 增量
        └── Attachment { type: skill_listing, content, skillCount }
              │
              ▼
normalizeMessagesForAPI()                   ← 发往 API 前归一化
  │
  └── normalizeAttachmentForAPI()
        └── wrapMessagesInSystemReminder()  ← 包裹 <system-reminder> 标签
              │                                ───────── ▶ ③ 包装
              ▼
<system-reminder>
The following skills are available for use with the Skill tool:
- update-config: ...
- loop: ...
</system-reminder>
```

</div>

<div class="mt-4 p-1 bg-gray-100 rounded text-sm">

**一句话总结**：每轮对话前，增量收集可用 skill 列表发送给模型

</div>
<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">

先调试一下看看，然后我们整体总结一下

</div>

---
layout: default
---

# 3.4 总结

Skill 信息是如何被组装进上下文并发送给模型的？

<div class="grid grid-cols-2 gap-4">

<div>

**架构总览**

```mermaid {scale: 0.55, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph L2["Skill 信息组装（教模型怎么用）"]
        direction TB
        N["所有命令 （ /xxx ）"] -- 筛选 --> D
        D["模型可用的 skill"]
        E["组装系统提示词时<br/>注入 Skill 使用指导"]
        F["组装用户上下文时<br/>注入可用 Skill 列表<br/>"]
        G["通过 API 参数发送给模型"]
        D --> E
        D --> F
        E -- 系统提示词 --> G
        F -- 用户上下文 --> G
    end
```

</div>

<div>

**细节展开**

```mermaid {scale: 0.34, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph detail["Skill 信息组装 — 细节补充"]
        direction TB
        Nd["所有命令 /xxx"] -- "getSkillToolCommands()<br/>memoize · 筛出模型可调用" --> Dd["模型可用 Skill"]
        Dd --> Ed["路径① 系统提示词
        getSystemPrompt()
        ↓
        getSessionSpecific
        GuidanceSection()
        ↓
        教模型怎么用"]
        Dd --> Fd["路径② 用户上下文
        getAttachments()
        ↓
        getSkillListingAttachments()
        ↓
        sentSkillNames 增量发送
        ↓
        wrapMessagesIn
        SystemReminder()
        ↓
        告诉模型有哪些可用"]
        Ed --> G1d["API system 字段"]
        Fd --> G2d["API messages(role=user) 字段
        &lt;system-reminder&gt;"]
        G1d --> Md["发送给模型"]
        G2d --> Md
    end
```

</div>

</div>

<div class="px-4 py-2 bg-gray-100 rounded text-sm">
一句话总结：读取模型可用的 skill 列表，组装进系统提示词和用户上下文，并发送给模型。
</div>

---
layout: default
---

# 4. Skill 的使用 - Skill 是如何被使用的？

Skill 有两种调用方式

<div class="grid grid-cols-2 gap-6 mt-10">
<div>
<v-click>

### 路径 1：用户手动调用

```
/review-pr 123
```

</v-click>
</div>
<div>
<v-click>

### 路径 2：模型自主调用

```
模型响应参数 
{
  "type": "tool_use",
  "name": "Skill",
  "input": { "skill": "review-pr", "args": "123" }
}
```

</v-click>
</div>
</div>


<div v-click class="mt-4 px-4 py-2 bg-gray-100 rounded text-sm">
之前我们看到 Claude Code 发送给模型的是使用指导，或者可用 skill 列表，并没有 skill 主体内容。可以想象，不管是用户还是模型调用 skill ，非常重要的一步都是获取 skill 的主体内容并将其传给模型。
</div>
<div v-click class="mt-4 px-4 py-2 bg-gray-100 rounded text-sm">
我们先看看用户输入 /skill-name 之后发生了什么
</div>

---
layout: default
---

# 4.0 背景知识：Agentic Loop

https://code.claude.com/docs/zh-CN/how-claude-code-works#work-effectively-with-claude-code

```mermaid {scale: 0.5, theme:'neutral', look: 'handDrawn'}
sequenceDiagram
    participant 人
    participant Agent
    participant 模型

    人->>Agent: 发送消息
    Agent->>模型: 收集上下文，发起请求<br>（Gather Context）<br>（包括在系统提示词中的 Skill 使用指导以及用户上下文中的可用 Skill 列表<system-reminder>skill_listing</system-reminder>）

    loop 持续循环，直到模型返回最终文本答案
        模型-->>Agent: 返回决策
        Note over Agent,模型: 决策可能是“工具调用指令”或“最终文本回答”
        opt 决策为工具调用（Take action）
            Agent->>Agent: 执行工具调用
            Agent->>模型: 附上工具执行结果，再次请求<br/>（Verify results）<br/>（系统提示词中含 Skill 使用指导、用户上下文中含可用 Skill 列表通过 skill_listing Attachment + sentSkillNames 增量发送）
        end
    end

    Note over Agent,模型: 此时模型已生成最终文本回答
    Agent-->>人: 呈现最终回答
```

---
layout: default
---

# 4.1.1 铺垫：用户输入 /skill-name 后发生了什么？

<div class="grid grid-cols-3 gap-4 mt-12 text-center">

<div v-click>
<div class="text-3xl mb-4">① 解析</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

REPL 检测到输入以 `/` 开头，解析出命令名和参数：`/review-pr 123` → `{ name: "review-pr", args: "123" }`

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">② 查找</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

在已加载的 `Command[](getCommands)` 中查找名为 `review-pr` 的 Command 对象，验证 Skill 存在且可用

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">③ 展开</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

调用 `command.getPromptForCommand("123")`，将 SKILL.md 正文展开为 prompt 文本，注入对话历史

</div>
</div>

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
还是通过调用链路辅助理解。
</div>

---
layout: default
---

# 4.1.2 用户手动调用 —— 调用链路

<div class="text-sm overflow-y-auto max-h-90">

```{all|4-6|7-10|11|13-15|all}
REPL 输入 "/review-pr 123"
  │
  ▼
processUserInput()                              ← processUserInput.ts:553
  │  检测 input.startsWith('/')
  ▼
processSlashCommand("/review-pr 123", ...)      ← processSlashCommand.tsx:427 ─── ▶ ① 解析
  │
  ├── parseSlashCommand(inputString)             ← slashCommandParsing.ts
  │     → { commandName: "review-pr", args: "123" }
  ├── hasCommand("review-pr", commands)          ← commands.ts:770                ─── ▶ ② 查找
  │
  └── getMessagesForSlashCommand(...)            ← processSlashCommand.tsx:691
        │
        └── getMessagesForPromptSlashCommand()   ← processSlashCommand.tsx:1081   ─── ▶ ③ 展开
              │                                         （详见 4.3 节）
              ├── command.getPromptForCommand("123", context)  ← ★ 核心
              │     → [{ type: "text", text: "# PR Review 指南\n..." }]
              │
              ├── registerSkillHooks(...)         ← processSlashCommand.tsx:1133
              ├── addInvokedSkill(...)            ← 记录已调用（压缩恢复用）
              ├── formatCommandLoadingMetadata()  ← <command-message> 标签
              │
              └── 返回 SlashCommandResult → push 到对话历史 → query()
```

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
看看手动调用之后的核心源码，展开 prompt 核心逻辑 getMessagesForSlashCommand(src/utils/processUserInput/processSlashCommand.tsx:703) 之后再分析
</div>


---
layout: default
---

# 4.1.3 用户手动调用 —— 关键源码

```ts {all|1-2|3-8|12-17|all}{maxHeight:'360px'}
// src/utils/processUserInput/processUserInput.ts:553
export async function processUserInput(input, context) {
  if (input.startsWith('/')) {
    // 动态 import processSlashCommand 模块
    const result = await processSlashCommand(input, context, ...)
    // result 包含: { messages, shouldQuery, allowedTools, ... }
    return result                     // → push 到对话历史 → query()
  }
  // ... 普通输入走 query() 路径 ...
}

// src/utils/processUserInput/processSlashCommand.tsx:435
export async function processSlashCommand(inputString, context) {
  const { commandName, args } = parseSlashCommand(inputString)
  if (!hasCommand(commandName, context.options.commands)) {
    // ...
  }
  return getMessagesForSlashCommand(command, args, context)
}
```
<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
先我们先调试一下，然后再继续看一下模型 skill 调用的链路
</div>

---
layout: default
---

# 4.2.1 铺垫：模型如何自主调用 Skill？

<div class="grid grid-cols-3 gap-4 mt-12 text-center">

<div v-click>
<div class="text-3xl mb-4">① 查找</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

模型从 `skill_listing` 中看到了 `review-pr` Skill，调用 Skill 工具：`Skill({ skill: "review-pr", args: "123" })`，Claude Code 在 Command[] 中查找

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">② 判断模式</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

检查 Skill 声明的 `context` 字段：是 `fork`（隔离子 Agent）还是 `inline`（当前对话展开）

</div>
</div>

<div v-click>
<div class="text-3xl mb-4">③ 执行</div>
<div class="p-4 bg-gray-100 rounded text-sm text-left">

**inline**：调用 `getMessagesForPromptSlashCommand` 展开，同 4.1 节<br/>
**fork**：启动独立子 Agent，有自己的 token 预算和工具白名单

</div>
</div>

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
看一眼调用链路
</div>


---
layout: default
---

# 4.2.2 模型调用 Skill —— 调用链路

<div class="text-sm overflow-y-auto max-h-90">

```{all|3-4|8,10,17|17-20|all}
模型调用 Skill({ skill: "review-pr", args: "123" })
  │
  ├── getAllCommands(context)                    ← SkillTool.ts:81               ─── ▶ ① 查找
  │    合并 getCommands(cwd) + MCP skills
  │
  ├── findCommand("review-pr", commands)         ← commands.ts:770
  │
  └── 判断执行模式：                                               ─── ▶ ② 判断模式
      │
      │   context === 'fork'?
      │   │
      │   ├── YES → executeForkedSkill(...)      ← SkillTool.ts:122             ─── ▶ ③ fork 执行
      │   │         ├── prepareForkedCommandContext()  ← forkedAgent.ts
      │   │         └── runAgent({ prompt, ... })      ← AgentTool/runAgent.ts:776
      │   │             子Agent 独立运行，有自己的 token 预算和工具白名单
      │   │
      │   └── NO  → inline 执行（默认）                            ─── ▶ ③ inline 执行
      │             └── processPromptSlashCommand()  ← processSlashCommand.tsx:1062
      │                  → getMessagesForPromptSlashCommand(...)
      │                    同 4.1 节用户调用，汇聚于此（详见 4.3）
      │
      └── 返回结果 → 模型继续处理
```

</div>

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
我们先调试一下看看。后面就剩最后一块 getMessagesForPromptSlashCommand 啦
</div>

---
layout: default
---

# 4.3.1 getMessagesForPromptSlashCommand 调用链路

两条路径的**汇聚点**，Skill prompt 在此展开：

<div class="text-sm">

```{all|6-7|15-18}
getMessagesForPromptSlashCommand(command, args, context, ...)
  │
  ├── 1. Coordinator 快捷路径
  │     feature COORDINATOR_MODE 开启且是主线程 → 委派给 worker，直接 return
  │
  ├── 2. command.getPromptForCommand(args, context)     返回 ← ★ 核心：Skil主体展开
  │     文件系统 Skill → 返回 Markdown 正文，Bundled Skill → 代码动态生成
  │
  ├── 3. registerSkillHooks()          ← 注册 Skill 声明的 hooks（如 PostToolUse）
  ├── 4. addInvokedSkill()             ← 记录已调用（上下文压缩时恢复用）
  ├── 5. formatCommandLoadingMetadata() ← <command-message> 标签（UI 展示用）
  ├── 6. parseToolListFromCLI()        ← 解析 allowedTools 白名单
  ├── 7. getAttachmentMessages()       ← 扫描 @path 引用（skip skill discovery）
  │
  └── 8. 组装返回值 → SlashCommandResult
        { messages: [metadata, prompt(isMeta), ...attachments, permissions],
          shouldQuery: true, allowedTools: [...], model?, effort? }
        → push 到对话历史 → query() 发往 API
```

</div>

---
layout: default
---

# 4.3.2 getMessagesForPromptSlashCommand 源码

```ts {hide|1-5|10-13|20-29|all}{maxHeight:'360px'}
// src/utils/processUserInput/processSlashCommand.tsx:1110
export async function getMessagesForPromptSlashCommand(
  command, args, context, ...
): Promise<SlashCommandResult> {
  // 1. Coordinator 快捷路径：委派给 worker
  if (isCoordinatorMode() && isMainThread) {
    return { messages: [delegateMessage], shouldQuery: true }
  }

  // 2. ★ 核心：展开 Skill prompt
  const promptContent = await command.getPromptForCommand(args, context)
  //    文件系统 Skill → Markdown 正文    Bundled Skill → 代码动态生成

  // 3. 附加机制
  registerSkillHooks(command.hooks)          // 注册 hooks
  addInvokedSkill(name, promptContent)       // 记录（压缩恢复）
  const metadata = formatCommandLoadingMetadata(command, args)
  const allowedTools = parseToolListFromCLI(command.allowedTools)

  // 4. 组装返回值
  return {
    messages: [
      UserMessage(metadata),                 // <command-message>
      UserMessage(promptContent, isMeta),    // Skill prompt
      ...attachmentMessages,                 // @path 引用
      AttachmentMessage(command_permissions) // allowedTools
    ],
    shouldQuery: true, allowedTools
  }
}
```

<div v-click class="mt-4 p-1 bg-gray-100 rounded text-sm">
调试看看，然后再进行总结
</div>
---
layout: default
---

# 4.4 总结

Skill 是如何被使用的？

<div class="grid grid-cols-2 gap-4">

<div>

**架构总览**

```mermaid {scale: 0.72, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph L3["Skill 的使用（实际使用）"]
        direction TB
        I["用户调用 skill <br>/skill-name"]
        J["模型通过 Skill 工具调用 skill <br>Skill({ skill: 'review-pr', 'args'})"]
        K["展开 Skill 具体内容<br/>追加到对话消息中"]
        L["通过 API 参数发送给模型"]
        I --> K
        J --> K
        K --> L
    end
```

</div>

<div>

**细节展开**

```mermaid {scale: 0.43, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph detail["Skill 的使用 — 细节补充"]
        direction TB
        Id["路径① 用户调用
        /review-pr 123
        ↓
        processUserInput()
        ↓
        processSlashCommand()
        ↓
        parseSlashCommand()
        ↓
        getCommand() 查找"]
        Jd["路径② 模型调用
        Skill({skill, args})
        ↓
        SkillTool.call()
        ↓
        getAllCommands()
        ↓
        findCommand()
        ↓
        context: fork? inline?"]
        Id --> Kd["getMessagesForPrompt
        SlashCommand() ★ 汇聚
        ↓
        getPromptForCommand()
        展开 Skill 主体
        ↓
        registerSkillHooks()
        addInvokedSkill()
        ↓
        SlashCommandResult"]
        Jd --> Kd
        Kd --> Ld["query() → API
        messages 字段"]
    end
```

</div>

</div>

<div class="p-1 bg-gray-100 rounded text-sm">
一句话总结：调用与模型调用前期有各自调用链路，最后汇总到统一的 skill 主体展开逻辑中，展开内容后追加到对话发送给模型。
</div>

---
layout: default
---

# 5.1 回顾：Skill 数据与加载

Skill 数据是如何被加载的？

<div class="grid grid-cols-2 gap-4">

<div>

**架构总览**

```mermaid {scale: 0.57, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph L1["Skill 数据与加载（加载）"]
        direction TB
        A1[".claude/skills/skill-name/SKILL.md 文件"] --> B1["加载文件系统中不同层级的 SKILL.md 及其引用文件"]
        A2["其他几种 skill 来源"] --> B2["不同加载流程，加载不同来源 skill"]
        B1 -- 汇总 --> C["所有 skill"]
        B2 -- 汇总 --> C
        P["其他命令..."]
        C -- 汇总 --> M["所有命令 （ /xxx ）"]
        P -- 汇总 --> M
    end
```

</div>

<div>

**细节展开**

```mermaid {scale: 0.36, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph detail["Skill 数据与加载 — 细节补充"]
        direction TB
        A1d["文件系统 SKILL.md"] --> B1d["getSkillDirCommands()"]
        A2d["Bundled · Plugin · MCP · 内置插件"] --> B2d["getBundledSkills()<br>getPluginSkills()<br>getBuiltinPluginSkillCommands()"]
        B1d --> Cd["getSkills()<br>CommandBase & PromptCommand
        统一类型"]
        B2d --> Cd
        P2d["Plugin / Workflow / Built-in 命令"]
        Cd --> M2d["loadAllCommands() memoize
        7来源按优先级合并"]
        P2d --> M2d
        M2d --> N2d["getCommands()"]
        N2d --> O2d["Command[] 列表"]
    end
```

</div>

</div>

<div class="p-1 bg-gray-100 rounded text-sm">
一句话总结：加载不同来源的 skill 并汇总成 Command 列表。
</div>

---
layout: default
---

# 5.2 回顾：Skill 信息组装
Skill 信息是如何被组装进上下文并发送给模型的？

<div class="grid grid-cols-2 gap-4">

<div>

**架构总览**

```mermaid {scale: 0.55, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph L2["Skill 信息组装（教模型怎么用）"]
        direction TB
        N["所有命令 （ /xxx ）"] -- 筛选 --> D
        D["模型可用的 skill"]
        E["组装系统提示词时<br/>注入 Skill 使用指导"]
        F["组装用户上下文时<br/>注入可用 Skill 列表<br/>"]
        G["通过 API 参数发送给模型"]
        D --> E
        D --> F
        E -- 系统提示词 --> G
        F -- 用户上下文 --> G
    end
```

</div>

<div>

**细节展开**

```mermaid {scale: 0.34, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph detail["Skill 信息组装 — 细节补充"]
        direction TB
        Nd["所有命令 /xxx"] -- "getSkillToolCommands()<br/>memoize · 筛出模型可调用" --> Dd["模型可用 Skill"]
        Dd --> Ed["路径① 系统提示词
        getSystemPrompt()
        ↓
        getSessionSpecific
        GuidanceSection()
        ↓
        教模型怎么用"]
        Dd --> Fd["路径② 用户上下文
        getAttachments()
        ↓
        getSkillListingAttachments()
        ↓
        sentSkillNames 增量发送
        ↓
        wrapMessagesIn
        SystemReminder()
        ↓
        告诉模型有哪些可用"]
        Ed --> G1d["API system 字段"]
        Fd --> G2d["API messages(role=user) 字段
        &lt;system-reminder&gt;"]
        G1d --> Md["发送给模型"]
        G2d --> Md
    end
```

</div>

</div>

<div class="px-4 py-2 bg-gray-100 rounded text-sm">
一句话总结：读取模型可用的 skill 列表，组装进系统提示词和用户上下文，并发送给模型。
</div>

---
layout: default
---

# 5.3 回顾：Skill 的使用

Skill 是如何被使用的？

<div class="grid grid-cols-2 gap-4">

<div>

**架构总览**

```mermaid {scale: 0.72, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph L3["Skill 的使用（实际使用）"]
        direction TB
        I["用户调用 skill <br>/skill-name"]
        J["模型通过 Skill 工具调用 skill <br>Skill({ skill: 'review-pr', 'args'})"]
        K["展开 Skill 具体内容<br/>追加到对话消息中"]
        L["通过 API 参数发送给模型"]
        I --> K
        J --> K
        K --> L
    end
```

</div>

<div>

**细节展开**

```mermaid {scale: 0.43, theme:'neutral', look: 'handDrawn'}
flowchart LR
    subgraph detail["Skill 的使用 — 细节补充"]
        direction TB
        Id["路径① 用户调用
        /review-pr 123
        ↓
        processUserInput()
        ↓
        processSlashCommand()
        ↓
        parseSlashCommand()
        ↓
        getCommand() 查找"]
        Jd["路径② 模型调用
        Skill({skill, args})
        ↓
        SkillTool.call()
        ↓
        getAllCommands()
        ↓
        findCommand()
        ↓
        context: fork? inline?"]
        Id --> Kd["getMessagesForPrompt
        SlashCommand() ★ 汇聚
        ↓
        getPromptForCommand()
        展开 Skill 主体
        ↓
        registerSkillHooks()
        addInvokedSkill()
        ↓
        SlashCommandResult"]
        Jd --> Kd
        Kd --> Ld["query() → API
        messages 字段"]
    end
```

</div>

</div>

<div class="p-1 bg-gray-100 rounded text-sm">
一句话总结：调用与模型调用前期有各自调用链路，最后汇总到统一的 skill 主体展开逻辑中，展开内容后追加到对话发送给模型。
</div>

---
layout: default
---

# 6.1 回顾与感受 - 回顾

AI 辅助体验

<v-clicks>

- AI
  - 辅助我理解代码（重要），否则时间 double ，最亮眼的是提出三层架构模型辅助理解
  - 各种杂活：话术打磨、抽象概括能力代码逻辑、画图、构建初版 slides.md、增加图中函数定义位置
  - 按文本工作量，70%+都是 AI 完成的（应该也能看出来有些 AI 味）
- 我
  - 理解代码链路与实现
  - 最重要的内容：该怎么讲（思考站在人的角度如何能快速理解脉络）。在理解代码逻辑的基础上，把控整体方向，目录编排，每块源码逻辑渐进式披露的模式/提炼每章需要哪些背景知识（并让 AI 补充）/一句话总结

</v-clicks>

---
layout: default
---

# 6.2 回顾与感受 - 感受

<v-clicks depth=2>

- 源码洞察
  - Claude Code 内部也是在进行大量探索
    - 猜测早期对 skill 的定位是带有 prompt 的命令，所以定义为 PromptCommand
    - 内部有大量的 feature 特性门控制逻辑
  - 虽然支持三方模型，但某些机制设计上更贴合第一方模型（或者说是第一方 API 服务），比如 `src/utils/api.ts#351` 中的一方有颗粒度更细的系统提示词缓存
  - 为啥每次都发送全量数据？当前大模型服务的“接口设计”选择了工程简单性（无状态API） 优先于传输带宽效率。这是一个合理的、处在商业与技术十字路口的权衡。
- 工程思考
  - Anthropic 肯定是通过 Claude Code 来开发 Claude Code ，这么复杂的系统工程，好奇他们的工程实践是怎么样的？我们也应该加快我们的工程层面落地
- 行业思考
  - CC 复杂度应该属于软件项目第一梯队，AI 能支撑起这种量级和复杂度的代码工程，程序员危  
  - 护城河很强，是个大型复杂系统。暴论：编程领域 Agent 格局定型了；通用领域 openclaw 和 hermes 双雄
</v-clicks>

---
layout: center
class: text-center
---

# Thank You

<div class="pt-8 text-lg opacity-70">

谢天谢地结束啦

</div>

<!--

todo:
1.如何在 list 中插入可点击链接 https://bun.com/docs/bundler#features
 -->