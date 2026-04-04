
# 🤖 Jules 自动代码反馈 

这是一个基于事件驱动的高级 GitHub Actions 工作流。它旨在完美衔接你现有的 CI/CD 流程，通过自动折叠旧评论、自动召唤 AI 代码审查员，并使用大语言模型（LLM）精准过滤无用通知，为你打造一个干净、智能、无噪音的 Pull Request 审查体验。

## ✨ 核心亮点

* 🚀 **零等待 & 零浪费 (事件驱动)**：不使用低效的轮询等待机制。它会静默监听底层的 `check_run` 事件，**只有在所有官方 CI 检查（Lint, Test, Build等）全部完美通过后**才会触发，为你节省 100% 的 Action 计费时长。

* 🧹 **物理清场 (自动折叠旧评论)**：每次更新代码（Push/Sync）并通过检查后，自动将上一次遗留的 AI 评论折叠并标记为 `RESOLVED`，保持 PR 页面清爽。

* 🤖 **自动召唤 AI 矩阵**：在战场清理完毕后，自动发送指令（如 `/gemini review`）唤醒你在仓库中集成的 AI Reviewer。

* 🎯 **智能评论狙击手 (Kimi K2 赋能)**：告别 AI 机器人的无效消息轰炸（例如“正在审阅”、“收到指令”）。内嵌调用 **NVIDIA NIM (Kimi K2)** 作为高精度文本分类器，只有当 AI 给出了**实质性的代码建议或发现了 Bug** 时，才会动态生成专属话术并 `@` 目标开发者。

## ⚙️ 运行流程图

1. 开发者提交代码 / 更新 PR。

2. 基础 CI/CD 管道开始运行（代码检查、单元测试等）。

3. 基础 CI 全部显示为 `success`。

4. 本工作流被触发 ➡️ 折叠旧的 Review 评论 ➡️ 发送 `AI_COMMANDS` 召唤 AI。

5. AI 机器人开始在 PR 中回复。

6. 本工作流的【智能狙击手】截获评论 ➡️ Kimi K2 鉴别评论是否有价值。

7. **有价值** ➡️ 自动引用评论内容并 `@` 目标用户，提醒查看代码反馈。

8. **无价值** ➡️ 静默丢弃，不产生通知噪音。

## 🛠️ 安装与配置指南

将 `.github/workflows/jules-auto-fix.yml` 文件放入你仓库的 `.github/workflows/` 目录中。为了让它正常工作，你需要在 GitHub 仓库中进行以下配置：

### 1. 修改文件中的自定义配置区 (env)

打开 `jules-auto-fix.yml` 文件，你可以直接修改以下顶层环境变量：

```yaml
env:
  # 目标被通知的用户名称（无需加 @，当发现有价值的代码审查时会 @ 这个人）
  TARGET_USER: "jules"
  
  # 需要在 PR 准备就绪时触发的 AI 命令 (JSON 数组格式)
  AI_COMMANDS: '["/gemini review"]'
```

### 2. 配置 Repository Variables（仓库变量）

进入你仓库的 **Settings -> Secrets and variables -> Actions -> Variables** 标签页，添加以下变量：

* `USER_NAME`：填入你自己的 GitHub 账号用户名。此账号将被加入防死循环白名单，避免机器人误判导致的无限套娃回复。

### 3. 配置 Repository Secrets（仓库机密）

进入你仓库的 **Settings -> Secrets and variables -> Actions -> Secrets** 标签页，添加以下密钥：

* `NVIDIA_API_KEY`：你的 NVIDIA NIM API 密钥（用于调用 `moonshotai/kimi-k2-instruct-0905` 模型进行智能评论分类）。

* `MY_PERSONAL_TOKEN`：你的 GitHub Personal Access Token (PAT)。

  * **为什么需要 PAT？** 因为 GitHub Actions 默认的 `GITHUB_TOKEN` 权限无法跨 Workflow 触发其他机器人的响应，也无法使用 GraphQL API 折叠评论。

  * **权限要求**：需赋予 `repo` (读写 PR 和 Issue) 相关权限。

## 🧪 测试模式

如果你想测试【智能狙击手】是否配置成功，白名单内的账号（如配置在 `USER_NAME` 里的账号）可以在 PR 中发布一条包含 `Mock AI Review` 关键词的评论。这将会强制绕过白名单拦截机制，直接触发 NVIDIA NIM API 进行处理和测试。

---
*Built for a noise-free, highly automated developer experience.*
