# 部署指南

## 1. 概述

本文档提供了聚合外卖比价平台的完整部署指南，包括开发环境、测试环境和生产环境的部署方案。

## 2. 环境要求

### 2.1 基础环境
- **操作系统**: Ubuntu 20.04+ / CentOS 8+ / macOS 12+
- **Node.js**: >= 18.0.0
- **MongoDB**: >= 5.0
- **Redis**: >= 6.0
- **Docker**: >= 20.10 (可选)
- **Docker Compose**: >= 2.0 (可选)

### 2.2 硬件要求

#### 开发环境
- **CPU**: 2核心
- **内存**: 4GB
- **存储**: 20GB

#### 生产环境
- **CPU**: 4核心+
- **内存**: 8GB+
- **存储**: 100GB+
- **网络**: 100Mbps+

## 3. Docker部署（推荐）

### 3.1 快速部署

```bash
# 1. 克隆项目
git clone <repository-url>
cd FoodDeliveryPriceComparisonApplication

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env 文件，设置必要的配置

# 3. 构建并启动
docker-compose up -d

# 4. 查看服务状态
docker-compose ps

# 5. 查看日志
docker-compose logs -f
```

### 3.2 生产环境部署

```bash
# 1. 使用生产配置文件
docker-compose -f docker-compose.prod.yml up -d

# 2. 配置SSL证书
cp your-ssl-cert.crt infrastructure/nginx/ssl/
cp your-ssl-key.key infrastructure/nginx/ssl/

# 3. 重启Nginx
docker-compose restart nginx
```

### 3.3 Docker配置优化

#### 生产环境docker-compose.prod.yml
```yaml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.prod
    restart: unless-stopped
    environment:
      - NODE_ENV=production
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.frontend.rule=Host(`your-domain.com`)"

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.prod
    restart: unless-stopped
    environment:
      - NODE_ENV=production
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M

  crawler:
    build:
      context: ./crawler
      dockerfile: Dockerfile.prod
    restart: unless-stopped
    deploy:
      replicas: 3
      resources:
        limits:
          memory: 2G
        reservations:
          memory: 1G

  mongodb:
    image: mongo:7.0
    restart: unless-stopped
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=your-strong-password
    volumes:
      - mongodb_prod_data:/data/db
    command: mongod --auth

  redis:
    image: redis:7.2-alpine
    restart: unless-stopped
    command: redis-server --requirepass your-redis-password
    volumes:
      - redis_prod_data:/data

volumes:
  mongodb_prod_data:
  redis_prod_data:
```

## 4. 手动部署

### 4.1 环境准备

#### 安装Node.js
```bash
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# CentOS/RHEL
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs
```

#### 安装MongoDB
```bash
# Ubuntu
wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org

# 启动MongoDB
sudo systemctl start mongod
sudo systemctl enable mongod
```

#### 安装Redis
```bash
# Ubuntu
sudo apt update
sudo apt install redis-server

# 配置Redis
sudo nano /etc/redis/redis.conf
# 设置密码: requirepass your-password

# 重启Redis
sudo systemctl restart redis-server
sudo systemctl enable redis-server
```

### 4.2 应用部署

```bash
# 1. 克隆代码
git clone <repository-url>
cd FoodDeliveryPriceComparisonApplication

# 2. 安装依赖
npm run install:all

# 3. 配置环境变量
cp .env.example .env
# 编辑配置文件

# 4. 构建应用
npm run build

# 5. 使用PM2启动服务
npm install -g pm2

# 启动后端服务
cd backend
pm2 start dist/index.js --name "food-compare-backend"

# 启动爬虫服务
cd ../crawler
pm2 start dist/index.js --name "food-compare-crawler"

# 启动前端服务
cd ../frontend
pm2 start npm --name "food-compare-frontend" -- start

# 6. 配置PM2开机自启
pm2 startup
pm2 save
```

## 5. Nginx配置

### 5.1 基础配置

```nginx
# /etc/nginx/sites-available/food-compare
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /path/to/ssl/cert.crt;
    ssl_certificate_key /path/to/ssl/private.key;

    # SSL配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # 前端静态文件
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # API接口
    location /api/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 超时设置
        proxy_connect_timeout 30s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
    }

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
}
```

### 5.2 负载均衡配置

```nginx
upstream backend {
    server 127.0.0.1:5000 weight=1;
    server 127.0.0.1:5001 weight=1;
    keepalive 32;
}

upstream frontend {
    server 127.0.0.1:3000 weight=1;
    server 127.0.0.1:3001 weight=1;
    keepalive 32;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        # 其他配置...
    }

    location /api/ {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        # 其他配置...
    }
}
```

## 6. 数据库配置

### 6.1 MongoDB配置

```javascript
// /etc/mongod.conf
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true

systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

net:
  port: 27017
  bindIp: 127.0.0.1

security:
  authorization: enabled

replication:
  replSetName: "rs0"  # 生产环境建议使用副本集
```

### 6.2 数据库初始化

```bash
# 连接MongoDB
mongo

# 创建管理员用户
use admin
db.createUser({
  user: "admin",
  pwd: "your-strong-password",
  roles: ["root"]
})

# 创建应用数据库和用户
use foodcompare
db.createUser({
  user: "foodcompare_user",
  pwd: "your-app-password",
  roles: ["readWrite"]
})

# 创建索引
db.users.createIndex({ "email": 1 }, { unique: true })
db.restaurants.createIndex({ "normalized_name": 1, "location": "2dsphere" })
db.products.createIndex({ "restaurant_id": 1, "platform": 1 })
```

### 6.3 Redis配置

```bash
# /etc/redis/redis.conf

# 基础配置
bind 127.0.0.1
port 6379
requirepass your-redis-password

# 内存配置
maxmemory 2gb
maxmemory-policy allkeys-lru

# 持久化配置
save 900 1
save 300 10
save 60 10000

# 日志配置
loglevel notice
logfile /var/log/redis/redis-server.log
```

## 7. 监控和日志

### 7.1 应用监控

```bash
# 安装监控工具
npm install -g pm2-logrotate

# 配置日志轮转
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 30

# 查看应用状态
pm2 status
pm2 logs
pm2 monit
```

### 7.2 系统监控

```bash
# 安装系统监控工具
sudo apt install htop iotop nethogs

# 监控脚本
#!/bin/bash
# monitor.sh

echo "=== 系统资源使用情况 ==="
echo "CPU使用率:"
top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1

echo "内存使用率:"
free -m | awk 'NR==2{printf "%.2f%%\n", $3*100/$2}'

echo "磁盘使用率:"
df -h | awk '$NF=="/"{printf "%s\n", $5}'

echo "=== 服务状态 ==="
systemctl is-active mongod
systemctl is-active redis-server
systemctl is-active nginx

echo "=== PM2应用状态 ==="
pm2 list
```

## 8. 备份策略

### 8.1 数据库备份

```bash
#!/bin/bash
# backup-mongodb.sh

BACKUP_DIR="/backup/mongodb"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_NAME="foodcompare_backup_$DATE"

# 创建备份目录
mkdir -p $BACKUP_DIR

# 备份数据库
mongodump --host localhost:27017 \
          --username foodcompare_user \
          --password your-app-password \
          --db foodcompare \
          --out $BACKUP_DIR/$BACKUP_NAME

# 压缩备份
tar -czf $BACKUP_DIR/$BACKUP_NAME.tar.gz -C $BACKUP_DIR $BACKUP_NAME
rm -rf $BACKUP_DIR/$BACKUP_NAME

# 删除7天前的备份
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete
```

### 8.2 代码备份

```bash
#!/bin/bash
# backup-code.sh

APP_DIR="/opt/food-compare"
BACKUP_DIR="/backup/code"
DATE=$(date +%Y%m%d_%H%M%S)

# 创建备份
tar -czf $BACKUP_DIR/code_backup_$DATE.tar.gz \
    --exclude=node_modules \
    --exclude=.git \
    --exclude=logs \
    -C $APP_DIR .

# 保留最近30天的备份
find $BACKUP_DIR -name "code_backup_*.tar.gz" -mtime +30 -delete
```

## 9. 安全配置

### 9.1 防火墙配置

```bash
# UFW配置
sudo ufw enable
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 允许必要端口
sudo ufw allow 22/tcp      # SSH
sudo ufw allow 80/tcp      # HTTP
sudo ufw allow 443/tcp     # HTTPS

# 限制MongoDB和Redis访问（仅本地）
sudo ufw deny 27017
sudo ufw deny 6379
```

### 9.2 应用安全

```bash
# 1. 设置文件权限
sudo chown -R www-data:www-data /opt/food-compare
sudo chmod -R 755 /opt/food-compare
sudo chmod 600 /opt/food-compare/.env

# 2. 配置fail2ban
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# 编辑jail.local，添加自定义规则
```

## 10. 性能优化

### 10.1 Node.js优化

```bash
# PM2集群模式
pm2 start ecosystem.config.js

# ecosystem.config.js
module.exports = {
  apps: [{
    name: 'food-compare-backend',
    script: './dist/index.js',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 5000
    }
  }]
}
```

### 10.2 数据库优化

```javascript
// MongoDB性能优化
db.adminCommand({setParameter: 1, internalQueryPlannerMaxIndexedSolutions: 64})
db.adminCommand({setParameter: 1, internalQueryPlannerMaxIntersectPerAnd: 3})

// 连接池配置
const mongoOptions = {
  maxPoolSize: 50,
  minPoolSize: 5,
  maxIdleTimeMS: 30000,
  serverSelectionTimeoutMS: 5000
}
```

## 11. 故障排除

### 11.1 常见问题

#### 服务无法启动
```bash
# 检查端口占用
sudo netstat -tlnp | grep :5000

# 检查日志
pm2 logs food-compare-backend --lines 50

# 检查配置文件
node -c dist/index.js
```

#### 数据库连接失败
```bash
# 检查MongoDB状态
sudo systemctl status mongod

# 测试连接
mongo --host localhost:27017 -u foodcompare_user -p

# 检查网络
telnet localhost 27017
```

#### 爬虫服务异常
```bash
# 检查Puppeteer依赖
npm list puppeteer

# 检查Chrome/Chromium
google-chrome --version

# 检查内存使用
ps aux | grep chrome
```

### 11.2 性能问题诊断

```bash
# 应用性能分析
npm install -g clinic
clinic doctor -- node dist/index.js

# 数据库性能分析
db.currentOp()
db.serverStatus()

# 系统资源监控
htop
iotop
```

## 12. 更新和维护

### 12.1 应用更新

```bash
#!/bin/bash
# update.sh

# 1. 备份当前版本
./backup-code.sh

# 2. 拉取新代码
git pull origin main

# 3. 安装依赖
npm run install:all

# 4. 构建应用
npm run build

# 5. 重启服务
pm2 reload all

# 6. 检查服务状态
pm2 status
```

### 12.2 数据库迁移

```bash
# 创建迁移脚本
mkdir -p migrations

# 运行迁移
node migrations/001-add-user-preferences.js
```

这个部署指南涵盖了从开发到生产的完整部署流程，包括安全配置、监控、备份等关键环节。根据实际需求调整相应配置。