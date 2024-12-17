# 网络库
## OkHttp
### 核心类
* OkHttpClient
* Request
* Response
* RealCall
* RealInterceptorChain：拦截器链，通过组合下一个拦截器实现责任链模式，proceed方法会生成下一个RealInterceptorChain并调用其intercept方法，intercept方法内部会调用下一个RealInterceptorChain的proceed方法，依次往复完成整个链式调用处理；
* ConnectionPool：连接池，复用socket连接


## Retrofit