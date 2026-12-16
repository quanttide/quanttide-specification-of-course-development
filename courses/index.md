# Course 聚合

聚合根。教学单元，课程清单直接展示。

```go
type Course struct {
    ID          string `json:"id"`
    Title       string `json:"title"`
    Name        string `json:"name"`
    Level       string `json:"level"`
    Description string `json:"description"`
}
```

## 字段

**`id`** — 唯一标识。课程的内部主键，UUID，全局唯一。跨系统认课用它，不拿路由短名当 ID。

**`title`** — 课程名。面向读者展示的标题，必填。

**`name`** — 路由短名。站内地址 `/courses/<name>`，与课程名解耦：课程名可以改，短名不动。必填。

**`level`** — 课程所属的一段，取正式定义的四段之一：`通识`、`学科`、`领域`、`职业`。段与段是先后关系。

**`description`** — 课程介绍。必填。

课时**不在课程上**：库里 `lessons` 表带 `course_id`，课程这边的课时是属性访问的结果（按外键取），序列化课程时不含课时。这样一份数据只活在一处，课程也不必每次连课时整门读写。

## API

| 路由 | 用途 |
|------|------|
| `GET /courses` | 课程列表，按 ID 排（ID 是自增序号，建课顺序即列表顺序） |
| `GET /courses/{id}` | 课程详情 |
| `POST /courses` | 创建课程 |
| `PUT /courses/{id}` | 更新课程 |
| `DELETE /courses/{id}` | 删除课程 |
| `GET /courses/{courseId}/lessons` | 这门课的课时（按外键取） |

## 示例

```json
{
  "id": "4fe77a2f-a43f-4a46-a336-62c082eca754",
  "title": "生产实习",
  "name": "prod",
  "level": "职业",
  "description": "拿企业真实课题当毕业论文：四周合成一个 Phase，一周一类任务。"
}
```

## 相关概念

课程级概念的规格见本目录：[requirement.md](./requirement.md)（需求）、[intent.md](./intent.md)（意图）、[blueprint.md](./blueprint.md)（蓝图）、[plan.md](./plan.md)（计划）。
