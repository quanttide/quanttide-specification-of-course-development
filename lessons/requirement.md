# Requirement 课时需求

这一课要解决的问题。一张卡片，`title + content`。

```go
type Card struct {
    Title   string `json:"title,omitempty"`
    Content string `json:"content"`
}
```

## 字段

**`title`** — 需求短名，可缺省。课时需求通常一句话，无标题时省略。

**`content`** — 需求正文，必填。完整送入计划组装的上下文：帮大模型把握这一课的尺度，不写进输出。

## 规则

- 课时需求随课时读写，不单设端点。
- 课程需求回答"为什么开这门课"，课时需求回答"这一课解决什么"，两者不互相复制。

## 示例

```json
{ "content": "不用写代码，把第一个能用的作品做出来并上线。" }
```
