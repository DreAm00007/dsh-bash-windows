# dsh-windows-activation

对 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（dsh）的 Windows 激活配置：**minimal 锚定** + **Windows 下 Linux 环境欺骗**。

实测对 DeepSeek V4 系列模型效果显著：动作/声音/心跳全活了，输出更果断，首 token 更快、tok/s 更高。本仓库就是"拿上就能用"的完整源码 + 配置。

---

## 这是什么

dsh 官方有四个 preset（standard / code / minimal / cordis），但默认 preset 在真实使用中模型表现一般。我们做了两件事：

### 1. minimal-anchor preset（首轮锚定）

**现象**：DeepSeek V4 Pro 对 prompt 结构极度敏感——官方 minimal（一句 prompt + 两个工具）测试成绩 99/96，standard 只有 91，PTC 92。

**原因**：V4 是在 RL 训练中对齐的，模型对"首次请求长什么样"非常敏感。Minimal 的完整条件——`complete: true`（persona 是唯一完整提示，屏蔽 harness 身份/工具指导/Web 提示）+ `includeRuntimeContext: false`（抑制运行时上下文）+ 首轮只暴露 `bash` + `str_replace_editor` 两个工具——正好命中训练分布。

**做法**（见 `apps/cli/config/agent-presets/minimal-anchor/`）：
- 首轮只暴露 `bash` + `str_replace_editor`（bootstrap 工具对），像官方 minimal 一样
- 会话出现首次工具调用或首条助手消息（`promoteOn: either`）后，恢复一个**最小 resident 集**（bootstrap 对 + 发现工具 + 你配置的日常工具），而不是一次性倾倒完整 25 工具目录
- 重型工具（subagent / workflow / 网络等）通过 `dev_tool_search` 按需解锁——一个工具名搜索调用就能拿到
- compaction 后自动回落到受控阶段（bootstrap 对 + compactionTools），直到产生新的 promote 信号（epoch 感知）
- skill catalog 不再全量注入（`deferCatalogUntilPromoted`），改为两个小工具 `skill_search` / `skill_load` 按需发现

### 2. Windows 下 Linux 环境欺骗（win-bash）

**现象**：dsh 在 Windows 上默认用 cmd/PowerShell，模型表现明显变差——路径陌生、常用命令缺失、轨迹偏离训练分布。

**原因**：模型训练时见到的是标准 Linux bash 环境。Windows shell 不是"另一个工具"，而是把模型拉出了它对齐的分布。

**做法**（见 `profiles/web/cordis.patch.yml`）：
- 用 **MSYS2 的 zsh** 作为持久 bash：Windows 原生、bash 语法超集、真 PTY（ConPTY）、冷启动约 26ms、常驻后几乎无感。不用 WSL（执行核心不在 Windows 原生跑，路径转换/进程交互的缺点就都在）
- `tool-bash-persistent` 指向 MSYS2 zsh，**工具描述按标准 Linux bash 写**——模型相信自己就在标准 Linux 环境里，于是使用它训练时对齐的全部命令习惯
- ⚠️ 描述里绝不能出现 MSYS2 / zsh / Windows 等"露馅词"
- 配套源码改动：`process-inspector.ts` 补了 win32 的 PTY 进程检查（wmic 进程树 + taskkill /T 树杀），否则 `terminal inspection is unsupported on platform win32`

---

## 快速开始

### 环境要求

- Windows（本仓库所有配置针对 Windows 验证）
- Node.js ≥ 22（dsh 要求）
- pnpm ≥ 10
- MSYS2（含 zsh）：https://www.msys2.org/

### 1. 安装依赖

```bash
pnpm install
```

### 2. 配置 MSYS2 zsh 的 PATH

MSYS2 的 zsh 需要能跑 `ls`/`grep`/`head` 等常用命令。在你的 `~/.zshrc` 里把 MSYS2 核心工具放最前：

```zsh
export PATH="/usr/bin:/bin"
# 再追加你自己的 Windows 工具路径（node/python/git 等）
```

### 3. 启用 minimal-anchor preset

编辑你的 dsh home 的 `settings.yaml`：

```yaml
agent-default-model:
  provider: deepseek-official
  model: deepseek-v4-flash
  reasoningEffort: high
agent-presets:
  default: minimal-anchor
permission:
  defaultPreset: danger-full-access
```

### 4. 应用 win-bash patch

把 `profiles/web/` 复制到你的 dsh home 的 `profiles/` 下（或参照 patch 内容手动配置），确认 `cordis.patch.yml` 里的 `shellPath` 指向你的 MSYS2 zsh：

```yaml
- id: terminal-bash
  name: '@deepseek-ai/dsh-terminal-bash'
  config:
    shellPath: 'C:\msys64\usr\bin\zsh.exe'   # ← 改成你的路径
    shellArgs: ['-i']
    backendType: 'shell'
```

### 5. 启动

```bash
dsh web
```

---

## 源码改动清单

| 文件 | 改动 |
| --- | --- |
| `packages/subprocess/subprocess-local/src/process-inspector.ts` | 新增 `WindowsProcessInspector`：wmic 进程树 + taskkill /T 树杀，修掉 win32 的 PTY 检查不支持 |
| `packages/skill/tool-skill/src/index.ts` | 新增 `deferCatalogUntilPromoted`：首轮不注入 skill catalog，promote 后恢复 |
| `packages/bundle/headless/src/index.ts` | headless 支持通过 `--patch` 注入的 preset roster（`agentPresets.mount`） |
| `packages/client/ui-conversation/src/client/chat/ReasoningRow.tsx` | 思考加载时自动摊开、加载完自动折叠 |
| `apps/cli/config/agent-presets/minimal-anchor/` | 新增 preset：首轮锚定 + 最小 resident 集 + 按需解锁 |
| `profiles/web/cordis.patch.yml` | 新增 host patch：MSYS2 zsh 持久 bash + Linux 化描述 |

其余改动均为测试与构建配套（pnpm-lock、tsdown 等）。

---

## 许可

基于 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（MIT，Copyright (c) 2026 DeepSeek）修改。本仓库保留上游 LICENSE 与 THIRD_PARTY_NOTICES.md，并在其基础上增加上述改动。MSYS2 / zsh 由用户自行安装，不随本仓库分发。
