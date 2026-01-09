# Cookie管理方案

## 1. 概述

Cookie管理是实现"千人千面"比价的核心技术，需要安全地存储和管理用户在各外卖平台的登录状态。

## 2. 技术架构

### 2.1 存储架构
```
Redis (缓存层)
├── cookie:user:{userId}:meituan     # 美团Cookie缓存
├── cookie:user:{userId}:eleme       # 饿了么Cookie缓存
├── cookie:user:{userId}:jddj        # 京东到家Cookie缓存
└── cookie:status:{userId}           # Cookie状态缓存

MongoDB (持久层)
└── users.platform_cookies           # 加密Cookie持久化存储
```

### 2.2 安全策略
- **加密算法**: AES-256-GCM
- **密钥管理**: 环境变量 + 用户密钥派生
- **传输安全**: HTTPS + Cookie HttpOnly标志

## 3. 核心功能实现

### 3.1 Cookie加密存储
```javascript
// 加密Cookie
const encryptCookie = (cookie, userKey) => {
  const cipher = crypto.createCipher('aes-256-gcm', userKey);
  let encrypted = cipher.update(cookie, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  return {
    data: encrypted,
    authTag: cipher.getAuthTag().toString('hex')
  };
};

// 解密Cookie
const decryptCookie = (encryptedData, userKey) => {
  const decipher = crypto.createDecipher('aes-256-gcm', userKey);
  decipher.setAuthTag(Buffer.from(encryptedData.authTag, 'hex'));
  let decrypted = decipher.update(encryptedData.data, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
};
```

### 3.2 Cookie有效性检测
```javascript
// 定期检测Cookie有效性
const validateCookie = async (platform, cookie) => {
  const testUrls = {
    meituan: 'https://www.meituan.com/api/user/info',
    eleme: 'https://www.ele.me/restapi/member/v2/users/self',
    jddj: 'https://api.jddj.com/user/info'
  };

  try {
    const response = await axios.get(testUrls[platform], {
      headers: { Cookie: cookie }
    });
    return response.status === 200 && response.data.user_id;
  } catch (error) {
    return false;
  }
};
```

### 3.3 自动更新机制
- 每6小时检测一次Cookie有效性
- 失效时通过WebSocket通知前端
- 用户重新授权后自动更新

## 4. API接口设计

### 4.1 Cookie管理接口
```javascript
// 保存Cookie
POST /api/user/cookies
{
  "platform": "meituan",
  "cookie": "encrypted_cookie_string"
}

// 获取Cookie状态
GET /api/user/cookies/status
Response: {
  "meituan": { "valid": true, "expires_at": "2024-01-01T00:00:00Z" },
  "eleme": { "valid": false, "expires_at": null },
  "jddj": { "valid": true, "expires_at": "2024-01-01T00:00:00Z" }
}

// 删除Cookie
DELETE /api/user/cookies/{platform}
```

## 5. 安全考虑

### 5.1 数据保护
- Cookie数据加密存储，即使数据库泄露也无法直接使用
- 定期轮换加密密钥
- 访问日志记录和异常监控

### 5.2 合规性
- 明确告知用户Cookie用途
- 提供Cookie删除功能
- 遵循GDPR等隐私法规

## 6. 监控和告警

### 6.1 关键指标
- Cookie有效率（目标: >95%）
- 加密/解密耗时（目标: <10ms）
- 异常访问次数（告警阈值: >100次/小时）

### 6.2 告警策略
- Cookie大量失效时发送告警
- 加密服务异常时立即通知
- 用户异常登录行为检测