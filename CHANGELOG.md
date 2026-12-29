# Changelog

## 1.1.6 — 2026-12-29

- 确认兼容 DSH **0.4.0-rc.1**：`ctx.tools.getAll()`、`ctx.tools.restrict()`、`tools/change`、`agent/created`、Cordis `{ global: true }` 监听选项均保留；本机实测 `tool_groups list` 正常（收起 66 个工具）。
- `engines.dsh` 放宽为 `>=0.2.2-rc.3 <0.5.0-0`；README 兼容性表更新（新增 DSH 0.4.x 与 0.4.0-rc.1 实测）。
- 无代码改动。

## 1.1.5 — 2026-12-21

- README 重写推广信息：新增「它解决什么问题」「前后对比」「安装」（补 `dsh plugin --profile web add github:...` 命令）、「反馈」「收录声明」（dsh-plugin.org 收录授权）；徽章版本不变。
- 无代码改动。

## 1.1.4 — 2026-12-21

- 兼容性声明写准：`engines.dsh` 由 `>=0.2.2-rc.3` 收紧为 `>=0.2.2-rc.3 <0.4.0-0`。
- README 增加「兼容性」一节：说明 DSH 0.2.x（`tools.definitions()`）/ 0.3.x（`tools.getAll()`）双兼容、`tools/change` 重算、dsh.so 的 L5 实测版本；旧版本号（1.1.1）与旧验证描述更新为 1.1.4 / 0.3.0-rc.4；dsh.so 安装徽章更新到 `0.3.0-rc.1`。

## 1.1.3 — 2026-12-15

- **修复：工具晚注册后分组不重算**。slimmer 在会话建立/插件加载时按当时的工具表解析分组；如果某个工具插件在它之后才注册工具（例如 `dsh-plugin-beyond-simulator` 的 `qxqy_*` 工具），匹配 0 个工具的组会被丢弃，之后那些工具就再也不受 `close` 约束。现在监听 `tools/change` 自动重算分组与 hidden 名单；hidden 不变时不重建 restriction，避免自激循环。
- 自测新增「工具晚注册后重算分组」场景。

## 1.1.2 — 2026-12-13

- **适配 DSH 0.3.0**：`ctx.tools.definitions()` 在新版本里改名为 `ctx.tools.getAll()`。旧调用会抛错，被 `install()` 的 try/catch 捕获后静默跳过——结果是插件加载正常、`tool_groups` 能调，但**没有任何会话被管理**，全局 `close` 全部失效。
- 现在优先用 `getAll()`，回退到 `definitions()`，0.2.x 与 0.3.x 都能工作。
- 自测覆盖两条路径（mock 分别模拟 0.3.0 的 `getAll` 与 0.2.x 的 `definitions`）。

## 1.1.1 — 2026-11-17

- README 加了 dsh.so 徽章（安装验证等级 + 风险评级）。

## 1.1.0 — 2026-11-15

- **三级配置**：全局 / 工作区（按会话 cwd）/ 窗口（按 session），按工具名累积覆盖，优先级窗口 > 工作区 > 全局。
- **窗口级选择落盘**到 `<DSH_HOME>/context-slimmer/sessions.json`，重启后保留。
- `tool_groups` 的 `open` / `close` 改为写窗口级配置；参数由 `group` 改为 `target`（组名 / 工具名 / 通配符）。
- `list` 现在同时报告三级配置与合并结果。
- 移除 `openByDefault`：用全局 `open` 表达同样的意思；不写 `close` 时仍默认收起所有已定义的组，保持 1.0 的行为。

## 1.0.0 — 2026-11-15

首个正式版本。相对 0.1.0（测试期）：

- 在真实 DSH 0.2.2-rc.3 环境完成端到端验证：
  - 主代理的工具按组收起，`open` / `close` 行为符合预期
  - 子代理不受影响
- 明确适用边界：本插件不改变会话使用的预设，只调整工具"看不看得到"；preset 自己注册的工具不会被收走。

## 0.1.0 — 2026-11-15（测试期）

首个版本。

- 按通配符把主代理的全局工具分组，默认收起；配置 `groups` 才生效。
- 提供 `tool_groups` 工具：`list` / `open` / `close`，模型可自己展开某一组，下一 step 生效。
- 只作用于主代理（`session.header.origin !== 'subagent'`），子代理不在处理范围内。
- 状态纯内存，重启回到 `openByDefault`。
- 补扫已存在的 agent（插件晚于会话加载时也能生效）。
- 急救开关：`DSH_CONTEXT_SLIMMER_OFF=1`。
