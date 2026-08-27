# Lesson 聚合

聚合内实体。教学内容的最小组织单元，归属课程。

```go
type Lesson struct {
    ID          string   `json:"id"`
    CourseID    string   `json:"courseId"`
    Name        string   `json:"name"`
    Title       string   `json:"title"`
    Description string   `json:"description,omitempty"`
    Status      string   `json:"status,omitempty"`
    Scenes      []string `json:"scenes,omitempty"`
}
```

## 字段

**`id`** — 唯一标识。课时的内部主键，UUID，全局唯一。

**`courseId`** — 所属课程。指向父级 Course 的外键。课时通过此字段挂载到课程下，构成 `Course → Lesson` 的包含关系。

**`name`** — 课时名称。面向学员展示的课时标识，必填。`name` 本身符合 slug 标准，兼具可读路径和编排用途，不需要额外的 `slug` 字段。

**`title`** — 课时标题。面向学员展示的课时名称，必填。

**`description`** — 课时描述。可选的课时简介，为空时不展示描述区域。

**`status`** — 发布状态。枚举值：`draft` 或 `published`。仅 `published` 课时对外可见。为空时语义等同 `draft`。

**`scenes`** — 场景列表。引用场景 ID 列表，构成 `Lesson → Scene` 的包含关系。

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
  "id": "less-1",
  "courseId": "prod",
  "name": "创立故事",
  "title": "创立故事",
  "description": "了解 Vibe Coding 与课程形态",
  "status": "published",
  "scenes": ["scen-1"]
}
```
