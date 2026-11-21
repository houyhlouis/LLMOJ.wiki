# LLMOJ Wiki

简体中文 | [English](https://github.com/houyhlouis/LLMOJ/wiki/Home.en) | [项目仓库](https://github.com/houyhlouis/LLMOJ)

LLMOJ 是基于 LibreOJ 的在线评测系统，提供 AI 辅助出题功能。初次部署请从[安装教程](https://github.com/houyhlouis/LLMOJ/wiki/Installation.zh-CN)开始；查找某个配置项请看[配置总览](https://github.com/houyhlouis/LLMOJ/wiki/Configuration.zh-CN)。

## 安装与维护

| 页面 | 内容 |
| --- | --- |
| [安装教程](https://github.com/houyhlouis/LLMOJ/wiki/Installation.zh-CN) | 安装脚本、全部参数、安装失败后重试 |
| [升级](https://github.com/houyhlouis/LLMOJ/wiki/Upgrade.zh-CN) | 保留配置和数据升级；兼容范围与回滚 |
| [功能升级](https://github.com/houyhlouis/LLMOJ/wiki/Community-Upgrade.zh-CN) | LLMOJ 各项功能的数据库修改，以及在自定义安装上应用它们 |
| [HTTPS](https://github.com/houyhlouis/LLMOJ/wiki/HTTPS.zh-CN) | 域名、TLS 证书和外部反向代理 |
| [Docker 源](https://github.com/houyhlouis/LLMOJ/wiki/Docker-Sources.zh-CN) | Docker 软件包源和镜像加速源 |
| [运维配置](https://github.com/houyhlouis/LLMOJ/wiki/Operations-Configuration.zh-CN) | 安装后的 Nginx、MariaDB、Redis、MinIO 与 systemd；健康检查、备份与计数修正 |
| [运维手册](https://github.com/houyhlouis/LLMOJ/wiki/Runbook.zh-CN) | doctor 发出警告、指标越界或用户报告问题时该怎么办；诊断包 |
| [容量](https://github.com/houyhlouis/LLMOJ/wiki/Capacity.zh-CN) | 小型网站在实测负载下的表现，以及本版本前后的对比 |
| [ARM64 服务器](https://github.com/houyhlouis/LLMOJ/wiki/ARM64.zh-CN) | 在 arm64（AArch64）上安装，C 与 C++ 的不同之处，以及两种架构的评测机 |

## 使用

| 页面 | 内容 |
| --- | --- |
| [比赛赛制](https://github.com/houyhlouis/LLMOJ/wiki/Contest-Rules.zh-CN) | NOI / OI、IOI、ICPC 与严格 IOI 的计分和反馈；比赛题目页的代码草稿；虚拟参赛 |
| [出题指南](https://github.com/houyhlouis/LLMOJ/wiki/Problem-Authoring.zh-CN) | 题面、测试数据、四种题目类型的评测设置，测试、共享与公开 |
| [题单与讨论](https://github.com/houyhlouis/LLMOJ/wiki/Study-Lists-and-Discussions.zh-CN) | 个人题单；讨论的发布权限、公开与隐藏 |
| [权限](https://github.com/houyhlouis/LLMOJ/wiki/Permissions.zh-CN) | 谁可以做什么：站点权限、特权、用户组和团队，以及以哪条规则为准 |
| [私人团队](https://github.com/houyhlouis/LLMOJ/wiki/Teams.zh-CN) | 通过编号加入、审核、分组与共享资源 |
| [题解](https://github.com/houyhlouis/LLMOJ/wiki/Solutions.zh-CN) | 题目页内的题解、我的讨论与 AI 题解 |
| [提交记录](https://github.com/houyhlouis/LLMOJ/wiki/Submissions.zh-CN) | 提交预览、测试数据版本与此前的评测结果 |
| [Hack](https://github.com/houyhlouis/LLMOJ/wiki/Hacks.zh-CN) | 发起 Hack、题目 STD 与 Hack 记录 |
| [自测](https://github.com/houyhlouis/LLMOJ/wiki/Self-Evaluation.zh-CN) | NOI / OI 比赛中的隐藏预测试与额度 |
| [下载题面](https://github.com/houyhlouis/LLMOJ/wiki/Statement-Downloads.zh-CN) | 以 Markdown 下载题面；以 ZIP（PDF、样例与附件）下载比赛题目 |
| [Fake 处罚](https://github.com/houyhlouis/LLMOJ/wiki/Submission-Moderation.zh-CN) | 作废作弊提交并保留证据 |
| [注册审核](https://github.com/houyhlouis/LLMOJ/wiki/Registration-Approval.zh-CN) | 注册设置与委派审核 |
| [两步验证](https://github.com/houyhlouis/LLMOJ/wiki/Two-Factor-Sign-In.zh-CN) | 验证器应用、通行密钥、恢复码与敏感操作确认 |
| [键盘与读屏软件](https://github.com/houyhlouis/LLMOJ/wiki/Accessibility.zh-CN) | 不用鼠标使用网站、实时更新、手机上的缩放 |

用户列表（`/u`）从网站首页“排名”面板的“查看全部”进入，需要 `ViewUsers` 权限。

## 评测

| 页面 | 内容 |
| --- | --- |
| [分布式评测](https://github.com/houyhlouis/LLMOJ/wiki/Distributed-Judging.zh-CN) | 架构、评测队列、排空与吊销评测机 |
| [远程评测机](https://github.com/houyhlouis/LLMOJ/wiki/Remote-Judge.zh-CN) | 部署独立的评测机并检查 |
| [评测机配置](https://github.com/houyhlouis/LLMOJ/wiki/Judge-Configuration.zh-CN) | 评测设置、沙箱与自检、容量与扩缩容 |

## AI

| 页面 | 内容 |
| --- | --- |
| [AI](https://github.com/houyhlouis/LLMOJ/wiki/AI.zh-CN) | 用户自己的模型和搜索服务、权限、AI 任务，以及站点的 AI 暂停和限制 |
| [AI 环境](https://github.com/houyhlouis/LLMOJ/wiki/AI-Environment.zh-CN) | AI 目录、本机沙箱连接、密钥与环境变量 |

## 参考

| 页面 | 内容 |
| --- | --- |
| [配置总览](https://github.com/houyhlouis/LLMOJ/wiki/Configuration.zh-CN) | 各配置项所在的位置 |
| [后端配置](https://github.com/houyhlouis/LLMOJ/wiki/Backend-Configuration.zh-CN) | 后端设置：账号、安全、数据库、邮件、存储、比赛和显示 |
| [前端配置](https://github.com/houyhlouis/LLMOJ/wiki/Frontend-Configuration.zh-CN) | 本地构建前端；可选的 CDN 设置 |
| [环境变量](https://github.com/houyhlouis/LLMOJ/wiki/Environment.zh-CN) | 运行、安装和构建用的环境变量；维护脚本 |
| [发布](https://github.com/houyhlouis/LLMOJ/wiki/Publishing.zh-CN) | 用 GitHub Desktop 应用更新、发布本 Wiki 和创建版本 |
| [依赖与工具链](https://github.com/houyhlouis/LLMOJ/wiki/Dependencies.zh-CN) | 受支持的 Node.js、pnpm、库和浏览器版本，暂缓升级的部分，自成一体的前端构建，依赖清单与安全通告检查 |
| [本地开发](https://github.com/houyhlouis/LLMOJ/wiki/Development.zh-CN) | 用一次性的数据库、Redis 和 MinIO 在本机运行后端和前端；示例数据与测试 |
| [使用 API](https://github.com/houyhlouis/LLMOJ/wiki/API.zh-CN) | 登录方式、错误与请求编号、分页、工作量证明、文件上传和实时评测更新 |

完整安装（`--role all`）包含网站、存储和本机评测，也可以再接入远程评测机。仅网页安装（`--role web`）不构建本机评测环境：提交由远程评测机评测，判题协议 9、声明质量策略 2 和回执版本 1 的评测机也负责运行 AI 验证标程和生成测试数据的程序（见[分布式评测](https://github.com/houyhlouis/LLMOJ/wiki/Distributed-Judging.zh-CN)）。

LLMOJ 运行在 amd64 和 arm64 的 Ubuntu 24.04 与 26.04 上；实际测试过的内容、环境和时间见[已测试的平台](https://github.com/houyhlouis/LLMOJ/wiki/Installation.zh-CN#已测试的平台)。本项目代码采用 MIT 许可，上游组件保留各自的许可。
