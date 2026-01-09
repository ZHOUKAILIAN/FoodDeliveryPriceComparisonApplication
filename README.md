# 🍔 聚合外卖比价平台

> 支持美团、饿了么、京东到家的千人千面比价服务

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/typescript-%5E5.3.0-blue.svg)](https://www.typescriptlang.org/)

## ✨ 项目特色

- 🎯 **千人千面比价**: 利用用户Cookie获取个性化价格（会员折扣、红包等）
- 🏪 **多平台支持**: 美团、饿了么、京东到家三大主流外卖平台
- ⚡ **高性能并发**: 多账号并发查询，秒级返回比价结果
- 🔍 **智能商品匹配**: 基于AI的跨平台商品名称对齐算法
- 🛡️ **安全可靠**: Cookie加密存储，符合隐私保护要求
- 📱 **现代化UI**: 基于Next.js + Ant Design的响应式设计

## 🏗️ 技术架构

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

### 技术栈

- **前端**: React 18 + Next.js 14 + Ant Design + TypeScript
- **后端**: Node.js + Express + MongoDB + Redis
- **爬虫**: Puppeteer + Bull Queue + 智能反反爬
- **部署**: Docker + Docker Compose + Nginx

## 🚀 快速开始

### 环境要求

- Node.js >= 18.0.0
- MongoDB >= 5.0
- Redis >= 6.0
- Docker & Docker Compose (可选)

### 1. 克隆项目

```bash
git clone <repository-url>
cd FoodDeliveryPriceComparisonApplication
```

### 2. 安装依赖

```bash
# 安装所有模块依赖
npm run install:all

# 或者分别安装
npm install              # 根目录依赖
npm run install:frontend # 前端依赖
npm run install:backend  # 后端依赖
npm run install:crawler  # 爬虫依赖
```

### 3. 环境配置

```bash
# 复制环境配置文件
cp .env.example .env

# 编辑配置文件
vim .env
```

### 4. 启动服务

#### 方式一：Docker Compose（推荐）

```bash
# 构建并启动所有服务
npm run docker:build
npm run docker:up

# 查看日志
npm run docker:logs
```

#### 方式二：本地开发

```bash
# 启动MongoDB和Redis
# 请确保MongoDB和Redis已安装并运行

# 启动所有服务
npm run dev

# 或者分别启动
npm run dev:backend   # 后端服务 (端口5000)
npm run dev:frontend  # 前端服务 (端口3000)
npm run dev:crawler   # 爬虫服务
```

### 5. 访问应用

- 前端应用: http://localhost:3000
- 后端API: http://localhost:5000
- API文档: http://localhost:5000/api-docs

## 📖 使用指南

### 基本流程

1. **注册账号**: 在前端页面注册用户账号
2. **绑定Cookie**: 在设置页面绑定各平台的登录Cookie
3. **搜索商家**: 输入商家名称和位置进行搜索
4. **查看比价**: 系统自动展示各平台的价格对比

### Cookie获取方法

1. 登录外卖平台网站（如美团、饿了么）
2. 打开浏览器开发者工具 (F12)
3. 切换到Network标签页
4. 刷新页面，找到任意请求
5. 复制请求头中的Cookie值
6. 在平台设置页面粘贴Cookie

## 🛠️ 开发指南

### 项目结构

```
├── frontend/           # 前端应用 (Next.js)
│   ├── src/
│   │   ├── components/ # 可复用组件
│   │   ├── pages/      # 页面组件
│   │   ├── hooks/      # 自定义Hooks
│   │   ├── store/      # 状态管理
│   │   └── utils/      # 工具函数
│   └── package.json
│
├── backend/            # 后端服务 (Express)
│   ├── src/
│   │   ├── controllers/ # 控制器
│   │   ├── services/    # 业务逻辑
│   │   ├── models/      # 数据模型
│   │   ├── routes/      # 路由定义
│   │   └── middleware/  # 中间件
│   └── package.json
│
├── crawler/            # 爬虫服务
│   ├── src/
│   │   ├── adapters/    # 平台适配器
│   │   │   ├── meituan/ # 美团爬虫
│   │   │   ├── eleme/   # 饿了么爬虫
│   │   │   └── jddj/    # 京东到家爬虫
│   │   ├── core/        # 爬虫引擎
│   │   └── utils/       # 工具函数
│   └── package.json
│
├── shared/             # 共享代码
│   ├── types/          # TypeScript类型
│   ├── constants/      # 常量定义
│   └── utils/          # 通用工具
│
├── docs/               # 项目文档
│   ├── technical_design.md
│   ├── architecture/   # 架构设计
│   ├── api/           # API文档
│   └── deployment/    # 部署文档
│
└── infrastructure/     # 基础设施配置
    ├── docker/        # Docker配置
    ├── nginx/         # Nginx配置
    └── monitoring/    # 监控配置
```

### 开发命令

```bash
# 开发环境
npm run dev              # 启动所有服务
npm run dev:frontend     # 只启动前端
npm run dev:backend      # 只启动后端
npm run dev:crawler      # 只启动爬虫

# 构建
npm run build            # 构建所有模块
npm run build:frontend   # 构建前端
npm run build:backend    # 构建后端
npm run build:crawler    # 构建爬虫

# 测试
npm test                 # 运行所有测试
npm run test:backend     # 后端测试
npm run test:crawler     # 爬虫测试

# 代码检查
npm run lint             # 检查所有模块
npm run lint:frontend    # 前端代码检查
npm run lint:backend     # 后端代码检查
npm run lint:crawler     # 爬虫代码检查
```

### 添加新平台

1. 在 `crawler/src/adapters/` 下创建新平台目录
2. 实现 `BaseAdapter` 接口
3. 在 `shared/types/` 中添加平台类型定义
4. 更新前端UI支持新平台
5. 添加相应的测试用例

## 📚 文档

- [技术设计方案](./docs/technical_design.md)
- [系统架构设计](./docs/architecture/system_architecture.md)
- [Cookie管理方案](./docs/architecture/cookie_management.md)
- [爬虫架构设计](./docs/architecture/crawler_architecture.md)
- [数据对齐策略](./docs/architecture/data_alignment.md)
- [API接口规范](./docs/api/api_specification.md)

## 🧪 测试

```bash
# 运行所有测试
npm test

# 运行特定模块测试
npm run test:backend
npm run test:crawler

# 监听模式运行测试
npm run test:watch
```

## 📦 部署

### Docker部署

```bash
# 生产环境构建
docker-compose -f docker-compose.prod.yml build

# 启动生产服务
docker-compose -f docker-compose.prod.yml up -d
```

### 手动部署

```bash
# 构建所有模块
npm run build

# 启动生产服务
NODE_ENV=production npm start
```

## 🔧 配置说明

### 环境变量

| 变量名 | 描述 | 默认值 |
|--------|------|--------|
| `NODE_ENV` | 运行环境 | development |
| `MONGODB_URI` | MongoDB连接字符串 | mongodb://localhost:27017/foodcompare |
| `REDIS_URL` | Redis连接字符串 | redis://localhost:6379 |
| `JWT_SECRET` | JWT密钥 | - |
| `ENCRYPTION_KEY` | Cookie加密密钥 | - |

更多配置请参考 [.env.example](./.env.example)

## 🤝 贡献指南

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

## ⚖️ 法律声明

- 本项目仅用于学习和研究目的
- 请遵守各外卖平台的服务条款
- 合理控制请求频率，避免对目标网站造成压力
- 仅获取公开信息，不存储敏感用户数据

## 📄 许可证

本项目采用 MIT 许可证。详情请见 [LICENSE](LICENSE) 文件。

## 🙋‍♂️ 支持

如果你觉得这个项目有用，请给它一个 ⭐️！

有问题或建议？请创建 [Issue](../../issues) 或联系维护者。

---

**注意**: 请确保在使用前仔细阅读各外卖平台的服务条款，并遵守相关法律法规。