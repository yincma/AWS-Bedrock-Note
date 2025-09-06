# Story 2.3: 验收标准自动生成

## Story ID
`STORY-2.3`

## Epic
Epic 2: 智能识别与结构化输出

## Story描述
作为一个项目经理，我想要系统为每个行动项生成验收标准，以便明确任务完成的定义。

## 优先级
🟡 **High** - 独特差异化功能，提升任务执行质量

## Story Points
8

## 验收标准

### 必须完成 (Must Have)
1. ✅ 基于行动项内容自动生成验收标准：
   - 每个行动项生成3-5条验收标准
   - 标准具体且可验证
   - 与行动项内容高度相关
   - 避免泛泛而谈的标准

2. ✅ SMART原则应用：
   - Specific（具体）：明确说明要做什么
   - Measurable（可衡量）：有明确的完成标志
   - Achievable（可达成）：在能力范围内
   - Relevant（相关）：与任务目标一致
   - Time-bound（有时限）：明确时间要求

3. ✅ 用户编辑功能：
   - 添加新的验收标准
   - 编辑现有标准
   - 删除不适用的标准
   - 调整标准顺序

4. ✅ 验收标准关联展示：
   - 与对应行动项绑定显示
   - 可展开/折叠查看
   - 标记完成状态
   - 显示完成进度

5. ✅ 导出包含验收标准：
   - 在CSV中包含验收标准列
   - Markdown格式保留层级
   - PDF导出时格式化显示
   - 支持复制到剪贴板

6. ✅ 验收标准模板：
   - 提供常见任务模板
   - 支持自定义模板
   - 模板快速应用
   - 模板管理界面

### 应该完成 (Should Have)
- 验收标准质量评分
- 智能推荐相似标准
- 批量生成优化
- 历史标准复用

### 可以完成 (Could Have)
- 验收标准依赖关系
- 自动化验证检查
- 团队标准库

## 技术细节

### 验收标准生成算法
```python
from typing import List, Dict
from dataclasses import dataclass
import re

@dataclass
class AcceptanceCriterion:
    id: str
    description: str
    is_verifiable: bool
    verification_method: str  # 如何验证
    expected_outcome: str     # 预期结果
    is_met: bool = False
    order: int = 0

class AcceptanceCriteriaGenerator:
    """验收标准生成器"""
    
    # 任务类型模板
    TASK_TEMPLATES = {
        'document': [
            "文档已创建并包含所有必要章节",
            "文档经过相关人员审核确认",
            "文档已上传到指定位置",
            "文档格式符合公司标准"
        ],
        'development': [
            "功能代码已完成并通过编译",
            "单元测试覆盖率达到80%以上",
            "代码已通过Code Review",
            "功能已部署到测试环境"
        ],
        'meeting': [
            "会议邀请已发送给所有参与者",
            "会议议程已提前分享",
            "会议纪要已在24小时内发送",
            "行动项已分配并确认"
        ],
        'analysis': [
            "数据收集完整且准确",
            "分析报告包含关键发现",
            "提出至少3个可行建议",
            "报告已获得管理层认可"
        ]
    }
    
    def generate_criteria(self, action_item: Dict) -> List[AcceptanceCriterion]:
        """为行动项生成验收标准"""
        
        # 1. 识别任务类型
        task_type = self.identify_task_type(action_item['description'])
        
        # 2. 获取基础模板
        base_criteria = self.get_template_criteria(task_type)
        
        # 3. 使用AI生成定制化标准
        ai_criteria = self.generate_with_ai(action_item)
        
        # 4. 合并和优化
        all_criteria = self.merge_and_optimize(base_criteria, ai_criteria)
        
        # 5. 确保SMART原则
        smart_criteria = self.apply_smart_principles(all_criteria, action_item)
        
        return smart_criteria[:5]  # 返回最多5条
    
    def identify_task_type(self, description: str) -> str:
        """识别任务类型"""
        description_lower = description.lower()
        
        type_keywords = {
            'document': ['文档', '报告', '方案', 'document', 'report'],
            'development': ['开发', '实现', '编码', '功能', 'develop', 'implement'],
            'meeting': ['会议', '讨论', '评审', 'meeting', 'review'],
            'analysis': ['分析', '调研', '评估', 'analyze', 'research']
        }
        
        for task_type, keywords in type_keywords.items():
            for keyword in keywords:
                if keyword in description_lower:
                    return task_type
        
        return 'general'
    
    def apply_smart_principles(self, criteria: List[str], action_item: Dict) -> List[AcceptanceCriterion]:
        """应用SMART原则优化验收标准"""
        smart_criteria = []
        
        for idx, criterion_text in enumerate(criteria):
            # 确保具体性
            specific_criterion = self.make_specific(criterion_text, action_item)
            
            # 确保可衡量
            measurable_criterion = self.make_measurable(specific_criterion)
            
            # 添加时间要求
            timed_criterion = self.add_time_bound(measurable_criterion, action_item.get('due_date'))
            
            # 验证方法
            verification_method = self.determine_verification_method(timed_criterion)
            
            smart_criteria.append(AcceptanceCriterion(
                id=f"ac_{action_item['id']}_{idx}",
                description=timed_criterion,
                is_verifiable=True,
                verification_method=verification_method,
                expected_outcome=self.extract_expected_outcome(timed_criterion),
                order=idx
            ))
        
        return smart_criteria
    
    def make_specific(self, criterion: str, action_item: Dict) -> str:
        """使标准更具体"""
        # 替换通用词汇为具体内容
        specific = criterion
        
        if '文档' in criterion and 'description' in action_item:
            # 提取文档名称
            doc_match = re.search(r'《([^》]+)》|"([^"]+)"', action_item['description'])
            if doc_match:
                doc_name = doc_match.group(1) or doc_match.group(2)
                specific = specific.replace('文档', f'《{doc_name}》')
        
        if '相关人员' in criterion and action_item.get('stakeholders'):
            specific = specific.replace('相关人员', ', '.join(action_item['stakeholders']))
        
        return specific
    
    def make_measurable(self, criterion: str) -> str:
        """使标准可衡量"""
        measurable_terms = {
            '完成': '100%完成',
            '提交': '已提交并获得确认',
            '审核': '通过审核并有书面确认',
            '测试': '测试通过率100%',
            '部署': '成功部署并可访问'
        }
        
        result = criterion
        for term, measurable in measurable_terms.items():
            if term in result and not any(m in result for m in ['%', '全部', '所有']):
                result = result.replace(term, measurable)
        
        return result
```

### AI生成Prompt
```python
ACCEPTANCE_CRITERIA_PROMPT = """为以下行动项生成具体、可验证的验收标准。

行动项：
- 描述：{description}
- 责任人：{assignee}
- 截止日期：{due_date}
- 优先级：{priority}

要求：
1. 生成3-5条验收标准
2. 每条标准必须：
   - 具体且明确（避免模糊用语）
   - 可以客观验证（有明确的完成标志）
   - 与任务直接相关
   - 包含可量化的指标（如适用）

3. 使用以下格式：
   - 标准描述
   - 如何验证
   - 预期结果

输出JSON格式：
```json
[
  {
    "description": "项目计划文档包含所有必要章节（范围、时间线、资源、风险）",
    "verification_method": "对照模板检查文档完整性",
    "expected_outcome": "文档通过完整性检查，无遗漏章节"
  }
]
```

请根据行动项的具体内容生成合适的验收标准。
"""

def generate_with_ai(action_item: Dict) -> List[Dict]:
    """使用AI生成验收标准"""
    prompt = ACCEPTANCE_CRITERIA_PROMPT.format(
        description=action_item['description'],
        assignee=action_item.get('assignee', '未分配'),
        due_date=action_item.get('due_date', '未设定'),
        priority=action_item.get('priority', 'medium')
    )
    
    response = call_bedrock_claude(prompt)
    
    import json
    try:
        criteria_data = json.loads(response['content'])
        return criteria_data
    except json.JSONDecodeError:
        # 降级到基础模板
        return []
```

### 前端验收标准组件
```typescript
// components/acceptance-criteria/CriteriaEditor.tsx
import { useState } from 'react';
import { AcceptanceCriterion } from '@/types';
import { DragDropContext, Droppable, Draggable } from 'react-beautiful-dnd';

interface CriteriaEditorProps {
  actionItemId: string;
  criteria: AcceptanceCriterion[];
  onUpdate: (criteria: AcceptanceCriterion[]) => void;
}

export function CriteriaEditor({ actionItemId, criteria, onUpdate }: CriteriaEditorProps) {
  const [isEditing, setIsEditing] = useState(false);
  const [editingId, setEditingId] = useState<string | null>(null);
  
  const handleAddCriterion = () => {
    const newCriterion: AcceptanceCriterion = {
      id: `ac_${Date.now()}`,
      description: '',
      isVerifiable: true,
      verificationMethod: '',
      expectedOutcome: '',
      isMet: false,
      order: criteria.length
    };
    
    onUpdate([...criteria, newCriterion]);
    setEditingId(newCriterion.id);
  };
  
  const handleDragEnd = (result: any) => {
    if (!result.destination) return;
    
    const items = Array.from(criteria);
    const [reorderedItem] = items.splice(result.source.index, 1);
    items.splice(result.destination.index, 0, reorderedItem);
    
    // 更新order
    const updatedItems = items.map((item, index) => ({
      ...item,
      order: index
    }));
    
    onUpdate(updatedItems);
  };
  
  return (
    <div className="space-y-2">
      <div className="flex justify-between items-center mb-3">
        <h4 className="font-medium">验收标准</h4>
        <button
          onClick={handleAddCriterion}
          className="text-sm text-blue-600 hover:text-blue-800"
        >
          + 添加标准
        </button>
      </div>
      
      <DragDropContext onDragEnd={handleDragEnd}>
        <Droppable droppableId="criteria">
          {(provided) => (
            <div {...provided.droppableProps} ref={provided.innerRef}>
              {criteria.map((criterion, index) => (
                <Draggable
                  key={criterion.id}
                  draggableId={criterion.id}
                  index={index}
                >
                  {(provided, snapshot) => (
                    <div
                      ref={provided.innerRef}
                      {...provided.draggableProps}
                      {...provided.dragHandleProps}
                      className={`p-3 border rounded-lg ${
                        snapshot.isDragging ? 'shadow-lg bg-gray-50' : 'bg-white'
                      }`}
                    >
                      <CriterionItem
                        criterion={criterion}
                        isEditing={editingId === criterion.id}
                        onEdit={() => setEditingId(criterion.id)}
                        onSave={(updated) => {
                          const newCriteria = criteria.map(c =>
                            c.id === updated.id ? updated : c
                          );
                          onUpdate(newCriteria);
                          setEditingId(null);
                        }}
                        onDelete={() => {
                          onUpdate(criteria.filter(c => c.id !== criterion.id));
                        }}
                      />
                    </div>
                  )}
                </Draggable>
              ))}
              {provided.placeholder}
            </div>
          )}
        </Droppable>
      </DragDropContext>
      
      {/* 模板选择器 */}
      <TemplateSelector
        onSelect={(template) => {
          const newCriteria = template.criteria.map((c, i) => ({
            ...c,
            id: `ac_${Date.now()}_${i}`,
            order: criteria.length + i
          }));
          onUpdate([...criteria, ...newCriteria]);
        }}
      />
    </div>
  );
}
```

### 验收标准检查组件
```typescript
// components/acceptance-criteria/CriteriaChecklist.tsx
export function CriteriaChecklist({ criteria, onUpdate }: Props) {
  const completedCount = criteria.filter(c => c.isMet).length;
  const totalCount = criteria.length;
  const completionRate = totalCount > 0 ? (completedCount / totalCount) * 100 : 0;
  
  return (
    <div className="space-y-3">
      {/* 进度条 */}
      <div className="mb-4">
        <div className="flex justify-between text-sm text-gray-600 mb-1">
          <span>完成进度</span>
          <span>{completedCount}/{totalCount}</span>
        </div>
        <div className="w-full bg-gray-200 rounded-full h-2">
          <div
            className="bg-green-600 h-2 rounded-full transition-all duration-300"
            style={{ width: `${completionRate}%` }}
          />
        </div>
      </div>
      
      {/* 标准列表 */}
      {criteria.map((criterion) => (
        <div key={criterion.id} className="flex items-start space-x-3">
          <input
            type="checkbox"
            checked={criterion.isMet}
            onChange={(e) => {
              const updated = { ...criterion, isMet: e.target.checked };
              onUpdate(criteria.map(c => c.id === criterion.id ? updated : c));
            }}
            className="mt-1"
          />
          <div className="flex-1">
            <p className={criterion.isMet ? 'line-through text-gray-500' : ''}>
              {criterion.description}
            </p>
            <p className="text-xs text-gray-500 mt-1">
              验证方法：{criterion.verificationMethod}
            </p>
          </div>
        </div>
      ))}
    </div>
  );
}
```

## 依赖关系
- **前置依赖：** Story 2.2（行动项提取）
- **后续Story依赖此Story：** Story 2.4（多格式导出）

## 测试要求

### 单元测试
- SMART原则应用测试
- 模板匹配测试
- 验证方法生成测试

### 集成测试
- AI生成质量测试
- 编辑功能测试
- 导出格式测试

### 验收测试
```python
def test_acceptance_criteria_generation():
    """测试验收标准生成"""
    action_item = {
        'id': 'ai_001',
        'description': '编写项目技术方案文档',
        'assignee': '张三',
        'due_date': '2024-03-20',
        'priority': 'high'
    }
    
    # 生成验收标准
    criteria = generator.generate_criteria(action_item)
    
    # 验证数量
    assert 3 <= len(criteria) <= 5
    
    # 验证SMART原则
    for criterion in criteria:
        assert criterion.is_verifiable
        assert criterion.verification_method
        assert criterion.expected_outcome
        assert '文档' in criterion.description or '方案' in criterion.description
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| 生成质量不稳定 | 中 | 高 | 模板+AI结合 |
| 标准过于通用 | 中 | 中 | 上下文增强 |
| 用户接受度 | 低 | 高 | 提供编辑功能 |

## 实施步骤

### Day 1: 核心算法
1. 实现SMART原则逻辑
2. 创建任务模板库
3. 开发生成算法
4. 单元测试

### Day 2: AI集成
1. 设计生成Prompt
2. 集成Bedrock调用
3. 质量优化
4. 错误处理

### Day 3: 前端编辑器
1. 开发编辑组件
2. 实现拖拽排序
3. 模板选择器
4. 完成状态追踪

### Day 4: 集成测试
1. 端到端测试
2. 导出功能测试
3. 性能优化
4. 文档完善

## 完成定义 (Definition of Done)

- [ ] 生成质量满足SMART原则
- [ ] 每个行动项有3-5条标准
- [ ] 编辑功能完整可用
- [ ] 模板库包含至少10个模板
- [ ] 单元测试覆盖率 > 80%
- [ ] 用户满意度 > 85%
- [ ] 响应时间 < 1秒
- [ ] 文档和培训材料完成

## 备注
- 考虑建立企业标准库
- 支持标准复用和分享
- 关注行业最佳实践
- 预留自动验证接口

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*