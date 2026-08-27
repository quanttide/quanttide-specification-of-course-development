# Criterion 聚合

聚合外引用。跨领域对接的原子单元，由课程研发阶段定义，学习云完成记录的 `criterion_id` 直连本实体 ID——无本地副本、无映射表、无注册快照。

```go
type Criterion struct {
    ID          string `json:"id"`
    SceneID     string `json:"sceneId,omitempty"`
    Title       string `json:"title"`
    Description string `json:"description"`
}
```

## 字段

**`id`** — 唯一标识。验收标准的内部主键，UUID，全局唯一。学习云完成记录的 `criterion_id` 直连此 ID——这是跨域对接的锚点。

**`sceneId`** — 所属场景。可选字段。有值时表示场景级标准，为空时表示课时级标准。场景级标准用于「每步判定」，课时级标准用于「跨场景约束」（如安全/合规）。

**`title`** — 标准名称。人类可读的验收标准名称，用于展示与检索，必填。不要求全局唯一——同一个课时下不重复即可。命名风格应简洁明确，如「会连接 Zed」「能独立完成部署」。

**`description`** — 判定规则。描述「什么算做对」的判定规则，必填，是验收标准的核心内容。例如 `title` 为「会连接 Zed」，`description` 为「Zed 启动且可编辑文件」。

## API

| 路由 | 用途 |
|------|------|
| `GET /criteria` | 验收标准全局列表 |
| `GET /criteria/{id}` | 验收标准详情 |
| `POST /criteria` | 创建验收标准 |
| `PUT /criteria/{id}` | 更新验收标准 |
| `DELETE /criteria/{id}` | 删除验收标准 |
| `GET /scenes/{sceneId}/criteria` | 场景下验收标准列表 |
| `POST /scenes/{sceneId}/criteria` | 场景下创建验收标准 |

## 示例

```json
{
  "id": "cri-1",
  "sceneId": "scen-1",
  "title": "会连接 Zed",
  "description": "Zed 启动且可编辑文件"
}
```
