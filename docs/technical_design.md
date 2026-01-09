# 聚合外卖比价平台 - 技术设计方案

## 1. 项目概述

### 1.1 项目目标
构建一个支持多平台（美团、饿了么、京东到家）的外卖比价系统，提供千人千面的真实价格比较服务。

### 1.2 核心特性
- 🏪 **多平台支持**: 美团、饿了么、京东到家
- 🎯 **千人千面**: 利用用户Cookie获取个性化价格（会员折扣、红包等）
- ⚡ **并发查询**: 多账号并发请求，提升查询效率
- 🔍 **智能匹配**: 跨平台商品名称对齐和价格比较
- 💾 **缓存优化**: 减少重复请求，提升用户体验

## 2. 技术栈选型

### 2.1 前端技术栈
```
React 18 + Next.js 14
├── UI框架: Ant Design / Tailwind CSS
├── 状态管理: Zustand (轻量级)
├── HTTP客户端: Axios
└── 构建工具: Vite / Next.js内置
```

**选型理由:**
- Next.js提供SSR支持，有利于SEO
- React生态成熟，组件丰富
- TypeScript提供类型安全

### 2.2 后端技术栈
```
Node.js + Express
├── 框架: Express.js
├── 数据库: MongoDB + Mongoose
├── 缓存: Redis
├── 爬虫引擎: Puppeteer
├── 任务队列: Bull Queue
└── 认证: JWT
```

**选型理由:**
- JavaScript全栈，降低学习成本
- Node.js异步特性适合爬虫并发
- MongoDB灵活的文档结构适合多平台数据

### 2.3 基础设施
```
部署方案
├── 容器化: Docker + Docker Compose
├── 反向代理: Nginx
├── 进程管理: PM2
└── 监控: Winston日志 + 自定义监控面板
```

## 3. 系统架构设计

### 3.1 整体架构图
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   前端应用      │    │   API网关       │    │   爬虫服务      │
│   (Next.js)     │◄──►│   (Express)     │◄──►│   (Puppeteer)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                               │                        │
                               ▼                        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Redis缓存     │◄──►│   MongoDB       │    │   任务队列      │
│   (Cookie/结果) │    │   (商品/用户)   │    │   (Bull Queue)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 3.2 核心模块划分

#### 3.2.1 用户管理模块
- 用户注册/登录
- Cookie管理（加密存储）
- 账号绑定状态追踪

#### 3.2.2 爬虫引擎模块
- 平台适配器（美团/饿了么/京东）
- Cookie注入和维护
- 反反爬机制
- 并发控制

#### 3.2.3 数据处理模块
- 商品名称标准化
- 价格信息提取
- 跨平台商品匹配
- 结果聚合和排序

#### 3.2.4 缓存策略模块
- 查询结果缓存（5分钟有效期）
- Cookie有效性缓存
- 热门商品预缓存

## 4. 核心技术方案

### 4.1 Cookie管理方案
**详见**: [cookie_management.md](./architecture/cookie_management.md)

**核心策略:**
- 加密存储用户Cookie（AES-256）
- 定期验证Cookie有效性
- 失效自动通知用户更新
- 支持多账号绑定

### 4.2 爬虫架构设计
**详见**: [crawler_architecture.md](./architecture/crawler_architecture.md)

**核心特性:**
- 基于Puppeteer的现代爬虫引擎
- 支持JS渲染和动态加载
- 智能反反爬策略
- 分布式爬虫节点支持

### 4.3 数据对齐策略
**详见**: [data_alignment.md](./architecture/data_alignment.md)

**匹配算法:**
- 基于编辑距离的商品名称匹配
- 商家名称 + 商品名称双重验证
- 价格范围合理性检查
- 人工标注数据训练

### 4.4 性能优化方案
**详见**: [performance_optimization.md](./architecture/performance_optimization.md)

**优化策略:**
- Redis多级缓存
- 数据库查询优化
- CDN静态资源加速
- 爬虫并发控制

## 5. API设计规范

### 5.1 RESTful API设计
**详见**: [api_specification.md](./api/api_specification.md)

### 5.2 核心接口预览
```javascript
// 用户管理
POST /api/auth/login
POST /api/auth/register
PUT  /api/user/cookies

// 商品查询
GET  /api/search/restaurants?keyword=麦当劳&location=北京
POST /api/compare/prices
GET  /api/compare/history/:id

// 系统监控
GET  /api/health
GET  /api/metrics
```

## 6. 数据库设计

### 6.1 MongoDB集合设计
**详见**: [database_design.md](./architecture/database_design.md)

### 6.2 核心集合结构
```javascript
// 用户集合
users: {
  _id, email, password_hash,
  platform_cookies: {
    meituan: {encrypted_cookie, expires_at, is_valid},
    eleme: {encrypted_cookie, expires_at, is_valid},
    jddj: {encrypted_cookie, expires_at, is_valid}
  }
}

// 商品集合
products: {
  _id, name, normalized_name, category,
  platforms: {
    meituan: {shop_id, product_id, price, discount},
    eleme: {shop_id, product_id, price, discount},
    jddj: {shop_id, product_id, price, discount}
  }
}
```

## 7. 部署架构

### 7.1 Docker化部署
**详见**: [deployment_guide.md](./deployment/deployment_guide.md)

### 7.2 服务组件
```yaml
# docker-compose.yml 预览
services:
  frontend:     # Next.js应用
  backend:      # Express API服务
  crawler:      # 爬虫服务集群
  mongodb:      # 数据库
  redis:        # 缓存服务
  nginx:        # 反向代理
```

## 8. 开发规范

### 8.1 代码规范
**详见**: [development_standards.md](./architecture/development_standards.md)

### 8.2 Git工作流
- 主分支: `main`
- 功能分支: `feature/功能名称`
- 发布分支: `release/版本号`
- 热修复: `hotfix/问题描述`

## 9. 风险评估与应对

### 9.1 技术风险
- **反爬风险**: 多IP代理池 + 请求频率控制
- **Cookie失效**: 自动检测 + 用户通知机制
- **性能瓶颈**: 水平扩展 + 缓存优化

### 9.2 法律风险
- 遵守robots.txt协议
- 合理使用频率，避免对目标网站造成压力
- 仅获取公开信息，不存储敏感数据

## 10. 开发里程碑

### Phase 1: 基础架构搭建 (2-3周)
- [ ] 项目初始化和环境配置
- [ ] 数据库设计和API框架
- [ ] 基础爬虫引擎开发

### Phase 2: 核心功能开发 (3-4周)
- [ ] 用户管理和Cookie系统
- [ ] 单平台爬虫实现
- [ ] 前端基础页面开发

### Phase 3: 多平台集成 (2-3周)
- [ ] 三大平台适配器开发
- [ ] 数据对齐算法实现
- [ ] 比价功能完善

### Phase 4: 优化和上线 (1-2周)
- [ ] 性能优化和缓存策略
- [ ] 监控和日志系统
- [ ] 部署和上线准备

---

## 下一步行动

请确认以上技术方案是否符合你的预期。确认后我将：

1. 创建详细的子模块技术文档
2. 初始化项目目录结构
3. 开始核心代码开发

**等待你的确认反馈** ✋