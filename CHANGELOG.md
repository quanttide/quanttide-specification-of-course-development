# Changelog

## [0.1.0-alpha.3] - 2026-12-13

### Removed

- **删掉 Scene 与 Criterion 两个聚合文档**：本规格只覆盖课程与课时。聚合总览、结构图、路由表、首页文档表一并收掉对应条目，首页口径改成"课程与课时的数据模型与 API 契约"。

## [0.1.0-alpha.2] - 2026-12-13

### Changed

- **Course 与 Lesson 按课程清单重写**：`Course` 只留 `id`（UUID）、`title`（课程名）、`name`（路由短名）、`level`（通识/学科/领域/职业）、`description`；`Lesson` 只留 `title`、`id`（可缺省，结构化正文才有）、`courseId`（外键）、`content`（课件路径）。删掉的：课程 `status`、`sortOrder`、`lessons` 字段，课时 `name`、`slug`、`description`、`status`、`duration`、`startSceneId`、`scenes`。
- 课程与课时改成两张表：课时凭 `courseId` 归位，课程不记课时列表；取课时是按外键查。
- `index.md` 去掉"所有实体共享 draft/published 状态"一节，改成课程与课时的关系说明；聚合结构图随之调整。
- 首页把"唯一事实源是 course-toolkit 的 Go 包"改成：课程与课时以课程清单为准、Go 包是它的实现，场景与验收标准以服务端为准。

## [0.1.0-alpha.1] - 2026-08-27

### 概览

课程域规格首版：以聚合视角组织文档结构。

### Added

- 领域规格：聚合总览、状态语义与 API 路由表（index.md）
- 四个聚合文档：Course（聚合根）、Lesson、Scene（含 Step/Choice 值对象）、Criterion（跨领域对接锚点）
- Criterion 直连契约说明：学习云完成记录 criterion_id 无本地副本、无映射表

### Changed

- **breaking**：取消 course/ 包装目录，各聚合文档扁平至根层（course/、lesson/、scene/、criterion/ 各含 index.md）
- 移除教学单位规格与旧六级模型（Program/Phase）表述
