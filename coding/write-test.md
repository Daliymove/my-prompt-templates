# 编写测试用例模板

## 模板

```
## 任务
为以下代码编写单元测试

## 被测代码
```java
{粘贴代码}
```

## 测试要求
- 测试框架：JUnit 5 + Mockito
- 覆盖场景：正常流程 + 边界条件 + 异常情况
- 覆盖率目标：80%+

## 特别关注
{描述需要特别关注的测试场景}

## 输出要求
1. 完整的测试类代码
2. 每个测试方法的场景说明
3. Mock点的解释
```

## 使用示例

```
## 任务
为以下代码编写单元测试

## 被测代码
```java
@Service
public class OrderService {
    @Autowired
    private OrderRepository orderRepo;
    @Autowired
    private InventoryService inventoryService;

    public Order createOrder(OrderDTO dto) {
        // 校验库存
        if (!inventoryService.checkStock(dto.getProductId(), dto.getQuantity())) {
            throw new BusinessException("库存不足");
        }
        // 创建订单
        Order order = new Order();
        order.setProductId(dto.getProductId());
        order.setQuantity(dto.getQuantity());
        order.setTotalPrice(dto.getPrice() * dto.getQuantity());
        order.setStatus(OrderStatus.CREATED);
        return orderRepo.save(order);
    }
}
```

## 测试要求
- 测试框架：JUnit 5 + Mockito
- 覆盖场景：正常流程 + 边界条件 + 异常情况
- 覆盖率目标：80%+

## 特别关注
- 库存不足的异常分支
- 价格计算的精度问题

## 输出要求
1. 完整的测试类代码
2. 每个测试方法的场景说明
3. Mock点的解释
```