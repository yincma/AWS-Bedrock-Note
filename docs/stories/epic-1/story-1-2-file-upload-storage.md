# Story 1.2: 文件上传与存储服务

## Story ID
`STORY-1.2`

## Epic
Epic 1: 基础设施与核心处理引擎

## Story描述
作为一个用户，我想要上传会议记录文件到系统，以便系统能够处理我的会议内容。

## 优先级
🔴 **Critical** - 核心功能，用户交互的第一步

## Story Points
8

## 验收标准

### 必须完成 (Must Have)
1. ✅ Web界面提供文件上传功能：
   - 支持拖放上传
   - 支持点击选择文件
   - 文件选择对话框过滤支持的格式

2. ✅ 文件格式和大小验证：
   - 支持txt格式（UTF-8编码）
   - 支持docx格式（Microsoft Word）
   - 支持markdown格式（.md）
   - 文件大小限制为10MB
   - 前端和后端双重验证

3. ✅ S3存储配置：
   - 文件成功上传到S3存储桶
   - 使用预签名URL直接上传
   - 适当的访问权限设置（私有桶）
   - 文件命名规则：`{userId}/{timestamp}-{uuid}-{originalName}`

4. ✅ 上传进度显示：
   - 实时百分比显示
   - 上传速度显示
   - 预估剩余时间
   - 取消上传功能

5. ✅ 错误处理：
   - 网络错误重试机制（最多3次）
   - 清晰的错误信息显示
   - 支持的错误类型：
     - 文件太大
     - 格式不支持
     - 网络超时
     - 服务器错误

6. ✅ 任务创建：
   - 生成唯一的任务ID（UUID v4）
   - 在DynamoDB创建任务记录
   - 返回任务ID给前端
   - 任务状态初始化为"pending"

### 应该完成 (Should Have)
- 文件内容预览（前100字符）
- 批量上传支持（最多5个文件）
- 上传历史记录
- 重复文件检测

### 可以完成 (Could Have)
- 文件压缩优化
- 断点续传
- 拖放区域美化动画

## 技术细节

### 前端实现
```typescript
// 使用react-dropzone处理拖放
interface UploadComponentProps {
  onUploadComplete: (taskId: string) => void;
  onError: (error: Error) => void;
}

// 文件验证
const acceptedFormats = {
  'text/plain': ['.txt'],
  'application/vnd.openxmlformats-officedocument.wordprocessingml.document': ['.docx'],
  'text/markdown': ['.md']
};

const maxFileSize = 10 * 1024 * 1024; // 10MB
```

### S3配置
```python
# S3 Bucket配置
bucket_name = "aws-bedrock-note-uploads-{environment}"
storage_class = "STANDARD_IA"  # 低频访问，节省成本

# 生命周期策略
lifecycle_rules = {
    "delete_after_30_days": {
        "status": "Enabled",
        "expiration": {"days": 30}
    }
}

# CORS配置
cors_rules = [{
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "PUT", "POST"],
    "AllowedOrigins": ["https://app.domain.com"],
    "MaxAgeSeconds": 3000
}]
```

### Lambda函数
```python
# 生成预签名URL
def generate_presigned_url(file_name: str, content_type: str) -> dict:
    """
    生成S3预签名上传URL
    返回：URL和必要的headers
    """
    pass

# 创建任务记录
def create_task_record(user_id: str, file_metadata: dict) -> str:
    """
    在DynamoDB中创建任务记录
    返回：任务ID
    """
    pass
```

### DynamoDB Schema
```python
# Meetings表
{
    "id": "uuid",  # 任务ID
    "userId": "string",  # Cognito用户ID
    "originalFileName": "string",
    "fileUrl": "string",  # S3 URL
    "status": "pending",  # 初始状态
    "uploadedAt": "timestamp",
    "fileSize": "number",
    "fileType": "string"
}
```

## 依赖关系
- **前置依赖：** Story 1.1（基础设施）
- **后续Story依赖此Story：** Story 1.3（AI处理）

## 测试要求

### 单元测试
- 文件验证逻辑测试
- 预签名URL生成测试
- 任务ID生成测试

### 集成测试
- 端到端上传流程测试
- S3存储验证
- DynamoDB记录创建验证

### 验收测试
```javascript
// Playwright E2E测试
test('用户可以成功上传会议记录文件', async ({ page }) => {
  // 1. 导航到上传页面
  // 2. 选择有效文件
  // 3. 验证进度显示
  // 4. 验证成功消息
  // 5. 验证任务ID返回
});

test('系统拒绝无效文件', async ({ page }) => {
  // 1. 尝试上传大于10MB的文件
  // 2. 验证错误消息
  // 3. 尝试上传不支持的格式
  // 4. 验证错误消息
});
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| S3上传失败 | 低 | 高 | 实现重试机制 |
| 大文件阻塞 | 中 | 中 | 分片上传 |
| CORS问题 | 低 | 高 | 充分测试配置 |

## 实施步骤

### Day 1: 后端API实现
1. 创建上传Lambda函数
2. 实现预签名URL生成
3. 配置S3桶和权限
4. 创建DynamoDB任务表

### Day 2: 前端上传组件
1. 实现react-dropzone集成
2. 添加文件验证
3. 实现进度跟踪
4. 错误处理UI

### Day 3: 集成测试
1. 前后端联调
2. 上传流程测试
3. 错误场景测试
4. 性能优化

## 完成定义 (Definition of Done)

- [ ] 前端上传组件完成
- [ ] 后端API实现完成
- [ ] S3配置正确
- [ ] 单元测试覆盖率 > 80%
- [ ] 集成测试通过
- [ ] E2E测试通过
- [ ] 文档更新
- [ ] Code Review完成
- [ ] 部署到开发环境

## 备注
- 考虑未来支持更多文件格式（PDF、音频）
- 预留批量上传接口
- 注意GDPR合规性（文件加密存储）

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*