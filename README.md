# replica-studio-marketplace

WorkBuddy 第三方插件市场仓库，提供 **Replica 复刻工坊**（`replica-studio` v1.0.0）：11 个 clean-room 应用复刻技能，全部工具以标准库 Python 内联在 SKILL.md 中，无 pip 依赖、无外部脚本路径。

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

## 其他用户如何安装

1. 在 WorkBuddy 插件页点右上角「+」→ 添加市场，填写本仓库地址（`owner/repo` 或完整 HTTPS Git 地址）。
2. 在市场中找到 `replica-studio`，点「安装」，并在插件管理中确认已启用。
3. 命令行方式：

```
/plugin marketplace add <owner>/<repo>
/plugin install replica-studio@replica-studio-marketplace
```

4. 新建任务/会话后，技能清单才会刷新出 `replica-recon` 等 11 个技能。

## 更新

推送新版本到本仓库（同时递增 `plugin.json` 与 `marketplace.json` 中的 `version`），用户在插件页执行更新或重新安装即可。

## 授权与来源

技能内容改编自 [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)（MIT）。本仓库仅保留 WorkBuddy 适配改造：中文触发词、工具内联、跨技能调用改写。合规红线（clean-room、只读取公开页面与本人账号、评论必须带链接、部署前品牌残留扫描）保持原样。

> 推送到你自己的仓库后，建议把 `replica-studio/.codebuddy-plugin/plugin.json` 的 `repository` 改为该仓库地址。

> 容器规则：插件 `skills/` 目录下直接放置 11 个技能目录；不要在 `skills/` 根再放一个 `SKILL.md`，否则技能发现会被截断。
