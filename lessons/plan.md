# Plan 课时计划

一个课时在某个例子版本下的正式文本：蓝图骨架填入例子名物，组装出可直接交付的文本。派生物，不反写蓝图。

```go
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

**`lessonId`** — 课时 ID，原样取自蓝图。线上数据按它挂载。

**`title`** — 课时标题。取例子版标题；例子没给就用蓝图标题。

**`scenes` / `criteria`** — 组装出的正式场景与验收标准，条数、顺序与蓝图完全一致。

**`checks`** — 条数核对，如 `"5/5"`；槽位标注不得残留。

## 规则

- 组装输入：课时蓝图 + 课时需求 + 课时意图 + 例子填空。需求与意图只进上下文，不进输出。
- 计划不落为事实源：蓝图或例子改了就重生成，不手工续写。
- 课时计划是课程计划的成员：整章或全课程的组装按课程计划走，单课时组装用于调试。

## 示例

```json
{
  "lessonId": "less-2",
  "title": "做出你的城市地图",
  "scenes": ["打开 WorkBuddy", "点开新链接，对比着看两眼"],
  "criteria": ["新版第一屏只有名字、一句话说明、一个开始按钮，门店信息结构与上一版完全一致"],
  "checks": { "scenes": "2/2", "criteria": "1/1" }
}
```
