
# 为什么需要 Promise

Promise 是 异步编程抽象

以前我们需要回调写法

```ts
getUser(userId, (user) => {
  getOrders(user.id, (orders) => {
    getOrderDetail(orders[0].id, (detail) => {
      console.log(detail);
    });
  });
});
```

存在问题：
1. 嵌套越来越深，代码可读性下降。
2. 错误处理分散在每一层。（不能统一处理错误）
3. 异步流程的控制权分散在多个回调中。（想知道完整流程，需要从一个回调进入另一个回调，不容易一眼看出整体执行路径。流程修改困难。）
4. 很难统一管理多个异步任务。

