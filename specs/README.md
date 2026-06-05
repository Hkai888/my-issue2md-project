# Specs 管理规范

## 核心原则

所有需求在开发前都应先沉淀到 `specs/` 目录中。

项目采用两级规格管理模式：

```text
specs/
├── features/
└── epics/
```

其中：

* Feature：小需求
* Epic：中大型需求

遵循「简单需求简单管理，复杂需求完整设计」原则。哎
---

# 如何判断 Feature 还是 Epic

## Feature（小需求）

满足以下大部分条件时，归类为 Feature：

* 新增查询条件
* 新增字段
* 新增导出列
* 修改业务规则
* 修复 Bug
* 新增配置项
* 修改接口参数
* 小范围优化

特点：

* 涉及模块较少
* 不涉及架构调整
* 不需要复杂设计
* 通常 1~2 天内完成

目录结构：

```text
specs/
└── features/
    └── add-company-key-filter.md
```

示例：

```text
specs/features/add-company-key-filter.md
specs/features/export-order-fields.md
specs/features/fix-mq-duplicate-consume.md
```

---

## Epic（中大型需求）

满足以下任意条件时，归类为 Epic：

* 涉及多个模块
* 涉及数据库设计
* 涉及 MQ 流程改造
* 涉及缓存设计
* 涉及架构调整
* 涉及状态机设计
* 涉及多个迭代开发
* 预计开发周期超过 3 天

典型示例：

* 企业到期自动清理
* TraceId 链路改造
* 工单流程重构
* 多租户改造
* AI 能力接入
* MQ 架构升级

目录结构：

```text
specs/
└── epics/
    └── enterprise-cleanup/
        ├── spec.md
        ├── design.md
        └── tasks.md
```

可选：

```text
acceptance.md
changelog.md
```

---

# Feature 模板

```markdown
# 标题

## 背景

为什么要做

## 方案

准备怎么实现

## 验收标准

实现完成后应该达到什么效果
```

Feature 应保持简洁。

建议：

* 20~100 行
* 一份文档解决问题
* 避免过度设计

---

# Epic 模板

## spec.md

描述：

* 背景
* 目标
* 范围
* 业务规则

---

## design.md

描述：

* 技术方案
* 数据结构
* 接口设计
* 状态机
* MQ 流程
* 时序图

---

## tasks.md

描述：

* 开发任务
* 测试任务
* 发布任务

例如：

```markdown
- [ ] 创建数据库表
- [ ] 实现 MQ 发送
- [ ] 实现状态回调
- [ ] 编写单元测试
- [ ] 完成联调验证
```

---

# 命名规范

统一使用 kebab-case。

推荐：

```text
enterprise-cleanup
traceid-propagation
logistics-mapping
order-export-enhancement
```

禁止：

```text
cleanup-final
cleanup-v2
cleanup-new
20260605-cleanup
最终版
最新版
```

---

# 时间管理原则

不要把日期写进目录名。

错误示例：

```text
specs/features/20260605-export.md
specs/epics/20260605-cleanup/
```

正确示例：

```text
specs/features/export-order-fields.md

specs/epics/enterprise-cleanup/
```

时间应写在文档头部：

```yaml
---
title: 企业到期自动清理
owner: zhi
status: draft
created: 2026-06-05
updated: 2026-06-05
---
```

Git 负责记录历史。

Spec 负责记录当前事实。

---

# AI 开发工作流

收到需求后：

1. 先判断属于 Feature 还是 Epic
2. 检查是否已有对应 Spec
3. 优先更新已有 Spec
4. 不要创建重复 Spec

开发前：

1. 阅读 Spec
2. 确认需求边界
3. 明确验收标准

开发中：

1. 严格按照 Spec 实现
2. 不随意修改设计
3. 发现需求变更先更新 Spec

开发后：

1. 验证验收标准
2. 更新文档内容
3. 保证代码与 Spec 一致

---

# 黄金原则

小需求写 Feature。

大需求写 Epic。

不要为了规范而过度设计。

Spec 的目标是帮助团队和 AI 理解需求，而不是增加维护成本。
