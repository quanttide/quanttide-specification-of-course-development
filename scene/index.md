# Scene 聚合

聚合内实体。视频片段，互动课时的基本单元，通过课时子路由按需加载。

```go
type Scene struct {
    ID        string   `json:"id"`
    LessonID  string   `json:"lessonId"`
    Name      string   `json:"name"`
    Title     string   `json:"title,omitempty"`
    Content   string   `json:"content"`
    Steps     []Step   `json:"steps,omitempty"`
    Choices   []Choice `json:"choices"`
    Criteria  []string `json:"criteria,omitempty"`
}
```

### 值对象

#### Step

场景内的操作步骤。

```go
type Step struct {
    Order       int    `json:"order"`
    Description string `json:"description"`
}
```

**`order`** — 步骤序号。步骤的执行顺序，从 1 开始。整数，值越小越先执行。客户端按 `order` 排序后依次展示。

**`description`** — 步骤内容。步骤的文字描述，面向学员展示。应简洁明确，一个步骤只描述一个动作。

#### Choice

场景内的分支选项，用户选择后跳转到目标场景。

```go
type Choice struct {
    Label         string `json:"label"`
    TargetSceneID string `json:"targetSceneId"`
}
```

**`label`** — 选项标签。面向学员展示的选项文本。应简洁明确，如「继续学习」「跳过练习」。

**`targetSceneId`** — 目标场景 ID。跳转目标场景的 ID。用户选择此选项后，客户端跳转到对应场景。空 `choices` 数组（而非某个 Choice 的 `targetSceneId` 为空）表示终结场景——这是课程树分支的唯一出口。

## 字段

**`id`** — 唯一标识。场景的内部主键，UUID，全局唯一。

**`lessonId`** — 所属课时。指向父级 Lesson 的外键。场景通过此字段挂载到课时下，构成 `Lesson → Scene` 的按需加载关系。

**`name`** — 场景名称。面向学员展示的场景标识，必填。`name` 本身符合 slug 标准，兼具可读路径和编排用途，不需要额外的 `slug` 字段。

**`title`** — 场景标题。可选的场景名称。有些场景只需要视频和分支，不需要额外的标题展示。

**`content`** — 内容地址。场景的核心载体，必填。指向内容资源的完整 URL，客户端直接加载播放。

**`steps`** — 操作步骤列表。可选，类型为 `Step[]`。不是所有场景都需要操作步骤——纯观看型场景可以省略。

**`choices`** — 分支选项。契约上始终存在（必填），类型为 `Choice[]`。空数组表示终结场景——这是课程树分支的唯一出口。

**`criteria`** — 本场景验收标准引用。引用验收标准 ID 列表，不内嵌 Criterion 实体。每步判定看场景级标准；课时总验收 = 场景全过 + 跨场景约束。

## API

| 路由 | 用途 |
|------|------|
| `GET /scenes/{id}` | 场景详情 |
| `PUT /scenes/{id}` | 更新场景 |
| `DELETE /scenes/{id}` | 删除场景 |
| `GET /lessons/{lessonId}/scenes` | 课时下场景列表 |
| `POST /lessons/{lessonId}/scenes` | 课时下创建场景 |

## 示例

```json
{
  "id": "scen-1",
  "lessonId": "less-1",
  "name": "open",
  "title": "开场",
  "content": "https://example.com/open.mp4",
  "steps": [{"order": 1, "description": "启动 Zed"}],
  "choices": [],
  "criteria": ["cri-1"]
}
```
