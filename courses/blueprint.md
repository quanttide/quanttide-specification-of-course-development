# Blueprint 课程蓝图

课程的结构层：章、章内课时顺序与挂载关系。蓝图不含例子名物，换例子一行不动。

```go
type Blueprint struct {
    Chapters []Chapter `json:"chapters"`
}

type Chapter struct {
    Name    string   `json:"name"`
    Lessons []string `json:"lessons"`
}
```

## 字段

**`chapters`** — 章列表，按序。章是课程蓝图的结构：课时属于哪一章由蓝图决定，课时本身不记章。

**`chapters[].name`** — 章名，如"第一章 为自己"。

**`chapters[].lessons`** — 章内课时 ID 列表，按序。只存课时 ID（挂载锚点），不复制课时数据：课时标题、需求、意图与课时蓝图都在课时聚合上，取整章蓝图时按引用拼出。

## 规则

- 蓝图是事实源，计划是派生物：计划由蓝图与例子填空组合生成，不反写蓝图。
- 课时 ID 随蓝图走：换例子不改，线上数据按它挂载。

## API

| 路由 | 用途 |
|------|------|
| `GET /courses/{courseId}/blueprint` | 课程蓝图 |
| `PUT /courses/{courseId}/blueprint` | 更新课程蓝图 |

## 示例

```json
{
  "chapters": [
    { "name": "第一章 为自己", "lessons": ["less-1", "less-2", "less-3", "less-4"] }
  ]
}
```
