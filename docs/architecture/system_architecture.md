# 系统架构设计

👉 **请查看**: [technical_design.md#3-系统架构设计](../technical_design.md#3-系统架构设计)

## 项目目录结构

```
FoodDeliveryPriceComparisonApplication/
├── frontend/                 # 前端应用 (Next.js)
│   ├── src/
│   │   ├── components/      # 可复用组件
│   │   ├── pages/           # 页面组件
│   │   ├── hooks/           # 自定义Hooks
│   │   ├── store/           # 状态管理
│   │   ├── utils/           # 工具函数
│   │   └── types/           # TypeScript类型定义
│   ├── public/              # 静态资源
│   ├── styles/              # 样式文件
│   └── package.json
│
├── backend/                  # 后端服务 (Node.js + Express)
│   ├── src/
│   │   ├── controllers/     # 控制器
│   │   ├── services/        # 业务逻辑
│   │   ├── models/          # 数据模型
│   │   ├── middleware/      # 中间件
│   │   ├── routes/          # 路由定义
│   │   ├── utils/           # 工具函数
│   │   └── config/          # 配置文件
│   ├── tests/               # 测试文件
│   └── package.json
│
├── crawler/                  # 爬虫服务
│   ├── src/
│   │   ├── adapters/        # 平台适配器
│   │   │   ├── meituan/     # 美团爬虫
│   │   │   ├── eleme/       # 饿了么爬虫
│   │   │   └── jddj/        # 京东到家爬虫
│   │   ├── core/            # 爬虫核心引擎
│   │   ├── utils/           # 爬虫工具
│   │   └── queue/           # 任务队列
│   └── package.json
│
├── shared/                   # 共享代码
│   ├── types/               # 通用类型定义
│   ├── constants/           # 常量定义
│   └── utils/               # 通用工具函数
│
├── infrastructure/           # 基础设施
│   ├── docker/              # Docker配置
│   ├── nginx/               # Nginx配置
│   └── monitoring/          # 监控配置
│
├── docs/                     # 文档
│   ├── technical_design.md  # 主技术方案
│   ├── architecture/        # 架构设计文档
│   ├── api/                 # API文档
│   └── deployment/          # 部署文档
│
├── scripts/                  # 构建和部署脚本
├── docker-compose.yml       # Docker编排文件
├── package.json             # 根目录包管理
└── README.md                # 项目说明
```

## 核心模块说明

### 前端模块 (frontend/)
- **Next.js 14**: 提供SSR支持和优秀的开发体验
- **组件化设计**: 高度可复用的UI组件
- **状态管理**: 使用Zustand进行轻量级状态管理

### 后端模块 (backend/)
- **Express框架**: 轻量级、灵活的Web框架
- **分层架构**: Controller -> Service -> Model的清晰分层
- **中间件系统**: 认证、日志、错误处理等

### 爬虫模块 (crawler/)
- **平台适配器**: 每个外卖平台独立的爬虫实现
- **核心引擎**: 基于Puppeteer的通用爬虫框架
- **任务队列**: 使用Bull Queue管理爬虫任务

### 共享模块 (shared/)
- **类型定义**: 前后端共享的TypeScript类型
- **常量管理**: 统一的常量定义
- **工具函数**: 通用的业务逻辑函数