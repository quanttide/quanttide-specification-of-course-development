# 课程研发规格

课程与课时的数据模型与 API 契约。

## 文档

| 文档 | 内容 |
|------|------|
| [index.md](./index.md) | 领域架构：实体关系、设计规则 |
| [courses/index.md](./courses/index.md) | Course 聚合（聚合根） |
| [courses/requirement.md](./courses/requirement.md) | 课程需求 |
| [courses/intent.md](./courses/intent.md) | 课程意图 |
| [courses/blueprint.md](./courses/blueprint.md) | 课程蓝图 |
| [courses/plan.md](./courses/plan.md) | 课程计划 |
| [lessons/index.md](./lessons/index.md) | Lesson 聚合 |
| [lessons/requirement.md](./lessons/requirement.md) | 课时需求 |
| [lessons/intent.md](./lessons/intent.md) | 课时意图 |
| [lessons/blueprint.md](./lessons/blueprint.md) | 课时蓝图 |
| [lessons/plan.md](./lessons/plan.md) | 课时计划 |

课程与课时的契约以课程清单为准，[course-toolkit](https://github.com/quanttide/quanttide-course-toolkit) 的 Go 包是该契约的实现。本规格与它同步演进。
