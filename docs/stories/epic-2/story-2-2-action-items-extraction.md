# Story 2.2: 行动项智能提取

## Story ID
`STORY-2.2`

## Epic
Epic 2: 智能识别与结构化输出

## Story描述
作为一个项目经理，我想要系统自动识别会议中的行动项，以便确保所有任务都被记录和跟踪。

## 优先级
🟡 **High** - 核心价值功能，直接影响会议执行力

## Story Points
10

## 验收标准

### 必须完成 (Must Have)
1. ✅ 语义理解识别行动项：
   - 识别关键词："需要完成"、"负责处理"、"请准备"
   - 识别时间词："下周前"、"月底之前"、"明天"
   - 识别责任词："负责"、"牵头"、"协助"
   - 上下文理解，避免误判

2. ✅ 行动项信息提取：
   - 任务描述（清晰、具体）
   - 责任人（主要负责人、协助人）
   - 截止时间（如果提及）
   - 优先级推断（基于语气和关键词）

3. ✅ 列表形式展示：
   - 表格或卡片布局
   - 支持勾选标记完成
   - 按优先级/时间排序
   - 状态标识（待办/进行中/完成）

4. ✅ 未分配处理：
   - 未识别责任人标记为"待分配"
   - 高亮显示需要确认
   - 支持批量分配
   - 发送分配提醒

5. ✅ 手动管理功能：
   - 添加新行动项
   - 编辑现有行动项
   - 删除错误识别
   - 合并重复项

6. ✅ CSV导出功能：
   - 标准CSV格式
   - 包含所有字段
   - UTF-8编码支持中文
   - 可导入项目管理工具（Jira、Trello等）

### 应该完成 (Should Have)
- 依赖关系识别
- 重复任务检测
- 历史任务关联
- 任务模板库

### 可以完成 (Could Have)
- 与项目管理工具API集成
- 任务提醒通知
- 进度跟踪

## 技术细节

### 行动项识别算法
```python
import re
from datetime import datetime, timedelta
from typing import List, Dict, Optional
from dataclasses import dataclass
from enum import Enum

class Priority(Enum):
    HIGH = "high"
    MEDIUM = "medium"
    LOW = "low"

@dataclass
class ActionItem:
    id: str
    description: str
    assignee: Optional[str]
    due_date: Optional[datetime]
    priority: Priority
    source_text: str  # 原始文本
    confidence: float  # 识别置信度

class ActionItemExtractor:
    """行动项提取器"""
    
    # 行动项关键词
    ACTION_KEYWORDS = [
        '需要', '必须', '应该', '负责', '完成', '提交',
        '准备', '处理', '跟进', '确认', '安排', '协调',
        'need to', 'must', 'should', 'will', 'responsible'
    ]
    
    # 时间关键词
    TIME_KEYWORDS = {
        '今天': 0, '明天': 1, '后天': 2,
        '本周': 7, '下周': 14, '本月底': 30,
        'today': 0, 'tomorrow': 1, 'next week': 7
    }
    
    # 优先级关键词
    PRIORITY_KEYWORDS = {
        Priority.HIGH: ['紧急', '立即', '马上', 'urgent', 'asap', 'critical'],
        Priority.MEDIUM: ['尽快', '优先', 'soon', 'priority'],
        Priority.LOW: ['有空', '之后', '以后', 'later', 'when possible']
    }
    
    def extract_action_items(self, text: str) -> List[ActionItem]:
        """从文本中提取行动项"""
        action_items = []
        sentences = self.split_sentences(text)
        
        for sentence in sentences:
            if self.is_action_item(sentence):
                action_item = self.parse_action_item(sentence)
                if action_item:
                    action_items.append(action_item)
        
        # 使用AI增强识别
        ai_items = self.extract_with_ai(text)
        action_items.extend(ai_items)
        
        # 去重和合并
        action_items = self.deduplicate_items(action_items)
        
        return action_items
    
    def is_action_item(self, sentence: str) -> bool:
        """判断句子是否包含行动项"""
        sentence_lower = sentence.lower()
        
        # 检查是否包含行动关键词
        for keyword in self.ACTION_KEYWORDS:
            if keyword in sentence_lower:
                return True
        
        # 检查是否是祈使句
        if self.is_imperative(sentence):
            return True
        
        return False
    
    def parse_action_item(self, sentence: str) -> Optional[ActionItem]:
        """解析行动项详情"""
        # 提取任务描述
        description = self.extract_description(sentence)
        if not description:
            return None
        
        # 提取责任人
        assignee = self.extract_assignee(sentence)
        
        # 提取截止时间
        due_date = self.extract_due_date(sentence)
        
        # 推断优先级
        priority = self.infer_priority(sentence)
        
        # 计算置信度
        confidence = self.calculate_confidence(sentence, description, assignee)
        
        return ActionItem(
            id=self.generate_id(),
            description=description,
            assignee=assignee,
            due_date=due_date,
            priority=priority,
            source_text=sentence,
            confidence=confidence
        )
    
    def extract_assignee(self, text: str) -> Optional[str]:
        """提取责任人"""
        patterns = [
            r'([^，,。.]+)负责',
            r'由([^，,。.]+)完成',
            r'请([^，,。.]+)处理',
            r'@(\w+)',
            r'指派给([^，,。.]+)',
        ]
        
        for pattern in patterns:
            match = re.search(pattern, text)
            if match:
                return match.group(1).strip()
        
        return None
    
    def extract_due_date(self, text: str) -> Optional[datetime]:
        """提取截止日期"""
        today = datetime.now()
        
        # 相对时间
        for keyword, days in self.TIME_KEYWORDS.items():
            if keyword in text:
                return today + timedelta(days=days)
        
        # 绝对日期 (简单示例)
        date_pattern = r'(\d{1,2})月(\d{1,2})日'
        match = re.search(date_pattern, text)
        if match:
            month = int(match.group(1))
            day = int(match.group(2))
            year = today.year
            # 处理跨年情况
            if month < today.month:
                year += 1
            try:
                return datetime(year, month, day)
            except ValueError:
                pass
        
        return None
    
    def infer_priority(self, text: str) -> Priority:
        """推断优先级"""
        text_lower = text.lower()
        
        for priority, keywords in self.PRIORITY_KEYWORDS.items():
            for keyword in keywords:
                if keyword in text_lower:
                    return priority
        
        # 默认中等优先级
        return Priority.MEDIUM
```

### AI增强提取Prompt
```python
ACTION_EXTRACTION_PROMPT = """分析以下会议记录，识别所有的行动项（需要完成的任务）。

会议内容：
{meeting_text}

请识别所有行动项，并以JSON格式输出，每个行动项包含：
- description: 任务描述（简洁明确）
- assignee: 责任人（如果能识别）
- due_date: 截止日期（如果提及，格式：YYYY-MM-DD）
- priority: 优先级（high/medium/low）
- source: 原文引用

输出格式：
```json
[
  {
    "description": "准备项目进度报告",
    "assignee": "张三",
    "due_date": "2024-03-15",
    "priority": "high",
    "source": "张三需要在下周五前准备好项目进度报告"
  }
]
```

注意：
- 只提取明确的行动项，不要推测
- 保持任务描述的具体性和可执行性
- 如果无法确定某个字段，使用null
"""

def extract_with_ai(text: str) -> List[ActionItem]:
    """使用AI增强行动项提取"""
    prompt = ACTION_EXTRACTION_PROMPT.format(meeting_text=text)
    
    response = call_bedrock_claude(prompt)
    
    # 解析JSON响应
    import json
    try:
        items_data = json.loads(response['content'])
        action_items = []
        
        for item_data in items_data:
            action_item = ActionItem(
                id=generate_id(),
                description=item_data['description'],
                assignee=item_data.get('assignee'),
                due_date=parse_date(item_data.get('due_date')),
                priority=Priority(item_data.get('priority', 'medium')),
                source_text=item_data.get('source', ''),
                confidence=0.9  # AI提取的置信度较高
            )
            action_items.append(action_item)
        
        return action_items
    except (json.JSONDecodeError, KeyError) as e:
        print(f"Failed to parse AI response: {e}")
        return []
```

### 前端行动项管理组件
```typescript
// components/action-items/ActionItemsTable.tsx
import { useState } from 'react';
import { ActionItem } from '@/types';

export function ActionItemsTable({ items, onUpdate }: Props) {
  const [editingId, setEditingId] = useState<string | null>(null);
  
  return (
    <div className="overflow-x-auto">
      <table className="min-w-full divide-y divide-gray-200">
        <thead className="bg-gray-50">
          <tr>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              状态
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              任务描述
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              责任人
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              截止日期
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              优先级
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              操作
            </th>
          </tr>
        </thead>
        <tbody className="bg-white divide-y divide-gray-200">
          {items.map((item) => (
            <ActionItemRow
              key={item.id}
              item={item}
              isEditing={editingId === item.id}
              onEdit={() => setEditingId(item.id)}
              onSave={(updated) => {
                onUpdate(updated);
                setEditingId(null);
              }}
              onDelete={() => handleDelete(item.id)}
            />
          ))}
        </tbody>
      </table>
      
      <div className="mt-4 flex justify-between">
        <button
          onClick={handleAddNew}
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          添加行动项
        </button>
        
        <button
          onClick={handleExportCSV}
          className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
        >
          导出为CSV
        </button>
      </div>
    </div>
  );
}
```

### CSV导出功能
```typescript
function exportToCSV(items: ActionItem[]): void {
  const headers = ['任务描述', '责任人', '截止日期', '优先级', '状态'];
  
  const rows = items.map(item => [
    item.description,
    item.assignee || '待分配',
    item.dueDate ? formatDate(item.dueDate) : '',
    item.priority,
    item.status
  ]);
  
  const csvContent = [
    headers.join(','),
    ...rows.map(row => row.map(cell => `"${cell}"`).join(','))
  ].join('\n');
  
  const blob = new Blob(['\ufeff' + csvContent], { type: 'text/csv;charset=utf-8;' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = `action-items-${Date.now()}.csv`;
  link.click();
}
```

## 依赖关系
- **前置依赖：** Story 1.3（AI处理）、Story 2.1（发言人识别）
- **后续Story依赖此Story：** Story 2.3（验收标准生成）

## 测试要求

### 单元测试
- 行动项识别逻辑测试
- 日期提取测试
- 优先级推断测试
- CSV生成测试

### 集成测试
- AI提取准确性测试
- 数据存储测试
- 导出功能测试

### 验收测试
```javascript
// E2E测试
test('行动项识别和管理', async ({ page }) => {
  // 1. 上传包含行动项的会议记录
  await uploadMeetingFile(page, 'meeting-with-actions.txt');
  
  // 2. 等待处理完成
  await waitForProcessing(page);
  
  // 3. 验证行动项被识别
  await page.goto('/results/task-id/action-items');
  const actionItems = await page.locator('.action-item-row');
  expect(await actionItems.count()).toBeGreaterThan(0);
  
  // 4. 测试编辑功能
  await page.click('.edit-button:first-child');
  await page.fill('input[name="assignee"]', '李四');
  await page.click('.save-button');
  
  // 5. 测试CSV导出
  const downloadPromise = page.waitForEvent('download');
  await page.click('button:text("导出为CSV")');
  const download = await downloadPromise;
  expect(download.suggestedFilename()).toContain('.csv');
});
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| 误识别率高 | 中 | 高 | 提供手动修正 |
| 日期解析错误 | 中 | 中 | 多种格式支持 |
| 责任人匹配失败 | 高 | 中 | 别名映射系统 |

## 实施步骤

### Day 1-2: 核心识别算法
1. 实现规则基础识别
2. 开发日期提取逻辑
3. 实现优先级推断
4. 单元测试编写

### Day 3: AI增强
1. 设计提取Prompt
2. 集成Bedrock调用
3. JSON解析处理
4. 准确性优化

### Day 4: 前端界面
1. 开发表格组件
2. 实现编辑功能
3. 添加/删除功能
4. CSV导出实现

### Day 5: 集成测试
1. 端到端流程测试
2. 导出功能验证
3. 性能优化
4. 文档完善

## 完成定义 (Definition of Done)

- [ ] 行动项识别准确率 > 85%
- [ ] 所有CRUD操作正常
- [ ] CSV导出功能可用
- [ ] 支持中英文混合
- [ ] 单元测试覆盖率 > 80%
- [ ] E2E测试通过
- [ ] 响应时间 < 2秒
- [ ] 文档更新完成

## 备注
- 考虑集成Jira、Trello API
- 预留批量操作接口
- 关注任务去重逻辑
- 保留审计日志

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*