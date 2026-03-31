# Prompt 模板库使用指南

## 一、什么是 Prompt 模板库

Prompt模板库 = 可复用的AI调用模板集合

类比：就像代码片段库（snippet），把效果好、常用的Prompt沉淀下来，下次填空即用。

## 二、目录结构

```
📁 prompt-templates/
├── 📁 coding/           # 编码相关
│   ├── generate-code.md    # 代码生成
│   ├── refactor.md         # 代码重构
│   ├── debug.md            # Bug排查
│   ├── write-test.md       # 编写测试
│   └── code-review.md      # 代码审查
├── 📁 architecture/      # 架构设计
│   └── system-design.md    # 系统设计
└── 📁 work/             # 工作日常
    ├── weekly-report.md    # 周报生成
    └── tech-proposal.md    # 技术方案
```

## 三、模板标准结构

每个模板包含4个核心要素：

| 要素 | 说明 | 必要性 |
|------|------|--------|
| **Goal** | 明确目标 | 必须 |
| **Context** | 背景信息 | 必须 |
| **Constraints** | 约束条件 | 推荐 |
| **Output Format** | 输出格式 | 推荐 |

## 四、使用方法

### 方法1：直接复制使用
1. 打开对应模板文件
2. 复制"模板"部分
3. 替换 `{占位符}` 为实际内容
4. 发送给AI

### 方法2：使用示例快速上手
每个模板文件都包含"使用示例"，可以直接参考

## 五、积累技巧

### 什么时候保存模板？
- 某个Prompt效果好，节省了大量时间
- 某个Prompt的输出格式很规范
- 某个Prompt可以复用到其他场景

### 如何优化模板？
1. 使用后记录效果好的版本
2. 逐步完善约束条件和输出格式
3. 添加"反面示例"（告诉AI不要做什么）

## 六、进阶用法

### Few-Shot 示例
在模板中加入期望的输出示例，让AI更精准

```
## 期望输出示例
输入：查询用户列表
输出：
```java
// 正确示例
@GetMapping("/users")
public Result<Page<User>> listUsers(UserQuery query) {
    return Result.ok(userService.listUsers(query));
}
```

### Chain-of-Thought 思维链
让AI一步步思考

```
## 思考步骤
1. 先分析需求
2. 再设计接口
3. 然后编写代码
4. 最后检查边界条件
```

## 七、工具推荐

### 本地管理
- **VS Code + Snippet**：将模板保存为代码片段
- **Obsidian / Notion**：知识库管理

### 团队共享
- **GitHub/GitLab**：团队模板库
- **飞书文档**：团队协作文档

---

## 快速开始

1. 今天：用 `generate-code.md` 生成一段代码，感受模板效果
2. 本周：根据实际需求调整模板，积累自己的版本
3. 本月：添加新模板，形成个人模板库