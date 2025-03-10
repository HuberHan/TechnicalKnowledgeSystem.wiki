## 卡顿的定义
* 卡顿是指在应该**连续**更新屏幕显示内容的场景（动画的连续播放或手指滑动列表的过程）下出现**连续两帧或者两帧以上**的画面没有发生变化的情况。
* 卡顿出现的原因分为两种：

> 1.渲染流程整体耗时超过一帧时间导致的卡顿；

> 2.应用自身代码逻辑导致的卡顿，也就是确实发生连续两次的绘制渲染，但是两次刷新的屏幕内容是一致的；

## 卡顿的分析工具
* Systrace：从整个系统的角度来分析卡顿的原因；
* MethodTrace：从进程的角度来进一步分析具体的调用栈；
* 

## 卡顿的分析思路
* 过滤关键Log确定是否是因为App侧发生超时导致出现卡顿；

> 1.主线程消息处理耗时日志：TAG为"Looper"的"Slow delivery"开头的Log以及"Slow dispatch"开头的Log；

> 2.绘制消息等待耗时日志：TAG为"Choreographer"的"Skipped "开头的Log；

* dump并分析CPU信息确定是否是CPU调度导致出现卡顿；

* Systrace分析具体耗时出现在哪一个环节，比如App主线程、Render线程还是SurfaceFlinger主线程；

* TraceView分析具体耗时的方法调用堆栈；

## 卡顿的常见原因
### 应用层面
* 主线程消息队列堵塞导致doFrame消息被delay执行；
* 主线程的doFrame消息中出现严重耗时导致卡顿，比如INPUT、ANIMATION、TRAVERSAL、Sync DrawFrame等任务执行耗时严重；
* 布局层级过深；
* 布局未按需加载；
* 过度绘制；
* 不必要的UI刷新；
* 线程使用不合理导致主线程执行非UI任务的耗时过长；

> [Android UI性能优化](https://github.com/HuberHan/TechnicalKnowledgeSystem/wiki/Android%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E4%B9%8BUI%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96)

> [Android流畅度优化之消息重排篇](https://github.com/HuberHan/TechnicalKnowledgeSystem/wiki/Android%E6%B5%81%E7%95%85%E5%BA%A6%E4%BC%98%E5%8C%96%E4%B9%8B%E6%B6%88%E6%81%AF%E9%87%8D%E6%8E%92%E7%AF%87)

> [Android 线程优化](https://github.com/HuberHan/TechnicalKnowledgeSystem/wiki/Android%E6%B5%81%E7%95%85%E5%BA%A6%E4%BC%98%E5%8C%96%E4%B9%8B%E7%BA%BF%E7%A8%8B%E4%BC%98%E5%8C%96)

### 系统层面
* CPU调度问题

> 重要任务跑在小核上导致耗时变长；

> 执行重要任务的线程优先级低；

> 绑定到单一核心上的重要任务需要等待其他正在执行的任务执行完；

* 资源抢占问题

> 进程过多导致CPU/IO/Memory等资源分配紧张；

> 低内存状态下HeapTask持续占用CPU资源；

* 系统锁耗时

> SystemServer内部多个核心模块存在锁，当App发起Binder调用，请求到SystemServer内部的某个存在锁的服务时会导致等锁；

* LMK频繁工作抢占CPU[低内存状态下的卡顿](https://www.androidperformance.com/2019/09/18/Android-Jank-Due-To-Low-Memory/)

> LMK会在系统可用内存较低的时候杀掉部分低优进程，如果被杀掉的进程是某个应用的子进程，那么可能会被主进程拉起，频繁的创建进程也会消耗CPU资源；

> LMK工作时通常系统可用内存很低，此时其他应用也会频繁触发GC，导致HeapTaskDaemon频繁占用CPU资源；

> 内存不足时主线程因为IO导致进入不可中断的sleep状态，此时如果处于应用启动、滑动列表等阶段，那么会出现卡顿的问题；

## 相关资料
* [SharedPreference耗时优化](https://juejin.cn/post/7054766647026352158)