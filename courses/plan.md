# Plan 课程计划

一门课在某个例子版本下的正式文本：蓝图给出结构与验收文案，例子填入名物，组装生成。计划是派生物，不反写蓝图与课时。

```go
type Plan struct {
    Example string        `json:"example"`
    Scope   string        `json:"scope"`
    Lessons []*LessonPlan `json:"lessons"`
}

type LessonPlan struct {
    LessonID string   `json:"lessonId"`
    Title    string   `json:"title"`
    Scenes   []string `json:"scenes"`
    Criteria []string `json:"criteria"`
    Checks   Checks   `json:"checks"`
}

type Checks struct {
    Scenes   string `json:"scenes"`
    Criteria string `json:"criteria"`
}
```

## 字段

**`example`** — 例子版本。计划的输入之一：贯穿作品的名物填空按版本给出（如 `game` / `store` / `storefront`）。例子不是顶层概念，只是计划输入。

**`scope`** — 组装范围：章名或 `all`。

**`lessons[].lessonId`** — 课时 ID，原样取自蓝图。线上数据按它挂载。

**`lessons[].title`** — 课时标题。取例子版标题；例子没给就用蓝图标题。

**`lessons[].scenes` / `criteria`** — 组装出的正式场景与验收标准。条数、顺序与蓝图完全一致。

**`checks`** — 结构守恒核对：如 `"5/5"`，组装后立即可校验。

## 规则

- 条数守恒：`scenes` 与 `criteria` 不增不减、不合并拆分；槽位标注（"（××随例子）"）不得残留在输出里。
- 课时需求与课时意图随课时进组装上下文：需求帮把握尺度，意图作判断依据；两者都不写进输出。
- 计划可重生成：蓝图或例子改了，重跑组装即可；旧计划不作事实源。

## API

| 路由 | 用途 |
|------|------|
| `GET /courses/{courseId}/plans` | 计划列表 |
| `POST /courses/{courseId}/plans` | 生成计划（指定例子版本与范围） |

## 示例

```json
{
  "example": "storefront",
  "scope": "第一章",
  "lessons": [
    {
      "lessonId": "less-2",
      "title": "做出你的城市地图",
      "scenes": ["打开 WorkBuddy", "点开新链接，对比着看两眼"],
      "criteria": ["新版第一屏只有名字、一句话说明、一个开始按钮，门店信息结构与上一版完全一致"],
      "checks": { "scenes": "2/2", "criteria": "1/1" }
    }
  ]
}
```
