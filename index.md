# 课程域规格

课程域：定义「教什么、用什么教」。组织侧信息（谁买单、谁学习）与教学实施（谁来教）不在本规格范围内。

## 聚合

课程域由四个聚合构成，核心聚合结构如下：

```
Course（聚合根）
├── Lesson
│   ├── Scene
│   │   ├── Step（值对象）
│   │   └── Choice（值对象）
│   └── Criterion（引用）
└── Criterion（引用）
```

| 聚合 | 聚合角色 | 职责 |
|------|---------|------|
| [Course](./course/) | 聚合根 | 课程，教学单元 |
| [Lesson](./lesson/) | 聚合内实体 | 课时，教学内容的最小组织单元 |
| [Scene](./scene/) | 聚合内实体 | 场景，课时的互动视频片段 |
| [Criterion](./criterion/) | 聚合外引用 | 验收标准，跨领域对接的原子单元 |

## 状态

聚合内所有实体共享同一状态语义：`draft`（草稿）与 `published`（已发布）。仅 `published` 内容对外可见。

## 路由

| 路径 | 聚合位置 |
|------|---------|
| `/courses` | 聚合根集合 |
| `/courses/{id}` | 单个聚合根 |
| `/courses/{courseId}/lessons` | 聚合根下的 Lesson 子集合 |
| `/lessons/{lessonId}/scenes` | Lesson 下的 Scene 子集合 |
| `/criteria` | 验收标准集合 |
| `/lessons/{lessonId}/criteria` | Lesson 下的 Criterion 引用 |
| `/scenes/{sceneId}/criteria` | Scene 下的 Criterion 引用 |
