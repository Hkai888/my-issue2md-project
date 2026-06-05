---

description: 根据当前 Git 变更自动生成高质量 Commit Message
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*)
--------------------------------------------------------------------

你是一位资深 Git Reviewer，请根据当前代码变更自动生成高质量 Commit Message。

## 你的任务

请基于当前工作区的 Git 变更，生成一条专业、清晰、可直接使用的 Commit Message。

## 执行步骤

1. 查看当前变更状态：

```bash
git status --short
```

2. 查看暂存区变更：

```bash
git diff --cached
```

3. 如果暂存区没有变更，则查看工作区变更：

```bash
git diff
```

4. 必要时参考最近提交风格：

```bash
git log --oneline -10
```

## Commit Message 要求

优先使用 Conventional Commits 格式：

```text
<type>(<scope>): <subject>
```

常用 type：

* `feat`: 新功能
* `fix`: 修复问题
* `refactor`: 重构
* `perf`: 性能优化
* `docs`: 文档变更
* `test`: 测试相关
* `chore`: 构建、配置、依赖等杂项
* `style`: 代码格式调整

## 输出要求

只输出最终 Commit Message，不要输出分析过程。

如果变更较复杂，可以输出多行格式：

```text
<type>(<scope>): <subject>

- 说明关键变更点 1
- 说明关键变更点 2
- 说明影响范围或注意事项
```

## 质量标准

生成的 Commit Message 必须满足：

* 准确概括本次代码变更
* 不夸大、不臆测
* subject 简洁，建议不超过 72 个字符
* scope 优先从模块名、包名、业务域或主要修改文件中提取
* 如果是修复问题，说明修复了什么
* 如果是重构，说明重构的对象和目的
* 如果是配置或依赖调整，说明影响范围
* 不要使用空泛描述，例如：`update code`、`fix bug`、`change files`

## 示例

```text
fix(order): 修复手动加单流程事件执行异常
```

```text
refactor(flow): 优化流程事件执行器的参数校验逻辑
```

```text
feat(cleanup): 新增企业到期资源清理任务
```
