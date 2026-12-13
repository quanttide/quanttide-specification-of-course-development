# 课程研发规格

课程域的数据模型与 API 契约。

## 文档

| 文档 | 内容 |
|------|------|
| [index.md](./index.md) | 领域架构：实体关系、设计规则 |
| [course/index.md](./course/index.md) | Course 聚合（聚合根） |
| [lesson/index.md](./lesson/index.md) | Lesson 聚合 |
| [scene/index.md](./scene/index.md) | Scene 聚合（含 Step / Choice 值对象） |
| [criterion/index.md](./criterion/index.md) | Criterion 引用（跨领域对接锚点） |

课程与课时的契约以课程清单为准，[course-toolkit](https://github.com/quanttide/quanttide-course-toolkit) 的 Go 包是该契约的实现；场景与验收标准以课程服务端为准。本规格与两侧同步演进。
