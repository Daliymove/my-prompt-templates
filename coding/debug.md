# Bug排查模板

## 模板

```
## 问题描述
{描述遇到的问题现象}

## 错误信息
```
{粘贴完整的错误堆栈}
```

## 相关代码
```java
{粘贴相关代码片段}
```

## 环境信息
- JDK版本：{如：JDK 17}
- Spring Boot版本：{如：3.2.0}
- 数据库：{如：MySQL 8.0}

## 已尝试的排查
{描述已经尝试过的排查方法}

## 期望
1. 分析问题原因
2. 给出解决方案
3. 解释为什么会出现这个问题
```

## 使用示例

```
## 问题描述
调用用户查询接口时，偶发性返回空结果，但数据库中确实有数据

## 错误信息
```
无异常堆栈，只是返回空列表
```

## 相关代码
```java
@Service
public class UserService {
    @Cacheable(value = "users", key = "#keyword")
    public List<User> searchUsers(String keyword) {
        return userMapper.selectList(
            new LambdaQueryWrapper<User>()
                .like(User::getUsername, keyword)
        );
    }
}
```

## 环境信息
- JDK版本：JDK 17
- Spring Boot版本：3.2.0
- 数据库：MySQL 8.0
- 缓存：Redis

## 已尝试的排查
1. 直接查数据库有数据
2. 重启服务后正常，过一段时间又出现

## 期望
1. 分析问题原因
2. 给出解决方案
3. 解释为什么会出现这个问题
```