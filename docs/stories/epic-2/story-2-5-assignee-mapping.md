# Story 2.5: 责任人映射配置

## Story ID
`STORY-2.5`

## Epic
Epic 2: 智能识别与结构化输出

## Story描述
作为一个团队管理者，我想要配置责任人别名映射，以便系统能准确识别团队成员。

## 优先级
🟢 **Medium** - 提升识别准确性的辅助功能

## Story Points
5

## 验收标准

### 必须完成 (Must Have)
1. ✅ 设置页面映射配置界面：
   - 清晰的表单布局
   - 添加映射规则按钮
   - 编辑现有规则
   - 删除规则功能
   - 实时保存提示

2. ✅ 多别名映射支持：
   - 一个正式姓名对应多个别名
   - 支持"小王"→"王建国"格式
   - 支持昵称、英文名映射
   - 支持部门简称映射

3. ✅ 映射规则自动应用：
   - 处理时自动替换
   - 优先级处理（精确匹配优先）
   - 冲突检测和提示
   - 应用前后对比

4. ✅ 导入/导出配置：
   - JSON格式导出
   - CSV格式支持
   - 批量导入验证
   - 导入冲突处理

5. ✅ 用户级别保存：
   - 映射配置绑定用户账户
   - 跨会话持久化
   - 云端同步
   - 版本历史

6. ✅ 命中率统计：
   - 显示各规则使用次数
   - 识别成功率统计
   - 未匹配名称列表
   - 优化建议

### 应该完成 (Should Have)
- 团队共享映射库
- 智能别名建议
- 模糊匹配支持
- 部门组织架构集成

### 可以完成 (Could Have)
- LDAP/AD集成
- 企业通讯录同步
- AI自动学习映射

## 技术细节

### 数据模型
```typescript
// 映射规则数据结构
interface AliasMapping {
  id: string;
  userId: string;
  rules: MappingRule[];
  createdAt: string;
  updatedAt: string;
  version: number;
}

interface MappingRule {
  id: string;
  formalName: string;      // 正式姓名
  aliases: string[];        // 别名列表
  department?: string;      // 部门（可选）
  email?: string;          // 邮箱（可选）
  enabled: boolean;        // 是否启用
  hitCount: number;        // 命中次数
  lastUsed?: string;       // 最后使用时间
  priority: number;        // 优先级（数字越小优先级越高）
}

// 统计数据
interface MappingStatistics {
  totalRules: number;
  totalHits: number;
  successRate: number;
  unmatchedNames: string[];
  topUsedRules: MappingRule[];
  suggestions: SuggestionItem[];
}
```

### 映射服务实现
```python
import json
import re
from typing import Dict, List, Optional, Tuple
from collections import defaultdict
import Levenshtein  # 用于模糊匹配

class AssigneeMappingService:
    """责任人映射服务"""
    
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.mapping_rules = self.load_user_mappings()
        self.hit_statistics = defaultdict(int)
        self.unmatched_names = set()
    
    def load_user_mappings(self) -> List[Dict]:
        """从数据库加载用户映射规则"""
        # 从DynamoDB加载
        response = dynamodb.get_item(
            TableName='UserMappings',
            Key={'userId': {'S': self.user_id}}
        )
        
        if 'Item' in response:
            return json.loads(response['Item']['rules']['S'])
        return []
    
    def save_user_mappings(self):
        """保存用户映射规则到数据库"""
        dynamodb.put_item(
            TableName='UserMappings',
            Item={
                'userId': {'S': self.user_id},
                'rules': {'S': json.dumps(self.mapping_rules)},
                'updatedAt': {'S': datetime.now().isoformat()}
            }
        )
    
    def apply_mappings(self, text: str) -> Tuple[str, Dict]:
        """
        应用映射规则到文本
        返回：(处理后文本, 映射统计)
        """
        processed_text = text
        mapping_stats = {
            'total_replacements': 0,
            'rules_applied': [],
            'before_after': []
        }
        
        # 按优先级排序规则
        sorted_rules = sorted(self.mapping_rules, key=lambda x: x.get('priority', 999))
        
        for rule in sorted_rules:
            if not rule.get('enabled', True):
                continue
            
            formal_name = rule['formalName']
            
            for alias in rule['aliases']:
                # 创建匹配模式（支持词边界）
                pattern = r'\b' + re.escape(alias) + r'\b'
                
                # 计算替换次数
                matches = re.findall(pattern, processed_text)
                if matches:
                    # 记录映射前后对比
                    mapping_stats['before_after'].append({
                        'before': alias,
                        'after': formal_name,
                        'count': len(matches)
                    })
                    
                    # 执行替换
                    processed_text = re.sub(pattern, formal_name, processed_text)
                    
                    # 更新统计
                    mapping_stats['total_replacements'] += len(matches)
                    mapping_stats['rules_applied'].append(rule['id'])
                    
                    # 更新命中统计
                    self.hit_statistics[rule['id']] += len(matches)
                    self.update_rule_statistics(rule['id'], len(matches))
        
        # 识别未匹配的潜在姓名
        self.identify_unmatched_names(processed_text)
        
        return processed_text, mapping_stats
    
    def identify_unmatched_names(self, text: str):
        """识别文本中未匹配的潜在姓名"""
        # 简单的中文姓名模式
        chinese_name_pattern = r'[^\s：:，,。.]{2,4}(?=：|:|说|表示|认为|建议|负责)'
        
        potential_names = re.findall(chinese_name_pattern, text)
        
        for name in potential_names:
            # 检查是否已在映射规则中
            if not self.is_name_mapped(name):
                self.unmatched_names.add(name)
    
    def is_name_mapped(self, name: str) -> bool:
        """检查姓名是否已映射"""
        for rule in self.mapping_rules:
            if name == rule['formalName'] or name in rule.get('aliases', []):
                return True
        return False
    
    def suggest_mappings(self) -> List[Dict]:
        """基于未匹配名称建议新的映射规则"""
        suggestions = []
        
        for unmatched in self.unmatched_names:
            # 查找相似的正式姓名
            for rule in self.mapping_rules:
                formal_name = rule['formalName']
                
                # 计算编辑距离
                distance = Levenshtein.distance(unmatched, formal_name)
                
                # 如果相似度高，建议作为别名
                if distance <= 2:  # 编辑距离小于等于2
                    suggestions.append({
                        'unmatched': unmatched,
                        'suggested_formal': formal_name,
                        'confidence': 1 - (distance / max(len(unmatched), len(formal_name)))
                    })
        
        return sorted(suggestions, key=lambda x: x['confidence'], reverse=True)
    
    def import_mappings(self, file_content: str, format: str = 'json') -> Dict:
        """导入映射配置"""
        import_stats = {
            'success': 0,
            'failed': 0,
            'conflicts': []
        }
        
        try:
            if format == 'json':
                new_rules = json.loads(file_content)
            elif format == 'csv':
                new_rules = self.parse_csv_mappings(file_content)
            else:
                raise ValueError(f"Unsupported format: {format}")
            
            # 检测冲突
            for new_rule in new_rules:
                conflict = self.check_conflict(new_rule)
                if conflict:
                    import_stats['conflicts'].append(conflict)
                    import_stats['failed'] += 1
                else:
                    self.add_or_update_rule(new_rule)
                    import_stats['success'] += 1
            
            # 保存到数据库
            self.save_user_mappings()
            
        except Exception as e:
            import_stats['error'] = str(e)
        
        return import_stats
    
    def export_mappings(self, format: str = 'json') -> str:
        """导出映射配置"""
        if format == 'json':
            return json.dumps(self.mapping_rules, indent=2, ensure_ascii=False)
        elif format == 'csv':
            import csv
            import io
            
            output = io.StringIO()
            writer = csv.writer(output)
            
            # 写入表头
            writer.writerow(['正式姓名', '别名', '部门', '启用', '命中次数'])
            
            # 写入数据
            for rule in self.mapping_rules:
                for alias in rule['aliases']:
                    writer.writerow([
                        rule['formalName'],
                        alias,
                        rule.get('department', ''),
                        '是' if rule.get('enabled', True) else '否',
                        rule.get('hitCount', 0)
                    ])
            
            return output.getvalue()
        else:
            raise ValueError(f"Unsupported format: {format}")
```

### 前端配置界面
```typescript
// components/settings/AssigneeMappingConfig.tsx
import { useState, useEffect } from 'react';
import { Plus, Trash2, Download, Upload, BarChart } from 'lucide-react';

export function AssigneeMappingConfig() {
  const [mappingRules, setMappingRules] = useState<MappingRule[]>([]);
  const [statistics, setStatistics] = useState<MappingStatistics | null>(null);
  const [showImportDialog, setShowImportDialog] = useState(false);
  const [editingRule, setEditingRule] = useState<string | null>(null);
  
  useEffect(() => {
    loadMappings();
    loadStatistics();
  }, []);
  
  const loadMappings = async () => {
    const response = await fetch('/api/user/mappings');
    const data = await response.json();
    setMappingRules(data.rules);
  };
  
  const handleAddRule = () => {
    const newRule: MappingRule = {
      id: `rule_${Date.now()}`,
      formalName: '',
      aliases: [''],
      enabled: true,
      hitCount: 0,
      priority: mappingRules.length
    };
    
    setMappingRules([...mappingRules, newRule]);
    setEditingRule(newRule.id);
  };
  
  const handleSaveRule = async (rule: MappingRule) => {
    const updated = mappingRules.map(r => r.id === rule.id ? rule : r);
    setMappingRules(updated);
    
    // 保存到后端
    await fetch('/api/user/mappings', {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ rules: updated })
    });
    
    setEditingRule(null);
  };
  
  const handleDeleteRule = async (ruleId: string) => {
    const updated = mappingRules.filter(r => r.id !== ruleId);
    setMappingRules(updated);
    
    await fetch('/api/user/mappings', {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ rules: updated })
    });
  };
  
  const handleExport = async (format: 'json' | 'csv') => {
    const response = await fetch(`/api/user/mappings/export?format=${format}`);
    const blob = await response.blob();
    
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `mapping-rules.${format}`;
    a.click();
    
    window.URL.revokeObjectURL(url);
  };
  
  return (
    <div className="space-y-6">
      {/* 标题和操作栏 */}
      <div className="flex justify-between items-center">
        <h2 className="text-xl font-semibold">责任人映射配置</h2>
        <div className="flex space-x-2">
          <button
            onClick={handleAddRule}
            className="flex items-center px-3 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
          >
            <Plus className="w-4 h-4 mr-1" />
            添加规则
          </button>
          
          <button
            onClick={() => setShowImportDialog(true)}
            className="flex items-center px-3 py-2 border border-gray-300 rounded hover:bg-gray-50"
          >
            <Upload className="w-4 h-4 mr-1" />
            导入
          </button>
          
          <button
            onClick={() => handleExport('json')}
            className="flex items-center px-3 py-2 border border-gray-300 rounded hover:bg-gray-50"
          >
            <Download className="w-4 h-4 mr-1" />
            导出
          </button>
        </div>
      </div>
      
      {/* 统计信息 */}
      {statistics && (
        <div className="bg-gray-50 p-4 rounded-lg">
          <div className="flex items-center mb-2">
            <BarChart className="w-5 h-5 mr-2 text-gray-600" />
            <h3 className="font-medium">使用统计</h3>
          </div>
          <div className="grid grid-cols-4 gap-4 text-sm">
            <div>
              <span className="text-gray-600">总规则数：</span>
              <span className="font-medium">{statistics.totalRules}</span>
            </div>
            <div>
              <span className="text-gray-600">总命中次数：</span>
              <span className="font-medium">{statistics.totalHits}</span>
            </div>
            <div>
              <span className="text-gray-600">识别成功率：</span>
              <span className="font-medium">{statistics.successRate}%</span>
            </div>
            <div>
              <span className="text-gray-600">未匹配名称：</span>
              <span className="font-medium">{statistics.unmatchedNames.length}</span>
            </div>
          </div>
        </div>
      )}
      
      {/* 映射规则列表 */}
      <div className="space-y-2">
        {mappingRules.map((rule) => (
          <MappingRuleCard
            key={rule.id}
            rule={rule}
            isEditing={editingRule === rule.id}
            onEdit={() => setEditingRule(rule.id)}
            onSave={handleSaveRule}
            onDelete={() => handleDeleteRule(rule.id)}
          />
        ))}
      </div>
      
      {/* 未匹配名称建议 */}
      {statistics && statistics.unmatchedNames.length > 0 && (
        <div className="mt-6">
          <h3 className="font-medium mb-2">未匹配的名称（建议添加映射）</h3>
          <div className="flex flex-wrap gap-2">
            {statistics.unmatchedNames.map(name => (
              <span
                key={name}
                className="px-2 py-1 bg-yellow-100 text-yellow-800 rounded text-sm cursor-pointer hover:bg-yellow-200"
                onClick={() => handleAddSuggestion(name)}
              >
                {name}
              </span>
            ))}
          </div>
        </div>
      )}
      
      {/* 导入对话框 */}
      {showImportDialog && (
        <ImportDialog
          onClose={() => setShowImportDialog(false)}
          onImport={handleImport}
        />
      )}
    </div>
  );
}

// 映射规则卡片组件
function MappingRuleCard({ rule, isEditing, onEdit, onSave, onDelete }: RuleCardProps) {
  const [localRule, setLocalRule] = useState(rule);
  
  if (isEditing) {
    return (
      <div className="border rounded-lg p-4 bg-white">
        <div className="space-y-3">
          <div>
            <label className="block text-sm font-medium mb-1">正式姓名</label>
            <input
              type="text"
              value={localRule.formalName}
              onChange={(e) => setLocalRule({ ...localRule, formalName: e.target.value })}
              className="w-full px-3 py-2 border rounded"
              placeholder="例如：王建国"
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-1">别名（每行一个）</label>
            <textarea
              value={localRule.aliases.join('\n')}
              onChange={(e) => setLocalRule({
                ...localRule,
                aliases: e.target.value.split('\n').filter(a => a.trim())
              })}
              className="w-full px-3 py-2 border rounded"
              rows={3}
              placeholder="例如：&#10;小王&#10;王工&#10;David Wang"
            />
          </div>
          
          <div className="flex justify-end space-x-2">
            <button
              onClick={() => onSave(localRule)}
              className="px-3 py-1 bg-green-600 text-white rounded text-sm"
            >
              保存
            </button>
            <button
              onClick={() => onEdit()}
              className="px-3 py-1 border border-gray-300 rounded text-sm"
            >
              取消
            </button>
          </div>
        </div>
      </div>
    );
  }
  
  return (
    <div className="border rounded-lg p-4 bg-white hover:shadow-sm transition-shadow">
      <div className="flex justify-between items-start">
        <div className="flex-1">
          <div className="flex items-center mb-1">
            <span className="font-medium">{rule.formalName}</span>
            <span className="ml-2 text-xs text-gray-500">
              命中 {rule.hitCount} 次
            </span>
          </div>
          <div className="text-sm text-gray-600">
            别名：{rule.aliases.join('、')}
          </div>
        </div>
        
        <div className="flex space-x-2">
          <button
            onClick={onEdit}
            className="text-blue-600 hover:text-blue-800"
          >
            编辑
          </button>
          <button
            onClick={onDelete}
            className="text-red-600 hover:text-red-800"
          >
            <Trash2 className="w-4 h-4" />
          </button>
        </div>
      </div>
    </div>
  );
}
```

## 依赖关系
- **前置依赖：** Story 2.1（发言人识别）、Story 2.2（行动项提取）
- **后续Story依赖此Story：** 无

## 测试要求

### 单元测试
- 映射规则应用测试
- 冲突检测测试
- 导入导出测试
- 统计计算测试

### 集成测试
- 端到端配置流程测试
- 数据持久化测试
- 并发更新测试

### 验收测试
```javascript
test('责任人映射配置', async ({ page }) => {
  // 1. 导航到设置页面
  await page.goto('/settings/mapping');
  
  // 2. 添加新规则
  await page.click('button:text("添加规则")');
  await page.fill('input[placeholder*="王建国"]', '王建国');
  await page.fill('textarea', '小王\n王工\nDavid');
  await page.click('button:text("保存")');
  
  // 3. 验证规则保存
  await expect(page.locator('text=王建国')).toBeVisible();
  
  // 4. 测试导出
  const downloadPromise = page.waitForEvent('download');
  await page.click('button:text("导出")');
  const download = await downloadPromise;
  expect(download.suggestedFilename()).toContain('.json');
  
  // 5. 验证应用效果
  await uploadMeetingWithAliases(page);
  await verifyAliasesReplaced(page);
});
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| 规则冲突 | 中 | 中 | 冲突检测和提示 |
| 性能影响 | 低 | 中 | 缓存和优化 |
| 数据同步问题 | 低 | 高 | 版本控制机制 |

## 实施步骤

### Day 1: 后端服务
1. 实现映射服务类
2. 数据库表设计
3. API端点开发
4. 统计功能实现

### Day 2: 前端界面
1. 配置页面布局
2. 规则编辑组件
3. 导入导出功能
4. 统计展示

### Day 3: 集成测试
1. 端到端流程测试
2. 应用效果验证
3. 性能优化
4. 文档编写

## 完成定义 (Definition of Done)

- [ ] 配置界面完成
- [ ] CRUD操作正常
- [ ] 导入导出功能可用
- [ ] 映射规则正确应用
- [ ] 统计功能准确
- [ ] 单元测试覆盖率 > 80%
- [ ] 响应时间 < 500ms
- [ ] 用户文档完成

## 备注
- 考虑团队级别的共享映射库
- 预留企业通讯录集成接口
- 关注隐私保护（姓名脱敏）
- 支持映射规则版本管理

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*