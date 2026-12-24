# FF-community-skills

「无限增幅」社群公开共享的 **AI Agent 技能与发布规则仓库**（当前版本：`0.1.0`，锁定 `0.1.x` 快速迭代）。

> **仓库边界说明**：本仓库为团队公开共享库，与维护者个人的私有环境仓 `FF-Dotfiles` 彻底分离。仅维护者可直接写入 `main`，欢迎群友提 **Issue** 或 **PR** 共同打磨。

## 目录结构

```text
FF-community-skills/
├── skills/
│   ├── FF-SKILL-研究配图：用减法画期刊级图表与插画/   # 日本图解 7 大流派 + Nano Banana 3 直出中文
│   ├── FF-SKILL-枫选：整理卡片并发布到频道/           # 枫选卡片整理、翻译、HTML 排版与验收
│   └── FF-SKILL-案例区：按规范整理群内AI案例/         # 无限增幅案例区（话题 27）排版与防重
├── rules/
│   ├── doubao-phrases.md                              # 豆包输入法常用语清单（直接抄作业）
│   └── publishing-checklist.md                        # 枫选与案例区通用编号、防重与验货规则
├── .github/ISSUE_TEMPLATE/                            # 全中文 Issue 模板
├── CHANGELOG.md                                       # 语义化版本更新日志
├── CONTRIBUTING.md                                    # 贡献与 PR 红线
└── VERSION                                            # 当前版本号（0.1.0）
```

## 三步上手（兼容 Windows 与 macOS）

### 第一步：一次安装

> 群友只需在电脑上让自己的 Agent 跑一遍对应命令（推荐用 **`npx skills add`**，跨 Windows / macOS 通用）：

**通用命令（Windows `pwsh` / macOS 终端均适用）**：

```sh
npx skills add itsfengfeng/FF-community-skills --all
```

如果只想按需装某一个技能：

```sh
npx skills add itsfengfeng/FF-community-skills --skill "FF-SKILL-研究配图：用减法画期刊级图表与插画"
```

也可以直接克隆到本地后建软链：

- **macOS (`zsh` / `bash`)**：
  ```sh
  git clone https://github.com/itsfengfeng/FF-community-skills.git "$HOME/Agent-Projects/FF-community-skills"
  mkdir -p "$HOME/.agents/skills"
  for d in "$HOME/Agent-Projects/FF-community-skills/skills/"FF-SKILL-*; do
    ln -sfn "$d" "$HOME/.agents/skills/$(basename "$d")"
  done
  ```
- **Windows (`pwsh`，无需管理员权限，若已开开发者模式可建软链；否则用 Junction)**：
  ```powershell
  git clone https://github.com/itsfengfeng/FF-community-skills.git "$env:USERPROFILE\Agent-Projects\FF-community-skills"
  New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills" | Out-Null
  Get-ChildItem "$env:USERPROFILE\Agent-Projects\FF-community-skills\skills" -Directory | ForEach-Object {
    $dst = Join-Path "$env:USERPROFILE\.agents\skills" $_.Name
    if (-not (Test-Path $dst)) { New-Item -ItemType Junction -Path $dst -Target $_.FullName | Out-Null }
  }
  ```

### 第二步：配上豆包输入法常用语

打开 [`rules/doubao-phrases.md`](rules/doubao-phrases.md)，直接复制对应短语填进豆包输入法「常用语」。以后在任意对话框一敲短语、补上链接或素材，Agent 就会自动按最新规则干活。

### 第三步：无感更新（零后台常驻）

每个技能顶部均带有**轻量 24 小时版本自检约定**：
- 每次调用技能时，若距离上次检查超过 24 小时，Agent 会顺手读取仓库根目录的 [`VERSION`](VERSION)（`https://raw.githubusercontent.com/itsfengfeng/FF-community-skills/main/VERSION`）。
- 发现远端版本高于本地时，直接提醒或执行更新：
  - `npx skills` 安装的：`npx skills update`（或重跑 `npx skills add itsfengfeng/FF-community-skills --all`）
  - `git clone` 软链的：进入仓库执行 `git pull`

## 权限与安全说明

- 本仓库为 **Public 公开库**，**严禁存放任何 API Key、Bot Token、Cookie 或个人本地路径**。
- 「枫选」与「案例区」技能中的公开群/频道 `chat_id` 仅作规则标注；没有维护者的 Bot Token，任何外人都无法向频道发帖或删帖。
- 想提建议、报 Bug 或投新技能，请使用 [Issues](https://github.com/itsfengfeng/FF-community-skills/issues) 或提交 Pull Request。
