# Story 3.1: 实时处理进度与透明度

## Story ID
`STORY-3.1`

## Epic
Epic 3: 用户体验优化与生产就绪

## Story描述
作为一个用户，我想要实时了解处理进度和状态，以便知道系统正在做什么以及需要等待多久。

## 优先级
🟡 **High** - 关键用户体验功能

## Story Points
8

## 验收标准

### 必须完成 (Must Have)
1. ✅ 详细的阶段进度显示：
   - 文件解析（10%）
   - 发言人识别（30%）
   - 生成摘要（60%）  
   - 提取行动项（80%）
   - 生成验收标准（100%）
   - 每个阶段有明确标识

2. ✅ 预估剩余时间：
   - 基于文件大小动态计算
   - 历史数据学习优化
   - 实时更新显示
   - 格式化显示（如"约2分钟"）

3. ✅ 处理日志流式输出：
   - 可选显示详细日志
   - 实时滚动更新
   - 日志级别过滤
   - 可复制日志内容

4. ✅ 取消处理功能：
   - 取消按钮始终可见
   - 确认对话框
   - 优雅终止处理
   - 清理临时资源

5. ✅ 错误信息展示：
   - 友好的错误描述
   - 可能的解决建议
   - 重试选项
   - 联系支持链接

6. ✅ WebSocket实时更新：
   - 建立WebSocket连接
   - 心跳保活机制
   - 自动重连
   - 降级到轮询方案

### 应该完成 (Should Have)
- 处理步骤可视化
- 音频提示完成
- 桌面通知
- 批处理进度

### 可以完成 (Could Have)
- 进度条动画优化
- 预计完成时间学习
- 处理统计展示

## 技术细节

### WebSocket服务器实现
```python
import asyncio
import json
from typing import Dict, Set
from fastapi import WebSocket, WebSocketDisconnect
from datetime import datetime

class ConnectionManager:
    """WebSocket连接管理器"""
    
    def __init__(self):
        self.active_connections: Dict[str, WebSocket] = {}
        self.task_subscriptions: Dict[str, Set[str]] = {}  # task_id -> client_ids
    
    async def connect(self, websocket: WebSocket, client_id: str):
        """建立连接"""
        await websocket.accept()
        self.active_connections[client_id] = websocket
        
        # 发送连接确认
        await self.send_personal_message(
            {"type": "connection", "status": "connected"},
            client_id
        )
    
    def disconnect(self, client_id: str):
        """断开连接"""
        if client_id in self.active_connections:
            del self.active_connections[client_id]
        
        # 清理订阅
        for task_id in list(self.task_subscriptions.keys()):
            if client_id in self.task_subscriptions[task_id]:
                self.task_subscriptions[task_id].remove(client_id)
                if not self.task_subscriptions[task_id]:
                    del self.task_subscriptions[task_id]
    
    async def subscribe_to_task(self, client_id: str, task_id: str):
        """订阅任务进度"""
        if task_id not in self.task_subscriptions:
            self.task_subscriptions[task_id] = set()
        self.task_subscriptions[task_id].add(client_id)
    
    async def send_personal_message(self, message: dict, client_id: str):
        """发送个人消息"""
        if client_id in self.active_connections:
            await self.active_connections[client_id].send_json(message)
    
    async def broadcast_task_progress(self, task_id: str, progress_data: dict):
        """广播任务进度"""
        if task_id in self.task_subscriptions:
            message = {
                "type": "progress",
                "taskId": task_id,
                "data": progress_data
            }
            
            for client_id in self.task_subscriptions[task_id]:
                await self.send_personal_message(message, client_id)

# WebSocket端点
manager = ConnectionManager()

@app.websocket("/ws/{client_id}")
async def websocket_endpoint(websocket: WebSocket, client_id: str):
    await manager.connect(websocket, client_id)
    
    try:
        while True:
            # 接收客户端消息
            data = await websocket.receive_json()
            
            if data["type"] == "subscribe":
                task_id = data["taskId"]
                await manager.subscribe_to_task(client_id, task_id)
                
                # 发送当前状态
                current_status = get_task_status(task_id)
                await manager.send_personal_message({
                    "type": "status",
                    "taskId": task_id,
                    "data": current_status
                }, client_id)
            
            elif data["type"] == "ping":
                # 心跳响应
                await manager.send_personal_message({"type": "pong"}, client_id)
            
            elif data["type"] == "cancel":
                # 取消任务
                task_id = data["taskId"]
                cancel_task(task_id)
                await manager.send_personal_message({
                    "type": "cancelled",
                    "taskId": task_id
                }, client_id)
    
    except WebSocketDisconnect:
        manager.disconnect(client_id)
```

### 进度更新服务
```python
import time
from enum import Enum
from typing import Optional
from dataclasses import dataclass

class ProcessingStage(Enum):
    INITIALIZING = "initializing"
    PARSING = "parsing"
    IDENTIFYING_SPEAKERS = "identifying_speakers"
    GENERATING_SUMMARY = "generating_summary"
    EXTRACTING_ACTIONS = "extracting_actions"
    GENERATING_CRITERIA = "generating_criteria"
    FINALIZING = "finalizing"
    COMPLETED = "completed"
    FAILED = "failed"

@dataclass
class ProgressUpdate:
    stage: ProcessingStage
    percentage: int
    message: str
    estimated_remaining: Optional[int]  # seconds
    details: Optional[dict] = None

class ProgressTracker:
    """进度追踪器"""
    
    STAGE_WEIGHTS = {
        ProcessingStage.INITIALIZING: 5,
        ProcessingStage.PARSING: 10,
        ProcessingStage.IDENTIFYING_SPEAKERS: 20,
        ProcessingStage.GENERATING_SUMMARY: 30,
        ProcessingStage.EXTRACTING_ACTIONS: 20,
        ProcessingStage.GENERATING_CRITERIA: 10,
        ProcessingStage.FINALIZING: 5
    }
    
    def __init__(self, task_id: str, file_size: int):
        self.task_id = task_id
        self.file_size = file_size
        self.start_time = time.time()
        self.current_stage = ProcessingStage.INITIALIZING
        self.stage_progress = 0
        self.historical_rates = self.load_historical_rates()
    
    def update_progress(self, stage: ProcessingStage, stage_progress: int = 0, message: str = ""):
        """更新进度"""
        self.current_stage = stage
        self.stage_progress = stage_progress
        
        # 计算总体进度
        overall_percentage = self.calculate_overall_percentage()
        
        # 估算剩余时间
        estimated_remaining = self.estimate_remaining_time()
        
        # 创建进度更新
        update = ProgressUpdate(
            stage=stage,
            percentage=overall_percentage,
            message=message or self.get_stage_message(stage),
            estimated_remaining=estimated_remaining,
            details={
                "fileSize": self.file_size,
                "elapsedTime": int(time.time() - self.start_time),
                "stageProgress": stage_progress
            }
        )
        
        # 广播更新
        asyncio.create_task(
            manager.broadcast_task_progress(self.task_id, update.__dict__)
        )
        
        # 记录到数据库
        self.save_progress_to_db(update)
        
        return update
    
    def calculate_overall_percentage(self) -> int:
        """计算总体进度百分比"""
        completed_weight = 0
        current_weight = 0
        
        for stage, weight in self.STAGE_WEIGHTS.items():
            if self.is_stage_completed(stage):
                completed_weight += weight
            elif stage == self.current_stage:
                current_weight = weight * (self.stage_progress / 100)
                break
        
        total_weight = sum(self.STAGE_WEIGHTS.values())
        return int((completed_weight + current_weight) / total_weight * 100)
    
    def estimate_remaining_time(self) -> Optional[int]:
        """估算剩余时间（秒）"""
        elapsed = time.time() - self.start_time
        current_percentage = self.calculate_overall_percentage()
        
        if current_percentage == 0:
            # 使用历史数据估算
            return self.estimate_from_history()
        
        # 基于当前速率估算
        rate = current_percentage / elapsed  # 百分比/秒
        remaining_percentage = 100 - current_percentage
        estimated = remaining_percentage / rate
        
        # 结合历史数据调整
        historical_estimate = self.estimate_from_history()
        if historical_estimate:
            # 加权平均
            estimated = estimated * 0.7 + historical_estimate * 0.3
        
        return int(estimated)
    
    def estimate_from_history(self) -> Optional[int]:
        """基于历史数据估算"""
        # 根据文件大小查找相似的历史记录
        size_bracket = self.get_size_bracket(self.file_size)
        
        if size_bracket in self.historical_rates:
            avg_time = self.historical_rates[size_bracket]
            elapsed = time.time() - self.start_time
            return max(0, int(avg_time - elapsed))
        
        return None
    
    def get_stage_message(self, stage: ProcessingStage) -> str:
        """获取阶段描述消息"""
        messages = {
            ProcessingStage.INITIALIZING: "正在初始化处理环境...",
            ProcessingStage.PARSING: "正在解析文件内容...",
            ProcessingStage.IDENTIFYING_SPEAKERS: "正在识别发言人...",
            ProcessingStage.GENERATING_SUMMARY: "正在生成会议摘要...",
            ProcessingStage.EXTRACTING_ACTIONS: "正在提取行动项...",
            ProcessingStage.GENERATING_CRITERIA: "正在生成验收标准...",
            ProcessingStage.FINALIZING: "正在完成处理...",
            ProcessingStage.COMPLETED: "处理完成！",
            ProcessingStage.FAILED: "处理失败"
        }
        return messages.get(stage, "处理中...")
```

### 前端WebSocket客户端
```typescript
// hooks/useWebSocketProgress.ts
import { useEffect, useState, useRef, useCallback } from 'react';

interface ProgressData {
  stage: string;
  percentage: number;
  message: string;
  estimatedRemaining?: number;
  details?: any;
}

export function useWebSocketProgress(taskId: string) {
  const [progress, setProgress] = useState<ProgressData | null>(null);
  const [isConnected, setIsConnected] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const ws = useRef<WebSocket | null>(null);
  const reconnectTimer = useRef<NodeJS.Timeout | null>(null);
  const pingInterval = useRef<NodeJS.Timeout | null>(null);
  
  const connect = useCallback(() => {
    const clientId = `client_${Date.now()}`;
    const wsUrl = `${process.env.NEXT_PUBLIC_WS_URL}/ws/${clientId}`;
    
    try {
      ws.current = new WebSocket(wsUrl);
      
      ws.current.onopen = () => {
        console.log('WebSocket connected');
        setIsConnected(true);
        setError(null);
        
        // 订阅任务进度
        ws.current?.send(JSON.stringify({
          type: 'subscribe',
          taskId: taskId
        }));
        
        // 启动心跳
        pingInterval.current = setInterval(() => {
          if (ws.current?.readyState === WebSocket.OPEN) {
            ws.current.send(JSON.stringify({ type: 'ping' }));
          }
        }, 30000); // 30秒心跳
      };
      
      ws.current.onmessage = (event) => {
        const data = JSON.parse(event.data);
        
        switch (data.type) {
          case 'progress':
          case 'status':
            setProgress(data.data);
            break;
          case 'cancelled':
            setProgress(prev => prev ? { ...prev, stage: 'cancelled' } : null);
            break;
          case 'error':
            setError(data.message);
            break;
        }
      };
      
      ws.current.onerror = (error) => {
        console.error('WebSocket error:', error);
        setError('连接错误');
      };
      
      ws.current.onclose = () => {
        console.log('WebSocket disconnected');
        setIsConnected(false);
        
        // 清理心跳
        if (pingInterval.current) {
          clearInterval(pingInterval.current);
        }
        
        // 自动重连
        reconnectTimer.current = setTimeout(() => {
          connect();
        }, 3000);
      };
      
    } catch (error) {
      console.error('Failed to connect WebSocket:', error);
      setError('无法建立连接');
      
      // 降级到轮询
      fallbackToPolling();
    }
  }, [taskId]);
  
  const fallbackToPolling = useCallback(() => {
    console.log('Falling back to polling');
    
    const poll = async () => {
      try {
        const response = await fetch(`/api/meetings/${taskId}/status`);
        const data = await response.json();
        setProgress(data);
        
        if (data.stage !== 'completed' && data.stage !== 'failed') {
          setTimeout(poll, 2000);
        }
      } catch (error) {
        console.error('Polling error:', error);
        setTimeout(poll, 5000);
      }
    };
    
    poll();
  }, [taskId]);
  
  const cancelTask = useCallback(() => {
    if (ws.current?.readyState === WebSocket.OPEN) {
      ws.current.send(JSON.stringify({
        type: 'cancel',
        taskId: taskId
      }));
    } else {
      // 通过API取消
      fetch(`/api/meetings/${taskId}/cancel`, { method: 'POST' });
    }
  }, [taskId]);
  
  useEffect(() => {
    connect();
    
    return () => {
      if (reconnectTimer.current) {
        clearTimeout(reconnectTimer.current);
      }
      if (pingInterval.current) {
        clearInterval(pingInterval.current);
      }
      if (ws.current) {
        ws.current.close();
      }
    };
  }, [connect]);
  
  return {
    progress,
    isConnected,
    error,
    cancelTask
  };
}
```

### 进度展示组件
```typescript
// components/processing/EnhancedProgressView.tsx
import { useWebSocketProgress } from '@/hooks/useWebSocketProgress';
import { formatDuration } from '@/utils/time';

export function EnhancedProgressView({ taskId }: { taskId: string }) {
  const { progress, isConnected, error, cancelTask } = useWebSocketProgress(taskId);
  const [showLogs, setShowLogs] = useState(false);
  const [logs, setLogs] = useState<string[]>([]);
  
  const stages = [
    { key: 'parsing', label: '解析文件', icon: '📄' },
    { key: 'identifying_speakers', label: '识别发言人', icon: '👥' },
    { key: 'generating_summary', label: '生成摘要', icon: '📝' },
    { key: 'extracting_actions', label: '提取行动项', icon: '✅' },
    { key: 'generating_criteria', label: '生成验收标准', icon: '🎯' }
  ];
  
  const getStageStatus = (stageKey: string) => {
    if (!progress) return 'pending';
    
    const currentIndex = stages.findIndex(s => s.key === progress.stage);
    const stageIndex = stages.findIndex(s => s.key === stageKey);
    
    if (stageIndex < currentIndex) return 'completed';
    if (stageIndex === currentIndex) return 'active';
    return 'pending';
  };
  
  const handleCancel = async () => {
    if (confirm('确定要取消处理吗？')) {
      await cancelTask();
    }
  };
  
  return (
    <div className="max-w-2xl mx-auto p-6">
      {/* 连接状态 */}
      <div className="flex items-center justify-between mb-4">
        <h2 className="text-2xl font-bold">处理进度</h2>
        <div className="flex items-center text-sm">
          <div className={`w-2 h-2 rounded-full mr-2 ${
            isConnected ? 'bg-green-500' : 'bg-red-500'
          }`} />
          <span className="text-gray-600">
            {isConnected ? '实时更新' : '连接中断'}
          </span>
        </div>
      </div>
      
      {/* 错误提示 */}
      {error && (
        <div className="mb-4 p-4 bg-red-50 border border-red-200 rounded-lg">
          <p className="text-red-800">{error}</p>
          <button className="mt-2 text-sm text-red-600 underline">
            重试
          </button>
        </div>
      )}
      
      {/* 总体进度 */}
      {progress && (
        <>
          <div className="mb-6">
            <div className="flex justify-between mb-2">
              <span className="text-sm font-medium">
                {progress.message}
              </span>
              <span className="text-sm text-gray-600">
                {progress.percentage}%
              </span>
            </div>
            
            <div className="w-full bg-gray-200 rounded-full h-3">
              <div
                className="bg-blue-600 h-3 rounded-full transition-all duration-500"
                style={{ width: `${progress.percentage}%` }}
              />
            </div>
            
            {progress.estimatedRemaining && (
              <p className="mt-2 text-sm text-gray-600">
                预计剩余时间：{formatDuration(progress.estimatedRemaining)}
              </p>
            )}
          </div>
          
          {/* 阶段进度 */}
          <div className="space-y-3 mb-6">
            {stages.map((stage, index) => {
              const status = getStageStatus(stage.key);
              
              return (
                <div key={stage.key} className="flex items-center">
                  <div className={`
                    w-10 h-10 rounded-full flex items-center justify-center
                    ${status === 'completed' ? 'bg-green-100 text-green-600' : ''}
                    ${status === 'active' ? 'bg-blue-100 text-blue-600 animate-pulse' : ''}
                    ${status === 'pending' ? 'bg-gray-100 text-gray-400' : ''}
                  `}>
                    {status === 'completed' ? '✓' : stage.icon}
                  </div>
                  
                  <div className="ml-4 flex-1">
                    <p className={`font-medium ${
                      status === 'pending' ? 'text-gray-400' : ''
                    }`}>
                      {stage.label}
                    </p>
                    {status === 'active' && progress.details?.stageProgress && (
                      <div className="mt-1 w-full bg-gray-200 rounded-full h-1">
                        <div
                          className="bg-blue-600 h-1 rounded-full"
                          style={{ width: `${progress.details.stageProgress}%` }}
                        />
                      </div>
                    )}
                  </div>
                  
                  {index < stages.length - 1 && (
                    <div className={`
                      ml-5 w-0.5 h-8 -mt-8
                      ${status === 'completed' ? 'bg-green-300' : 'bg-gray-200'}
                    `} />
                  )}
                </div>
              );
            })}
          </div>
          
          {/* 操作按钮 */}
          <div className="flex justify-between">
            <button
              onClick={() => setShowLogs(!showLogs)}
              className="text-sm text-gray-600 hover:text-gray-800"
            >
              {showLogs ? '隐藏' : '显示'}详细日志
            </button>
            
            <button
              onClick={handleCancel}
              className="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
            >
              取消处理
            </button>
          </div>
          
          {/* 日志输出 */}
          {showLogs && (
            <div className="mt-4 p-4 bg-gray-900 text-gray-100 rounded-lg h-48 overflow-y-auto font-mono text-xs">
              {logs.map((log, i) => (
                <div key={i}>{log}</div>
              ))}
            </div>
          )}
        </>
      )}
    </div>
  );
}
```

## 依赖关系
- **前置依赖：** Story 1.3（AI处理）、Story 1.4（前端界面）
- **后续Story依赖此Story：** 无

## 测试要求

### 单元测试
- WebSocket连接测试
- 进度计算测试
- 时间估算测试
- 重连机制测试

### 集成测试
- 端到端实时更新测试
- 取消功能测试
- 降级机制测试

### 验收测试
```javascript
test('实时进度更新', async ({ page }) => {
  // 1. 上传文件开始处理
  const taskId = await uploadFile(page);
  
  // 2. 验证WebSocket连接
  await expect(page.locator('.connection-status')).toContainText('实时更新');
  
  // 3. 验证进度更新
  await expect(page.locator('.progress-bar')).toBeVisible();
  await expect(page.locator('.progress-percentage')).not.toContainText('0%');
  
  // 4. 验证阶段切换
  await page.waitForSelector('.stage-active:has-text("识别发言人")');
  
  // 5. 测试取消功能
  await page.click('button:text("取消处理")');
  await page.click('button:text("确定")');
  await expect(page.locator('.status')).toContainText('已取消');
});
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| WebSocket连接不稳定 | 中 | 高 | 自动重连+降级轮询 |
| 进度估算不准 | 高 | 低 | 历史数据学习 |
| 并发连接过多 | 低 | 高 | 连接池管理 |

## 实施步骤

### Day 1: WebSocket服务
1. 实现连接管理器
2. 开发WebSocket端点
3. 心跳和重连机制
4. 订阅管理

### Day 2: 进度追踪
1. 实现进度追踪器
2. 阶段权重配置
3. 时间估算算法
4. 历史数据存储

### Day 3: 前端集成
1. WebSocket Hook开发
2. 进度展示组件
3. 日志输出界面
4. 错误处理

### Day 4: 测试优化
1. 连接稳定性测试
2. 进度准确性验证
3. 性能优化
4. 用户体验改进

## 完成定义 (Definition of Done)

- [ ] WebSocket连接稳定
- [ ] 进度实时更新
- [ ] 时间估算准确率 > 80%
- [ ] 取消功能正常
- [ ] 降级机制可用
- [ ] 单元测试覆盖率 > 80%
- [ ] 响应延迟 < 100ms
- [ ] 文档完成

## 备注
- 考虑Server-Sent Events作为备选
- 预留批处理进度接口
- 关注移动端体验
- 支持离线重连

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*