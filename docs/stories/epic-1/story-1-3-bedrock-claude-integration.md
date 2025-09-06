# Story 1.3: Bedrock Claude集成与基础处理

## Story ID
`STORY-1.3`

## Epic
Epic 1: 基础设施与核心处理引擎

## Story描述
作为一个用户，我想要系统使用AI处理我的会议记录，以便获得智能化的会议摘要。

## 优先级
🔴 **Critical** - 核心AI功能，产品的主要价值所在

## Story Points
13

## 验收标准

### 必须完成 (Must Have)
1. ✅ Lambda函数成功调用AWS Bedrock Claude API：
   - 使用Claude 4.0 Sonnet模型
   - 正确配置AWS SDK (boto3)
   - IAM角色具有Bedrock调用权限
   - 区域选择优化（最近的可用区域）

2. ✅ Prompt工程实现：
   - 基础会议摘要prompt模板
   - 支持中英文内容处理
   - Token计算和限制（200K tokens）
   - 系统prompt和用户prompt分离

3. ✅ 处理结果存储：
   - 保存到DynamoDB MeetingSummaries表
   - 包含字段：任务ID、状态、结果、token使用量
   - 原始响应和格式化结果分别存储
   - 处理时间记录

4. ✅ 错误处理和重试：
   - 区分可重试错误（超时、限流）和不可重试错误（无效输入）
   - 指数退避重试策略（初始1秒，最多3次）
   - 错误日志详细记录
   - 失败任务标记和原因说明

5. ✅ 处理超时设置：
   - Lambda函数超时：5分钟
   - Bedrock API调用超时：4分钟
   - 超时后标记任务失败
   - 超时告警配置

6. ✅ API状态端点：
   - 返回处理状态：pending/processing/completed/failed
   - 包含进度百分比（估算）
   - 错误信息（如果失败）
   - 预计完成时间

### 应该完成 (Should Have)
- Prompt版本管理
- A/B测试不同prompt
- Token使用优化
- 响应流式处理

### 可以完成 (Could Have)
- 多模型支持（Claude Instant备选）
- Prompt模板库
- 成本追踪

## 技术细节

### Bedrock配置
```python
import boto3
from typing import Dict, Any

# Bedrock客户端配置
bedrock_client = boto3.client(
    'bedrock-runtime',
    region_name='us-east-1'  # 确认区域可用性
)

# 模型配置
MODEL_ID = "anthropic.claude-4-sonnet-20240229"
MAX_TOKENS = 4096
TEMPERATURE = 0.3  # 保持输出稳定性
```

### Prompt模板
```python
SYSTEM_PROMPT = """你是一个专业的会议记录助手。你的任务是分析会议记录并生成结构化的摘要。

要求：
1. 提取会议的主要议题和讨论要点
2. 识别关键决策和结论
3. 总结下一步行动计划
4. 保持客观和准确，不添加原文中没有的信息
5. 使用清晰的结构和要点形式

输出格式：
## 会议概要
[总体描述]

## 主要议题
- 议题1：[描述]
- 议题2：[描述]

## 关键决策
- 决策1：[描述]
- 决策2：[描述]

## 下一步行动
- 行动1：[描述]
- 行动2：[描述]
"""

def create_user_prompt(meeting_text: str) -> str:
    return f"""请分析以下会议记录并生成摘要：

{meeting_text}

请按照指定格式输出摘要。"""
```

### Lambda处理函数
```python
import json
import uuid
from datetime import datetime
from typing import Dict, Any

def process_meeting_handler(event: Dict[str, Any], context: Any) -> Dict[str, Any]:
    """
    处理会议记录的主Lambda函数
    """
    try:
        # 1. 从SQS获取任务
        task_id = event['Records'][0]['body']['taskId']
        
        # 2. 更新状态为processing
        update_task_status(task_id, 'processing')
        
        # 3. 从S3获取文件内容
        meeting_text = get_file_from_s3(task_id)
        
        # 4. 调用Bedrock Claude
        summary = call_bedrock_claude(meeting_text)
        
        # 5. 保存结果到DynamoDB
        save_summary(task_id, summary)
        
        # 6. 更新状态为completed
        update_task_status(task_id, 'completed')
        
        return {
            'statusCode': 200,
            'body': json.dumps({'taskId': task_id, 'status': 'completed'})
        }
        
    except Exception as e:
        # 错误处理
        handle_error(task_id, str(e))
        raise

def call_bedrock_claude(text: str) -> Dict[str, Any]:
    """
    调用Bedrock Claude API
    """
    request_body = {
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": MAX_TOKENS,
        "temperature": TEMPERATURE,
        "system": SYSTEM_PROMPT,
        "messages": [
            {
                "role": "user",
                "content": create_user_prompt(text)
            }
        ]
    }
    
    response = bedrock_client.invoke_model(
        modelId=MODEL_ID,
        body=json.dumps(request_body)
    )
    
    return json.loads(response['body'].read())
```

### DynamoDB Schema更新
```python
# MeetingSummaries表
{
    "meetingId": "string",  # 主键
    "version": "number",     # 排序键（支持多次处理）
    "summary": {
        "overallSummary": "string",
        "keyTopics": ["string"],
        "keyDecisions": ["string"],
        "nextSteps": ["string"]
    },
    "aiModel": "string",
    "promptVersion": "string",
    "tokenUsage": {
        "promptTokens": "number",
        "completionTokens": "number",
        "totalTokens": "number"
    },
    "processingTime": "number",  # 毫秒
    "createdAt": "timestamp"
}
```

### 错误重试策略
```python
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=10),
    retry=retry_if_exception_type((ConnectionError, TimeoutError))
)
def call_bedrock_with_retry(text: str) -> Dict[str, Any]:
    """
    带重试的Bedrock调用
    """
    return call_bedrock_claude(text)
```

## 依赖关系
- **前置依赖：** Story 1.1（基础设施）、Story 1.2（文件上传）
- **后续Story依赖此Story：** Story 1.4（结果展示）、Story 2.1（发言人识别）

## 测试要求

### 单元测试
- Prompt生成测试
- 错误处理逻辑测试
- 重试机制测试
- Token计算测试

### 集成测试
- Bedrock API调用测试（使用mock）
- DynamoDB写入测试
- SQS消息处理测试
- 端到端处理流程测试

### 验收测试
```python
# 测试用例
def test_successful_processing():
    """测试成功的会议处理流程"""
    # 1. 上传测试文件
    # 2. 触发处理
    # 3. 验证状态更新
    # 4. 验证摘要生成
    # 5. 验证token记录

def test_error_handling():
    """测试错误处理"""
    # 1. 测试无效输入
    # 2. 测试超时处理
    # 3. 测试重试机制
    # 4. 验证错误记录
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| Bedrock API限流 | 中 | 高 | 实现请求队列和限流 |
| 处理成本过高 | 中 | 中 | Token使用监控和优化 |
| 模型响应质量 | 低 | 高 | Prompt持续优化 |
| 区域可用性 | 低 | 高 | 多区域fallback |

## 实施步骤

### Day 1-2: Bedrock集成
1. 配置IAM权限
2. 实现Bedrock客户端
3. 开发基础prompt
4. 测试API调用

### Day 3: Lambda函数开发
1. 实现处理Lambda
2. 集成SQS触发
3. 添加错误处理
4. 实现重试逻辑

### Day 4: 数据存储
1. 创建DynamoDB表
2. 实现数据存储逻辑
3. 添加状态管理
4. 优化查询性能

### Day 5: 测试和优化
1. 单元测试编写
2. 集成测试
3. 性能优化
4. 文档完善

## 完成定义 (Definition of Done)

- [ ] Bedrock API成功调用
- [ ] Lambda函数部署完成
- [ ] 错误处理机制完善
- [ ] 单元测试覆盖率 > 80%
- [ ] 集成测试通过
- [ ] 处理时间 < 30秒（1小时会议）
- [ ] 成本监控配置
- [ ] 文档更新
- [ ] Code Review完成

## 备注
- 密切关注Bedrock API的定价和限制
- 准备fallback到其他AI模型的方案
- 考虑实现响应缓存机制
- 监控prompt效果，持续优化

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*