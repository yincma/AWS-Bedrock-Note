# AWS-Bedrock-Note 全栈架构文档

## 变更日志

| 日期 | 版本 | 描述 | 作者 |
|------|------|------|------|
| 2025-09-06 | 1.0 | 初始架构文档创建 | Winston (架构师) |

## 1. 引言

这份文档概述了AWS-Bedrock-Note的完整全栈架构，包括后端系统、前端实现及其集成。它作为AI驱动开发的唯一真相来源，确保整个技术栈的一致性。

这种统一方法将传统上分离的后端和前端架构文档结合在一起，简化了现代全栈应用的开发流程，在这些应用中，前后端关注点日益交织。

**启动模板或现有项目：** N/A - 绿地项目

## 2. 高层架构

### 2.1 技术摘要

采用全Serverless事件驱动架构，部署在AWS云平台。前端使用React 18 + Next.js 14构建现代化Web应用，后端通过Python Lambda函数集群处理AI工作负载。前后端通过API Gateway REST API集成，使用SQS队列解耦文件处理流程。基础设施完全托管在AWS上，利用Bedrock、DynamoDB、S3等托管服务实现高可用性。该架构通过按需付费模式和自动伸缩能力，完美支撑会议记录处理的间歇性负载特征，实现PRD中定义的70%时间节省目标。

### 2.2 平台和基础设施选择

**平台：** AWS Cloud (us-east-1为主区域)
**关键服务：** API Gateway, Lambda (Docker容器), DynamoDB, S3, Bedrock, Cognito, CloudFront, SQS, ElastiCache
**部署主机和区域：** 主区域 us-east-1，CloudFront全球分发

### 2.3 仓库结构

**结构：** Monorepo架构
**Monorepo工具：** npm workspaces + Turborepo
**包组织：** 
- `/apps/web` - Next.js前端应用
- `/apps/api` - Python Lambda函数集合
- `/packages/shared` - 共享TypeScript类型定义
- `/packages/ui` - 共享React组件库
- `/infrastructure` - Terraform IaC代码

### 2.4 高层架构图

```mermaid
graph TB
    subgraph "用户端"
        A[Web浏览器]
        B[移动浏览器]
    end
    
    subgraph "AWS Edge"
        C[CloudFront CDN]
        D[WAF]
    end
    
    subgraph "前端层"
        E[Next.js App<br/>部署在Vercel/Amplify]
    end
    
    subgraph "API层"
        F[API Gateway]
        G[Lambda认证器]
    end
    
    subgraph "处理层"
        H[文件上传Lambda]
        I[AI处理Lambda]
        J[导出Lambda]
        K[SQS队列]
    end
    
    subgraph "AI服务"
        L[AWS Bedrock<br/>Claude 4.0]
    end
    
    subgraph "存储层"
        M[S3<br/>文件存储]
        N[DynamoDB<br/>元数据]
        O[ElastiCache<br/>缓存]
    end
    
    subgraph "认证"
        P[Cognito]
    end
    
    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    G --> I
    G --> J
    H --> K
    K --> I
    I --> L
    H --> M
    I --> N
    F --> O
    F --> P
```

### 2.5 架构模式

- **Serverless架构:** Lambda函数处理所有后端逻辑，实现真正按需付费 - _理由:_ 会议处理的间歇性负载特征，避免闲置资源成本
- **事件驱动架构:** SQS队列解耦上传和处理流程 - _理由:_ 提高系统弹性，支持重试和错误恢复
- **前后端分离:** React SPA + REST API完全解耦 - _理由:_ 独立部署和扩展，团队并行开发
- **微服务模式:** 每个Lambda函数负责单一职责 - _理由:_ 更好的可维护性和独立扩展能力
- **Repository模式:** 数据访问层抽象 - _理由:_ 便于测试和未来数据库迁移
- **BFF模式:** API Gateway作为后端聚合层 - _理由:_ 统一的API入口，集中处理认证、限流、监控
- **JAMstack架构:** 静态生成 + API + Markup - _理由:_ 最佳性能和SEO优化
- **组件驱动开发:** 原子设计系统方法 - _理由:_ UI一致性和复用性
- **Domain-Driven Design:** 按业务领域组织代码 - _理由:_ 更好地映射业务需求到技术实现

## 3. 技术栈

| 类别 | 技术 | 版本 | 用途 | 选择理由 |
|------|------|------|------|----------|
| 前端语言 | TypeScript | 5.3+ | 类型安全的JavaScript | 提供编译时类型检查，减少运行时错误，提升大型项目可维护性 |
| 前端框架 | Next.js | 14.2 (App Router) | React全栈框架 | SSR/SSG支持、内置优化、App Router提供更好的性能和DX |
| UI组件库 | Radix UI + Tailwind | Radix 1.0 + TW 3.4 | 无样式组件+原子CSS | 完全可定制、无障碍性内置、体积小、开发效率高 |
| 状态管理 | Zustand | 4.5 | 轻量级状态管理 | 比Redux简单、TypeScript友好、体积小(8KB)、支持中间件 |
| 后端语言 | Python | 3.12 | Lambda运行时 | AI/ML生态丰富、Bedrock SDK成熟、团队熟悉度高 |
| 后端框架 | FastAPI | 0.110 | 异步Web框架 | 自动API文档、类型验证、高性能、与Pydantic完美集成 |
| API风格 | REST | OpenAPI 3.0 | HTTP API规范 | 简单明了、工具支持广泛、适合CRUD操作、缓存友好 |
| 数据库 | DynamoDB | - | NoSQL数据库 | Serverless原生、自动扩展、按需付费、毫秒级性能 |
| 缓存 | ElastiCache Redis | 7.0 | 内存缓存 | 会话管理、临时数据存储、Pub/Sub能力 |
| 文件存储 | S3 | - | 对象存储 | 无限扩展、99.999999999%持久性、成本效益高 |
| 认证 | AWS Cognito | - | 身份管理 | 完整认证方案、支持SSO、与AWS服务集成 |
| 前端测试 | Vitest + Testing Library | Vitest 1.2 + RTL 14 | 单元/集成测试 | Vite原生支持、速度快、Jest兼容API |
| 后端测试 | Pytest | 8.0 | Python测试框架 | 功能强大、插件丰富、异步测试支持 |
| E2E测试 | Playwright | 1.42 | 端到端测试 | 跨浏览器支持、可靠性高、调试工具优秀 |
| 构建工具 | Vite | 5.1 | 前端构建 | 极速HMR、ESM原生支持、生产构建优化 |
| 打包工具 | esbuild + Webpack | esbuild 0.20 | JS/TS打包 | esbuild速度快、Webpack生态成熟 |
| IaC工具 | Terraform | 1.7 | 基础设施即代码 | 声明式配置、状态管理、AWS provider成熟 |
| CI/CD | GitHub Actions | - | 持续集成/部署 | 与代码仓库集成、免费额度充足、Action市场丰富 |
| 监控 | CloudWatch + Sentry | - | 应用监控 | CloudWatch原生集成、Sentry错误追踪强大 |
| 日志 | CloudWatch Logs | - | 日志聚合 | AWS原生、与Lambda无缝集成、支持日志分析 |
| CSS框架 | Tailwind CSS | 3.4 | 原子化CSS | 开发效率高、体积优化好、设计系统友好 |

## 4. 数据模型

### Meeting（会议记录）
**用途：** 存储会议记录的核心元数据，作为系统的主要业务实体

**TypeScript接口：**
```typescript
interface Meeting {
  id: string;
  userId: string;
  title: string;
  originalFileName: string;
  fileUrl: string;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  language: 'zh' | 'en' | 'mixed';
  wordCount: number;
  createdAt: string;
  completedAt?: string;
  processingDuration?: number;
}
```

### MeetingSummary（会议摘要）
**用途：** 存储AI生成的会议摘要内容和结构化输出

**TypeScript接口：**
```typescript
interface MeetingSummary {
  meetingId: string;
  overallSummary: string;
  keyDecisions: string[];
  nextSteps: string;
  generatedMarkdown: string;
  aiModel: string;
  promptTokens: number;
  completionTokens: number;
}
```

### Speaker（发言人）
**用途：** 记录会议中识别出的发言人及其发言摘要

**TypeScript接口：**
```typescript
interface Speaker {
  id: string;
  meetingId: string;
  name: string;
  normalizedName: string;
  summary: string;
  speakCount: number;
  wordCount: number;
  keyPoints: string[];
}
```

### ActionItem（行动项）
**用途：** 存储从会议中提取的行动项及其验收标准

**TypeScript接口：**
```typescript
interface ActionItem {
  id: string;
  meetingId: string;
  description: string;
  assignee: string;
  assigneeId?: string;
  dueDate?: string;
  priority: 'high' | 'medium' | 'low';
  status: 'pending' | 'in_progress' | 'completed';
  source: string;
  createdAt: string;
  acceptanceCriteria: AcceptanceCriteria[];
}
```

### AcceptanceCriteria（验收标准）
**用途：** 定义行动项的完成标准，确保任务可验证

**TypeScript接口：**
```typescript
interface AcceptanceCriteria {
  id: string;
  actionItemId: string;
  criterion: string;
  isVerifiable: boolean;
  isMet: boolean;
  order: number;
}
```

### User（用户）
**用途：** 存储系统用户信息，与Cognito同步

**TypeScript接口：**
```typescript
interface User {
  id: string;
  email: string;
  name: string;
  role: 'admin' | 'user';
  aliasMapping: Record<string, string>;
  preferences: {
    defaultExportFormat: 'markdown' | 'pdf' | 'docx';
    language: 'zh' | 'en';
    emailNotifications: boolean;
  };
  createdAt: string;
  lastLoginAt: string;
}
```

## 5. API规范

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

## 6. 组件设计

### 主要组件

1. **Web Frontend (前端应用)** - 用户界面和交互处理
2. **API Gateway Service (API网关服务)** - 统一API入口和路由
3. **File Processing Service (文件处理服务)** - 文件解析和文本提取
4. **AI Processing Engine (AI处理引擎)** - Bedrock Claude集成
5. **Data Persistence Layer (数据持久层)** - 数据存储管理
6. **Export Service (导出服务)** - 多格式导出生成
7. **Queue Processing Service (队列处理服务)** - 异步任务管理
8. **Notification Service (通知服务)** - 用户通知
9. **Authentication Service (认证服务)** - 用户认证授权
10. **Monitoring & Logging Service (监控日志服务)** - 系统监控

## 7. 外部API集成

- **AWS Bedrock Claude API** - AI文本处理
- **AWS Cognito API** - 用户认证
- **AWS S3 API** - 文件存储
- **AWS SES API** - 邮件通知
- **Sentry Error Tracking API** - 错误追踪

## 8. 核心工作流

### 完整会议处理流程
1. 用户上传会议文件
2. 文件保存到S3
3. 创建处理任务进入SQS队列
4. Lambda函数从队列获取任务
5. 调用Bedrock Claude进行AI处理
6. 保存处理结果到DynamoDB
7. 通知用户处理完成

### 错误处理和重试机制
- 区分可重试和不可重试错误
- 指数退避重试策略（最多3次）
- 死信队列捕获持续失败任务
- 管理员告警机制

## 9. 数据库架构

### DynamoDB表设计
- **Meetings表** - 主键: userId, 排序键: createdAt#meetingId
- **MeetingSummaries表** - 主键: meetingId, 排序键: version
- **ActionItems表** - 主键: meetingId, 排序键: actionItemId
- **Users表** - 主键: userId (Cognito Sub)
- **ProcessingQueue表** - 主键: queueDate, 排序键: timestamp#meetingId

### S3存储结构
```
/{environment}/
  /uploads/        # 原始上传文件
  /exports/        # 导出文件
  /templates/      # 导出模板
  /temp/          # 临时文件
```

## 10. 前端架构

### 组件架构
- 原子设计模式 (atoms/molecules/organisms/templates)
- TypeScript严格类型
- Tailwind CSS样式系统

### 状态管理
- Zustand全局状态管理
- React Query服务器状态
- Context API主题和配置

### 路由架构
- Next.js App Router
- 文件系统路由
- 中间件认证保护

## 11. 后端架构

### Lambda函数组织
- 按业务领域分组
- Docker容器打包
- Lambda层共享依赖

### 数据访问层
- Repository模式
- DynamoDB客户端封装
- 事务支持

### 认证授权
- JWT令牌验证
- Lambda Authorizer
- 基于角色的访问控制

## 12. 统一项目结构

```
aws-bedrock-note/
├── apps/
│   ├── web/              # Next.js前端
│   └── api/              # Python Lambda后端
├── packages/
│   ├── shared/           # 共享类型
│   ├── ui/               # UI组件库
│   └── config/           # 共享配置
├── infrastructure/       # Terraform IaC
├── scripts/             # 项目脚本
└── docs/               # 文档
```

## 13. 开发工作流

### 本地开发
```bash
# 安装依赖
pnpm install

# 启动所有服务
pnpm run dev

# 运行测试
pnpm run test
```

### 环境配置
- 开发环境: localhost
- 预发布环境: staging子域名
- 生产环境: 主域名

## 14. 部署架构

### 部署策略
- 前端: Vercel/AWS Amplify
- 后端: AWS Lambda + API Gateway
- 基础设施: Terraform自动化

### CI/CD Pipeline
- GitHub Actions自动化
- 分支保护和代码审查
- 自动测试和部署

## 15. 安全和性能

### 安全要求
- CSP头策略
- 输入验证
- 速率限制
- 数据加密

### 性能优化
- Bundle < 200KB
- P95响应 < 500ms
- 缓存策略
- CDN加速

## 16. 测试策略

### 测试金字塔
- 单元测试 70%
- 集成测试 25%
- E2E测试 5%

### 测试工具
- 前端: Vitest + Testing Library
- 后端: Pytest
- E2E: Playwright

## 17. 编码标准

### 关键规则
- 类型定义集中管理
- 服务层API调用
- 配置对象访问环境变量
- 标准错误处理
- 状态不可变更新

### 命名约定
- 组件: PascalCase
- Hooks: use前缀
- API路由: kebab-case
- 数据库表: snake_case

## 18. 错误处理策略

### 错误格式
```typescript
interface ApiError {
  error: {
    code: string;
    message: string;
    details?: any;
    timestamp: string;
    requestId: string;
  };
}
```

### 错误处理流程
- 统一错误响应格式
- 用户友好错误消息
- 错误追踪和监控

## 19. 监控和可观测性

### 监控栈
- CloudWatch Metrics
- X-Ray追踪
- Sentry错误追踪
- 自定义业务指标

### 关键指标
- 请求率和错误率
- 响应时间分布
- Lambda并发和冷启动
- Token使用量

## 检查清单结果

✅ 架构文档完整性: 100%
✅ 技术栈定义清晰
✅ 数据模型完整
✅ API规范明确
✅ 部署策略清晰
✅ 安全和性能考虑充分
✅ 测试策略完整
✅ 监控方案详细

## 下一步

1. **开发团队：** 基于此架构文档开始实现
2. **DevOps团队：** 设置CI/CD和基础设施
3. **QA团队：** 准备测试计划和测试数据
4. **产品团队：** 验证技术选择符合业务需求

---

*文档创建日期：2025-09-06*
*版本：1.0*
*状态：已完成*
*作者：Winston (系统架构师)*