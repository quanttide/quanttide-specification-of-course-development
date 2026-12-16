# Intent 课程意图

课程要达成的目标与取舍立场。由卡片列表构成，`title + content`；它是判断依据，不是正文。

```go
type Card struct {
    Title   string `json:"title"`
    Content string `json:"content"`
}

type Intent struct {
    Cards []Card `json:"cards"`
}
```

## 字段

**`title`** — 卡片标题。意图的对象，如"定位"、章名。

**`content`** — 卡片正文。意图本身，完整送入计划组装的上下文。必填。

## 卡片从哪来

课程文档"二、意图"各成卡片：

- 定位：一卡；
- 各章教学意图：一章一卡。

## 规则

- 意图是组装计划的判断依据：填空是否合意、改写是否走样，照意图判断；意图不写进计划输出。
- 意图随课程读写，不单设端点。

## 示例

```json
{
  "cards": [
    { "title": "定位", "content": "从“学编程”转变为“用 AI 做出有人用的东西”。" },
    { "title": "第一章 为自己", "content": "建立“我能做出来”的信心。" }
  ]
}
```
