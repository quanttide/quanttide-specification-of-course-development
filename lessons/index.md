# Lesson 聚合

聚合内实体。教学内容的最小组织单元，按外键归属课程。

```go
type Lesson struct {
    Title    string `json:"title"`
    ID       string `json:"id,omitempty"`
    CourseID string `json:"courseId"`
    Content  string `json:"content"`
}
```

## 字段

**`title`** — 课时标题。课程页列表与课时页页眉用，必填。

**`id`** — 课时 ID，课程服务里的那个。**可缺省**：只有带结构化正文的课时才有；没有它的课时退回成品课件。缺省时不写进 JSON（`omitempty`）。

**`courseId`** — 所属课程。指向 `Course.id` 的外键，必填。课时的归属只写在这一侧：课程不重复记课时列表。

**`content`** — 课件路径。相对课程仓的 profile 目录，必填。站内按 `courses/<目录>/lessons/<课时>` 落位。

## 与课程的关系

课时在另一张表里，凭 `courseId` 归位。取一门课的课时是"按外键查"，不是"读课程的字段"——因此一课时的归属只有一处定义，课程与课时可以分开读写。

## API

| 路由 | 用途 |
|------|------|
| `GET /lessons` | 课时全局列表 |
| `POST /lessons` | 创建课时 |
| `GET /lessons/{id}` | 课时详情 |
| `PUT /lessons/{id}` | 更新课时 |
| `DELETE /lessons/{id}` | 删除课时 |
| `GET /courses/{courseId}/lessons` | 课程下课时列表 |
| `POST /courses/{courseId}/lessons` | 课程下创建课时 |

## 示例

```json
{
  "title": "创立故事",
  "id": "less-1",
  "courseId": "4fe77a2f-a43f-4a46-a336-62c082eca754",
  "content": "prod/lesson1-story/index.html"
}
```

## 相关概念

课时级概念的规格见本目录：[requirement.md](./requirement.md)（需求）、[intent.md](./intent.md)（意图）、[blueprint.md](./blueprint.md)（蓝图）、[plan.md](./plan.md)（计划）。
