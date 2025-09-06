# Story 2.1: 发言人识别与独立摘要

## Story ID
`STORY-2.1`

## Epic
Epic 2: 智能识别与结构化输出

## Story描述
作为一个项目经理，我想要系统识别不同发言人并生成独立摘要，以便快速了解每个人的主要观点。

## 优先级
🟡 **High** - 核心差异化功能，提升会议记录价值

## Story Points
8

## 验收标准

### 必须完成 (Must Have)
1. ✅ 自动识别发言人标记：
   - 识别格式："张三："、"李四说："、"[王五]"
   - 支持中文姓名（2-4个字）
   - 支持英文姓名（First Last格式）
   - 支持混合格式（如"David张："）

2. ✅ 为每个发言人生成独立摘要：
   - 提取每个人的核心观点
   - 保持原意不失真
   - 摘要长度适中（每人100-300字）
   - 按重要性排序观点

3. ✅ 发言人分组展示：
   - 按发言顺序或重要性排序
   - 每人显示独立卡片
   - 展示姓名和角色（如识别到）
   - 可折叠/展开详细内容

4. ✅ 支持中英文识别：
   - 中文姓名正确解析
   - 英文姓名正确解析
   - 拼音姓名支持
   - 昵称和简称处理

5. ✅ 未识别内容处理：
   - 归类为"其他发言"
   - 独立显示未分类内容
   - 提供手动分配功能
   - 标记可能的发言人

6. ✅ 发言统计信息：
   - 发言次数统计
   - 总字数统计
   - 发言时长估算（基于字数）
   - 参与度百分比

### 应该完成 (Should Have)
- 发言人角色推断
- 情感倾向分析
- 发言时间分布图
- 导出发言人报告

### 可以完成 (Could Have)
- 发言人头像支持
- 声纹识别准备
- 多语言支持

## 技术细节

### 发言人识别算法
```python
import re
from typing import List, Dict, Tuple
from dataclasses import dataclass

@dataclass
class Speaker:
    name: str
    original_name: str  # 原始识别的名称
    statements: List[str]
    word_count: int
    speak_count: int

def identify_speakers(text: str) -> Dict[str, Speaker]:
    """
    识别会议记录中的发言人
    """
    speakers = {}
    
    # 发言人识别正则表达式
    patterns = [
        r'([^：:\s]{2,4})[：:]',  # 中文姓名：内容
        r'\[([^\]]+)\]',          # [姓名]内容
        r'([A-Z][a-z]+ [A-Z][a-z]+):',  # English Name:
        r'([^说\s]{2,4})说[：:]',  # 某某说：
    ]
    
    current_speaker = None
    lines = text.split('\n')
    
    for line in lines:
        # 尝试识别发言人
        speaker_found = False
        for pattern in patterns:
            match = re.match(pattern, line)
            if match:
                speaker_name = match.group(1)
                current_speaker = normalize_speaker_name(speaker_name)
                
                if current_speaker not in speakers:
                    speakers[current_speaker] = Speaker(
                        name=current_speaker,
                        original_name=speaker_name,
                        statements=[],
                        word_count=0,
                        speak_count=0
                    )
                
                # 提取发言内容
                content = line[match.end():].strip()
                if content:
                    speakers[current_speaker].statements.append(content)
                    speakers[current_speaker].word_count += len(content)
                    speakers[current_speaker].speak_count += 1
                
                speaker_found = True
                break
        
        # 如果没有找到新发言人，继续使用当前发言人
        if not speaker_found and current_speaker and line.strip():
            speakers[current_speaker].statements.append(line.strip())
            speakers[current_speaker].word_count += len(line.strip())
    
    return speakers

def normalize_speaker_name(name: str) -> str:
    """
    标准化发言人姓名
    """
    # 移除多余空格
    name = name.strip()
    
    # 处理常见别名
    aliases = {
        '小王': '王经理',
        '小李': '李工',
        # 从用户配置加载更多别名
    }
    
    return aliases.get(name, name)
```

### AI摘要生成Prompt
```python
SPEAKER_SUMMARY_PROMPT = """分析以下是{speaker_name}在会议中的所有发言，生成一个结构化的个人发言摘要。

发言内容：
{statements}

请按以下格式输出：

## 主要观点
1. [最重要的观点]
2. [次重要的观点]
3. [其他关键观点]

## 提出的建议
- [建议1]
- [建议2]

## 承担的任务
- [任务1]
- [任务2]

## 关注的问题
- [问题1]
- [问题2]

注意：
- 保持客观，不添加原文没有的信息
- 突出该发言人的独特贡献
- 如果某个部分没有内容，可以省略该部分
"""

def generate_speaker_summary(speaker: Speaker) -> str:
    """
    为单个发言人生成AI摘要
    """
    statements_text = '\n'.join(speaker.statements)
    
    prompt = SPEAKER_SUMMARY_PROMPT.format(
        speaker_name=speaker.name,
        statements=statements_text
    )
    
    # 调用Bedrock Claude
    response = call_bedrock_claude(prompt)
    return response['content']
```

### 数据模型更新
```typescript
// Speaker表结构
interface SpeakerRecord {
  id: string;
  meetingId: string;
  name: string;
  normalizedName: string;
  summary: {
    keyPoints: string[];
    suggestions: string[];
    tasks: string[];
    concerns: string[];
  };
  statistics: {
    speakCount: number;
    wordCount: number;
    percentageOfMeeting: number;
  };
  statements: string[];  // 原始发言列表
  createdAt: string;
}
```

### 前端展示组件
```typescript
// components/results/SpeakerCard.tsx
interface SpeakerCardProps {
  speaker: SpeakerRecord;
  expanded?: boolean;
  onToggle?: () => void;
}

export function SpeakerCard({ speaker, expanded = false, onToggle }: SpeakerCardProps) {
  return (
    <div className="border rounded-lg p-4 mb-4">
      <div 
        className="flex justify-between items-center cursor-pointer"
        onClick={onToggle}
      >
        <div>
          <h3 className="text-lg font-semibold">{speaker.name}</h3>
          <div className="text-sm text-gray-600">
            发言 {speaker.statistics.speakCount} 次 · 
            {speaker.statistics.wordCount} 字 · 
            占比 {speaker.statistics.percentageOfMeeting}%
          </div>
        </div>
        <button className="text-gray-500">
          {expanded ? '▼' : '▶'}
        </button>
      </div>
      
      {expanded && (
        <div className="mt-4">
          {speaker.summary.keyPoints.length > 0 && (
            <div className="mb-3">
              <h4 className="font-medium mb-1">主要观点</h4>
              <ul className="list-disc list-inside text-sm">
                {speaker.summary.keyPoints.map((point, i) => (
                  <li key={i}>{point}</li>
                ))}
              </ul>
            </div>
          )}
          
          {speaker.summary.tasks.length > 0 && (
            <div className="mb-3">
              <h4 className="font-medium mb-1">承担任务</h4>
              <ul className="list-disc list-inside text-sm">
                {speaker.summary.tasks.map((task, i) => (
                  <li key={i}>{task}</li>
                ))}
              </ul>
            </div>
          )}
        </div>
      )}
    </div>
  );
}
```

## 依赖关系
- **前置依赖：** Story 1.3（AI处理基础）
- **后续Story依赖此Story：** Story 2.2（行动项提取）、Story 2.5（责任人映射）

## 测试要求

### 单元测试
- 发言人识别正则测试
- 姓名标准化测试
- 统计计算测试
- 分组逻辑测试

### 集成测试
- 端到端发言人识别测试
- AI摘要生成测试
- 数据存储测试

### 验收测试用例
```python
def test_speaker_identification():
    """测试发言人识别功能"""
    test_text = """
    张三：我们需要讨论一下项目进度。
    李四说：我同意，目前进度有些滞后。
    [王五] 技术方案需要重新评估。
    David: We should consider the budget.
    张三：那我们下周开会详细讨论。
    """
    
    speakers = identify_speakers(test_text)
    
    assert len(speakers) == 4
    assert '张三' in speakers
    assert speakers['张三'].speak_count == 2
    assert 'David' in speakers
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| 发言人识别错误 | 中 | 中 | 提供手动修正功能 |
| 中英文混合处理 | 中 | 低 | 完善正则表达式 |
| 摘要质量不稳定 | 低 | 中 | Prompt持续优化 |

## 实施步骤

### Day 1: 发言人识别算法
1. 实现识别正则表达式
2. 开发姓名标准化逻辑
3. 编写单元测试
4. 处理边界情况

### Day 2: AI摘要生成
1. 设计发言人摘要Prompt
2. 集成Bedrock调用
3. 优化摘要质量
4. 批量处理优化

### Day 3: 数据存储和API
1. 创建Speaker数据表
2. 实现存储逻辑
3. 开发查询API
4. 添加缓存机制

### Day 4: 前端展示
1. 开发SpeakerCard组件
2. 实现展开/折叠交互
3. 添加统计图表
4. 响应式适配

## 完成定义 (Definition of Done)

- [ ] 发言人识别准确率 > 90%
- [ ] 所有格式都能正确识别
- [ ] AI摘要质量符合预期
- [ ] 前端展示清晰美观
- [ ] 单元测试覆盖率 > 80%
- [ ] 集成测试通过
- [ ] 文档更新
- [ ] Code Review完成
- [ ] 性能满足要求

## 备注
- 考虑未来支持语音转文字后的说话人分离
- 预留与视频会议系统集成的接口
- 关注GDPR合规（发言人隐私）

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*