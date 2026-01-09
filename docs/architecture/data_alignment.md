# 数据对齐策略

## 1. 概述

由于不同外卖平台的商品名称、商家名称可能存在差异，需要智能的数据对齐算法来实现准确的跨平台比价。

## 2. 数据对齐挑战

### 2.1 商家名称差异
```
美团: "麦当劳(王府井店)"
饿了么: "麦当劳 王府井餐厅"
京东到家: "McDonald's王府井"
```

### 2.2 商品名称差异
```
美团: "巨无霸套餐"
饿了么: "巨无霸汉堡套餐"
京东到家: "Big Mac套餐"
```

### 2.3 价格表示差异
```
美团: "¥35.5"
饿了么: "35.5元"
京东到家: "35.50"
```

## 3. 数据标准化

### 3.1 商家名称标准化
```javascript
class RestaurantNameNormalizer {
  static normalize(name) {
    return name
      .toLowerCase()
      .replace(/\s+/g, '')                    // 移除空格
      .replace(/[()（）]/g, '')               // 移除括号
      .replace(/店|餐厅|restaurant/g, '')     // 移除常见后缀
      .replace(/[·•]/g, '')                   // 移除特殊符号
      .trim();
  }

  static extractBrand(name) {
    const brands = [
      '麦当劳', 'mcdonald', 'kfc', '肯德基',
      '星巴克', 'starbucks', '必胜客', 'pizzahut'
    ];

    const normalized = this.normalize(name);
    for (const brand of brands) {
      if (normalized.includes(brand.toLowerCase())) {
        return brand;
      }
    }
    return normalized;
  }
}
```

### 3.2 商品名称标准化
```javascript
class ProductNameNormalizer {
  static normalize(name) {
    return name
      .toLowerCase()
      .replace(/\s+/g, '')
      .replace(/[()（）\[\]]/g, '')
      .replace(/套餐|汉堡|饮料|小食/g, '')
      .trim();
  }

  static extractKeywords(name) {
    const keywords = [];
    const patterns = [
      /巨无霸|bigmac/i,
      /薯条|fries/i,
      /可乐|cola/i,
      /鸡翅|wings/i
    ];

    patterns.forEach(pattern => {
      if (pattern.test(name)) {
        keywords.push(pattern.source);
      }
    });

    return keywords;
  }
}
```

## 4. 相似度计算算法

### 4.1 编辑距离算法
```javascript
class SimilarityCalculator {
  static levenshteinDistance(str1, str2) {
    const matrix = [];
    const len1 = str1.length;
    const len2 = str2.length;

    // 初始化矩阵
    for (let i = 0; i <= len1; i++) {
      matrix[i] = [i];
    }
    for (let j = 0; j <= len2; j++) {
      matrix[0][j] = j;
    }

    // 填充矩阵
    for (let i = 1; i <= len1; i++) {
      for (let j = 1; j <= len2; j++) {
        const cost = str1[i - 1] === str2[j - 1] ? 0 : 1;
        matrix[i][j] = Math.min(
          matrix[i - 1][j] + 1,     // 删除
          matrix[i][j - 1] + 1,     // 插入
          matrix[i - 1][j - 1] + cost // 替换
        );
      }
    }

    return matrix[len1][len2];
  }

  static similarity(str1, str2) {
    const maxLen = Math.max(str1.length, str2.length);
    if (maxLen === 0) return 1;

    const distance = this.levenshteinDistance(str1, str2);
    return 1 - distance / maxLen;
  }
}
```

### 4.2 语义相似度
```javascript
class SemanticMatcher {
  static synonyms = {
    '巨无霸': ['bigmac', 'big mac'],
    '薯条': ['fries', 'french fries'],
    '可乐': ['cola', 'coke'],
    '套餐': ['combo', 'meal', 'set']
  };

  static semanticSimilarity(name1, name2) {
    let score = 0;
    const words1 = this.extractWords(name1);
    const words2 = this.extractWords(name2);

    for (const word1 of words1) {
      for (const word2 of words2) {
        if (this.areSynonyms(word1, word2)) {
          score += 0.8; // 同义词匹配
        } else if (word1 === word2) {
          score += 1.0; // 完全匹配
        }
      }
    }

    return Math.min(score / Math.max(words1.length, words2.length), 1);
  }

  static areSynonyms(word1, word2) {
    for (const [key, synonyms] of Object.entries(this.synonyms)) {
      if ((word1 === key && synonyms.includes(word2)) ||
          (word2 === key && synonyms.includes(word1)) ||
          (synonyms.includes(word1) && synonyms.includes(word2))) {
        return true;
      }
    }
    return false;
  }
}
```

## 5. 商品匹配算法

### 5.1 多维度匹配
```javascript
class ProductMatcher {
  static async matchProducts(product1, product2) {
    const weights = {
      name: 0.4,        // 商品名称权重
      restaurant: 0.3,  // 商家名称权重
      category: 0.2,    // 分类权重
      price: 0.1        // 价格权重
    };

    // 计算各维度相似度
    const nameSimilarity = this.calculateNameSimilarity(
      product1.name, product2.name
    );

    const restaurantSimilarity = this.calculateRestaurantSimilarity(
      product1.restaurant, product2.restaurant
    );

    const categorySimilarity = product1.category === product2.category ? 1 : 0;

    const priceSimilarity = this.calculatePriceSimilarity(
      product1.price, product2.price
    );

    // 加权计算总相似度
    const totalSimilarity =
      nameSimilarity * weights.name +
      restaurantSimilarity * weights.restaurant +
      categorySimilarity * weights.category +
      priceSimilarity * weights.price;

    return {
      similarity: totalSimilarity,
      isMatch: totalSimilarity > 0.7, // 阈值可调
      details: {
        name: nameSimilarity,
        restaurant: restaurantSimilarity,
        category: categorySimilarity,
        price: priceSimilarity
      }
    };
  }

  static calculateNameSimilarity(name1, name2) {
    const normalized1 = ProductNameNormalizer.normalize(name1);
    const normalized2 = ProductNameNormalizer.normalize(name2);

    // 结合编辑距离和语义相似度
    const editSimilarity = SimilarityCalculator.similarity(normalized1, normalized2);
    const semanticSimilarity = SemanticMatcher.semanticSimilarity(name1, name2);

    return Math.max(editSimilarity, semanticSimilarity);
  }

  static calculatePriceSimilarity(price1, price2) {
    const diff = Math.abs(price1 - price2);
    const avgPrice = (price1 + price2) / 2;
    const diffRatio = diff / avgPrice;

    // 价格差异在20%以内认为相似
    return Math.max(0, 1 - diffRatio / 0.2);
  }
}
```

## 6. 机器学习优化

### 6.1 训练数据收集
```javascript
class MatchingDataCollector {
  static async collectUserFeedback(matchResult, userConfirmation) {
    const trainingData = {
      product1: matchResult.product1,
      product2: matchResult.product2,
      algorithmScore: matchResult.similarity,
      userConfirmed: userConfirmation,
      timestamp: Date.now()
    };

    await this.saveTrainingData(trainingData);
  }

  static async saveTrainingData(data) {
    // 保存到训练数据集
    await db.collection('training_data').insertOne(data);
  }
}
```

### 6.2 模型训练和优化
```javascript
class MatchingModelTrainer {
  static async trainModel() {
    const trainingData = await this.loadTrainingData();

    // 特征提取
    const features = trainingData.map(data => [
      data.nameSimilarity,
      data.restaurantSimilarity,
      data.categorySimilarity,
      data.priceSimilarity
    ]);

    const labels = trainingData.map(data => data.userConfirmed ? 1 : 0);

    // 使用简单的逻辑回归或随机森林
    const model = await this.trainLogisticRegression(features, labels);

    return model;
  }

  static async optimizeWeights(validationData) {
    // 使用网格搜索优化权重
    const weightCombinations = this.generateWeightCombinations();
    let bestWeights = null;
    let bestAccuracy = 0;

    for (const weights of weightCombinations) {
      const accuracy = await this.evaluateWeights(weights, validationData);
      if (accuracy > bestAccuracy) {
        bestAccuracy = accuracy;
        bestWeights = weights;
      }
    }

    return bestWeights;
  }
}
```

## 7. 性能优化

### 7.1 缓存策略
```javascript
class MatchingCache {
  static cacheKey(product1, product2) {
    const key1 = `${product1.platform}:${product1.id}`;
    const key2 = `${product2.platform}:${product2.id}`;
    return `match:${[key1, key2].sort().join(':')}`;
  }

  static async getMatchResult(product1, product2) {
    const key = this.cacheKey(product1, product2);
    const cached = await redis.get(key);
    return cached ? JSON.parse(cached) : null;
  }

  static async setMatchResult(product1, product2, result) {
    const key = this.cacheKey(product1, product2);
    await redis.setex(key, 3600, JSON.stringify(result)); // 1小时缓存
  }
}
```

### 7.2 批量处理
```javascript
class BatchMatcher {
  static async matchProductsBatch(products1, products2) {
    const results = [];
    const batchSize = 100;

    for (let i = 0; i < products1.length; i += batchSize) {
      const batch1 = products1.slice(i, i + batchSize);
      const batchResults = await Promise.all(
        batch1.map(async (product1) => {
          const matches = await Promise.all(
            products2.map(product2 =>
              ProductMatcher.matchProducts(product1, product2)
            )
          );

          // 找到最佳匹配
          const bestMatch = matches.reduce((best, current) =>
            current.similarity > best.similarity ? current : best
          );

          return {
            product: product1,
            bestMatch: bestMatch.isMatch ? bestMatch : null
          };
        })
      );

      results.push(...batchResults);
    }

    return results;
  }
}
```

## 8. 质量评估

### 8.1 评估指标
- **准确率**: 正确匹配的商品数量 / 总匹配数量
- **召回率**: 正确匹配的商品数量 / 应该匹配的商品数量
- **F1分数**: 准确率和召回率的调和平均数

### 8.2 A/B测试
```javascript
class MatchingABTest {
  static async runExperiment(algorithmA, algorithmB, testData) {
    const resultsA = await this.evaluateAlgorithm(algorithmA, testData);
    const resultsB = await this.evaluateAlgorithm(algorithmB, testData);

    return {
      algorithmA: resultsA,
      algorithmB: resultsB,
      winner: resultsA.f1Score > resultsB.f1Score ? 'A' : 'B'
    };
  }
}
```