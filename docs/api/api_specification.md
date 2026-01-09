# API接口规范

## 1. 概述

本文档定义了聚合外卖比价平台的RESTful API接口规范。

## 2. 通用规范

### 2.1 基础信息
- **Base URL**: `https://api.foodcompare.com/v1`
- **协议**: HTTPS
- **数据格式**: JSON
- **字符编码**: UTF-8

### 2.2 认证方式
```javascript
// JWT Token认证
Authorization: Bearer <jwt_token>

// API Key认证（可选）
X-API-Key: <api_key>
```

### 2.3 响应格式
```javascript
// 成功响应
{
  "success": true,
  "data": {...},
  "message": "操作成功",
  "timestamp": 1640995200000
}

// 错误响应
{
  "success": false,
  "error": {
    "code": "INVALID_PARAMS",
    "message": "参数错误",
    "details": "缺少必要参数: location"
  },
  "timestamp": 1640995200000
}
```

### 2.4 状态码规范
- `200` - 成功
- `201` - 创建成功
- `400` - 请求参数错误
- `401` - 未认证
- `403` - 权限不足
- `404` - 资源不存在
- `429` - 请求频率超限
- `500` - 服务器内部错误

## 3. 用户认证接口

### 3.1 用户注册
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "nickname": "张三"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "user_id": "user_123456",
    "email": "user@example.com",
    "nickname": "张三",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

### 3.2 用户登录
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 3600,
    "user": {
      "user_id": "user_123456",
      "email": "user@example.com",
      "nickname": "张三"
    }
  }
}
```

### 3.3 刷新Token
```http
POST /auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## 4. Cookie管理接口

### 4.1 保存平台Cookie
```http
PUT /user/cookies
Authorization: Bearer <token>
Content-Type: application/json

{
  "platform": "meituan",
  "cookie": "sessionid=abc123; userid=456789"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "platform": "meituan",
    "status": "valid",
    "expires_at": "2024-01-01T00:00:00Z"
  }
}
```

### 4.2 获取Cookie状态
```http
GET /user/cookies/status
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "meituan": {
      "valid": true,
      "expires_at": "2024-01-01T00:00:00Z",
      "last_validated": "2024-01-01T00:00:00Z"
    },
    "eleme": {
      "valid": false,
      "expires_at": null,
      "last_validated": "2024-01-01T00:00:00Z"
    },
    "jddj": {
      "valid": true,
      "expires_at": "2024-01-01T00:00:00Z",
      "last_validated": "2024-01-01T00:00:00Z"
    }
  }
}
```

### 4.3 删除平台Cookie
```http
DELETE /user/cookies/{platform}
Authorization: Bearer <token>
```

## 5. 搜索接口

### 5.1 搜索餐厅
```http
GET /search/restaurants?keyword=麦当劳&location=北京&lat=39.9042&lng=116.4074
Authorization: Bearer <token>
```

**查询参数**:
- `keyword` (required): 搜索关键词
- `location` (required): 位置描述
- `lat` (optional): 纬度
- `lng` (optional): 经度
- `platforms` (optional): 指定平台，逗号分隔，如 "meituan,eleme"

**响应**:
```json
{
  "success": true,
  "data": {
    "restaurants": [
      {
        "id": "rest_123456",
        "name": "麦当劳(王府井店)",
        "normalized_name": "麦当劳",
        "platforms": {
          "meituan": {
            "restaurant_id": "mt_456789",
            "name": "麦当劳(王府井店)",
            "rating": 4.5,
            "delivery_fee": 3.0,
            "minimum_order": 20.0,
            "delivery_time": "30-45分钟",
            "distance": "1.2km",
            "available": true
          },
          "eleme": {
            "restaurant_id": "elm_789012",
            "name": "麦当劳 王府井餐厅",
            "rating": 4.3,
            "delivery_fee": 4.0,
            "minimum_order": 25.0,
            "delivery_time": "35-50分钟",
            "distance": "1.1km",
            "available": true
          }
        },
        "best_platform": "meituan",
        "price_difference": {
          "lowest": "meituan",
          "highest": "eleme",
          "difference_amount": 1.0
        }
      }
    ],
    "total": 15,
    "search_time": 2.5
  }
}
```

### 5.2 获取餐厅菜单
```http
GET /restaurants/{restaurant_id}/menu
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "restaurant": {
      "id": "rest_123456",
      "name": "麦当劳(王府井店)"
    },
    "categories": [
      {
        "name": "主食",
        "products": [
          {
            "id": "prod_123456",
            "name": "巨无霸套餐",
            "description": "经典巨无霸汉堡+中薯条+中可乐",
            "platforms": {
              "meituan": {
                "product_id": "mt_prod_789",
                "price": 35.5,
                "original_price": 39.0,
                "discount": "会员9折",
                "available": true,
                "image": "https://..."
              },
              "eleme": {
                "product_id": "elm_prod_012",
                "price": 36.0,
                "original_price": 40.0,
                "discount": "新用户立减4元",
                "available": true,
                "image": "https://..."
              }
            },
            "best_price": {
              "platform": "meituan",
              "price": 35.5,
              "savings": 0.5
            }
          }
        ]
      }
    ]
  }
}
```

## 6. 比价接口

### 6.1 提交比价任务
```http
POST /compare/prices
Authorization: Bearer <token>
Content-Type: application/json

{
  "restaurants": [
    {
      "platform": "meituan",
      "restaurant_id": "mt_456789"
    },
    {
      "platform": "eleme",
      "restaurant_id": "elm_789012"
    }
  ],
  "location": {
    "lat": 39.9042,
    "lng": 116.4074,
    "address": "北京市东城区王府井大街"
  }
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "task_id": "task_123456",
    "status": "processing",
    "estimated_time": 30,
    "platforms_count": 3
  }
}
```

### 6.2 获取比价结果
```http
GET /compare/results/{task_id}
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "task_id": "task_123456",
    "status": "completed",
    "created_at": "2024-01-01T00:00:00Z",
    "completed_at": "2024-01-01T00:00:30Z",
    "results": {
      "matched_products": [
        {
          "product_name": "巨无霸套餐",
          "platforms": {
            "meituan": {
              "price": 35.5,
              "discount_info": "会员9折",
              "delivery_fee": 3.0
            },
            "eleme": {
              "price": 36.0,
              "discount_info": "新用户立减4元",
              "delivery_fee": 4.0
            },
            "jddj": {
              "price": 37.0,
              "discount_info": "满30减3",
              "delivery_fee": 2.0
            }
          },
          "best_deal": {
            "platform": "meituan",
            "total_price": 38.5,
            "savings": 2.5
          },
          "matching_confidence": 0.95
        }
      ],
      "platform_summary": {
        "meituan": {
          "total_items": 15,
          "average_price": 32.5,
          "delivery_fee": 3.0,
          "total_cost": 490.5
        },
        "eleme": {
          "total_items": 14,
          "average_price": 33.2,
          "delivery_fee": 4.0,
          "total_cost": 468.8
        }
      }
    }
  }
}
```

### 6.3 获取比价历史
```http
GET /compare/history?page=1&limit=20
Authorization: Bearer <token>
```

## 7. 用户偏好接口

### 7.1 保存搜索偏好
```http
PUT /user/preferences
Authorization: Bearer <token>
Content-Type: application/json

{
  "default_location": {
    "lat": 39.9042,
    "lng": 116.4074,
    "address": "北京市东城区王府井大街"
  },
  "preferred_platforms": ["meituan", "eleme"],
  "price_priority": 0.8,
  "delivery_time_priority": 0.6,
  "rating_priority": 0.7
}
```

### 7.2 获取用户偏好
```http
GET /user/preferences
Authorization: Bearer <token>
```

## 8. 系统监控接口

### 8.1 健康检查
```http
GET /health
```

**响应**:
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "timestamp": 1640995200000,
    "services": {
      "database": "healthy",
      "redis": "healthy",
      "crawler": "healthy"
    },
    "version": "1.0.0"
  }
}
```

### 8.2 系统指标
```http
GET /metrics
Authorization: Bearer <admin_token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "active_users": 1250,
    "daily_searches": 5680,
    "crawler_success_rate": 0.94,
    "average_response_time": 2.3,
    "platform_status": {
      "meituan": {
        "success_rate": 0.96,
        "average_time": 2.1
      },
      "eleme": {
        "success_rate": 0.92,
        "average_time": 2.8
      }
    }
  }
}
```

## 9. 错误码定义

| 错误码 | 描述 | HTTP状态码 |
|--------|------|------------|
| `INVALID_PARAMS` | 请求参数错误 | 400 |
| `UNAUTHORIZED` | 未认证 | 401 |
| `FORBIDDEN` | 权限不足 | 403 |
| `NOT_FOUND` | 资源不存在 | 404 |
| `RATE_LIMITED` | 请求频率超限 | 429 |
| `COOKIE_INVALID` | Cookie无效 | 400 |
| `PLATFORM_UNAVAILABLE` | 平台服务不可用 | 503 |
| `CRAWLER_FAILED` | 爬虫任务失败 | 500 |
| `MATCHING_FAILED` | 商品匹配失败 | 500 |

## 10. 限流规则

| 接口类型 | 限制 | 时间窗口 |
|----------|------|----------|
| 登录接口 | 5次/IP | 15分钟 |
| 搜索接口 | 100次/用户 | 1小时 |
| 比价接口 | 20次/用户 | 1小时 |
| Cookie管理 | 10次/用户 | 1小时 |