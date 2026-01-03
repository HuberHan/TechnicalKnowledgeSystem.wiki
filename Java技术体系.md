# Java语言
## Java泛型

## Java反射
[理解Java反射机制](https://gityuan.com/2015/07/18/java-reflection/)

## Java线程与线程池
[text](url)

### 线程池
* 优点（即为何使用线程池）
* Executors框架下的线程池（分类、特点以及不足）
* 自定义线程池的最佳实现（线程数量corePoolSize/maximumPoolSize、线程工厂、任务队列、饱和处理策略）
1. 根据任务类型（CPU密集型任务/IO密集型任务）确定线程的数量
2. 根据任务的提交频率选择任务队列（避免无界队列带来的OOM问题）
3. 定制线程池工厂（方便排查问题）
4. 扩展线程池的相关方法，监控任务执行的情况
* 参考资料
[Java线程池分析](https://gityuan.com/2016/01/16/thread-pool/)

# Java虚拟机
## 跨平台基石
### 跨语言交互
[Android JNI原理分析](https://gityuan.com/2016/05/28/android-jni/)

## 内存管理

## 线程管理

## 执行引擎

## 编译
### 条件编译
通过if语句和常量来实现代码的选择性编译，即if语句中的常量的值为false，对应的代码块将不会被编译到产物中；
[Java中的条件编译](https://gityuan.com/2015/07/26/java-condition-compile/)

# Java