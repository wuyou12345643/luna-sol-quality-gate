# Luna Worker 与 Sol 质量门禁

下载本仓库后，在 Codex 中打开**仓库根目录**并新建聊天，即可在支持自定义子代理的本地 Codex 客户端中使用项目级 `luna_worker`。它只接收范围明确、可独立完成的委派任务；主控负责整合和最终验收。

## 快速使用

1. 在 GitHub 选择 **Code → Download ZIP** 并解压完整仓库，或运行 `git clone https://github.com/wuyou12345643/luna-sol-quality-gate.git`。
2. 在 Codex 中打开解压或克隆后的 **`luna-sol-quality-gate` 仓库根目录**，保留隐藏的 `.codex` 和 `.agents` 目录，新建聊天。
3. 需要委派时，在支持自定义子代理的界面中选择 `luna_worker`，或直接要求：“请让 `luna_worker` 完成这个边界清晰的子任务，并由主控检查实际产物后汇总。”简单任务由主控直接完成。
4. 如需完整的 Sol 验收流程，在聊天中调用 `$luna-sol-quality-gate`；主控模型需要你自行选择和确认，Skill 不会自动切换模型。

项目级 Agent 位于 [`.codex/agents/luna-worker.toml`](.codex/agents/luna-worker.toml)，配置为 `gpt-5.6-luna`、`max`；项目级 Skill 位于 [`.agents/skills/luna-sol-quality-gate/SKILL.md`](.agents/skills/luna-sol-quality-gate/SKILL.md)。下载和打开仓库不会自动启动工作者，是否派遣及派遣数量由实际任务决定。

若找不到 Agent，请确认当前工作目录是**仓库根目录**、隐藏目录未丢失，并在新聊天中重试；模型是否可用及界面显示方式仍取决于账号和客户端。仅浏览 GitHub 页面、下载后打开 README，或打开其他项目，都不会加载这个项目级 Agent。它也不会出现在插件目录中。[官方自定义 Agent 文档](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [官方 Skill 文档](https://learn.chatgpt.com/docs/build-skills)

## 在其他项目中使用

将 [`v1/agents/luna-worker.toml`](v1/agents/luna-worker.toml) 复制到个人 `~/.codex/agents/luna-worker.toml`；如需质量门禁 Skill，再把 [`v1/skills/luna-sol-quality-gate`](v1/skills/luna-sol-quality-gate/) 安装到当前 Codex 识别的用户 Skill 目录。遇到同名文件时先比较内容，保留已有自定义配置。新建聊天或重启 Codex 后检查是否生效。

## 版本与协作示意

- [v1](v1/) 保留原始的个人安装包。
- [v2](v2/) 保留项目级 Agent 包及其说明；**v2 是打包方式的版本号，不是名为 `luna_worker_v2` 的另一个 Agent**。只复制 v2 目录时，应在 Codex 中打开该目录；从本仓库完整下载时，按上面的步骤打开仓库根目录即可。

![主控制定方案、分派任务并最终验收，三个工作者分别交付产物的示意图](v2/docs/images/controller-three-workers.png)

图中的“1 个主脑 + 3 个工作者”只是协作示例，并不表示 Codex 会自动创建三个代理。质量门禁是指令流程，不能替代实际验收、CI 或权限控制。
