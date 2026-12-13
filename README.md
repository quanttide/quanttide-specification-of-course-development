# 课程研发规格

课程与课时的数据模型与 API 契约。

## 文档

| 文档 | 内容 |
|------|------|
| [index.md](./index.md) | 领域架构：实体关系、设计规则 |
| [course/index.md](./course/index.md) | Course 聚合（聚合根） |
| [lesson/index.md](./lesson/index.md) | Lesson 聚合 |

课程与课时的契约以课程清单为准，[course-toolkit](https://github.com/quanttide/quanttide-course-toolkit) 的 Go 包是该契约的实现。本规格与它同步演进。
