# 课程树

课程内容的数据模型与 API 契约。唯一事实源是 [course-toolkit](https://github.com/quanttide/quanttide-course-toolkit) 的 Go 包定义（`packages/go`），各语言 SDK 与服务端实现均与其对齐。

结构：三级课程树 `Course → Lesson → Scene`，加验收标准 `Criterion`。旧六级模型中的 Program、Phase 已废弃。

## 文档

| 文档 | 内容 |
|------|------|
| [model.md](./model.md) | 实体字段定义 |
| [api.md](./api.md) | API 路由与状态语义 |
| [examples.md](./examples.md) | JSON 标本（与 toolkit fixtures 同源） |

## 依赖版本

各语言包随契约变更发版，标签遵循 `<scope>/vX.Y.Z`（Go 包另有工具链别名标签，见 toolkit CONTRIBUTING.md）。本规格文档与 Go 包 alpha 版本同步演进。
