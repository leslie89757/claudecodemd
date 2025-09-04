# 📚 CLAUDE.md 使用示例

## 示例 1：创建 REST API

### 用户需求
"我需要创建一个用户管理的 REST API"

### Claude Code 使用模板后的响应过程

#### 1. 深度需求分析（使用 5W1H）
```markdown
✅ What: 用户管理 REST API（CRUD 操作）
✅ Why: 提供用户数据的标准化访问接口
✅ Who: 前端应用、移动端、第三方集成
✅ When: 高频访问，需要考虑并发
✅ Where: 云端部署，需要考虑分布式
✅ How: RESTful 规范，JWT 认证，分页查询
```

#### 2. 场景覆盖（不留白）
```javascript
// 考虑所有边界情况
const scenarios = {
  normalFlow: ['创建', '查询', '更新', '删除'],
  edgeCases: [
    '用户名重复',
    '邮箱格式错误',
    '密码强度不足',
    '并发更新冲突',
    'SQL注入防护',
    'XSS防护'
  ],
  errorHandling: [
    '数据库连接失败',
    '网络超时',
    '权限不足',
    '资源不存在'
  ]
};
```

#### 3. 生成的高质量代码
```javascript
// 用户控制器 - 包含完整的错误处理和验证
class UserController {
  async createUser(req, res) {
    try {
      // 1. 参数验证
      const validation = validateUserInput(req.body);
      if (!validation.valid) {
        return res.status(400).json({
          error: 'VALIDATION_ERROR',
          details: validation.errors
        });
      }

      // 2. 业务逻辑检查
      const existingUser = await UserService.findByEmail(req.body.email);
      if (existingUser) {
        return res.status(409).json({
          error: 'USER_EXISTS',
          message: 'Email already registered'
        });
      }

      // 3. 密码加密
      const hashedPassword = await bcrypt.hash(req.body.password, 10);

      // 4. 创建用户（带事务）
      const user = await db.transaction(async (trx) => {
        return await UserService.create({
          ...req.body,
          password: hashedPassword
        }, trx);
      });

      // 5. 审计日志
      await AuditLogger.log('USER_CREATED', {
        userId: user.id,
        createdBy: req.user.id
      });

      // 6. 返回结果（排除敏感信息）
      const sanitizedUser = excludeFields(user, ['password']);
      return res.status(201).json({
        success: true,
        data: sanitizedUser
      });

    } catch (error) {
      // 7. 错误处理
      logger.error('Failed to create user', error);
      
      if (error.code === 'ER_DUP_ENTRY') {
        return res.status(409).json({
          error: 'DUPLICATE_ENTRY',
          message: 'User already exists'
        });
      }

      return res.status(500).json({
        error: 'INTERNAL_ERROR',
        message: 'Failed to create user'
      });
    }
  }
}
```

## 示例 2：性能优化任务

### 用户需求
"优化这个查询函数的性能"

### Claude Code 响应

#### 1. 性能分析（10x 思维）
```javascript
// 原始代码：O(n²) 复杂度
function findDuplicates(arr) {
  const duplicates = [];
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] === arr[j] && !duplicates.includes(arr[i])) {
        duplicates.push(arr[i]);
      }
    }
  }
  return duplicates;
}

// 优化后：O(n) 复杂度 - 10倍性能提升
function findDuplicatesOptimized(arr) {
  const seen = new Set();
  const duplicates = new Set();
  
  for (const item of arr) {
    if (seen.has(item)) {
      duplicates.add(item);
    } else {
      seen.add(item);
    }
  }
  
  return Array.from(duplicates);
}

// 性能测试结果
// 10,000 items: 2ms vs 200ms (100x faster)
// 100,000 items: 20ms vs 20,000ms (1000x faster)
```

## 示例 3：调试复杂问题

### 用户需求
"应用随机崩溃，帮我找出原因"

### Claude Code 使用攻坚模式

#### 1. 问题分解
```markdown
□ 收集错误日志
□ 分析崩溃模式
□ 识别共同特征
□ 定位问题代码
□ 验证修复方案
```

#### 2. 系统性排查
```javascript
// 添加全面的错误追踪
class ErrorTracker {
  static track() {
    // 1. 全局错误捕获
    process.on('uncaughtException', (error) => {
      console.error('Uncaught Exception:', error);
      this.logError(error, 'uncaughtException');
    });

    // 2. Promise 拒绝处理
    process.on('unhandledRejection', (reason, promise) => {
      console.error('Unhandled Rejection at:', promise, 'reason:', reason);
      this.logError(reason, 'unhandledRejection');
    });

    // 3. 内存监控
    setInterval(() => {
      const usage = process.memoryUsage();
      if (usage.heapUsed / usage.heapTotal > 0.9) {
        console.warn('Memory usage critical:', usage);
        this.logMetric('memory_critical', usage);
      }
    }, 60000);
  }

  static logError(error, type) {
    // 详细的错误信息收集
    const errorInfo = {
      type,
      message: error.message,
      stack: error.stack,
      timestamp: new Date().toISOString(),
      memory: process.memoryUsage(),
      cpu: process.cpuUsage(),
      environment: process.env.NODE_ENV
    };

    // 发送到监控系统
    MonitoringService.send(errorInfo);
  }
}
```

## 效果对比

| 方面 | 使用模板前 | 使用模板后 |
|------|------------|------------|
| **需求理解** | 表面理解，经常需要澄清 | 深入理解，考虑潜在需求 |
| **代码完整性** | 只处理正常流程 | 覆盖所有边界情况 |
| **错误处理** | 基础 try-catch | 分层错误处理，优雅降级 |
| **性能考虑** | 功能优先 | 性能与功能并重 |
| **安全性** | 事后补充 | 设计时内置 |
| **可维护性** | 一般 | 优秀，考虑未来扩展 |

## 🎯 最佳实践总结

1. **始终使用 TodoWrite** - 让 Claude Code 系统地管理任务
2. **强调边界条件** - 在需求中明确提及要考虑异常情况
3. **要求性能指标** - 明确性能要求，如响应时间 <100ms
4. **强调安全性** - 提醒考虑安全风险和防护措施
5. **请求最佳实践** - 明确要求使用行业最佳实践

通过这些示例，你可以看到 CLAUDE.md 模板如何显著提升 Claude Code 的输出质量！