# Intent 课时意图

这一课要达成什么。一张卡片，`title + content`；供组装判断，不写进输出。

```go
type Card struct {
    Title   string `json:"title,omitempty"`
    Content string `json:"content"`
}
```

## 字段

**`title`** — 意图短名，可缺省。

**`content`** — 意图正文，必填。组装计划时的判断依据：填空是否合意、改写是否走样，照意图判断；意图本身不出现在计划输出里。

## 规则

- 课时意图随课时读写，不单设端点。
- 课程意图回答"这门课为什么这样设计"，课时意图回答"这一课要发生什么变化"，两者不互相复制。

## 示例

```json
{ "content": "只换外壳、不动核心再做一遍，体会软件的核心被复用、万变不离其宗。" }
```
