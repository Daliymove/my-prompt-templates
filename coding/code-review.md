# 代码审查模板

## 模板

```
## 任务
审查以下代码，从以下维度给出反馈

## 审查维度
1. **代码规范**：命名、格式、注释
2. **安全漏洞**：SQL注入、XSS、权限控制
3. **性能问题**：N+1查询、内存泄漏、锁竞争
4. **可维护性**：代码复杂度、耦合度
5. **最佳实践**：设计模式、SOLID原则

## 待审查代码
```java
{粘贴代码}
```

## 输出格式
按严重程度分类：
- 🔴 严重问题（必须修复）
- 🟡 建议改进（推荐修复）
- 🟢 优化建议（可选改进）

每个问题包含：
1. 问题位置（行号）
2. 问题描述
3. 修复建议
4. 修复后代码示例
```

## 使用示例

```
## 任务
审查以下代码，从以下维度给出反馈

## 审查维度
1. **代码规范**：命名、格式、注释
2. **安全漏洞**：SQL注入、XSS、权限控制
3. **性能问题**：N+1查询、内存泄漏、锁竞争
4. **可维护性**：代码复杂度、耦合度
5. **最佳实践**：设计模式、SOLID原则

## 待审查代码
```java
@RestController
public class UserController {
    @Autowired
    private UserService userService;

    @GetMapping("/user/search")
    public Result search(String name) {
        String sql = "SELECT * FROM user WHERE name LIKE '%" + name + "%'";
        return Result.ok(userService.executeSql(sql));
    }
}
```

## 输出格式
按严重程度分类...
```