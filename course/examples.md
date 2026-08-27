# JSON 标本

与 toolkit `tests/fixtures/` 同源：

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
