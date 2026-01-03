# Java语言
## Java泛型
* 泛型的本质：javac编译器的语法糖，在编译期间擦除泛型信息；
* 泛型的作用：实现更通用的类
* 泛型的实现方式：类型擦除和类型膨胀
* Java泛型的实现原理：在编译期间擦除泛型信息，在必要的地方加入类型强转以保证类型安全，在必要的时候加入桥接以保留子类的多态性；
* 参考资料：
[Java泛型](https://www.jianshu.com/p/9da8ad003f37)

## Java反射
* 底层实现原理
每个类在被加载到虚拟机之后都会生成一个Class类型的对象，而Class对象中保存了这个类的所有信息；运行时可以通过该对象来访问类型信息，
* 优点和缺点
* 实践案例

[Java反射实践](https://github.com/HuberHan/TechnicalKnowledgeSystem/wiki/Java%E5%8F%8D%E5%B0%84%E5%AE%9E%E8%B7%B5)
[理解Java反射机制](https://gityuan.com/2015/07/18/java-reflection/)

## Java方法调用（重载与重写）
* 本质：找到方法的入口地址，因为重写会导致多态性，所以虚拟机通过虚方法表在运行时确定最终的方法入口地址；
* 重载与多态性无关，重写与多态性有关：重载是方法名相同，但是方法签名不同；重写是方法名和方法签名均相同；
[方法调用的本质（含重载与重写区别）](https://www.jianshu.com/p/b5b919f24f82)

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