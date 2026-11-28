# replica-studio-marketplace

Replica 复刻工坊（`replica-studio` v1.0.0）的 GitHub 分发仓库。插件包含 11 个 clean-room 应用复刻技能；所有 Python 工具均为标准库实现并内联在 `SKILL.md` 中，无 pip 依赖、无外部脚本路径。

本页只说明如何从 GitHub 获取插件文件；不描述通过 WorkBuddy 插件市场添加或安装的流程。

## 从 GitHub 下载安装

1. 在本仓库页面点击 `Code` → `Download ZIP` 下载压缩包；或使用 Git 克隆：

   ```bash
   git clone https://github.com/minixware/replica-studio-marketplace.git
   ```

2. 解压后进入仓库，插件本体是 `replica-studio/` 目录。请保留其内部 `.codebuddy-plugin/`、`ai.workbuddy/`、`skills/` 结构，不要只复制单个 `SKILL.md`。
3. 将整个 `replica-studio/` 目录复制到你正在使用的 WorkBuddy 插件市场目录，例如 `~/.workbuddy/plugins/marketplaces/workbuddy-plugins-local/replica-studio/`。目标目录已存在时，先备份再替换。
4. 在 WorkBuddy 中刷新插件列表并启用 `replica-studio`。新开会话后，技能清单中会出现 `replica-recon` 等 11 个技能。

## 目录结构

```
.
├── .codebuddy-plugin/marketplace.json   # 市场清单（仓库型市场的入口）
└── replica-studio/                      # 插件本体
    ├── .codebuddy-plugin/plugin.json
    ├── ai.workbuddy/assets/icon.svg
    ├── README.md
    └── skills/replica-*/SKILL.md        # 11 个技能
```

## 更新

从 GitHub 重新下载或拉取最新仓库，用新版 `replica-studio/` 替换本地目录；版本号以 `replica-studio/.codebuddy-plugin/plugin.json` 与 `.codebuddy-plugin/marketplace.json` 中的 `version` 为准。

## 授权与来源

技能内容改编自 [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)（MIT）。本仓库仅保留 WorkBuddy 适配改造：中文触发词、工具内联、跨技能调用改写。合规红线（clean-room、只读取公开页面与本人账号、评论必须带链接、部署前品牌残留扫描）保持原样。

`replica-studio/.codebuddy-plugin/plugin.json` 的 `repository` 字段已指向本仓库：`https://github.com/minixware/replica-studio-marketplace`。
