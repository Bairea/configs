# DeepSeek Harness (dsh) 配置：模型供应商 + 插件

> 记录本机 Windows `desktop` profile 的模型与插件配置。更新日期 2026-12-17。
> 来源：`~/.dsh/profiles/desktop/cordis.patch.yml`、`package.json`、`pnpm-workspace.yaml`、
> `~/.dsh/.credentials.yaml`（只看键名）、`dsh plugin --profile desktop list` 以及各插件自带 `cordis.patch.yml`。

## 0. 本机环境与 profile

| 项目 | 当前值 |
|------|--------|
| 系统 | Windows x64 |
| 桌面版安装目录 | `%LOCALAPPDATA%\Programs\DeepSeek Harness\`（`DeepSeek Harness.exe`） |
| 宿主版本 | `0.3.0-rc.3`（`dsh --version` 与 exe `FileVersion` 一致；`~/.dsh/dsh-runtimes/dsh-primary-runtime/runtime.json` 的 `desktopVersion` 记为 `0.3.0-rc.2`） |
| 运行时 | Node `24.22.3`、pnpm `11.28.5`、Python `3.12.14` |
| 正在用的 profile | **`desktop`** → `C:\Users\baizhicong\.dsh\profiles\desktop\` |
| 凭据文件 | `~/.dsh/.credentials.yaml`（只存凭据名到值的映射，配置里只写 `apiKeyEnv`） |

- 桌面版（`DeepSeek Harness.exe`）固定用 `desktop` profile；`~/.dsh/profiles/` 下还有十几个历史 profile（`web`、`open-design` 等），不是桌面版当前加载的那一个，改错 profile 不会报错，只会"改了没反应"。
- `CLI` 已在PATH里：Git Bash 用 `~/bin/dsh`，Windows 用安装目录自带的 `dsh.cmd`（内部指向 `app.asar/.../dsh-desktop-host/lib/cli.js`）。
- profile 组合顺序：`package.json` 的 `dsh.profile.bundles`（按数组顺序）→ profile 根 `cordis.yml`（当前是空数组 `[]`，不要改）→ `cordis.patch.yml`（本机覆盖层）→ 启动时附加的 `--patch`。
- 桌面版 profile 由 Electron 应用独占管理：`dsh --profile desktop --dump-config` 会直接报错
  `profile "desktop" is managed exclusively by the Electron application`，要核对配置请直接读 `cordis.patch.yml` / `dsh plugin --profile desktop list`。

## 1. 模型配置（`cordis.patch.yml`）

### 1.1 默认模型

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: zy-api-ds
    model: deepseek-v4.1-flash
    reasoningEffort: max
```

另外 `llm-deepseek`（官方 API Key 通道）当前只留了一个模型：

```yaml
- id: llm-deepseek
  name: "@deepseek-ai/dsh-llm-deepseek-api-key"
  config:
    models:
      - id: deepseek-flash
        name: DeepSeek-V4.1-Flash
        contextWindow: 1000000
        systemPromptUpdate: in-history
        toolUpdate: addition-only
        inputModalities:
          - text
          - image
```

### 1.2 自定义供应商（`llm-pi-ai`）

以下是本机 `cordis.patch.yml` 中 `llm-pi-ai` 行的完整现状（patch 规则：同 `id` 的 `config` 整体替换、不深合并，所以新增/删减供应商时必须保留整块）：

```yaml
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      zy-api-a:
        apiKeyEnv: ZY_API_A_API_KEY
        api: openai-completions
        baseURL: https://image.yydsapi.uno
        compat:
          thinkingFormat: openai
          supportsReasoningEffort: true
        models:
          - id: grok-4.6
            name: Grok 4.6
          - id: grok-4.7
            name: Grok 4.7
            contextWindow: 500000
            input:
              - text
              - image
            reasoningEfforts:
              low: low
              medium: medium
              high: high
              xhigh: xhigh
        retryPolicy:
          mode: normal
          maxRetries: 3
          retryableCodes:
            - EMPTY_RESPONSE
            - RATE_LIMIT
            - SERVER
            - TIMEOUT
            - TRANSPORT
            - INVALID_REQUEST
          backoff:
            initialDelayMs: 500
            maxDelayMs: 10000
            jitterRatio: 0.1
      zy-api-o1:
        apiKeyEnv: ZY_API_O1_API_KEY
        api: openai-responses
        baseURL: https://image.yydsapi.uno
        models:
          - id: gpt-6.2-sol
            name: GPT-6.2 Sol
            input:
              - text
              - image
            reasoningEfforts:
              low: low
              medium: medium
              high: high
              xhigh: xhigh
              max: max
            contextWindow: 272000
            maxTokens: 128000
          - id: gpt-6.3-astra
            name: GPT-6.3 Astra
        retryPolicy:
          mode: normal
          maxRetries: 3
          retryableCodes:
            - EMPTY_RESPONSE
            - RATE_LIMIT
            - SERVER
            - TIMEOUT
            - TRANSPORT
            - INVALID_REQUEST
          backoff:
            initialDelayMs: 500
            maxDelayMs: 10000
            jitterRatio: 0.1
        displayName: zy-api-gpt
      open-design:
        displayName: Open Design (Responses)
        apiKeyEnv: OPEN_DESIGN_API_KEY
        api: openai-responses
        baseURL: https://amr-link.open-design.ai/v1
        models:
          - id: deepseek-v4.1-flash
            name: deepseek-v4.1-flash
            input:
              - text
              - image
            contextWindow: 1048000
            maxTokens: 384000
            reasoningEfforts:
              off: none
              minimal: minimal
              low: low
              medium: medium
              high: high
              xhigh: xhigh
              max: max
      open-design-chat:
        displayName: Open Design (Chat)
        apiKeyEnv: OPEN_DESIGN_API_KEY
        api: openai-completions
        baseURL: https://amr-link.open-design.ai/v1
        models:
          - id: deepseek-v4.1-flash
            name: deepseek-v4.1-flash
            input:
              - text
              - image
            contextWindow: 1048000
            maxTokens: 384000
            reasoningEfforts:
              off: off
              minimal: minimal
              low: low
              medium: medium
              high: high
              xhigh: xhigh
              max: max
      command-code:
        apiKeyEnv: COMMAND_CODE_API_KEY
        api: openai-completions
        baseURL: https://api.commandcode.ai/provider/v1
        models:
          - id: deepseek/deepseek-v4.1-flash
            name: DeepSeek V4.1 Flash (latest)
            contextWindow: 1000000
            maxTokens: 384000
            input:
              - text
              - image
            reasoningEfforts:
              off: off
              low: low
              medium: medium
              high: high
              xhigh: xhigh
              max: max
          - id: deepseek/deepseek-v4.1-flash-fast
            name: DeepSeek V4.1 Flash Fast (latest)
            contextWindow: 1000000
            maxTokens: 384000
            input:
              - text
              - image
            reasoningEfforts:
              off: off
              low: low
              medium: medium
              high: high
              xhigh: xhigh
              max: max
      command-code-response:
        displayName: Command Code (Responses)
        apiKeyEnv: COMMAND_CODE_API_KEY
        api: openai-responses
        baseURL: https://api.commandcode.ai/provider/v1
        models:
          - id: deepseek/deepseek-v4.1-flash
            name: DeepSeek V4.1 Flash (Responses)
            contextWindow: 1000000
            maxTokens: 384000
            input:
              - text
              - image
            reasoningEfforts:
              off: none
              minimal: minimal
              low: low
              medium: medium
              high: high
              xhigh: xhigh
              max: max
          - id: deepseek/deepseek-v4.1-flash-fast
            name: DeepSeek V4.1 Flash Fast (Responses)
            contextWindow: 1000000
            maxTokens: 384000
            input:
              - text
              - image
            reasoningEfforts:
              off: none
              minimal: minimal
              low: low
              medium: medium
              high: high
              xhigh: xhigh
              max: max
      zy-api-ds:
        apiKeyEnv: ZY_API_DS_API_KEY
        api: openai-completions
        baseURL: https://image.yydsapi.uno
        models:
          - id: deepseek-v4.1-flash
            name: deepseek-v4.1-flash
            input:
              - text
              - image
            reasoningEfforts:
              high: high
              max: max
            maxTokens: 384000
          - id: deepseek-v4.1-flash-1017
            name: deepseek-v4.1-flash-1017
            maxTokens: 384000
            input:
              - text
              - image
            reasoningEfforts:
              high: high
              max: max
```

供应商概览：

| 供应商 id | 显示名 | 协议 `api` | `baseURL` | 凭据名 | 模型 |
|-----------|--------|------------|-----------|--------|------|
| `zy-api-a` | （默认） | `openai-completions` | `https://image.yydsapi.uno` | `ZY_API_A_API_KEY` | `grok-4.6`、`grok-4.7` |
| `zy-api-o1` | `zy-api-gpt` | `openai-responses` | `https://image.yydsapi.uno` | `ZY_API_O1_API_KEY` | `gpt-6.2-sol`、`gpt-6.3-astra` |
| `open-design` | Open Design (Responses) | `openai-responses` | `https://amr-link.open-design.ai/v1` | `OPEN_DESIGN_API_KEY` | `deepseek-v4.1-flash` |
| `open-design-chat` | Open Design (Chat) | `openai-completions` | `https://amr-link.open-design.ai/v1` | `OPEN_DESIGN_API_KEY` | `deepseek-v4.1-flash` |
| `command-code` | （默认） | `openai-completions` | `https://api.commandcode.ai/provider/v1` | `COMMAND_CODE_API_KEY` | `deepseek/deepseek-v4.1-flash`、`...-flash-fast` |
| `command-code-response` | Command Code (Responses) | `openai-responses` | `https://api.commandcode.ai/provider/v1` | `COMMAND_CODE_API_KEY` | 同上两个 |
| `zy-api-ds` | （默认，**当前默认模型走这里**） | `openai-completions` | `https://image.yydsapi.uno` | `ZY_API_DS_API_KEY` | `deepseek-v4.1-flash`、`deepseek-v4.1-flash-1017` |

要点：

- `apiKeyEnv` 只写凭据引用名，密钥本身存 `~/.dsh/.credentials.yaml` 的 `refs`。
- 手工声明的路由必须给出 `api`、`baseURL` 与非空 `models` 列表。
- `reasoningEfforts` 的键是选择器里显示的等级，值是该等级在协议中实际发送的拼写：
  `openai-responses` 通道通常把 `off` 发成 `none`，`openai-completions` 通道直接发 `off`。
- `retryPolicy` 由 `dsh-llm-retry` 执行，省略时默认 normal 模式、最多重试 5 次；本机 `zy-api-a` 与 `zy-api-o1` 显式写了 3 次及退避参数。
- `zy-api-a` 的 `compat` 指定 `thinkingFormat: openai` + `supportsReasoningEffort: true`。

### 1.3 同文件里的其他界面 / 行为设置

| 行 id | 当前 config | 说明 |
|-------|-------------|------|
| `ui-settings-general` | `welcomeNoticeVersion: 2026-08-13.1` | 欢迎提示已读版本 |
| `ui-chat` | `transcriptView: standard`、`performanceUsage: detailed` | 对话记录视图与用量显示 |
| `ui-settings` | `enabled: true` | 设置面板启用 |
| `ui-settings-account` | `version: 1`、`step: done`、`usage: detailed`、`developerTools: true`、`purpose: null`、`process: standard`、`completion: api-key` | 账号/引导流程已完成状态 |
| `ui-theme` | `preference: dark` | 深色主题 |
| `browserskill` | 见下方 | 浏览器技能插件配置 |
| `agent-preset-registry` | `default: standard`、`selectedDefault: standard` | 默认 agent 预设 |
| `dsh-web-tools` | 见下方 | 联网工具路由配置 |
| `plugin-market` | `indexes`: jsDelivr `dsh-plugin-catalog`、`dshopen.org`、`aaamechanic.github.io/dsh-plugin-market` | 插件市场索引源 |
| `ui-cua` | `enabled: true`、`blockSystemInput: false` | 界面操控（CUA）已启用，不阻断系统输入 |

`browserskill` 当前配置：

```yaml
- id: browserskill
  config:
    bskPath: C:/Users/baizhicong/.local/bin/bsk.exe
    defaultTimeoutMs: 120000
    maxSessions: 5
    observationEnabled: true
    thumbnailIntervalMs: 1500
    idleIntervalMs: 8000
    lazyTools: true
```

> 注：`@wxg-prc-cpg/browser-skill-dsh-plugin@0.7.0` 的 `config` schema 目前只声明了 `bskPath` 与 `manageDaemon` 两个键；上面其余旧键仍留在本机 patch 里，插件当前版本不会读取它们（保留不影响启动）。`manageDaemon` 在 Windows 默认 `true`。

`dsh-web-tools` 当前配置：

```yaml
- id: dsh-web-tools
  name: dsh-web-tools
  config:
    defaultProvider: exa
    fallbackOrder:
      - firecrawl
      - tavily
      - jina
    providerEnabled:
      tavily: true
      exa: true
      firecrawl: true
      parallel: true
      brave: true
      you: true
      jina: true
      searxng: true
    providerOptions:
      tavily:
        autoParameters: true
    searchRoutingPolicy: ordered
```

### 1.4 凭据键名

`~/.dsh/.credentials.yaml` 的 `refs` 下当前存在这些键（只列名字，不记值）：

| 凭据名 | 被谁引用 |
|--------|----------|
| `ZY_API_A_API_KEY` | `zy-api-a` |
| `ZY_API_O1_API_KEY` | `zy-api-o1` |
| `ZY_API_DS_API_KEY` | `zy-api-ds`（当前默认模型） |
| `OPEN_DESIGN_API_KEY` | `open-design`、`open-design-chat` |
| `COMMAND_CODE_API_KEY` | `command-code`、`command-code-response` |
| `WEB_TOOLS_EXA`、`WEB_TOOLS_TAVILY`、`WEB_TOOLS_JINA`、`WEB_TOOLS_FIRECRAWL` | `dsh-web-tools` 各家搜索供应商（插件设置/凭据读取） |
| `OPENCODE_GO_KEY`、`OPENDESIGN_CONTROL_KEY`、`COMMANDCODE_API_KEY` | 当前 `desktop` profile 的 `cordis.patch.yml` 未直接引用（供其他 profile/插件内部读取的历史键） |

请求报 `MISSING_CREDENTIAL` 时优先核对上表对应的键是否存在。

## 2. 插件（`desktop` profile）

宿主按 `package.json` 的 `dsh.profile.bundles` 加载。当前共 20 个 bundle：9 个内置 `@deepseek-ai/*` + 11 个第三方包（每个第三方包 1 个 bundle；其中 `billion-context` 在 patch 里还会额外 `insert` 出 `bili-native`、`bili-compaction-gate` 两行）。

### 2.1 内置 bundle（随桌面宿主提供，不在 profile 的 `dependencies` 里）

- `@deepseek-ai/dsh-base`
- `@deepseek-ai/dsh-web-app`
- `@deepseek-ai/dsh-desktop-host`
- `@deepseek-ai/dsh-experimental-auto-review`
- `@deepseek-ai/dsh-experimental-tool-worktree`
- `@deepseek-ai/dsh-experimental-ralph-bundle`
- `@deepseek-ai/dsh-experimental-session-titles-bundle`
- `@deepseek-ai/dsh-experimental-plugin-market-bundle`
- `@deepseek-ai/dsh-client-ui-connectors`

### 2.2 第三方插件清单（本机实装版本）

| 插件包 | 版本 | 行 id（写 `cordis.patch.yml` 时用） | 作用 |
|--------|------|-----------------------------------|------|
| `@copylee/dsh-computer-use` | 0.8.0 | `copylee-computer-use` | 看屏幕、点鼠标、敲键盘、开关应用（**仅 Windows**，本机已装） |
| `dsh-better-sidebar` | 0.35.1 | `better-sidebar` | 右侧栏：文件树 / 编辑器 / Git / 任务 / 终端 / 底部工作台 |
| `@changfenhuang/dsh-genui` | 0.18.2 | `genui` | 把 `dsh-ui` 围栏渲染成可交互组件 |
| `dsh-web-tools` | 0.6.0 | `dsh-web-tools`（并改写 `tool-web` / `web` 行） | 多供应商 `web_search` / `web_fetch` |
| `dsh-notify-me` | 1.28.13 | `notify-me` | 系统通知 / 提示音 / 标题标记，支持审批快捷裁决与外部推送 |
| `@michengai/dsh-skills-manager` | 1.5.15 | `skills-manager` | 统一管理本机与项目技能，GitHub 安装、预览更新、备份回退 |
| `@wxg-prc-cpg/browser-skill-dsh-plugin` | 0.7.0 | `browserskill` | 打包 `browser-skill` 技能，自动修复 `PATH` 并按需管理 `bsk` daemon |
| `dsh-cost-meter` | 1.9.117 | `cost-meter` | 会话/模型/调用费用与 Token 统计、余额与套餐额度 |
| `dsh-research` | 0.4.6 | `research-market` | 侧边栏科研插件市场 |
| `billion-context` | 0.1.219 | `bili-native`、`bili-compaction-gate` | 上下文压缩；接管/关闭默认压缩并调整重试白名单 |
| `dsh-rtk-optimizer` | 0.1.0 | `dsh-rtk-optimizer` | 对 `bash` 命令给 RTK 改写建议、压缩工具输出，`/rtk` 查看状态 |

`package.json` 中的实际依赖写法：

```json
{
  "dependencies": {
    "@changfenhuang/dsh-genui": "0.18.2",
    "@copylee/dsh-computer-use": "^0.8.0",
    "@michengai/dsh-skills-manager": "1.5.15",
    "@wxg-prc-cpg/browser-skill-dsh-plugin": "0.7.0",
    "billion-context": "^0.1.219",
    "dsh-better-sidebar": "0.35.1",
    "dsh-cost-meter": "1.9.117",
    "dsh-notify-me": "1.28.13",
    "dsh-research": "0.4.6",
    "dsh-rtk-optimizer": "github:sleepinginsummer/dsh-rtk-optimizer",
    "dsh-web-tools": "https://codeload.github.com/A3Boy/dsh-web-tools/tar.gz/refs/tags/v0.6.0"
  }
}
```

`billion-context` 与 `dsh-web-tools` 不在普通 npm 版本源上（前者走 `allowBuilds` 的 GitHub tarball，后者钉的是 GitHub tag `v0.6.0` 的 tarball）。`pnpm-workspace.yaml` 当前为：

```yaml
packages:
  - .
nodeLinker: hoisted
autoInstallPeers: false
minimumReleaseAgeExclude:
  - '@changfenhuang/dsh-genui@0.14.0'
  - '@wxg-prc-cpg/browser-skill-dsh-plugin@0.4.2'
  - '@michengai/dsh-skills-manager@1.5.15'
  - dsh-cost-meter@1.9.117
  - dsh-notify-me@1.28.13
allowBuilds:
  billion-context@https://codeload.github.com/ranxianglei/billion-context/tar.gz/fcc2e848486cc2152e36b6658c517fbfa51ec428: true
```

> 安装新插件时由 CLI 自动维护 `package.json` 的 `dependencies` 与 `dsh.profile.bundles`，pnpm 也可能自动往 `minimumReleaseAgeExclude` / `allowBuilds` 追加条目；这些都不要手改。

### 2.3 安装 / 更新命令（Windows）

```bash
# CLI 已在 PATH；Git Bash 可直接用 dsh，Windows 也可用完整路径
# "%LOCALAPPDATA%\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd"
dsh plugin --profile desktop list
dsh plugin --profile desktop add @changfenhuang/dsh-genui@0.18.2
dsh plugin --profile desktop add dsh-better-sidebar@0.35.1
dsh plugin --profile desktop add dsh-web-tools
dsh plugin --profile desktop add dsh-notify-me
dsh plugin --profile desktop add @copylee/dsh-computer-use@0.8.0
dsh plugin --profile desktop update <包名>
dsh plugin --profile desktop remove <包名>
```

每个 bundle 自带的 `cordis.patch.yml` 自行 `insert` 行（如 `better-sidebar`、`genui`、`notify-me`、`dsh-web-tools`、`skills-manager`、`browserskill`、`research-market`、`cost-meter`、`dsh-rtk-optimizer`、`copylee-computer-use`、`bili-native` 等）；**profile 自己的 `cordis.patch.yml` 里不要再写重复的 `insert`**，只在需要覆盖配置时写同 `id` 的条目。

### 2.4 各插件说明与踩坑

#### 1）电脑使用：`@copylee/dsh-computer-use` 0.8.0（`copylee-computer-use`）

装完直接生效：会话里多出 `computer`、`computer_batch`、`open_application`、`windows`、`ui_elements`、`clipboard`、`switch_display`、`request_access`、`app_skill` 等工具，系统提示里多出 "Computer use (Windows desktop)"。本机为 Windows，已实装；包声明 `"os": ["win32"]`。

配置项（一般用默认值，`config: {}`）：

```yaml
- id: copylee-computer-use
  name: "@copylee/dsh-computer-use"
  config:
    accessMode: per-app       # per-app（按应用授权）| allow-all（不弹审批）
    overlay: true             # 橙色光晕 + 顶部提示条（不进截图）
    hostWindow: pet           # pet 迷你进度卡片 | card 悬浮卡片 | minimize | keep
    autoScreenshot: true      # 每个动作后自动回传截图
    settleMs: 400
    maxLongEdge: 1366
    maxPixels: 1150000
    jpegQuality: 70
    typingMode: stream        # stream 分段粘贴 | type 逐字 | paste 一次粘贴
    blockedApps: []           # 例如 ["alipay"]
    nativeHelper: true        # 用 DSH 自带 koffi 在进程内截图/输入
```

踩坑：

- **别装第二个 computer-use 插件**。这类插件都抢同一批工具名（`computer`、`screenshot`…），同时装会互相顶掉甚至加载失败；之前的 `dsh-computer-use-win`、Hermes 之类一定要先停用。
- 默认 `per-app` 审批模式下模型每次要 `request_access` 列应用让你批准；会话权限为"完全权限 / 自动审查"时这一步自动通过。
- **UAC 弹窗、锁屏、以管理员身份运行的窗口点不动**（Windows UIPI 限制），这不是插件 bug。
- `nativeHelper` 首次用系统自带 `csc.exe` 编译（约 1 秒，缓存在 `%LOCALAPPDATA%\dsh-computer-use\`）；开了"智能应用控制（Smart App Control）"的机器 `csc` 可能被拦，插件会退回在 PowerShell 里跑 helper，再不行就关掉 `nativeHelper`。
- 截图会作为图片附件进会话历史，**删了仍被引用的截图会让那个会话打不开**；孤儿截图由 DSH 定期清理。

#### 2）侧边栏：`dsh-better-sidebar` 0.35.1（`better-sidebar`）

右侧栏 + 底部工作台：文件树（git 颜色、全局搜索、拖拽上传、多选打包下载、右键"添加到对话"）、可编辑的 CodeMirror、Markdown+Mermaid 预览、Git 面板（含只读提交图、AI 提交信息）、任务/子代理拓扑、终端、上下文中心、划选快捷浮层等。宿主版本要求见包内 `engines.dsh`：`>=0.3.0-rc.1 <0.4.0`（本机 0.3.0-rc.3 满足）。

- 设置入口：左下角更多 → 设置 → 侧边卡片；或侧边栏主页 → 更多 → 侧边栏设置。
- 该 bundle 自带 `!!js` 守卫：若已有其他已启用的 entry 挂了 `dsh-better-sidebar`，本行会自动 `disabled`。**不要**在 profile 的 `cordis.patch.yml` 里再手写 `insert`，否则会出现"两个侧边栏"。
- 覆盖配置时同 `id: better-sidebar` 写 `config`，例如 `listLimit`（文件树单层读取上限，默认 1000）：

```yaml
- id: better-sidebar
  name: dsh-better-sidebar
  config:
    listLimit: 1000
```

- **`fs` 路由没有工作区包含校验**：宿主用户能读写的路径它都能读写，只靠操作系统权限兜底，等同本地 shell 权限。
- 终端由 DSH 自身提供；底部提示 "host provides no terminal capability" 说明该部署没挂 terminal controller。
- 升级后偏好"丢了"其实是存在 `better-sidebar` 挂载行上（老 `settings.yaml` 会一次性迁移，不反向覆盖）。
- 遇到 pnpm 11 报 `Ignored build scripts`，到 `~/.dsh/profiles/desktop` 里跑 `pnpm approve-builds`。

#### 3）生成式 UI：`@changfenhuang/dsh-genui` 0.18.2（`genui`）

包名必须是 **`@changfenhuang/dsh-genui`**（无 scope 的 `dsh-genui` 是另一套 Vue/OpenTiny 实现，peer 依赖不匹配，装了会直接失败）。

装完会多出：`render_ui`、`validate_dsh_ui` 两个工具、一个 `genui` 技能，浏览器端把 ```` ```dsh-ui ```` 围栏渲染成 stat / table / chart / mermaid / plot / quiz / panel 等组件。

```yaml
- id: genui
  name: "@changfenhuang/dsh-genui"
  config:
    renderUiTool: true    # 关掉就不注册 render_ui 工具，围栏和 panel 照常工作
    fenceFeedback: true   # 围栏 JSON 校验失败时，同一轮把错误回给模型让它自己改
```

踩坑：

- 从老组织名迁过来要清干净：v0.9.2 之前是 `@omdsh-dev/dsh-genui`，先移除再装新的，否则两个一起挂。
- **别用 `link:` 装刚 clone 的目录**：`link:` 不会打包/解析 peer 资源（mermaid、three.js、React），会缺件；`link:` 只用于本地开发。
- 围栏语言必须严格是 `dsh-ui`，body 必须是合法 JSON；渲染不出来先看控制台有没有 `[genui] client active; fence-channel=dom`，没有＝客户端没加载（刷新/重装），有＝围栏写错了（用 `validate_dsh_ui` 先验）。
- ECharts / Mermaid / 3D 引擎首次用到时才懒加载，第一次会有一两秒空白；换版本或清缓存后硬刷新一次。
- pnpm 11 的 `minimumReleaseAge` 会拦 24 小时内发布的新版本；看到 "minimum release age" 报错时等 24h 或保留 `pnpm-workspace.yaml` 里的排除项。

#### 4）联网：`dsh-web-tools` 0.6.0（`dsh-web-tools` + 改写 `tool-web` / `web`）

本机从 GitHub tag `v0.6.0` 的 tarball 安装（`https://codeload.github.com/A3Boy/dsh-web-tools/tar.gz/refs/tags/v0.6.0`）。

它的 bundle patch 做三件事：

1. 把 DSH 默认禁用的 `tool-web` 行重新启用并整块重写配置（`search: true`、`fetch: true`、查询/结果/超时/输出上限等）；
2. 把 `web` 行的 `searchProvider` / `fetchProvider` 指向 `dsh-web-tools` / `dsh-web-tools-fetch`；
3. `insert` 出 `id: dsh-web-tools` 的插件行。

profile 的 `cordis.patch.yml` 只覆盖了插件行自身配置（见 1.3 的 `defaultProvider: exa`、回退顺序 `firecrawl → tavily → jina`、`searchRoutingPolicy: ordered`、8 家 `providerEnabled` 全开、Tavily `autoParameters: true`）。

踩坑：

- **不要在 `cordis.patch.yml` 里单独覆盖 `tool-web`**。patch 的 `config` 是整块替换、不深合并，少写一个键就回落默认值；尤其 `fetch: true` 决定 `web_fetch` 工具本身是否注册。非要改就照抄插件的完整块（含 `disabled: false` 与 `tool-web` 的全部键）。
- 搜索供应商的 API Key 走 DSH credentials / 设置页（`WEB_TOOLS_EXA`、`WEB_TOOLS_TAVILY`、`WEB_TOOLS_JINA`、`WEB_TOOLS_FIRECRAWL` 已在 `.credentials.yaml`）。
- 若启用 SearXNG，务必在 `settings.yml` 的 `search.formats` 加 `- json` 再重启容器，否则报 `no usable provider` / 403。
- 小红书 / X 使用独立浏览器 profile（CDP 直连本地 Edge/Chrome），不需装扩展或 Playwright，但要求该浏览器已登录；登录失效会明确报 `login wall` / `search-restricted`。
- 升级：`dsh plugin --profile desktop update dsh-web-tools`；本地路径/软链装过出现缓存问题时在 profile 目录跑一次 `pnpm install`。

#### 5）通知提醒：`dsh-notify-me` 1.28.13（`notify-me`）

离开 DSH 页面也能在"需要你裁决"或"后台回复完成"时提醒：系统通知 + 提示音 + 标签页标题标记，支持外部推送（Discord / Bark / Gotify / 飞书群机器人 / Server酱 / WxPusher / 自定义 Webhook）。

打包的 `cordis.patch.yml` 默认配置要点：

```yaml
- id: notify-me
  name: dsh-notify-me
  config:
    allowedOrigins: []
    gateway:
      target: ''
      credentialsFile: ''
      headers: {}
    hostFallback:
      enabled: false
      target: ''
      credentialsFile: ''
      events: ['turn/end', 'approval/asked']
      includeSubagents: false
      turnEndThrottleMs: 15000
      titlePrefix: 'DSH'
      language: 'auto'
      pageLeaseMs: 60000
      healthPath: '/__dsh-notify-me/host-fallback'
    relay:
      enabled: false
      path: ''
      target: ''
      credentialsFile: ''
      snippetLimit: 3000
      bodyTemplate: ''
    winToast:
      enabled: true     # Windows 原生 toast 默认开启
```

- 日常开关在 **设置 → Notify me**（首次安装后刷新一次页面出现）。总开关、系统通知/提示音/音量、页面打开时是否也提醒、当前对话不弹、子代理会话不提醒、点击通知回到对话等。
- **Windows 原生 toast**：宿主默认通过 WinRT 发通知——审批两条带「同意 / 拒绝」按钮，"需要你" / "回复完成"不带按钮；首次发送时在当前用户 HKCU 注册协议处理器与 AppUserModelId（含 IconUri），不需要管理员权限。`winToast.enabled: false` 可关掉，全走页面通知通道。
- 高级设置里的外部推送和同源 relay 走 `gateway` / `hostFallback` / `relay`；网关凭据用 `credentialsFile` 指向权限 0600 的 JSON，不要写进 patch 文件。
- 多个 DSH 客户端同时在线可能各弹一次；若 profile 未装配 `dsh-client-ui-session` 退化为只有设置卡、不发通知。

#### 6）技能管理：`@michengai/dsh-skills-manager` 1.5.15（`skills-manager`）

统一管理本机与项目技能：从 GitHub 安装、预览更新、备份回退；插件签名页在「插件 → 已安装 → Skills Manager」，技能管理入口在「设置 → 技能」。`README` 提到主界面侧边栏「插件 → Skills Manager 详情页」可开启侧栏直达入口，主工作区以 960px 居中展开完整面板；无论是否开启，DSH 原有「设置 → 技能」入口始终保留，两处数据实时同步。

- 它会把多个 Agent 工具（DSH / Cursor / Codex / OpenCode 等）的技能目录统一登记管理，支持按技能来源与工具查看安装位置。
- 升级后刷新页面；更新插件后建议重启 DSH。

#### 7）浏览器技能：`@wxg-prc-cpg/browser-skill-dsh-plugin` 0.7.0（`browserskill`）

打包官方 `browser-skill` agent skill，自动把 `~/.local/bin` 修进 `PATH`，并提供按需的 `bsk` CLI / 浏览器扩展安装引导。实际通过 DSH 的 shell 工具执行 `bsk open / click / fill / sync / close` 等命令，`bsk` daemon 会按 `DSH_SESSION_ID` 自动隔离会话作用域。

- 本机 `bsk.exe` 在 `C:/Users/baizhicong/.local/bin/bsk.exe`，已配置 `bskPath` 指向它。
- Windows 上 `manageDaemon` 默认 `true`：DSH Desktop 运行在 Job Object 里，`bsk` 自己脱离启动会报 `os error 5`，所以由插件以 `bsk daemon start --foreground` 隐藏控制台子进程方式托管 daemon；升级 `bsk` 后要重启 DSH 让前台 daemon 重启到新二进制。
- 更新插件：`dsh plugin --profile desktop update @wxg-prc-cpg/browser-skill-dsh-plugin --latest`，然后重启 profile。
- 若技能未安装成功，可在会话里跑 `/browser-skill` 按引导安装 `bsk` 与浏览器扩展；扩展只由用户本人安装，不要 `sudo`。

#### 8）费用统计：`dsh-cost-meter` 1.9.117（`cost-meter`）

按会话、模型和调用查看费用与 Token 用量，集中显示账户余额、套餐额度和预算；支持 API 费用与 Plan 等值费用分开统计、多厂商定价（内置 170+ 模型 ID 价格目录与自动匹配）、峰谷提醒、侧栏和输入区独立显示设置。支持的 Coding Plan 订阅额度查询（19 家）包含 OpenKodo、Ollama Cloud、WorkBuddy 官方积分、OpenDesign、小米 MiMo、SCNet、火山方舟、千问 Token Plan、阿里云等。设置入口在「设置 → Cost（费用）」。

- 余额/额度密钥优先走宿主环境变量或设置页录入；不要写进仓库文档。
- 价格目录可官方同步；额度卡片里的隐藏项可在 "Hidden quotas" 恢复。

#### 9）科研插件市场：`dsh-research` 0.4.6（`research-market`）

侧边栏的精选科研插件目录（文献检索、参考文献管理、写作与审稿类插件），一键装到当前 profile。目录数据来自 `dsh-research.com` 的同一份 JSON。入口：「侧边栏 → Curated research plugins」「插件 → 已安装 → dsh-research」「设置 → Research plugins」。

#### 10）上下文压缩：`billion-context` 0.1.219（`bili-native` + `bili-compaction-gate`）

上下文压缩插件（小上下文窗口也能跑长会话）。其 bundle patch 会：

- `insert` 两行：`bili-native`（包名 `billion-context`）与 `bili-compaction-gate`（包名 `billion-context/dsh-compaction-gate`）；
- 把宿主 `compaction-basic` 设为 `auto: false`，把 `command-compact` 设为 `disabled: true`，并给 `preset-standard` / `preset-ptc` / `preset-minimal` / `preset-cordis` 注入 `biliBasicCompactionPolicy`；
- 给 `llm-deepseek`、`llm-deepseek-account` 补上包含 `MALFORMED_RESPONSE` 的 `retryPolicy.retryableCodes`。

踩坑：

- **不要停用 `bili-compaction-gate` 这一行**：它承载预设等待的服务，停掉会让预设一直 pending；要卸载就从 `dsh.profile.bundles` 移除 `billion-context`（`dsh plugin --profile desktop remove billion-context`）。
- 想恢复 `/compact` 命令可在 profile patch 写 `- id: command-compact` + `disabled: false`，但该命令走宿主压缩调用，bili 的 wire guard 仍会拒绝。

#### 11）RTK 优化：`dsh-rtk-optimizer` 0.1.0（`dsh-rtk-optimizer`）

Host 拦截器，不注册模型工具，全局挂在两个工具事件上：

- `tools/pre-execute`：`bash` 调用时若本机有 `rtk` 二进制（`rtk rewrite <command>`），`mode: suggest`（默认）在结果末尾附注 `[rtk-optimizer] rtk suggests: ...`；`mode: rewrite` 会 deny 一次并在错误反馈里给出改写后的命令（同一命令 30s 内只 deny 一次）。
- `tools/post-execute`：对成功返回的 `bash` / `grep` / `read` 文本输出按配置压缩（`readCompaction` 等可单独开关）。
- 命令：`/rtk [show|verify|stats|clear-stats|reset|set|help]`，可运行时切 `mode`、`enabled`、`guardWhenRtkMissing`、`readCompaction`。
- 本机装的是 `github:sleepinginsummer/dsh-rtk-optimizer` 源；`rtk` 未安装时原命令原样执行（`guardWhenRtkMissing: true`），探测结果缓存 60s。

### 2.5 通用踩坑

- **装完宿主侧立刻生效，客户端要硬刷新**：桌面窗口里按 `Ctrl+Shift+R`（或重启应用），否则已打开的页面看不到新插件（尤其 better-sidebar / genui / computer-use 的设置卡）。
- **改了 `cordis.patch.yml` 要重启 DSH**；界面里的设置项是热写入（volatile），保存即生效，不用重启。
- **命令行认 entry id，不认包名**：用 agent 的 plugin 管理工具做 `set_plugin` / 停用时，`target` 要写 `include:copylee-computer-use`、`include:genui`、`include:better-sidebar`、`include:dsh-web-tools`、`include:browserskill` 等（来自各 bundle 的 `insert` 行 id）。
- **插件"装了但没反应"先查三件事**：宿主版本是否满足插件 `engines.dsh`、profile 是不是 `desktop`、页面有没有刷新。
- 同 `id` 的 patch 条目会**整块替换** `config`（不深合并）；改任何插件配置前先看它 bundle 自带的 `cordis.patch.yml`，把要保留的键全部重述。
- 代理环境下 `github:` 依赖可能拉不动：`dsh-web-tools` / `dsh-rtk-optimizer` / `billion-context` 都走 GitHub，先配好 pnpm/HTTP_PROXY（见 `dev_env.md` 的代理章节）再装。
- **凭据只写引用名**：配置里出现的是 `ZY_API_*` 等名字，密钥在 `~/.dsh/.credentials.yaml`，不要复制到项目文档或提交到仓库。
