# Blueprint 课时蓝图

课时的结构骨架：场景骨架、验收文案与承接约束。不含例子名物，换例子一行不动；课时 ID（`Lesson.id`）是挂载锚点。

```go
type Blueprint struct {
    Scenes      []string `json:"scenes"`
    Criteria    []string `json:"criteria"`
    Constraints []string `json:"constraints,omitempty"`
}
```

## 字段

**`scenes`** — 场景骨架，有序。条数是蓝图的常量；带"（××随例子）"标注的条目由例子填空改写，未标注的表述换例子不动。

**`criteria`** — 验收文案，有序，同上。验收文案是学员自核与互核的依据，不是评分细则。

**`constraints`** — 跨课时承接约束，如"玩具版必须是 1.1 与 1.2 做出的那个作品，不另起炉灶"。可缺省。

## 规则

- 课时蓝图随课时读写；课程蓝图按课时 ID 引用它：章结构在课程蓝图，课时数据不复制进课程蓝图。
- 蓝图是事实源：计划由它生成，条数守恒；计划不反写蓝图。

## 示例

```json
{
  "scenes": ["打开 WorkBuddy", "点开新链接，对比着试（动作随例子）"],
  "criteria": ["新版第一屏只有名字、一句话说明、一个开始按钮，核心与上一版完全一致（核心随例子）"]
}
```
