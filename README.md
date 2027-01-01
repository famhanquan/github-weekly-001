# GitHub 周榜 001 期 · 开源项目合集

整理自抖音「诺离」的《GitHub 周榜 001 期》，收录视频里提到的 5 个开源项目源码，方便在本仓库统一查阅。

> 各子目录均为上游项目源码的快照，版权与许可证归各自作者所有，请遵守各目录下的 LICENSE 文件。

## 项目一览

| 项目 | 原仓库 | 语言 / 许可证 | 一句话介绍 | 目录 |
|---|---|---|---|---|
| Horizon | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python · MIT | 私人 AI 新闻筛选工具：抓取多来源信息，经 LLM 筛选摘要后定时推送简报 | [`Horizon/`](./Horizon) |
| NOCA | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python · Apache-2.0 | NVIDIA 开源的电脑智能体（computer-use）工具包，在隔离虚拟机里执行桌面/浏览器/终端任务 | [`NOCA/`](./NOCA) |
| Reverse API Engineer | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python · MIT | 将没有 API 的网站逆向成带类型定义的 API 客户端，自动录制请求、生成代码并验证 | [`reverse-api-engineer/`](./reverse-api-engineer) |
| Agent Sprite Forge | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python · MIT | 面向编程 Agent 的技能包：一句话生成 2D 游戏角色、动作、地图甚至浏览器小游戏 | [`agent-sprite-forge/`](./agent-sprite-forge) |
| Deep-Live-Cam | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | Python · AGPL-3.0 | 一张照片即可在图片/视频/实时摄像头画面里换脸 | [`Deep-Live-Cam/`](./Deep-Live-Cam) |

## 快速使用（各项目官方入口）

- **Horizon**：`uv sync` → `uv run horizon-wizard` 配置兴趣与模型 Key → `uv run horizon`
- **Reverse API Engineer**：`uv pip install reverse-api-engineer`，配合 Claude Code / Codex / Cursor 等 Agent 使用
- **Agent Sprite Forge**：`python tools/install_skills.py --apply` 安装技能到你的 Agent 技能目录
- **Deep-Live-Cam**：`pip install -r requirements.txt` → `python run.py`（NVIDIA GPU 用 `run-cuda.bat`，AMD 可用 DirectML）
- **NOCA**：需要 Docker + GPU + 隔离虚拟机环境，详见目录内 README

## 附加数据：GitHub 功能生态榜单（2027-01-01 抓取）

`GitHub功能榜单/` 目录收录了一份实抓数据：GitHub Marketplace 全部 1405 个 Apps 的安装量排名、1793 个 Actions 的 Star 排名，以及 200 个高星仓库的原生功能启用率实测。

- [`GitHub功能榜单/网上安装最多的功能与前十应用.md`](./GitHub功能榜单/网上安装最多的功能与前十应用.md) — 按功能类型汇总与安装量前十应用
- [`GitHub功能榜单/功能可用性与合规说明.md`](./GitHub功能榜单/功能可用性与合规说明.md) — 前十应用的在架状态、免费额度与合规前提，及本仓库与 5 个项目的可用情况
- [`GitHub功能榜单/GitHub仓库功能全量榜单.md`](./GitHub功能榜单/GitHub仓库功能全量榜单.md) — 汇总报告（各榜 Top 100 + 口径说明）
- [`GitHub功能榜单/GitHub_Apps_安装量全量榜_1405.csv`](./GitHub功能榜单/GitHub_Apps_安装量全量榜_1405.csv) — Apps 全量安装量
- [`GitHub功能榜单/GitHub_Actions_Star全量榜_1793.csv`](./GitHub功能榜单/GitHub_Actions_Star全量榜_1793.csv) — Actions 全量 Star
- [`GitHub功能榜单/高星仓库原生功能明细_200.csv`](./GitHub功能榜单/高星仓库原生功能明细_200.csv) — 200 个仓库逐项功能开关

## 说明

- 本仓库**不包含**虚拟环境 `.venv`、模型权重（`Deep-Live-Cam/models`，约 614MB）等大文件；需要时请按各项目 README 下载。
- `Deep-Live-Cam` 采用 AGPL-3.0，分发或修改后提供网络服务时需遵守其开源义务；换脸功能请遵守当地法律法规与平台规则，勿用于欺诈或侵害他人权益。
