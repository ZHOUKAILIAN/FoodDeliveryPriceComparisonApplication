# 爬虫架构设计

## 1. 概述

基于Puppeteer构建的现代化爬虫系统，支持JavaScript渲染、反反爬策略、多平台适配。

## 2. 整体架构

### 2.1 爬虫引擎架构
```
爬虫调度器 (Scheduler)
├── 任务队列 (Bull Queue)
├── 浏览器池 (Browser Pool)
├── 代理池 (Proxy Pool)
└── 结果处理器 (Result Handler)

平台适配器 (Adapters)
├── 美团适配器 (MeituanAdapter)
├── 饿了么适配器 (ElemeAdapter)
└── 京东到家适配器 (JDDJAdapter)
```

### 2.2 核心组件

#### 2.2.1 浏览器池管理
```javascript
class BrowserPool {
  constructor(poolSize = 5) {
    this.pool = [];
    this.poolSize = poolSize;
    this.activeConnections = 0;
  }

  async getBrowser() {
    if (this.pool.length > 0) {
      return this.pool.pop();
    }

    if (this.activeConnections < this.poolSize) {
      this.activeConnections++;
      return await puppeteer.launch({
        headless: true,
        args: [
          '--no-sandbox',
          '--disable-setuid-sandbox',
          '--disable-dev-shm-usage',
          '--disable-web-security'
        ]
      });
    }

    // 等待可用浏览器
    return new Promise((resolve) => {
      const checkPool = () => {
        if (this.pool.length > 0) {
          resolve(this.pool.pop());
        } else {
          setTimeout(checkPool, 100);
        }
      };
      checkPool();
    });
  }

  releaseBrowser(browser) {
    this.pool.push(browser);
  }
}
```

#### 2.2.2 反反爬策略
```javascript
class AntiDetection {
  static async setupPage(page) {
    // 隐藏webdriver特征
    await page.evaluateOnNewDocument(() => {
      Object.defineProperty(navigator, 'webdriver', {
        get: () => undefined,
      });
    });

    // 随机User-Agent
    const userAgents = [
      'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36...',
      'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36...'
    ];
    await page.setUserAgent(userAgents[Math.floor(Math.random() * userAgents.length)]);

    // 设置随机viewport
    await page.setViewport({
      width: 1366 + Math.floor(Math.random() * 200),
      height: 768 + Math.floor(Math.random() * 200)
    });

    // 模拟人类行为
    await page.evaluateOnNewDocument(() => {
      // 重写Date.now以避免时间检测
      const originalDateNow = Date.now;
      Date.now = () => originalDateNow() + Math.floor(Math.random() * 1000);
    });
  }

  static async randomDelay(min = 1000, max = 3000) {
    const delay = Math.random() * (max - min) + min;
    await new Promise(resolve => setTimeout(resolve, delay));
  }
}
```

## 3. 平台适配器实现

### 3.1 美团适配器
```javascript
class MeituanAdapter extends BaseAdapter {
  constructor() {
    super('meituan');
    this.baseUrl = 'https://www.meituan.com';
    this.searchUrl = 'https://www.meituan.com/meishi/';
  }

  async searchRestaurant(keyword, location, userCookie) {
    const browser = await this.browserPool.getBrowser();
    const page = await browser.newPage();

    try {
      await AntiDetection.setupPage(page);

      // 注入用户Cookie
      if (userCookie) {
        await page.setCookie(...this.parseCookie(userCookie));
      }

      // 访问搜索页面
      await page.goto(`${this.searchUrl}${location}`);
      await AntiDetection.randomDelay();

      // 输入搜索关键词
      await page.type('#searchInput', keyword);
      await page.click('.search-btn');

      // 等待结果加载
      await page.waitForSelector('.restaurant-list', { timeout: 10000 });

      // 提取餐厅信息
      const restaurants = await page.evaluate(() => {
        return Array.from(document.querySelectorAll('.restaurant-item')).map(item => ({
          name: item.querySelector('.restaurant-name')?.textContent,
          rating: item.querySelector('.rating')?.textContent,
          deliveryFee: item.querySelector('.delivery-fee')?.textContent,
          minimumOrder: item.querySelector('.minimum-order')?.textContent,
          estimatedTime: item.querySelector('.delivery-time')?.textContent
        }));
      });

      return restaurants;
    } catch (error) {
      console.error('美团爬取失败:', error);
      throw error;
    } finally {
      await page.close();
      this.browserPool.releaseBrowser(browser);
    }
  }

  async getMenuItems(restaurantId, userCookie) {
    // 获取菜单详情的实现
    // ...
  }
}
```

### 3.2 饿了么适配器
```javascript
class ElemeAdapter extends BaseAdapter {
  constructor() {
    super('eleme');
    this.baseUrl = 'https://www.ele.me';
  }

  async searchRestaurant(keyword, location, userCookie) {
    // 饿了么特定的爬取逻辑
    // ...
  }
}
```

## 4. 任务队列管理

### 4.1 队列配置
```javascript
const Queue = require('bull');

const crawlerQueue = new Queue('crawler tasks', {
  redis: {
    host: process.env.REDIS_HOST,
    port: process.env.REDIS_PORT,
  },
  defaultJobOptions: {
    removeOnComplete: 100,
    removeOnFail: 50,
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 2000,
    },
  },
});

// 处理爬虫任务
crawlerQueue.process('search', 5, async (job) => {
  const { platform, keyword, location, userCookie } = job.data;
  const adapter = AdapterFactory.create(platform);
  return await adapter.searchRestaurant(keyword, location, userCookie);
});
```

### 4.2 并发控制
```javascript
class ConcurrencyController {
  constructor() {
    this.platformLimits = {
      meituan: 3,    // 美团同时最多3个请求
      eleme: 2,      // 饿了么同时最多2个请求
      jddj: 2        // 京东到家同时最多2个请求
    };
    this.activeTasks = {
      meituan: 0,
      eleme: 0,
      jddj: 0
    };
  }

  async acquireSlot(platform) {
    while (this.activeTasks[platform] >= this.platformLimits[platform]) {
      await new Promise(resolve => setTimeout(resolve, 100));
    }
    this.activeTasks[platform]++;
  }

  releaseSlot(platform) {
    this.activeTasks[platform]--;
  }
}
```

## 5. 数据提取和清洗

### 5.1 通用数据提取器
```javascript
class DataExtractor {
  static extractPrice(priceText) {
    const price = priceText?.match(/¥?(\d+(?:\.\d+)?)/)?.[1];
    return price ? parseFloat(price) : null;
  }

  static extractDeliveryTime(timeText) {
    const time = timeText?.match(/(\d+)-?(\d+)?分钟/);
    return time ? {
      min: parseInt(time[1]),
      max: parseInt(time[2] || time[1])
    } : null;
  }

  static normalizeRestaurantName(name) {
    return name
      ?.replace(/\(.*?\)/g, '')  // 移除括号内容
      ?.replace(/（.*?）/g, '')  // 移除中文括号内容
      ?.trim();
  }
}
```

## 6. 错误处理和重试机制

### 6.1 错误分类
```javascript
class CrawlerError extends Error {
  constructor(message, type, platform) {
    super(message);
    this.type = type;
    this.platform = platform;
  }
}

// 错误类型
const ErrorTypes = {
  NETWORK_ERROR: 'network_error',
  PARSING_ERROR: 'parsing_error',
  ANTI_CRAWLER: 'anti_crawler',
  COOKIE_INVALID: 'cookie_invalid'
};
```

### 6.2 智能重试策略
```javascript
class RetryHandler {
  static async handleError(error, attempt, maxAttempts) {
    if (attempt >= maxAttempts) {
      throw error;
    }

    let delay = 1000;

    switch (error.type) {
      case ErrorTypes.NETWORK_ERROR:
        delay = Math.pow(2, attempt) * 1000; // 指数退避
        break;
      case ErrorTypes.ANTI_CRAWLER:
        delay = 5000 + Math.random() * 5000; // 随机延迟
        break;
      case ErrorTypes.COOKIE_INVALID:
        throw error; // 不重试，直接抛出
    }

    await new Promise(resolve => setTimeout(resolve, delay));
  }
}
```

## 7. 监控和性能优化

### 7.1 性能指标
- 平均响应时间（目标: <5秒）
- 成功率（目标: >90%）
- 并发处理能力（目标: 每分钟100个任务）

### 7.2 监控实现
```javascript
class CrawlerMonitor {
  static recordMetrics(platform, duration, success) {
    const metrics = {
      platform,
      duration,
      success,
      timestamp: Date.now()
    };

    // 发送到监控系统
    this.sendToMonitoring(metrics);
  }

  static async sendToMonitoring(metrics) {
    // 集成Prometheus或其他监控系统
  }
}
```