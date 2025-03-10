## 卡顿的定义
* 卡顿是指在应该**_连续_**更新屏幕显示内容的场景（动画的连续播放或手指滑动列表的过程）下出现**连续两帧或者两帧以上**的画面没有发生变化的情况。
* 卡顿出现的原因分为两种：1.渲染流程耗时严重导致的卡顿；2.应用自身代码逻辑导致出现的卡顿（连续两帧或两帧以上的画面相同）

## 卡顿的分析工具
* Systrace：从整个系统的角度来分析卡顿的原因；
* MethodTrace：从进程的角度来进一步分析具体的调用栈；
* 

## 卡顿的分析思路
* 关键Log
主线程消息处理耗时日志：TAG为"Looper"的"Slow delivery"开头的Log以及"Slow dispatch"开头的Log；
绘制消息等待耗时日志：TAG为"Choreographer"的"Skipped "开头的Log；
* CPU信息

* Systrace分析：
* TraceView分析：

## 卡顿的常见原因
### 应用层面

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







[SharedPreference耗时优化](https://juejin.cn/post/7054766647026352158)