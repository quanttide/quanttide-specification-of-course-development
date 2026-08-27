# Changelog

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
