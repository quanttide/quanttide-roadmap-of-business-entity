# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added
- `qtdata/product.md` → `qtdata/product/index.md`：归齐 product/ 结构，消除文件与目录同名并存
- `qtdata/product/lite.md`、`qtcloud/product/lite.md`、`qtconsult/product/lite.md`：三产品 lite 路线图初版——数据配方与代算、云库存、咨询最佳实践包与两个待决问题（源自生产实习群 11-30 介绍）
- `qtclass/product/lite.md` 增「内容与课程」：提示词清单异常分支细化、生产实习标准化上架

### Changed
- 对照公测期现状清理：index.md 战略定位改四条业务线、发展策略改产品制与标准化交付单元、当前重点改公测运营、未来方向改市场验证；qtclass 近期交付与 product/studio 定位/退场清单对齐工作台四屏（B/G 只读投影回归）
- qtclass/index.md：正文清空，只留标题（近期交付停在 11-27、四端变化未进，用户裁决清空）
- qtclass/product/cli.md：口径修正——「无命令、无依赖」已不成立（已立 skills 框架，首个 skill qtclass-crowd-task-clarify，clap 依赖），产品规划不变

### Removed
- qtconsult/project/self.md（自我客户）：验证自己已不需要，公测期主场是市场验证
- qtclass/product/site.md：口径停在 v0.1.2，与 site 实况（首页上线、课程页与训练营详情下线、价格页并入课堂）脱节，整篇删除；仍开放的两件——价目源同步与价格口径——移交 site 包 ROADMAP 承接
- qtclass/product/studio.md、lite.md、provider.md：三篇路线图部分已由 qtclass 各包 ROADMAP 承接（studio 四屏与创作空间定位、lite 内容与课程两条与部署口径、provider 账号支付 Phase 0-5）；provider 的设计全文迁入 provider 包 dev-guide 存档 `auth-pay.md`，原「现状盘点」段基于重写前的聚合架构，作废不迁
- qtclass/product/：整个目录清空——cli 篇迁为 cli 包 ROADMAP，product/index.md 总览并入 qtclass 仓根 ROADMAP（模型收敛三条判断与共同原则），qtclass 目录只留领域 index.md

### Added
- qtclass/product/auth-pay.md：量潮课堂接入账号与支付系统设计（qtcloud-auth JWT 校验、qtcloud-pay 钱包与订单代理、分阶段落地），自 `~/下载` 迁入并按格式标准整理；product/index.md 加入口链接
- qtclass/product/：产品路线图按 scope 分篇——site/studio/lite/provider/cli 各一篇，index 收为总览与共同原则（规则不写入代码、数据结构先行）
- qtconsult/product/studio.md：量潮咨询 Studio 产品路线图——视角从顾问作业台转向主体的板

### Changed
- qtclass/product/auth-pay.md 并入 provider.md：设计全文归数据面路线图，落地 Phase 0-5 转待办勾选项
- qtclass/product/studio.md 落点改口径（用户裁决终态）：toolkit 暂不引入——三件模型独立实现于 studio `lib/models/`，迭代稳定后固定回 toolkit；app ROADMAP 与 studio TODO 同步
- qtclass/product/studio.md 结构重写（用户裁决）：分解树 → **Solution + SolutionStep**——答案先立、路随答案走；Solution 三字段孪生（参考答案非标准答案、可选）；步骤单元一层不嵌套，`after` 前置边组 DAG（多入度是树给不了的），判断标准与注解全进 content；教学动作挂件砍除、三档 kind 砍除；核心判断与脚手架分工同步
- qtclass/product/studio.md 与索引：Brief 更名 **Assignment（大作业）**（命名由用户定），studio 定位补齐「大作业的解体思路」——先立靶子解体才有对象；数据契约随后由用户定为三字段 `id`(uuid) / `title` / `content`（content 当前 Markdown 长文本、预留视频等格式），原四问不再作结构化字段；洞察归档保留原词
- qtclass/product/studio.md 重写：studio 转向单用户教学设计工作台——核心判断「本体是 v0.1 互动编排引擎，节点载荷暂为文档非视频」；教学创作空间保持优先（新思路优先）；学员交互与客户面七项退场附精简理由；原待办改标现场执行。qtclass/index.md 近期交付与 product/index.md 总览表同步
- qtclass/product/site.md：口径对齐 v0.1.2 实况——训练营不并入课程列表（所有课程都是实践课，单一列表）、价格只留三档服务模式、学习页下线；同步修正 scope 表“报名”表述
- 新增 qtclass/product/lite.md 篇：Web 首切片落地（三页 + 静态契约 + 任务书首迁），v0.1 剩余只留登录与提交通道；site 篇口径同步（任务书已迁出）
- qtclass/product/index.md：双入口改三端表述（lite 任务系统/教学客户面 studio/展示 site），评审录入改仓内自持注记
- qtclass/index.md：近期交付 studio 0.2.0 改教学闭环表述

### Removed
- intro/training-base.md（实训基地公司级全景）迁至 quanttide-org intention 仓库（domains/quanttide-org/data/intention/training-base.md）——实训基地归属组织管理领域；qtclass/qtrecurit 领域侧文件保留，引用指向新位置

### Changed
- AGENTS.md/README.md：intro（公司级层）停用，跨领域主题全景改在归属领域的意图仓库维护

## [0.1.1] - 2026-06-26

### Changed

- qtdata/us-loan-scraper.md → qtdata/sec-credit.md：以 Issue #33 为骨架重写，标题改为「SEC信贷协议识别」

## [0.1.0] - 2026-06-15

### Changed

- 美国贷款合同爬虫蓝图性能优化章节升级：三风险拆解 + 五条已验证优化方案 + 三阶段实施策略

## [0.0.2] - 2026-04-30

### Added

- 添加工作蓝图入口索引
- 添加浙江理工大学大数据微专业蓝图
- 添加量潮数据工作蓝图
- 更新量潮课堂工作蓝图
- 添加内部培训文档

## [0.0.1] - 2026-04-20

### Added

- 初始化项目
- 添加组织架构文档
- 移除 qtrecurit 招聘路线图：整体迁移至量潮创新联盟路线图仓（quanttide-roadmap-of-innovation-alliance），README/AGENTS 引用同步修正
