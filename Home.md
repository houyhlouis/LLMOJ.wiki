# LLMOJ Wiki

简体中文 | [English](https://github.com/houyhlouis/LLMOJ/wiki/Home.en) | [项目仓库](https://github.com/houyhlouis/LLMOJ)

LLMOJ 是基于 LibreOJ 的 AI 辅助在线评测平台。从 [配置总览](https://github.com/houyhlouis/LLMOJ/wiki/Configuration.zh-CN) 查找配置项，首次部署从安装教程开始。CPU 核心数或内存调整后，请按 [评测配置与扩缩容](https://github.com/houyhlouis/LLMOJ/wiki/Judge-Configuration.zh-CN) 同步更新执行槽、CPU 绑定和 systemd 单元。

用户列表从网站首页“排名”面板右上角的“查看全部”按钮进入（`/u`），顶部导航栏不再提供用户入口。该按钮仅对具有 `ViewUsers` 权限的用户显示。

| 场景 | 页面 |
| --- | --- |
| 个人主页的私人团队、编号加入、审核、分组与资源 | [团队](https://github.com/houyhlouis/LLMOJ/wiki/Teams.zh-CN) |
| 题目页内题解、我的讨论及旧 AI 题解分类 | [题解](https://github.com/houyhlouis/LLMOJ/wiki/Solutions.zh-CN) |
| 提交列表悬浮详情、实时结果、权限与原页面入口 | [提交预览](https://github.com/houyhlouis/LLMOJ/wiki/Submissions.zh-CN) |
| 作弊记录归零、证据保留和管理员重评恢复 | [Fake 评测](https://github.com/houyhlouis/LLMOJ/wiki/Submission-Moderation.zh-CN) |
| NOI / OI、IOI、ICPC 与严格 IOI 的计分和反馈 | [比赛赛制](https://github.com/houyhlouis/LLMOJ/wiki/Contest-Rules.zh-CN) |
| 提交详情 Hack、题目 STD 编辑、结果列表与筛选 | [Hack](https://github.com/houyhlouis/LLMOJ/wiki/Hacks.zh-CN) |
| NOI 比赛可选 Self Eval、make/std 编辑、正式 SPJ 与全场额度 | [自测](https://github.com/houyhlouis/LLMOJ/wiki/Self-Evaluation.zh-CN) |
| 社区功能、比赛和评测任务扩展的迁移与升级兼容 | [社区功能升级](https://github.com/houyhlouis/LLMOJ/wiki/Community-Upgrade.zh-CN) |
| 网页注册设置、委派审核、待审核申请限制 | [注册审核](https://github.com/houyhlouis/LLMOJ/wiki/Registration-Approval.zh-CN) |
| 身份验证器验证码、通行密钥、恢复码与敏感操作确认 | [两步验证](https://github.com/houyhlouis/LLMOJ/wiki/Two-Factor-Sign-In.zh-CN) |
| 保留配置与数据升级、兼容检查和回滚 | [一键升级](https://github.com/houyhlouis/LLMOJ/wiki/Upgrade.zh-CN) |
| 安装入口、全部参数和安装重试 | [Installation](https://github.com/houyhlouis/LLMOJ/wiki/Installation.zh-CN) |
| 后端 YAML：账号、安全、数据库、邮件、存储、比赛和显示偏好 | [Backend-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Backend-Configuration.zh-CN) |
| 评测 YAML、CPU／内存扩缩容、服务单元、验证和回滚 | [Judge-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Judge-Configuration.zh-CN) |
| 用户 AI 模型、搜索服务、权限和任务设置 | [AI](https://github.com/houyhlouis/LLMOJ/wiki/AI.zh-CN) |
| AI 目录、沙盒通信、密钥持久化和环境变量 | [AI-Environment](https://github.com/houyhlouis/LLMOJ/wiki/AI-Environment.zh-CN) |
| 全部运行／安装／构建环境变量与维护工具参数 | [Environment](https://github.com/houyhlouis/LLMOJ/wiki/Environment.zh-CN) |
| 本地前端构建、可选 CDN/bootstrap 配置 | [Frontend-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Frontend-Configuration.zh-CN) |
| Nginx、MariaDB、Redis、MinIO、systemd 与安装后变更 | [Operations-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Operations-Configuration.zh-CN) |
| 分布式流程图与网页／评测节点职责 | [Distributed-Judging](https://github.com/houyhlouis/LLMOJ/wiki/Distributed-Judging.zh-CN) |
| 独立评测机配置与连接检查 | [Remote-Judge](https://github.com/houyhlouis/LLMOJ/wiki/Remote-Judge.zh-CN) |
| Docker 软件包与镜像源 | [Docker-Sources](https://github.com/houyhlouis/LLMOJ/wiki/Docker-Sources.zh-CN) |
| 域名、TLS 和外部反向代理 | [HTTPS](https://github.com/houyhlouis/LLMOJ/wiki/HTTPS.zh-CN) |
| GitHub Desktop 更新文档与发布 Wiki | [Publishing](https://github.com/houyhlouis/LLMOJ/wiki/Publishing.zh-CN) |

默认完整安装保留网页、存储和本机评测，可额外连接远程评测机。`--role web` 不构建本机 rootfs；目前远程提交评测不能替代 AI 验证／数据生成所需的本机 worker。

注册审核与升级工具基于 `20dec6f86213e886e79859187b9ef599bd33ec25` 扩展；新增文件须随对应版本发布。Ubuntu 24.04 amd64 已通过实际部署与功能验证；各次修订的验证范围以测试报告为准。项目主体采用 MIT；各上游组件保留各自许可。
