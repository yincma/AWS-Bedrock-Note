# Story 1.4: 基础Web界面与结果展示

## Story ID
`STORY-1.4`

## Epic
Epic 1: 基础设施与核心处理引擎

## Story描述
作为一个用户，我想要查看AI处理后的会议摘要，以便了解会议的关键内容。

## 优先级
🔴 **Critical** - 用户价值交付的关键界面

## Story Points
8

## 验收标准

### 必须完成 (Must Have)
1. ✅ React + Next.js前端应用部署成功：
   - Next.js 14 App Router配置
   - TypeScript严格模式启用
   - Tailwind CSS样式系统集成
   - 可通过浏览器访问（开发环境）

2. ✅ 首页文件上传区域：
   - 设计简洁直观
   - 拖放区域明显（虚线边框）
   - 上传按钮突出显示
   - 支持格式说明清晰

3. ✅ 处理状态页面：
   - 显示"处理中"动画（spinner或进度条）
   - 自动轮询状态更新（每2秒）
   - 显示当前处理阶段
   - 预估剩余时间（基于文件大小）

4. ✅ 结果展示页面：
   - Markdown格式渲染
   - 清晰的版式设计
   - 章节导航（会议概要、主要议题、决策、行动项）
   - 语法高亮和格式化

5. ✅ 下载功能：
   - "下载摘要"按钮
   - 支持下载为.txt文件
   - 文件名包含时间戳
   - 下载进度提示

6. ✅ 响应式设计：
   - 桌面端优化（1366x768以上）
   - 最大内容宽度1200px
   - 居中布局
   - 字体大小适配

### 应该完成 (Should Have)
- 深色模式支持
- 复制到剪贴板功能
- 打印优化样式
- 面包屑导航

### 可以完成 (Could Have)
- 动画过渡效果
- 键盘快捷键
- 全屏预览模式

## 技术细节

### 项目结构
```
apps/web/
├── app/
│   ├── layout.tsx         # 根布局
│   ├── page.tsx           # 首页（上传）
│   ├── processing/
│   │   └── [taskId]/
│   │       └── page.tsx   # 处理状态页
│   └── results/
│       └── [taskId]/
│           └── page.tsx   # 结果展示页
├── components/
│   ├── upload/
│   │   ├── DropZone.tsx
│   │   └── UploadButton.tsx
│   ├── processing/
│   │   ├── ProcessingStatus.tsx
│   │   └── ProgressIndicator.tsx
│   └── results/
│       ├── SummaryView.tsx
│       └── DownloadButton.tsx
├── hooks/
│   ├── useTaskStatus.ts
│   └── useFileUpload.ts
└── services/
    └── api.ts
```

### 核心组件实现

#### 文件上传组件
```typescript
'use client';

import { useCallback } from 'react';
import { useDropzone } from 'react-dropzone';
import { useRouter } from 'next/navigation';
import { uploadFile } from '@/services/api';

export function DropZone() {
  const router = useRouter();
  
  const onDrop = useCallback(async (acceptedFiles: File[]) => {
    if (acceptedFiles.length === 0) return;
    
    try {
      const file = acceptedFiles[0];
      const taskId = await uploadFile(file);
      router.push(`/processing/${taskId}`);
    } catch (error) {
      console.error('Upload failed:', error);
      // 显示错误提示
    }
  }, [router]);

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept: {
      'text/plain': ['.txt'],
      'application/vnd.openxmlformats-officedocument.wordprocessingml.document': ['.docx'],
      'text/markdown': ['.md']
    },
    maxSize: 10 * 1024 * 1024,
    multiple: false
  });

  return (
    <div
      {...getRootProps()}
      className={`
        border-2 border-dashed rounded-lg p-12
        transition-colors cursor-pointer
        ${isDragActive ? 'border-blue-500 bg-blue-50' : 'border-gray-300 hover:border-gray-400'}
      `}
    >
      <input {...getInputProps()} />
      {isDragActive ? (
        <p className="text-center text-blue-600">释放文件以上传...</p>
      ) : (
        <div className="text-center">
          <p className="text-gray-600 mb-2">拖放会议记录文件到此处</p>
          <p className="text-sm text-gray-500">或点击选择文件</p>
          <p className="text-xs text-gray-400 mt-4">支持 .txt, .docx, .md 格式，最大 10MB</p>
        </div>
      )}
    </div>
  );
}
```

#### 处理状态组件
```typescript
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useTaskStatus } from '@/hooks/useTaskStatus';

export function ProcessingStatus({ taskId }: { taskId: string }) {
  const router = useRouter();
  const { status, progress, error } = useTaskStatus(taskId);

  useEffect(() => {
    if (status === 'completed') {
      router.push(`/results/${taskId}`);
    }
  }, [status, taskId, router]);

  if (error) {
    return (
      <div className="text-red-600">
        处理失败：{error.message}
      </div>
    );
  }

  return (
    <div className="max-w-md mx-auto">
      <h2 className="text-2xl font-bold mb-6">正在处理您的会议记录</h2>
      
      <div className="mb-6">
        <div className="flex justify-between mb-2">
          <span className="text-sm text-gray-600">进度</span>
          <span className="text-sm text-gray-600">{progress}%</span>
        </div>
        <div className="w-full bg-gray-200 rounded-full h-2">
          <div 
            className="bg-blue-600 h-2 rounded-full transition-all duration-300"
            style={{ width: `${progress}%` }}
          />
        </div>
      </div>

      <div className="text-center">
        <div className="inline-block animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600" />
        <p className="mt-4 text-gray-600">
          {getStatusMessage(status, progress)}
        </p>
      </div>
    </div>
  );
}

function getStatusMessage(status: string, progress: number): string {
  if (progress < 30) return '正在解析文件...';
  if (progress < 60) return '正在分析内容...';
  if (progress < 90) return '正在生成摘要...';
  return '即将完成...';
}
```

#### 结果展示组件
```typescript
'use client';

import { useEffect, useState } from 'react';
import ReactMarkdown from 'react-markdown';
import { getSummary } from '@/services/api';

export function SummaryView({ taskId }: { taskId: string }) {
  const [summary, setSummary] = useState<string>('');
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchSummary() {
      try {
        const data = await getSummary(taskId);
        setSummary(data.markdown);
      } catch (error) {
        console.error('Failed to fetch summary:', error);
      } finally {
        setLoading(false);
      }
    }

    fetchSummary();
  }, [taskId]);

  if (loading) {
    return <div>加载中...</div>;
  }

  return (
    <div className="prose prose-lg max-w-none">
      <ReactMarkdown>{summary}</ReactMarkdown>
    </div>
  );
}
```

### API服务层
```typescript
// services/api.ts
const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3001';

export async function uploadFile(file: File): Promise<string> {
  // 1. 获取预签名URL
  const { uploadUrl, taskId } = await getPresignedUrl(file.name, file.type);
  
  // 2. 直接上传到S3
  await fetch(uploadUrl, {
    method: 'PUT',
    body: file,
    headers: {
      'Content-Type': file.type
    }
  });
  
  // 3. 触发处理
  await startProcessing(taskId);
  
  return taskId;
}

export async function getTaskStatus(taskId: string) {
  const response = await fetch(`${API_BASE_URL}/meetings/${taskId}/status`);
  return response.json();
}

export async function getSummary(taskId: string) {
  const response = await fetch(`${API_BASE_URL}/meetings/${taskId}/summary`);
  return response.json();
}
```

### 样式配置（Tailwind）
```javascript
// tailwind.config.js
module.exports = {
  content: [
    './app/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      animation: {
        'spin': 'spin 1s linear infinite',
      },
      typography: {
        DEFAULT: {
          css: {
            maxWidth: 'none',
          },
        },
      },
    },
  },
  plugins: [
    require('@tailwindcss/typography'),
  ],
}
```

## 依赖关系
- **前置依赖：** Story 1.1（基础设施）、Story 1.3（AI处理）
- **后续Story依赖此Story：** Story 2.4（多格式导出）

## 测试要求

### 单元测试
- 组件渲染测试
- Hook逻辑测试
- API调用测试

### 集成测试
- 文件上传流程测试
- 状态轮询测试
- 结果展示测试

### E2E测试
```typescript
// Playwright测试
test('完整的上传到结果流程', async ({ page }) => {
  // 1. 访问首页
  await page.goto('/');
  
  // 2. 上传文件
  const fileInput = page.locator('input[type="file"]');
  await fileInput.setInputFiles('test-meeting.txt');
  
  // 3. 等待跳转到处理页面
  await page.waitForURL(/\/processing\/.+/);
  
  // 4. 等待处理完成并跳转到结果页面
  await page.waitForURL(/\/results\/.+/, { timeout: 60000 });
  
  // 5. 验证结果显示
  await expect(page.locator('h2')).toContainText('会议概要');
  
  // 6. 测试下载功能
  const downloadPromise = page.waitForEvent('download');
  await page.click('button:text("下载摘要")');
  const download = await downloadPromise;
  expect(download.suggestedFilename()).toContain('.txt');
});
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| 轮询过于频繁 | 中 | 低 | 实现智能轮询间隔 |
| 大文本渲染性能 | 低 | 中 | 虚拟滚动或分页 |
| 浏览器兼容性 | 低 | 中 | 充分测试主流浏览器 |

## 实施步骤

### Day 1: Next.js项目设置
1. 初始化Next.js应用
2. 配置TypeScript和Tailwind
3. 设置路由结构
4. 配置环境变量

### Day 2: 上传界面
1. 实现DropZone组件
2. 添加文件验证
3. 集成API调用
4. 错误处理

### Day 3: 处理状态页面
1. 实现状态轮询Hook
2. 创建进度显示组件
3. 添加动画效果
4. 错误状态处理

### Day 4: 结果展示
1. 集成Markdown渲染
2. 实现下载功能
3. 优化排版样式
4. 响应式适配

## 完成定义 (Definition of Done)

- [ ] 所有页面可访问
- [ ] 文件上传功能正常
- [ ] 状态轮询工作正常
- [ ] 结果正确展示
- [ ] 下载功能可用
- [ ] 单元测试覆盖率 > 70%
- [ ] E2E测试通过
- [ ] 响应式设计验证
- [ ] 浏览器兼容性测试
- [ ] 性能优化完成

## 备注
- 使用Next.js的App Router而非Pages Router
- 考虑实现PWA支持
- 预留国际化接口
- 注意无障碍性（ARIA标签）

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*