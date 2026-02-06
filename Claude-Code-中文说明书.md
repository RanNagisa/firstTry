# Claude Code 中文说明书

> Claude Code 是 Anthropic 官方推出的 AI 编程助手 CLI 工具，能够直接在终端中帮你编写代码、修复 Bug、管理 Git、执行命令等。

---

## 目录

- [一、安装与启动](#一安装与启动)
- [二、基本用法](#二基本用法)
- [三、CLI 命令参数](#三cli-命令参数)
- [四、交互模式](#四交互模式)
- [五、斜杠命令](#五斜杠命令)
- [六、快捷键](#六快捷键)
- [七、权限模式](#七权限模式)
- [八、会话管理](#八会话管理)
- [九、项目记忆 (CLAUDE.md)](#九项目记忆-claudemd)
- [十、Settings 配置](#十settings-配置)
- [十一、Hooks 自动化钩子](#十一hooks-自动化钩子)
- [十二、Skills 自定义技能](#十二skills-自定义技能)
- [十三、MCP 服务器](#十三mcp-服务器)
- [十四、IDE 集成](#十四ide-集成)
- [十五、高级功能](#十五高级功能)
- [十六、最佳实践](#十六最佳实践)
- [十七、常见问题](#十七常见问题)

---

## 一、安装与启动

### 安装

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex

# Homebrew (macOS)
brew install --cask claude-code

# WinGet (Windows)
winget install Anthropic.ClaudeCode
```

### 首次启动

```bash
cd 你的项目目录
claude
```

首次运行会提示登录，登录后即可使用。

### 更新

```bash
claude update
```

---

## 二、基本用法

### 启动交互会话

```bash
claude                          # 进入交互模式
claude "帮我重构这个函数"         # 带初始提示进入交互模式
```

### 单次查询（非交互）

```bash
claude -p "解释一下这段代码"                   # 输出后自动退出
cat error.log | claude -p "分析这个错误日志"    # 通过管道传入内容
```

### 继续上次对话

```bash
claude -c                       # 继续最近一次会话
claude -r "功能开发"             # 按名称恢复指定会话
```

---

## 三、CLI 命令参数

| 参数 | 说明 | 示例 |
|------|------|------|
| `--model` | 指定模型 | `claude --model opus` |
| `-p, --print` | 非交互模式 | `claude -p "查询"` |
| `-c, --continue` | 继续上次对话 | `claude -c` |
| `-r, --resume` | 恢复指定会话 | `claude -r "会话名"` |
| `--permission-mode` | 设置权限模式 | `claude --permission-mode plan` |
| `--tools` | 限制可用工具 | `claude --tools "Read,Edit,Bash"` |
| `--add-dir` | 添加额外目录 | `claude --add-dir ../libs` |
| `--max-turns` | 限制最大轮次 | `claude -p --max-turns 3 "查询"` |
| `--max-budget-usd` | 设置花费上限 | `claude -p --max-budget-usd 5.00 "查询"` |
| `--output-format` | 输出格式 | `claude -p --output-format json "查询"` |
| `--append-system-prompt` | 追加系统提示 | `claude --append-system-prompt "使用中文回答"` |
| `--system-prompt` | 替换系统提示 | `claude --system-prompt "你是Python专家"` |
| `--chrome` | 启用 Chrome 浏览器集成 | `claude --chrome` |
| `--init` | 初始化项目 CLAUDE.md | `claude --init` |
| `--debug` | 调试模式 | `claude --debug` |
| `-v, --version` | 显示版本号 | `claude -v` |

---

## 四、交互模式

在交互模式中，你可以使用以下快捷输入方式：

### 快捷前缀

| 前缀 | 说明 | 示例 |
|------|------|------|
| `/` | 斜杠命令或技能 | `/compact`、`/commit` |
| `!` | 直接执行 bash 命令 | `! npm test` |
| `@` | 引用文件或资源 | `@src/app.ts`、`@github:issue://123` |

### 文件引用（@ 提及）

| 格式 | 说明 |
|------|------|
| `@文件名` | 引用整个文件 |
| `@目录/` | 引用整个目录（注意结尾斜杠） |
| `@file.ts#5-10` | 引用文件第 5-10 行 |
| `@browser` | 引用浏览器内容（需 Chrome 扩展） |
| `@terminal:名称` | 引用终端输出 |

### 多行输入

| 方式 | 快捷键 |
|------|--------|
| 快速换行 | `\ + Enter` |
| macOS | `Option + Enter` |
| 支持的终端 | `Shift + Enter` |
| 换行符 | `Ctrl + J` |

---

## 五、斜杠命令

在交互模式中输入 `/` 查看全部命令，常用命令如下：

| 命令 | 说明 |
|------|------|
| `/clear` | 清除对话历史 |
| `/compact [指令]` | 压缩上下文（可选聚焦方向） |
| `/config` | 打开设置界面 |
| `/context` | 查看上下文使用情况 |
| `/cost` | 显示 Token 用量统计 |
| `/exit` | 退出会话 |
| `/help` | 获取使用帮助 |
| `/init` | 初始化项目 CLAUDE.md |
| `/mcp` | 管理 MCP 服务器 |
| `/memory` | 编辑 CLAUDE.md 记忆文件 |
| `/model` | 切换 AI 模型 |
| `/permissions` | 查看/更新权限 |
| `/plan` | 进入计划模式 |
| `/rename <名称>` | 重命名当前会话 |
| `/resume [会话]` | 恢复或列出会话 |
| `/rewind` | 回退代码和/或对话 |
| `/stats` | 查看使用统计 |
| `/status` | 显示版本和账号信息 |
| `/theme` | 更换颜色主题 |
| `/copy` | 复制上一条回复到剪贴板 |
| `/tasks` | 管理后台任务 |
| `/todos` | 列出待办事项 |
| `/usage` | 显示套餐限额和速率限制 |
| `/vim` | 切换 Vim 模式 |
| `/hooks` | 管理钩子 |
| `/doctor` | 检查 Claude Code 健康状态 |

---

## 六、快捷键

### 通用控制

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + C` | 取消输入或中断生成 |
| `Ctrl + D` | 退出 Claude Code |
| `Ctrl + L` | 清屏 |
| `Ctrl + O` | 切换详细输出 |
| `Ctrl + R` | 反向搜索命令历史 |
| `Ctrl + G` | 在文本编辑器中打开提示 |
| `Ctrl + V` / `Cmd + V` | 粘贴剪贴板图片 |
| `Ctrl + B` | 将正在运行的任务放入后台 |
| `Ctrl + T` | 切换任务列表显示 |
| `Esc + Esc` | 回退代码/对话（检查点） |
| `Shift + Tab` / `Alt + M` | 切换权限模式 |
| `Alt + P` | 切换模型 |
| `Alt + T` | 切换扩展思考模式 |

### 文本编辑

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + K` | 删除到行尾 |
| `Ctrl + U` | 删除整行 |
| `Ctrl + Y` | 粘贴已删除文本 |
| `Alt + B` | 光标后退一个单词 |
| `Alt + F` | 光标前进一个单词 |

---

## 七、权限模式

Claude Code 提供多种权限控制级别：

| 模式 | 说明 |
|------|------|
| **Ask**（默认） | 每次工具调用都会询问 |
| **Plan** | 先展示计划，确认后再执行 |
| **Auto-Accept** | 自动接受文件编辑 |
| **Bypass** | 跳过所有确认（谨慎使用） |

### 切换方式

- 运行时：`Shift + Tab` 或 `Alt + M`
- 启动时：`claude --permission-mode plan`
- 配置文件：
```json
{
  "permissions": {
    "defaultMode": "acceptEdits"
  }
}
```

### 精细权限控制

在 `settings.json` 中配置：

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Bash(npm run test)",
      "Bash(npm run build)"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ],
    "ask": [
      "Bash(git push *)"
    ]
  }
}
```

---

## 八、会话管理

### 保存与恢复

```bash
claude -c                      # 继续最近会话
claude -r "功能名称"            # 按名称恢复会话
/resume                        # 在交互模式中选择会话
/rename "新名称"               # 重命名当前会话
```

### 检查点（回退）

- 按两次 `Esc` 打开检查点菜单
- 可以选择：回退代码、回退对话、或两者都回退
- VS Code 中：鼠标悬停在消息上会出现回退按钮

---

## 九、项目记忆 (CLAUDE.md)

CLAUDE.md 是项目级的持久化上下文，每次会话 Claude 都会读取。

### 创建方式

在项目根目录或 `.claude/` 下创建 `CLAUDE.md`：

```markdown
# 项目概览

## 技术栈
- React 18 + TypeScript
- Node.js 18
- PostgreSQL

## 开发规范
- 使用 pnpm，不用 npm
- 提交前运行测试
- 遵循 Prettier 格式化

## 重要目录结构
- API 路由在 /api
- 组件在 /components
- 工具函数在 /lib

## 注意事项
- 数据库迁移需要手动审查
```

### 模块化规则

在 `.claude/rules/` 目录下创建针对特定路径的规则：

```
.claude/rules/
├── api/
│   └── RULES.md         # 针对 /api 目录的规则
├── components/
│   └── RULES.md         # 针对 /components 的规则
└── RULES.md             # 全局规则
```

### 相关命令

```
/memory              # 编辑记忆文件
/init                # 初始化 CLAUDE.md
```

---

## 十、Settings 配置

### 配置文件位置

| 范围 | 路径 | 是否共享 |
|------|------|----------|
| 用户级 | `~/.claude/settings.json` | 否 |
| 项目级 | `.claude/settings.json` | 是（通过 Git） |
| 本地级 | `.claude/settings.local.json` | 否（被 gitignore） |

### 常用配置项

```json
{
  // 默认模型
  "model": "claude-opus-4-6",

  // 权限配置
  "permissions": {
    "allow": ["Read", "Bash(npm run test)"],
    "deny": ["Bash(rm -rf *)"],
    "defaultMode": "acceptEdits"
  },

  // 环境变量
  "env": {
    "NODE_ENV": "production"
  },

  // 始终启用扩展思考
  "alwaysThinkingEnabled": true,

  // API Key 辅助脚本
  "apiKeyHelper": "/path/to/script.sh"
}
```

### 添加 JSON Schema（IDE 提示）

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json"
}
```

---

## 十一、Hooks 自动化钩子

Hooks 可以在特定生命周期事件发生时自动执行 Shell 命令。

### 支持的事件

| 事件 | 触发时机 |
|------|----------|
| `SessionStart` | 会话开始或恢复 |
| `UserPromptSubmit` | 用户提交提示时 |
| `PreToolUse` | 工具执行前（可阻止） |
| `PostToolUse` | 工具执行成功后 |
| `PostToolUseFailure` | 工具执行失败后 |
| `PermissionRequest` | 权限对话框出现时 |
| `Notification` | Claude 需要用户注意时 |
| `SubagentStart` | 子代理启动时 |
| `SubagentStop` | 子代理完成时 |
| `Stop` | Claude 完成回复时 |
| `PreCompact` | 上下文压缩前 |
| `SessionEnd` | 会话结束时 |

### 配置示例

**编辑后自动格式化（Prettier）：**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

**桌面通知（Claude 空闲时）：**

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "notify-send 'Claude Code 需要你的关注'"
          }
        ]
      }
    ]
  }
}
```

**阻止危险命令：**

```bash
#!/bin/bash
INPUT=$(cat)
if echo "$INPUT" | jq -r '.tool_input.command' | grep -q "rm -rf /"; then
  echo "已阻止：危险命令" >&2
  exit 2  # exit 2 表示阻止执行
fi
exit 0
```

---

## 十二、Skills 自定义技能

Skills 是可复用的工作流，类似自定义斜杠命令。

### 创建 Skill

在 `~/.claude/skills/<名称>/SKILL.md`（个人）或 `.claude/skills/<名称>/SKILL.md`（项目）中创建：

```yaml
---
name: review-code
description: 审查代码质量、性能和安全性
---

请审查以下方面：
1. 代码质量和可读性
2. 性能考量
3. 安全漏洞
4. 最佳实践
5. 测试覆盖率
```

### Frontmatter 配置项

```yaml
---
name: my-skill                           # 显示名称（作为斜杠命令）
description: 技能说明                     # Claude 据此判断何时使用
disable-model-invocation: true           # 仅用户手动调用
user-invocable: false                    # 仅 Claude 自动调用
allowed-tools: Read, Grep, Bash          # 可用工具
model: opus                              # 使用的模型
context: fork                            # 在隔离子代理中运行
agent: Explore                           # 子代理类型
argument-hint: [issue-number]            # 自动补全提示
---
```

### 字符串替换

```yaml
---
name: fix-issue
---

修复 issue $ARGUMENTS[0]：
- 阅读 issue $0 的内容
- 实现修复
- 编写测试
- 提交更改
```

### 动态注入上下文

```yaml
- PR 差异: !`gh pr diff`
- 评论: !`gh pr view --comments`
```

### 调用方式

```
/skill-name              # 手动调用
/fix-issue 123           # 带参数调用
```

---

## 十三、MCP 服务器

MCP（Model Context Protocol）让 Claude 可以连接外部工具和服务。

### 添加 MCP 服务器

**HTTP 远程服务器：**
```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

**Stdio 本地服务器：**
```bash
claude mcp add --transport stdio db --env DB_URL=postgresql://localhost/mydb -- npx -y database-mcp
```

**带认证：**
```bash
claude mcp add --transport http myapi --header "Authorization: Bearer token" https://api.example.com/mcp
```

**指定作用范围：**
```bash
claude mcp add --scope project --transport http github https://api.githubcopilot.com/mcp/
```

### 常用 MCP 服务器

| 服务 | 命令 |
|------|------|
| GitHub | `claude mcp add --transport http github https://api.githubcopilot.com/mcp/` |
| Sentry | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` |
| 数据库 | `claude mcp add --transport stdio db -- npx -y @bytebase/dbhub --dsn "postgresql://..."` |

### 管理命令

```bash
claude mcp list                    # 列出所有服务器
claude mcp get github              # 查看服务器详情
claude mcp remove github           # 移除服务器
claude mcp reset-project-choices   # 重置审批选择
```

### MCP 作用范围

| 范围 | 存储位置 | 共享方式 |
|------|----------|----------|
| `local`（默认） | `~/.claude.json` | 项目特定，私有 |
| `project` | `.mcp.json` | 整个项目，版本控制 |
| `user` | `~/.claude.json` | 所有项目，私有 |

### 使用 MCP 资源

```
@server:protocol://resource/path     # 引用 MCP 资源
@github:issue://123                  # GitHub Issue
@postgres:schema://users             # 数据库 Schema
```

---

## 十四、IDE 集成

### VS Code

**安装方式：**
- 在 VS Code 扩展市场搜索 "Claude Code" 安装
- 或通过命令行安装

**主要功能：**
- 内联代码差异审查
- Plan 模式预览
- @ 文件引用
- 多会话标签页
- 检查点回退

**常用快捷键：**

| 快捷键 | 功能 |
|--------|------|
| `Cmd/Ctrl + Esc` | 切换编辑器与 Claude 焦点 |
| `Cmd/Ctrl + Shift + Esc` | 打开新会话标签 |
| `Option/Alt + K` | 插入 @ 引用 |
| `Cmd/Ctrl + N` | 新建会话 |

**设置项（VS Code Settings）：**

| 设置 | 说明 |
|------|------|
| `claudeCode.selectedModel` | 默认模型 |
| `claudeCode.useTerminal` | 使用终端模式 |
| `claudeCode.initialPermissionMode` | 权限模式 |
| `claudeCode.autosave` | 自动保存文件 |

### JetBrains IDE

支持 IntelliJ IDEA、PyCharm、WebStorm、GoLand 等。

**安装方式：**
1. 在 JetBrains Marketplace 搜索 "Claude Code Beta"
2. 安装后重启 IDE

**常用快捷键：**

| 快捷键 | 功能 |
|--------|------|
| `Cmd/Ctrl + Esc` | 打开 Claude |
| `Cmd + Option + K` / `Alt + Ctrl + K` | 插入文件引用 |

**WSL 用户设置：**
在插件设置中指定命令路径：
```
wsl -d Ubuntu -- bash -lic "claude"
```

---

## 十五、高级功能

### 扩展思考模式

让 Claude 对复杂问题进行深度推理：

```bash
# 启动时启用
claude --betas interleaved-thinking

# 会话中切换
Alt + T
```

配置始终启用：
```json
{
  "alwaysThinkingEnabled": true
}
```

### 子代理（Subagents）

Claude 可以派生专门的子代理处理复杂子任务，并行工作以提高效率。

### Headless 模式

用于脚本和 CI/CD 管线：

```bash
# JSON 格式输出
claude -p "分析代码" --output-format json

# 限制轮次和预算
claude -p --max-turns 5 --max-budget-usd 2.00 "修复所有 lint 错误"
```

### Chrome 浏览器集成

```bash
claude --chrome
```

启用后可使用 `@browser` 引用浏览器页面内容。

### 任务列表

对于多步骤任务，Claude 会自动创建任务列表：
- `Ctrl + T` 切换任务列表显示
- 任务在上下文压缩后仍然保留
- 可跨会话共享：`CLAUDE_CODE_TASK_LIST_ID=my-project claude`

---

## 十六、最佳实践

### 提示词编写

1. **具体明确**：说清楚要做什么，在哪里做
   - 好：「在 src/auth.ts 中添加 JWT 令牌刷新逻辑」
   - 差：「修复登录」

2. **提供上下文**：引用相关文件和规范
   - 「参考 @api/types.ts 中的 API Schema」

3. **给出验证标准**：让 Claude 知道如何确认完成
   - 「确保所有测试通过」

### 高效工作流

1. **用 Plan 模式处理复杂任务**：先审查方案再执行
2. **及时使用 `/compact`**：上下文快满时压缩
3. **善用 CLAUDE.md**：把项目规范写入记忆文件
4. **利用 Skills**：将重复性工作流封装为技能
5. **配置 Hooks**：自动化格式化、lint 等操作
6. **连接 MCP 服务器**：扩展外部工具能力

### 代码审查流程

```
1. 让 Claude 分析代码：claude -p "审查 src/ 目录的代码质量"
2. 使用 Plan 模式审查变更：/plan
3. 确认或请求修改
4. 查看消耗：/cost
```

### 安全注意事项

- 不要将包含密钥的文件（`.env`、`credentials.json`）提交到 Git
- 使用权限控制阻止危险命令
- 定期检查 Claude 的工具调用

---

## 十七、常见问题

### Q: 如何减少 Token 消耗？

- 使用 `/compact` 压缩上下文
- 将参考文档放入 Skills 而非对话中
- 使用子代理隔离独立任务
- 对简单任务使用 `--model haiku`

### Q: 如何让 Claude 记住项目规范？

在项目根目录创建 `CLAUDE.md` 或 `.claude/CLAUDE.md`，写入技术栈、代码规范、目录结构等信息。每次会话 Claude 都会自动读取。

### Q: 如何在 CI/CD 中使用？

```bash
# 非交互模式 + JSON 输出
claude -p --output-format json --max-turns 10 "运行测试并修复失败的用例"
```

### Q: 会话数据存储在哪里？

会话数据保存在本地 `~/.claude/` 目录中，可通过 `claude -r` 恢复。

### Q: 如何反馈问题？

- 在 Claude Code 中使用 `/help`
- 在 GitHub 上提交 Issue：https://github.com/anthropics/claude-code/issues

---

## 参考链接

| 资源 | 链接 |
|------|------|
| 官方文档 | https://code.claude.com/docs |
| 快速入门 | https://code.claude.com/docs/en/quickstart.md |
| CLI 参考 | https://code.claude.com/docs/en/cli-reference.md |
| 常见工作流 | https://code.claude.com/docs/en/common-workflows.md |
| 最佳实践 | https://code.claude.com/docs/en/best-practices.md |
| MCP 服务器目录 | https://github.com/modelcontextprotocol/servers |
| 问题反馈 | https://github.com/anthropics/claude-code/issues |

---

*本说明书基于 Claude Code 最新版本编写，内容可能随版本更新而变化。*
