# Replica 复刻工坊（replica-studio）

按功能与交互流程复刻一个应用的 clean-room 工作流插件。11 个技能串成一条流水线：逆向测绘 → 架构设计 → 设计令牌 → 逐屏重建 → 后端接线 → 测试 → 一致性评分 → 差评分析 → 更名 → 上架文案 → 上线预检。

## 组件

仅含 11 个技能，无连接器、无命令行工具、无外部 Python 依赖（工具为标准库 Python，代码内联在技能文档里）。

| 阶段 | 技能 |
|---|---|
| 逆向与规划 | `replica-recon`、`replica-architect`、`replica-design`、`replica-build` |
| 工程与验证 | `replica-backend`、`replica-test`、`replica-diff`、`replica-entrepreneur` |
| 商业化与发布 | `replica-brand`、`replica-launch`、`replica-deploy` |

每个技能的 `description` 同时含英文原触发词与中文触发词，例如「和原版差多少」「一致性评分」「克隆这个应用」「部署上线」。

## 运行前提

- Python ≥ 3.8（macOS / Linux / Windows 均可，无需 pip 安装）。
- 工作区可写：全部产物写在当前工作区的 `replica/` 目录下。
- 可选：`npm i -D @playwright/test`（仅 `replica-test` 的端到端测试需要）。
- 用户自持：域名、DNS、Stripe / Resend / Google OAuth、Apple 与 Google 开发者账号。技能只输出 DNS 记录、环境变量名和命令，不代注册、不填写密码或真实密钥。

## 自包含工具机制（本版重构要点）

旧版技能用硬编码绝对路径调用脚本，换机即失效。本插件改为：

1. 每个工具的完整源码内联在该技能文档的「工具准备」代码块中；
2. 首次执行时运行该代码块，把脚本写入工作区 `replica/.tools/`；
3. 后续命令统一使用 `python3 replica/.tools/<工具名>.py ...`，与安装位置无关。

`sweep.py` 默认跳过 `replica/`，因此 `.tools/` 不会造成品牌残留误报。随技能附带的数据模板（CSV / JSON / TS / Markdown）同样内联在文档末尾的「附：随技能附带的模板」一节，可直接复制到工作区。

跨技能预检（如 `replica-deploy`）不再重复内联工具，改为按技能名调用对应技能。

## 文件契约

技能之间不互相调用、不共享内存，全部通过工作区 `replica/` 下的约定文件传递状态：`recon.md`、`features.csv`、`architecture.md`、`design/tokens.json`、`build-log.md`、`backend.md`、`test-plan.md`、`bugs.md`、`parity.md`、`reviews.csv`、`feedback.md`、`fixes.md`、`brand.md`、`brand.json`、`launch/`、`deploy.md`。任一技能可单独运行、随时中断续跑、人工修改中间产物。

## 合规红线

clean-room：只重建功能与交互流程，不复制源码、私有 API、Logo、商标、文案；只读取公开页面与本人账号，不绕过登录或付费墙、不批量爬取、不压测原版服务；上线前必须通过 `sweep.py` 更名门禁；用户评论必须真实且带链接，样本量如实声明。商标检查仅为筛查，不构成法律意见。

## 来源与许可

上游项目 [replica-skill](https://github.com/Jakeschincariol/replica-skill)，MIT 许可，版权归 Jake Schincariol。本插件为 WorkBuddy 移植版，改动包括：技能名调用改造、中文触发词、工具与模板内联、路径解耦。

## 卸载

在插件管理中禁用或移除 `replica-studio`。工作区中的 `replica/` 产物不受影响。
