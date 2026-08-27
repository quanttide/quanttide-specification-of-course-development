# API 与状态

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
