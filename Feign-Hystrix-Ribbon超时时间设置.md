### 概述
我最近在开发一个支付服务，用于整合其他第三方支付平台（如微信支付、支付宝支付）的接口，对内部提供统一的支付能力。

需要支付能力的业务系统只需要引入支付服务提供的接口模块，即可很方便的使用支付服务的所有功能。

接口模块内部采用spring-cloud-starter-openfeign实现远程调用，同时也引入了Hystrix和Ribbon。

### 示例代码

```
/**
 * @author yuqi [307530884@qq.com] <2019/4/2>
 * @version 1.0
 */
@FeignClient(value = "PAYMENT-SERVICE")
public interface PaymentApiInvoker {

    @PostMapping(value = "/pay/getCallPayParams", params = "payWay=WX_JSPAY")
    ServiceResult<CallPayResultOfWxJsPay> getCallPayParamsOfWxJsPay(
            @RequestParam("payWay") PayWay payWay,
            @Validated @RequestBody CallPayParamsModelOfWxJsPay callPayParamsModelOfWxJsPay);

    @PostMapping(value = "/pay/result")
    ServiceResult<PayResult> queryPayResult(@Validated @RequestBody QueryPayResultModel queryPayResultModel);

}

```


### 问题出现
在做测试的时候，调用接口1秒钟之后必抛异常：

```
2019-04-16 10:46:23.822 ERROR 163528 --- [nio-9050-exec-1] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed; nested exception is com.netflix.hystrix.exception.HystrixRuntimeException: PaymentApiInvoker#getCallPayParamsOfWxJsPay(PayWay,CallPayParamsModelOfWxJsPay) timed-out and no fallback available.] with root cause

java.util.concurrent.TimeoutException: null
```

从第二行的`java.util.concurrent.TimeoutException`可以看出是调用超时了。

第一行的`nested exception is com.netflix.hystrix.exception.HystrixRuntimeException`表明异常是由Hystrix抛出的。

看到这里，我当时毫不犹豫的打开~~百度~~进行了一番查找，网上给出的结论是增加配置信息`hystrix.command.default.execution.isolation.thread.timeoutInMilliseconds=10000`，凭着我的动手能力，毫不犹豫的`Ctrl C、Ctrl V、Restart`。

结果又抛异常了：

```
java.net.SocketTimeoutException: Read timed out
...
...
```

又是一阵~~百度~~，原来还有ribbon也需要配置超时时间

```
ribbon.ReadTimeout=10000
ribbon.ConnectTimeout=10000
```

搞定！？？？

### 新的问题
从配置信息中可以看出，以上关于hystrix和ribbon的配置其实是全局有效的。

**有没有办法只配置支付服务而不影响其他服务了？**

怀着这样的问题，我睡了一觉，醒来后打开Google一阵search，来到了`spring cloud netfix`在github上的[Issues](https://github.com/spring-cloud/spring-cloud-netflix/issues)页，又是一阵search，终于被我找到了。

详细可以查看[#1864](https://github.com/spring-cloud/spring-cloud-netflix/issues/1864)里面的讨论。

在Spring Cloud Feign中，hystrix的超时配置是和FeignClient中的单个方法绑定的。

此处`PaymentApiInvoker`有两个方法`getCallPayParamsOfWxJsPay`和`queryPayResult`，需要增加如下配置：

```
# hystrix超时时间，feign+hystrix时使用类名+方法签名做为hystrix的commandKey
hystrix.command.PaymentApiInvoker#getCallPayParamsOfWxJsPay(PayWay,CallPayParamsModelOfWxJsPay).execution.isolation.thread.timeoutInMilliseconds=10000
hystrix.command.PaymentApiInvoker#queryPayResult(QueryPayResultModel).execution.isolation.thread.timeoutInMilliseconds=10000

```

ribbon为各服务建立独立的线程池，ribbon的超时配置是和服务绑定的。需要增加如下配置：

```
# ribbon超时时间，一个服务一个线程池。PAYMENT-SERVICE为支付服务名
PAYMENT-SERVICE.ribbon.ReadTimeout=10000
PAYMENT-SERVICE.ribbon.ConnectTimeout=10000
```

搞定！！！

### 总结
凡事都应该做到追根溯源。到源头上去，往往能得到更完善的答案。





