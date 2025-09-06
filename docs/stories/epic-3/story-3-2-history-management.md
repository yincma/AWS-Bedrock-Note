# Story 3.2: 历史记录管理系统

## Story ID
`STORY-3.2`

## Epic
Epic 3: 用户体验优化与生产就绪

## Story描述
作为一个用户，我想要查看和管理我的历史处理记录，以便回顾过往会议和复用处理结果。

## 优先级
🟡 **High** - 重要的用户价值功能

## Story Points
8

## 验收标准

### 必须完成 (Must Have)
1. ✅ 时间轴展示：
   - 按日期分组显示
   - 时间倒序排列
   - 无限滚动加载
   - 今天/昨天/本周标识

2. ✅ 筛选功能：
   - 日期范围选择
   - 会议主题搜索
   - 处理状态过滤
   - 多条件组合

3. ✅ 全文搜索：
   - 搜索会议内容
   - 高亮匹配结果
   - 搜索建议
   - 搜索历史

4. ✅ 批量操作：
   - 批量选择
   - 批量删除
   - 批量导出
   - 全选/反选

5. ✅ 记录详情：
   - 处理时间
   - 文件名
   - 处理状态
   - 结果预览（前200字）
   - 快速操作按钮

6. ✅ 重新处理：
   - 使用最新AI模型
   - 保留原始结果
   - 版本对比
   - 处理参数调整

### 应该完成 (Should Have)
- 收藏功能
- 标签分类
- 分享链接
- 回收站

### 可以完成 (Could Have)
- 协作评论
- 版本历史
- 数据分析

## 技术细节

### 数据模型和索引设计
```python
# DynamoDB表设计
HISTORY_TABLE = {
    'TableName': 'MeetingHistory',
    'KeySchema': [
        {'AttributeName': 'userId', 'KeyType': 'HASH'},
        {'AttributeName': 'createdAt#meetingId', 'KeyType': 'RANGE'}
    ],
    'GlobalSecondaryIndexes': [
        {
            'IndexName': 'StatusIndex',
            'Keys': [
                {'AttributeName': 'userId', 'KeyType': 'HASH'},
                {'AttributeName': 'status#createdAt', 'KeyType': 'RANGE'}
            ]
        },
        {
            'IndexName': 'SearchIndex',
            'Keys': [
                {'AttributeName': 'userId', 'KeyType': 'HASH'},
                {'AttributeName': 'searchableText', 'KeyType': 'RANGE'}
            ]
        }
    ]
}

# ElasticSearch索引映射
ES_INDEX_MAPPING = {
    "mappings": {
        "properties": {
            "meetingId": {"type": "keyword"},
            "userId": {"type": "keyword"},
            "title": {
                "type": "text",
                "analyzer": "ik_max_word",  # 中文分词
                "search_analyzer": "ik_smart"
            },
            "content": {
                "type": "text",
                "analyzer": "ik_max_word",
                "search_analyzer": "ik_smart"
            },
            "summary": {"type": "text"},
            "speakers": {"type": "keyword"},
            "actionItems": {"type": "text"},
            "createdAt": {"type": "date"},
            "status": {"type": "keyword"},
            "tags": {"type": "keyword"},
            "fileSize": {"type": "long"},
            "processingTime": {"type": "long"}
        }
    }
}
```

### 历史记录服务
```python
from typing import List, Dict, Optional
from datetime import datetime, timedelta
import boto3
from elasticsearch import Elasticsearch

class HistoryService:
    """历史记录管理服务"""
    
    def __init__(self):
        self.dynamodb = boto3.resource('dynamodb')
        self.table = self.dynamodb.Table('MeetingHistory')
        self.es = Elasticsearch([{'host': 'localhost', 'port': 9200}])
    
    def get_user_history(
        self,
        user_id: str,
        start_date: Optional[datetime] = None,
        end_date: Optional[datetime] = None,
        status: Optional[str] = None,
        limit: int = 20,
        last_evaluated_key: Optional[Dict] = None
    ) -> Dict:
        """获取用户历史记录"""
        
        # 构建查询条件
        key_condition = Key('userId').eq(user_id)
        
        if start_date and end_date:
            range_condition = Key('createdAt#meetingId').between(
                f"{start_date.isoformat()}#",
                f"{end_date.isoformat()}#zzz"
            )
            key_condition = key_condition & range_condition
        
        # 查询参数
        query_params = {
            'KeyConditionExpression': key_condition,
            'Limit': limit,
            'ScanIndexForward': False  # 倒序
        }
        
        if last_evaluated_key:
            query_params['ExclusiveStartKey'] = last_evaluated_key
        
        if status:
            query_params['FilterExpression'] = Attr('status').eq(status)
        
        # 执行查询
        response = self.table.query(**query_params)
        
        # 处理结果
        items = self.enrich_history_items(response['Items'])
        
        return {
            'items': items,
            'lastEvaluatedKey': response.get('LastEvaluatedKey'),
            'hasMore': 'LastEvaluatedKey' in response
        }
    
    def search_history(
        self,
        user_id: str,
        query: str,
        filters: Optional[Dict] = None,
        from_: int = 0,
        size: int = 20
    ) -> Dict:
        """全文搜索历史记录"""
        
        # 构建ES查询
        es_query = {
            "bool": {
                "must": [
                    {"term": {"userId": user_id}},
                    {
                        "multi_match": {
                            "query": query,
                            "fields": ["title^2", "content", "summary", "actionItems"],
                            "type": "best_fields",
                            "operator": "or",
                            "fuzziness": "AUTO"
                        }
                    }
                ]
            }
        }
        
        # 添加过滤条件
        if filters:
            if filters.get('dateRange'):
                es_query['bool']['filter'] = {
                    "range": {
                        "createdAt": {
                            "gte": filters['dateRange']['start'],
                            "lte": filters['dateRange']['end']
                        }
                    }
                }
            
            if filters.get('status'):
                es_query['bool']['must'].append(
                    {"term": {"status": filters['status']}}
                )
        
        # 执行搜索
        result = self.es.search(
            index="meeting_history",
            body={
                "query": es_query,
                "from": from_,
                "size": size,
                "highlight": {
                    "fields": {
                        "content": {},
                        "summary": {},
                        "title": {}
                    }
                },
                "sort": [
                    {"_score": {"order": "desc"}},
                    {"createdAt": {"order": "desc"}}
                ]
            }
        )
        
        return {
            'total': result['hits']['total']['value'],
            'items': [self.format_search_result(hit) for hit in result['hits']['hits']],
            'took': result['took']
        }
    
    def delete_history_items(self, user_id: str, meeting_ids: List[str]) -> Dict:
        """批量删除历史记录"""
        
        success_count = 0
        failed_items = []
        
        with self.table.batch_writer() as batch:
            for meeting_id in meeting_ids:
                try:
                    # 先查询获取完整的key
                    response = self.table.query(
                        KeyConditionExpression=Key('userId').eq(user_id),
                        FilterExpression=Attr('meetingId').eq(meeting_id),
                        Limit=1
                    )
                    
                    if response['Items']:
                        item = response['Items'][0]
                        batch.delete_item(
                            Key={
                                'userId': user_id,
                                'createdAt#meetingId': item['createdAt#meetingId']
                            }
                        )
                        
                        # 同时从ES删除
                        self.es.delete(index="meeting_history", id=meeting_id)
                        
                        success_count += 1
                except Exception as e:
                    failed_items.append({
                        'meetingId': meeting_id,
                        'error': str(e)
                    })
        
        return {
            'success': success_count,
            'failed': len(failed_items),
            'failedItems': failed_items
        }
    
    def reprocess_meeting(self, user_id: str, meeting_id: str, options: Dict = None) -> str:
        """重新处理会议记录"""
        
        # 获取原始文件
        original = self.get_meeting_details(user_id, meeting_id)
        if not original:
            raise ValueError(f"Meeting {meeting_id} not found")
        
        # 创建新的处理任务
        new_task_id = self.create_reprocess_task({
            'originalMeetingId': meeting_id,
            'fileUrl': original['fileUrl'],
            'userId': user_id,
            'options': options or {},
            'version': 2  # 标记为重新处理版本
        })
        
        return new_task_id
```

### 前端历史记录界面
```typescript
// components/history/HistoryView.tsx
import { useState, useEffect, useCallback } from 'react';
import { useInfiniteQuery } from '@tanstack/react-query';
import { Calendar, Search, Filter, Download, Trash2, RefreshCw } from 'lucide-react';
import { format, isToday, isYesterday, isThisWeek } from 'date-fns';
import { zhCN } from 'date-fns/locale';

export function HistoryView() {
  const [filters, setFilters] = useState({
    dateRange: null,
    status: 'all',
    searchQuery: ''
  });
  const [selectedItems, setSelectedItems] = useState<Set<string>>(new Set());
  const [showFilters, setShowFilters] = useState(false);
  
  // 无限滚动查询
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isLoading,
    refetch
  } = useInfiniteQuery({
    queryKey: ['history', filters],
    queryFn: ({ pageParam = null }) => fetchHistory({ ...filters, cursor: pageParam }),
    getNextPageParam: (lastPage) => lastPage.lastEvaluatedKey
  });
  
  // 全文搜索
  const handleSearch = useCallback(
    debounce((query: string) => {
      setFilters(prev => ({ ...prev, searchQuery: query }));
    }, 500),
    []
  );
  
  // 批量删除
  const handleBatchDelete = async () => {
    if (selectedItems.size === 0) return;
    
    if (!confirm(`确定要删除 ${selectedItems.size} 条记录吗？`)) return;
    
    try {
      await deleteHistoryItems(Array.from(selectedItems));
      setSelectedItems(new Set());
      refetch();
      toast.success('删除成功');
    } catch (error) {
      toast.error('删除失败');
    }
  };
  
  // 格式化日期分组
  const groupByDate = (items: MeetingHistory[]) => {
    const groups: Record<string, MeetingHistory[]> = {};
    
    items.forEach(item => {
      const date = new Date(item.createdAt);
      let groupKey: string;
      
      if (isToday(date)) {
        groupKey = '今天';
      } else if (isYesterday(date)) {
        groupKey = '昨天';
      } else if (isThisWeek(date)) {
        groupKey = '本周';
      } else {
        groupKey = format(date, 'yyyy年MM月', { locale: zhCN });
      }
      
      if (!groups[groupKey]) {
        groups[groupKey] = [];
      }
      groups[groupKey].push(item);
    });
    
    return groups;
  };
  
  const allItems = data?.pages.flatMap(page => page.items) ?? [];
  const groupedItems = groupByDate(allItems);
  
  return (
    <div className="max-w-6xl mx-auto p-6">
      {/* 标题和操作栏 */}
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold">历史记录</h1>
        
        <div className="flex space-x-2">
          {selectedItems.size > 0 && (
            <>
              <span className="text-sm text-gray-600 self-center">
                已选择 {selectedItems.size} 项
              </span>
              <button
                onClick={handleBatchDelete}
                className="flex items-center px-3 py-2 bg-red-600 text-white rounded hover:bg-red-700"
              >
                <Trash2 className="w-4 h-4 mr-1" />
                删除
              </button>
            </>
          )}
          
          <button
            onClick={() => setShowFilters(!showFilters)}
            className="flex items-center px-3 py-2 border border-gray-300 rounded hover:bg-gray-50"
          >
            <Filter className="w-4 h-4 mr-1" />
            筛选
          </button>
        </div>
      </div>
      
      {/* 搜索栏 */}
      <div className="mb-4">
        <div className="relative">
          <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-5 h-5 text-gray-400" />
          <input
            type="text"
            placeholder="搜索会议内容..."
            onChange={(e) => handleSearch(e.target.value)}
            className="w-full pl-10 pr-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>
      </div>
      
      {/* 筛选器 */}
      {showFilters && (
        <FilterPanel
          filters={filters}
          onChange={setFilters}
          onClose={() => setShowFilters(false)}
        />
      )}
      
      {/* 历史记录列表 */}
      {isLoading ? (
        <div className="text-center py-12">
          <div className="inline-block animate-spin rounded-full h-8 w-8 border-b-2 border-gray-900"></div>
        </div>
      ) : (
        <div className="space-y-6">
          {Object.entries(groupedItems).map(([date, items]) => (
            <div key={date}>
              <h3 className="text-lg font-semibold mb-3 text-gray-700">{date}</h3>
              <div className="space-y-2">
                {items.map((item) => (
                  <HistoryCard
                    key={item.meetingId}
                    item={item}
                    isSelected={selectedItems.has(item.meetingId)}
                    onSelect={(selected) => {
                      const newSelected = new Set(selectedItems);
                      if (selected) {
                        newSelected.add(item.meetingId);
                      } else {
                        newSelected.delete(item.meetingId);
                      }
                      setSelectedItems(newSelected);
                    }}
                    onReprocess={() => handleReprocess(item.meetingId)}
                  />
                ))}
              </div>
            </div>
          ))}
          
          {/* 加载更多 */}
          {hasNextPage && (
            <div className="text-center py-4">
              <button
                onClick={() => fetchNextPage()}
                disabled={isFetchingNextPage}
                className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 disabled:opacity-50"
              >
                {isFetchingNextPage ? '加载中...' : '加载更多'}
              </button>
            </div>
          )}
        </div>
      )}
    </div>
  );
}

// 历史记录卡片
function HistoryCard({ item, isSelected, onSelect, onReprocess }: CardProps) {
  return (
    <div className="bg-white border rounded-lg p-4 hover:shadow-md transition-shadow">
      <div className="flex items-start">
        <input
          type="checkbox"
          checked={isSelected}
          onChange={(e) => onSelect(e.target.checked)}
          className="mt-1 mr-3"
        />
        
        <div className="flex-1">
          <div className="flex justify-between items-start mb-2">
            <div>
              <h4 className="font-medium text-lg">{item.title}</h4>
              <p className="text-sm text-gray-600">
                {format(new Date(item.createdAt), 'yyyy-MM-dd HH:mm')}
              </p>
            </div>
            
            <StatusBadge status={item.status} />
          </div>
          
          <p className="text-gray-700 mb-3 line-clamp-2">
            {item.summary}
          </p>
          
          <div className="flex justify-between items-center">
            <div className="text-sm text-gray-500">
              <span>{item.speakerCount} 位发言人</span>
              <span className="mx-2">•</span>
              <span>{item.actionItemCount} 个行动项</span>
            </div>
            
            <div className="flex space-x-2">
              <button
                onClick={() => window.open(`/results/${item.meetingId}`)}
                className="text-blue-600 hover:text-blue-800 text-sm"
              >
                查看
              </button>
              <button
                onClick={onReprocess}
                className="text-green-600 hover:text-green-800 text-sm"
              >
                <RefreshCw className="w-4 h-4 inline mr-1" />
                重新处理
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}
```

## 依赖关系
- **前置依赖：** Story 1.3（数据存储）、Story 1.4（前端界面）
- **后续Story依赖此Story：** 无

## 测试要求

### 单元测试
- 查询逻辑测试
- 搜索算法测试
- 批量操作测试
- 日期分组测试

### 集成测试
- 分页加载测试
- 搜索性能测试
- 批量删除测试

### 验收测试
```javascript
test('历史记录管理', async ({ page }) => {
  // 1. 访问历史记录页面
  await page.goto('/history');
  
  // 2. 验证记录显示
  await expect(page.locator('.history-card')).toHaveCount(greaterThan(0));
  
  // 3. 测试搜索
  await page.fill('input[placeholder*="搜索"]', '项目进度');
  await page.waitForTimeout(600); // 等待防抖
  await expect(page.locator('.history-card')).toHaveCount(greaterThan(0));
  
  // 4. 测试筛选
  await page.click('button:text("筛选")');
  await page.selectOption('select[name="status"]', 'completed');
  await expect(page.locator('.status-badge:text("完成")')).toBeVisible();
  
  // 5. 测试批量删除
  await page.check('input[type="checkbox"]', { index: 0 });
  await page.check('input[type="checkbox"]', { index: 1 });
  await page.click('button:text("删除")');
  await page.click('button:text("确定")');
  
  // 6. 测试重新处理
  await page.click('button:has-text("重新处理")').first();
  await expect(page).toHaveURL(/\/processing\//);
});
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| 数据量过大 | 高 | 中 | 分页和索引优化 |
| 搜索性能 | 中 | 高 | ElasticSearch优化 |
| 删除误操作 | 中 | 高 | 确认对话框+回收站 |

## 实施步骤

### Day 1: 后端服务
1. DynamoDB表设计
2. ElasticSearch配置
3. 查询API实现
4. 搜索功能开发

### Day 2: 批量操作
1. 批量删除API
2. 重新处理功能
3. 数据导出
4. 权限验证

### Day 3: 前端界面
1. 历史列表组件
2. 搜索和筛选
3. 无限滚动
4. 批量选择

### Day 4: 优化测试
1. 性能优化
2. 搜索准确性
3. E2E测试
4. 用户体验改进

## 完成定义 (Definition of Done)

- [ ] 历史记录正确显示
- [ ] 搜索功能准确快速
- [ ] 批量操作正常
- [ ] 重新处理可用
- [ ] 分页加载流畅
- [ ] 单元测试覆盖率 > 80%
- [ ] 搜索响应 < 500ms
- [ ] 文档完成

## 备注
- 考虑添加数据导出功能
- 预留协作共享接口
- 关注GDPR合规（数据删除）
- 支持高级搜索语法

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*