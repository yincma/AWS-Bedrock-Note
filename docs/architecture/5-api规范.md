# 5. API规范

详细的OpenAPI 3.0规范请参见 [api-specification.yaml](./api/openapi.yaml)

主要端点包括：
- `POST /meetings` - 创建新的会议处理任务
- `GET /meetings` - 获取用户的会议列表
- `GET /meetings/{meetingId}` - 获取会议详情
- `GET /meetings/{meetingId}/status` - 获取处理状态
- `GET /meetings/{meetingId}/summary` - 获取会议摘要
- `GET /meetings/{meetingId}/speakers` - 获取发言人列表
- `GET /meetings/{meetingId}/action-items` - 获取行动项列表
- `POST /meetings/{meetingId}/export` - 导出会议记录
- `GET /user/profile` - 获取用户配置
- `PATCH /user/profile` - 更新用户配置
