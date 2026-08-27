# Course 聚合

聚合根。教学单元，学员端目录直接展示。

```go
type Course struct {
    ID          string   `json:"id"`
    Name        string   `json:"name"`
    Description string   `json:"description,omitempty"`
    Status      string   `json:"status,omitempty"`
    Lessons     []string `json:"lessons,omitempty"`
}
```

## 字段

**`id`** — 唯一标识。课程的内部主键，UUID，全局唯一。客户端不直接构造 `id`，由服务端分配。

**`name`** — 课程名称。面向学员展示的课程标题，必填。`name` 本身符合 slug 标准，兼具可读路径和编排用途，不需要额外的 `slug` 字段。

**`description`** — 课程描述。可选的课程简介，用于学员端展示。为空时不展示描述区域。

**`status`** — 发布状态。枚举值：`draft`（草稿）或 `published`（已发布）。仅 `published` 内容对外可见。为空时语义等同 `draft`。

**`lessons`** — 课时列表。引用课时 ID 列表，构成 `Course → Lesson` 的包含关系。

## API

| 路由 | 用途 |
|------|------|
| `GET /courses` | 课程列表 |
| `GET /courses/{id}` | 课程详情 |
| `POST /courses` | 创建课程 |
| `PUT /courses/{id}` | 更新课程 |
| `DELETE /courses/{id}` | 删除课程 |

## 示例

```json
{
  "id": "prod",
  "name": "生产实习",
  "description": "走进真实业务",
  "status": "published",
  "lessons": ["less-1"]
}
```
