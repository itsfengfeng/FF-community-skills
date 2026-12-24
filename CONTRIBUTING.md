# 参与贡献（CONTRIBUTING）

本仓库为公开仓库，`main` 分支仅维护者可直推。欢迎群友通过 **Issue** 或 **Pull Request（PR）** 提出改进、补充新技能或投稿案例。

## 提交前必查（红线）

1. **严禁提交任何敏感凭据**：API Key、Bot Token、Cookie、密码、私有 Webhook 或个人账号隐私一律禁止入库。
2. **严禁写死个人本地绝对路径**：不要在规则或脚本里写死 `C:\Users\某人\...` 或 `/Users/某人/...`；路径请使用通用占位符或动态变量（如 `$HOME` / `$env:USERPROFILE`）。
3. **双端兼容**：凡涉及终端命令，请同时写明 **Windows（PowerShell `pwsh`）** 与 **macOS（`zsh`/`bash`）** 的写法。
4. **全简体中文**：文档描述、Issue 标题、PR 说明与 commit 信息统一使用简洁地道的简体中文。

## 分支与提交规范

- 从 `main` 切出新分支（如 `feat/xxx` 或 `fix/xxx`）。
- Commit 格式示例：
  - `新增：补充 XX 流派案例`
  - `修复：修正枫选卡片换行规则`
  - `文档：更新豆包常用语清单`
- 合并到 `main` 后，由维护者统一递增 `VERSION`、补全 `CHANGELOG.md` 并打 GitHub Release 标签。
