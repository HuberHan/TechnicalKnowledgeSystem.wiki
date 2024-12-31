# 网络库
## OkHttp
### 主要构成
* OkHttpClient：上层接口，基于构造者模式实现，建议实现为全局单例（充分利用内部的连接池和线程池）
* Request/Response：请求和响应的封装类，基于构造者模式实现
* RealCall：请求的封装，提供同步和异步执行的方法
* Interceptor：拦截器，将每一次网络请求过程拆分为不同步骤，每个步骤对应一个具体的拦截器类；通过组合下一个拦截器实现责任链模式，proceed方法会生成下一个RealInterceptorChain并调用其intercept方法，intercept方法内部会调用下一个RealInterceptorChain的proceed方法，依次往复完成整个链式调用处理
* RealInterceptorChain：拦截器链，基于拦截器模式实现每一次网络请求的过程
* ConnectionPool：连接池，用于复用已创建的socket连接

### 拦截处理过程
* 拦截器链中拦截器及其顺序：

* 各个拦截器的作用

### 异步请求调度
* 主要实现类

* 请求复用


## Retrofit