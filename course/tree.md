# 数据模型与 API 契约

字段名即服务端 API 的 JSON 标签（camelCase），各语言 SDK 一一对应，不做转换层。必填列对齐 `tests/schemas/` 的 JSON Schema。

## Course 课程

教学单元，学员端目录直接展示。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `id` | string | ✅ | 唯一标识 |
| `name` | string | ✅ | 课程名称 |
| `slug` | string | ✅ | URL 标识 |
| `description` | string | — | 课程描述 |
| `status` | string | — | `draft` / `published` |
| `sortOrder` | int | — | 目录阶梯顺序 |

## Lesson 课时

教学内容的最小组织单元，归属课程（`courseId`）。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `id` | string | ✅ | 唯一标识 |
| `courseId` | string | ✅ | 所属课程 |
| `title` | string | ✅ | 课时标题 |
| `slug` | string | ✅ | URL 标识 |
| `description` | string | — | 课时描述 |
| `duration` | int | — | 课时时长（分钟），默认 45 |
| `sortOrder` | int | — | 课时顺序 |
| `status` | string | — | `draft` / `published` |
| `startSceneId` | string | — | 入口场景 ID |
| `criteria` | string[] | — | 课时总验收标准引用列表 |

## Scene 场景

视频片段，互动课时的基本单元。场景不内嵌于课程树展开——通过课时子路由按需加载。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `id` | string | ✅ | 唯一标识 |
| `lessonId` | string | ✅ | 所属课时 |
| `title` | string | — | 场景标题 |
| `slug` | string | ✅ | URL 标识 |
| `videoUrl` | string | ✅ | 本段视频地址 |
| `steps` | Step[] | — | 操作步骤列表 |
| `verifyTip` | string | — | 验证方式提示 |
| `choices` | Choice[] | ✅ | 分支选项；**空数组表示终结场景**（契约上始终存在） |
| `criteria` | string[] | — | 本场景完成的验收标准引用列表 |

### Step

`{ "order": int, "content": string }`

### Choice

`{ "label": string, "targetSceneId": string }`

## Criterion 验收标准

跨领域对接的原子单元：由课程研发阶段定义，学习云完成记录的 `criterion_id` **直连本实体 ID**——无本地副本、无映射表、无注册快照。

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `id` | string | ✅ | 唯一标识 |
| `lessonId` | string | ✅ | 所属课时 |
| `sceneId` | string | — | 所属场景；**缺省为课时级标准** |
| `title` | string | ✅ | 标准名称（人类可读，非全局唯一） |
| `description` | string | ✅ | 判定规则（什么算做对） |

验收语义：每步判定看场景级标准；课时总验收 = 全部场景标准通过 + 跨场景约束（如安全/合规），两条链路共用同一 Criterion 清单。

## 状态语义

- 仅 `published` 内容对外可见；
- 枚举为小写字符串（沿用 API 形态），不再使用大写枚举值表述。

## API 路由

以下为课程云（qtcloud-course provider）的课程域路由。模板常量与具体路径构造函数由 toolkit Go 包 `Route*` 提供，消费方不得手写字符串：

| 路由模板 | 用途 |
|----------|------|
| `GET /courses` · `GET /courses/{id}` · `POST /courses` · `PUT /courses/{id}` · `DELETE /courses/{id}` | 课程 CRUD |
| `GET /lessons` · `POST /lessons` · `GET/PUT/DELETE /lessons/{id}` | 课时全局 CRUD |
| `GET/POST /courses/{courseId}/lessons` | 课程下课时列表 / 创建 |
| `GET/PUT/DELETE /scenes/{id}` · `GET/POST /lessons/{lessonId}/scenes` | 场景 CRUD 与按需加载 |
| `GET /criteria` + 单资源与 lesson/scene 子路由 | 验收标准清单与维护 |

静态路径常量：`/courses` `/lessons` `/scenes` `/criteria`。

## JSON 标本

与 `tests/fixtures/` 同源：

```json
{
  "id": "less-1",
  "courseId": "prod",
  "title": "创立故事",
  "slug": "story",
  "duration": 45,
  "sortOrder": 1,
  "status": "published",
  "startSceneId": "scen-1",
  "criteria": ["cri-1", "cri-2"]
}
```

```json
{
  "id": "scen-1",
  "lessonId": "less-1",
  "title": "开场",
  "slug": "open",
  "videoUrl": "https://example.com/open.mp4",
  "steps": [{ "order": 1, "content": "启动 Zed" }],
  "verifyTip": "确认 Zed 已启动",
  "choices": [],
  "criteria": ["cri-1"]
}
```

```json
{
  "id": "cri-1",
  "lessonId": "less-1",
  "sceneId": "scen-1",
  "title": "会连接 Zed",
  "description": "Zed 启动且可编辑文件"
}
```
