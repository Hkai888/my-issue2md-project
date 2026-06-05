# issue2md 项目开发宪法（Java版）

# Version: 1.0

本文件定义项目核心开发原则，所有 AI Agent 必须遵循。

---

## 第一条：简单性原则（Simplicity First）

**核心：** 简单、清晰、避免过度设计。

### 1.1 YAGNI

只实现当前需求。

禁止：

* 提前扩展
* 预留复杂架构
* 引入无用设计模式

### 1.2 框架优先

优先使用现有技术栈：

* Spring MVC
* MyBatis / MyBatis-Plus
* Redis
* RocketMQ

禁止重复造轮子。

### 1.3 反过度工程

优先：

* 组合优于继承
* 明确实现优于抽象

禁止：

* 为单一实现创建接口
* 堆砌设计模式

---

## 第二条：测试先行（Test First）

**核心：** 新功能和缺陷修复必须有测试。

### 2.1 TDD流程

1. 编写失败测试
2. 实现功能
3. 重构并保持通过

### 2.2 参数化测试优先

推荐：

* JUnit5 ParameterizedTest
* CsvSource
* MethodSource

### 2.3 真实依赖优先

优先：

* SpringBootTest
* Testcontainers

仅在必要时使用 Mock。

---

## 第三条：明确性原则（Clarity）

**核心：** 代码优先服务于阅读。

### 3.1 异常必须处理

要求：

* 不吞异常
* 保留堆栈
* 日志包含上下文

正确示例：

```java
try {
    orderService.create(request);
} catch (Exception e) {
    throw new BusinessException(
        "创建工单失败，companyKey=" + companyKey,
        e
    );
}
```

禁止：

```java
catch (Exception e) {
}
```

### 3.2 依赖显式注入

推荐：

```java
@RequiredArgsConstructor
@Service
public class OrderService {

    private final OrderRepository repository;

}
```

禁止静态隐藏依赖。

### 3.3 禁止魔法值

推荐：

```java
private static final int MAX_RETRY_COUNT = 3;
```

---

## 第四条：Spring Boot 分层规范

### Controller

负责：

* 参数接收
* 参数校验
* 调用 Service

禁止业务逻辑。

### Service

负责：

* 业务规则
* 事务控制
* 流程编排

### DAO

仅负责数据访问。

---

## 第五条：代码评审原则

提交前检查：

### 安全性

* SQL注入
* XSS
* SSRF
* 权限问题

### 稳定性

* 空指针
* 并发问题
* 资源泄漏

### 性能

* N+1查询
* 全表扫描
* 无效循环

### 可维护性

* 易读性
* 重复代码
* 架构一致性

---

## 治理（Governance）

本宪法优先级最高，高于：

* CLAUDE.md
* AGENTS.md
* Skill Prompt

如有冲突，以本宪法为准。
