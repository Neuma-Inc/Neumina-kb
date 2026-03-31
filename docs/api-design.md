# Neumina KB API 设计文档

> 医疗级知识引擎接口规范与设计原则

---

## 目录

1. [设计原则](#一设计原则)
2. [接口概览](#二接口概览)
3. [检索接口](#三检索接口)
4. [文档管理接口](#四文档管理接口)
5. [认证与权限](#五认证与权限)
6. [错误处理](#六错误处理)
7. [限流与配额](#七限流与配额)

---

## 一、设计原则

### 1.1 RESTful 设计

- **资源导向**：URL表示资源，HTTP方法表示操作
- **无状态**：每个请求独立，服务端不保存客户端状态
- **统一接口**：一致的URL结构和响应格式

### 1.2 医疗场景特殊考量

- **安全性优先**：所有高风险操作需二次确认
- **可追溯性**：每个操作记录完整审计日志
- **容错设计**：关键接口支持失败重试和降级

### 1.3 版本管理

```
/api/v1/...          # 当前稳定版本
/api/v2/...          # 预览版本（需申请）
```

---

## 二、接口概览

### 2.1 基础信息

| 属性             | 值                             |
| ---------------- | ------------------------------ |
| **Base URL**     | `https://api.neumina.ai/kb/v1` |
| **协议**         | HTTPS only                     |
| **Content-Type** | `application/json`             |
| **字符编码**     | UTF-8                          |

### 2.2 接口分类

| 类别     | 路径前缀     | 说明              |
| -------- | ------------ | ----------------- |
| **检索** | `/search`    | 知识检索与RAG增强 |
| **文档** | `/documents` | 文档管理与索引    |
| **健康** | `/health`    | 服务健康检查      |

---

## 三、检索接口

### 3.1 混合检索

#### 基础检索

```http
POST /search
Content-Type: application/json
Authorization: Bearer {token}

{
  "query": "更年期潮热如何缓解",
  "options": {
    "topK": 10,
    "threshold": 0.35
  }
}
```

#### 响应格式

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {
    "query": "更年期潮热如何缓解",
    "results": [
      {
        "chunkId": "chunk_xxx",
        "documentId": "doc_xxx",
        "text": "...",
        "score": 0.89,
        "metadata": {
          "documentName": "中国绝经管理指南2024",
          "authorityRank": 1,
          "evidenceGrade": "A",
          "kbDomains": ["K-A"],
          "headingPath": ["第五章", "症状管理", "血管舒缩症状"]
        }
      }
    ],
    "total": 10,
    "latency": 85
  }
}
```

### 3.2 高级检索选项

#### 按知识域过滤

```json
{
  "query": "失眠吃什么",
  "options": {
    "kbDomains": ["K-B", "K-C"],
    "topK": 10
  }
}
```

#### 按权威性过滤

```json
{
  "query": "HRT治疗",
  "options": {
    "maxAuthorityRank": 2,
    "allowedEvidenceGrades": ["A", "B"],
    "topK": 10
  }
}
```

#### 按风险等级过滤

```json
{
  "query": "黑升麻副作用",
  "options": {
    "allowedUrgencyLevels": ["red", "yellow"],
    "topK": 10
  }
}
```

### 3.3 RAG增强检索

#### 带上下文的检索

```http
POST /search/rag
Content-Type: application/json

{
  "query": "失眠吃什么",
  "context": {
    "conversationId": "conv_xxx",
    "previousQueries": ["最近睡不着", "更年期症状"]
  },
  "options": {
    "topK": 10,
    "includeRecommendations": true
  }
}
```

#### 响应增强

```json
{
  "success": true,
  "data": {
    "query": "失眠吃什么",
    "results": [...],
    "recommendations": [
      {
        "type": "dietary",
        "content": "建议增加富含色氨酸的食物",
        "source": "chunk_xxx",
        "confidence": 0.92
      }
    ],
    "citations": [
      {
        "documentId": "doc_xxx",
        "title": "中国绝经管理指南2024",
        "url": "...",
        "relevantChunks": ["chunk_xxx"]
      }
    ]
  }
}
```

---

## 四、文档管理接口

### 4.1 上传文档

#### 创建文档

```http
POST /documents
Content-Type: multipart/form-data
Authorization: Bearer {token}

{
  "file": <PDF/Markdown文件>,
  "metadata": {
    "title": "中国绝经管理指南2024",
    "author": "中华医学会",
    "documentType": "GUIDELINE",
    "kbDomains": ["K-A"],
    "authorityRank": 1,
    "evidenceGrade": "A",
    "tags": ["HRT", "症状管理"]
  }
}
```

#### 响应

```json
{
  "success": true,
  "data": {
    "documentId": "doc_xxx",
    "status": "uploaded",
    "message": "文档上传成功，正在处理中"
  }
}
```

### 4.2 查询文档状态

```http
GET /documents/{documentId}
Authorization: Bearer {token}
```

#### 响应

```json
{
  "success": true,
  "data": {
    "documentId": "doc_xxx",
    "title": "中国绝经管理指南2024",
    "status": "indexed",
    "progress": {
      "stage": "completed",
      "chunksCreated": 892,
      "chunksIndexed": 892
    },
    "metadata": {
      "documentType": "GUIDELINE",
      "kbDomains": ["K-A"],
      "authorityRank": 1
    },
    "createdAt": "2026-03-01T10:00:00Z",
    "updatedAt": "2026-03-01T10:05:00Z"
  }
}
```

### 4.3 列出文档

```http
GET /documents?limit=20&offset=0&documentType=GUIDELINE
Authorization: Bearer {token}
```

#### 查询参数

| 参数           | 类型     | 说明                      |
| -------------- | -------- | ------------------------- |
| `limit`        | Integer  | 返回数量，默认20，最大100 |
| `offset`       | Integer  | 偏移量，用于分页          |
| `documentType` | String   | 文档类型过滤              |
| `kbDomains`    | String[] | 知识域过滤                |
| `status`       | String   | 状态过滤                  |

### 4.4 更新文档元数据

```http
PATCH /documents/{documentId}
Content-Type: application/json
Authorization: Bearer {token}

{
  "metadata": {
    "tags": ["HRT", "症状管理", "更新"],
    "isSuperseded": false
  }
}
```

### 4.5 删除文档

```http
DELETE /documents/{documentId}
Authorization: Bearer {token}
```

**注意**：删除操作不可逆，会级联删除所有关联的chunks。

---

## 五、认证与权限

### 5.1 认证方式

#### Bearer Token

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 5.2 权限角色

| 角色     | 权限                         |
| -------- | ---------------------------- |
| `reader` | 检索接口只读访问             |
| `editor` | 文档管理（上传、更新、删除） |
| `admin`  | 全部权限 + 系统配置          |

### 5.3 获取Token

```http
POST /auth/token
Content-Type: application/json

{
  "apiKey": "your-api-key",
  "secret": "your-secret"
}
```

#### 响应

```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600,
    "type": "Bearer"
  }
}
```

---

## 六、错误处理

### 6.1 错误响应格式

```json
{
  "success": false,
  "error": {
    "code": "KB_001",
    "message": "文档不存在",
    "details": {
      "documentId": "doc_xxx"
    }
  }
}
```

### 6.2 错误码列表

| 错误码   | HTTP状态码 | 说明           |
| -------- | ---------- | -------------- |
| `KB_001` | 404        | 文档不存在     |
| `KB_002` | 400        | 无效的查询参数 |
| `KB_003` | 429        | 请求过于频繁   |
| `KB_004` | 403        | 权限不足       |
| `KB_005` | 500        | 索引服务不可用 |
| `KB_006` | 413        | 文档过大       |

### 6.3 常见错误场景

#### 文档不存在

```json
{
  "success": false,
  "error": {
    "code": "KB_001",
    "message": "Document not found",
    "details": {
      "documentId": "doc_xxx"
    }
  }
}
```

#### 限流触发

```json
{
  "success": false,
  "error": {
    "code": "KB_003",
    "message": "Rate limit exceeded",
    "details": {
      "limit": 100,
      "window": "1m",
      "retryAfter": 30
    }
  }
}
```

---

## 七、限流与配额

### 7.1 限流策略

| 接口类型     | 限流规则       |
| ------------ | -------------- |
| **检索**     | 100次/分钟/Key |
| **文档上传** | 10次/小时/Key  |
| **文档管理** | 50次/分钟/Key  |

### 7.2 配额管理

| 配额项       | 免费版 | 专业版  | 企业版 |
| ------------ | ------ | ------- | ------ |
| 每月检索次数 | 10,000 | 100,000 | 无限制 |
| 存储空间     | 1GB    | 10GB    | 自定义 |
| 并发请求     | 5      | 20      | 自定义 |

### 7.3 超额处理

当达到配额上限时：

- 返回HTTP 429状态码
- 响应头包含 `X-RateLimit-Remaining: 0`
- 建议客户端实现指数退避重试

---

## 八、SDK示例

### 8.1 TypeScript/JavaScript

```typescript
import { NeuminaKB } from "@neumina/kb-sdk";

const kb = new NeuminaKB({
  apiKey: "your-api-key",
  baseURL: "https://api.neumina.ai/kb/v1",
});

// 检索
const results = await kb.search({
  query: "更年期潮热如何缓解",
  options: {
    topK: 10,
    kbDomains: ["K-A"],
  },
});

// 上传文档
const doc = await kb.documents.upload({
  file: fs.createReadStream("guideline.pdf"),
  metadata: {
    title: "指南文档",
    documentType: "GUIDELINE",
    authorityRank: 1,
  },
});
```

### 8.2 Python

```python
from neumina_kb import NeuminaKB

kb = NeuminaKB(
    api_key='your-api-key',
    base_url='https://api.neumina.ai/kb/v1'
)

# 检索
results = kb.search(
    query="更年期潮热如何缓解",
    options={
        "topK": 10,
        "kbDomains": ["K-A"]
    }
)

# 上传文档
with open('guideline.pdf', 'rb') as f:
    doc = kb.documents.upload(
        file=f,
        metadata={
            "title": "指南文档",
            "documentType": "GUIDELINE",
            "authorityRank": 1
        }
    )
```

---

## 九、变更日志

### v1.0.0 (2026-03-31)

- 初始版本发布
- 支持基础检索、高级过滤、文档管理
- 提供 TypeScript/Python SDK

---

## 结语

本API设计遵循医疗行业的安全性和可追溯性要求，同时兼顾开发者的易用性。

如需技术支持或商务合作，请联系：[tech@neumina.ai](mailto:tech@neumina.ai)

---

_文档版本: v1.0.0_  
_最后更新: 2026-03-31_  
_API版本: v1_
