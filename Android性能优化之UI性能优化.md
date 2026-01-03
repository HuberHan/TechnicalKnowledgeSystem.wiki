## 明确优化目标
Android渲染机制要求应用每次生成一帧画面的耗时不能超过设备的屏幕刷新间隔，否则会给用户带来画面更新不流畅的感觉。因此，UI性能优化的目标就是将应用每一帧的刷新耗时降低到设备屏幕刷新间隔（一般是16ms）以内。

围绕这个目标，UI性能优化分三步进行：**识别（如何发现问题）->诊断（如何分析问题）->解决（如何解决问题）**。由于Android应用运行过程十分复杂，导致UI性能问题出现的原因也有很多，因此，有必要先对优化方向进行分类，这样可以针对不同的优化方向展开具体的优化工作。

## 优化方向拆解
优化方向一般分为横向优化和纵向优化，横向优化是围绕时间线对UI渲染流程进行分析优化，侧重于主线程任务的耗时优化，纵向优化是围绕应用运行过程中涉及的所有线程进行分析优化，侧重于某个时刻系统**资源调度**和**使用效率**的优化。

横向优化一般包括**渲染消息调度优化**、UI**布局优化**、**过度绘制优化**、**过度刷新（invalidate、requestLayout）优化**等方面，纵向优化一般包括**线程池优化**、线程**调度优化**、**内存优化**、**IPC优化**、**锁优化**、以及**GC优化**等方面。

## 横向优化
![image](https://github.com/user-attachments/assets/55d4c32c-493d-4b4f-b263-977f77c997ea)

### 渲染流程优化
优化思路：通过分析每一帧的耗时分布来确定主要耗时阶段，然后使用TraceView对相关阶段进行进一步的耗时分析；

分析工具：设置 -> 开发者选项 -> GPU渲染工具 -> 显示条形图

优化方案：
1. 按需：资源按需加载，如布局使用ViewStub、实例创建使用懒加载模式；
2. 缓存：资源缓存复用，如View缓存、IO缓存、线程池；
3. 异步：非主线程任务异步执行；
4. 预加载：CPU资源闲时预加载；
5. 打散：严重耗时任务拆成多个子任务并分散到多帧执行；
6. 重排：非必要任务延后执行（利用Choreographer对主线程任务进行调度，一般利用COMMIT任务执行）；

### doFrame消息前置
优化思路：通过将doFrame消息对应的同步屏障提前至队头来加速绘制任务；
[Android性能优化之消息重排](https://github.com/HuberHan/TechnicalKnowledgeSystem/wiki/Android%E6%B5%81%E7%95%85%E5%BA%A6%E4%BC%98%E5%8C%96%E4%B9%8B%E6%B6%88%E6%81%AF%E9%87%8D%E6%8E%92%E7%AF%87)

### UI布局优化
优化思路：按需inflate、布局层级浅、按需绘制；
1. 减少布局层级、避免嵌套RelativeLayout、避免使用LinearLayout的weight属性、层级超过5层需考虑优化层级；

分析工具：Hierarchy Viewer（使用ViewServer来解决非root手机无法使用的问题）
1. 分析布局中的View层级情况以及每个View的测量、布局、绘制步骤的耗时程度；
2. 测量耗时严重可能是因为嵌套了RelativeLayout或者LinearLayout中使用weight属性；
3. 布局耗时严重可能是因为布局层级过深；
4. 绘制耗时严重可能和自定义View的onDraw逻辑有关或者过度绘制情况比较严重；

优化手段：
1. 使用merge标签减少布局嵌套层次，只能用于根布局；
2. 使用ViewStub标签对子布局进行按需加载，只能用于布局；
3. 使用include标签实现布局复用，对性能无影响，主要是减少重复的布局实现；

示例：
1. ListView通过复用ContentView以及使用ViewHolder避免重复的findViewById；

参考资料：https://www.jianshu.com/p/4f44a178c547

### 过度绘制优化
最理想的绘制情况是每个像素点在每一帧中只被绘制一次，如果每一帧中同一个像素点出现多次绘制，那么就出现了过度绘制的问题，过度绘制的严重程度与重绘次数成正比；

分析工具：设置 -> 开发者选项 -> 调试GPU过度绘制 -> 显示GPU过度绘制
![image](https://github.com/user-attachments/assets/0c6281bb-e603-46ac-9bee-b34ab9f39816)

常见的过度绘制问题：
1. 重复设置背景

> 考虑移除不同层级中的相同的背景；

> 考虑移除根布局DecorView的背景；

> 考虑将图片占位背景设置为透明背景

2. 绘制区域过大

> 自定义View的onDraw方法中使用Canvas的clipXXX方法对绘制区域进行限制；

参考资料：https://blog.csdn.net/lmj623565791/article/details/45556391/

### 过度刷新优化

常见的过度刷新问题比如requestLayout频次过多；

思路：
首先，限定特定场景（如点击进入直播间2秒内、滑动进入直播间2秒内、直播间停留5s内）分析线上的requestLayout是由哪些API触发的，各个API调用次数的分布情况；

接着，分析主要API的调用是否存在冗余（比如setLayoutParams是否重复设置相同的LayoutParams）；

最后，通过代理或者替换的方式将优化后的类的实例嵌入到调用链路中，从而减少不必要的requestLayout调用，降低性能开销；

### 动画刷新频率全局统一
思路：自定义AnimationFrameCallbackProvider来替换AnimationHandler的成员变量mProvider，从而实现对属性动画的刷新节奏进行统一管理；

## 纵向优化
除了主线程任务繁重直接导致的卡顿丢帧以外，还有其他的影响因素：比如内存不足引发频繁GC、磁盘资源紧张引发IO阻塞、线程上下文频繁切换、锁等待等；

### UI线程优先级自适应调整
高优执行的任务（比如播放器起播）所在的线程优先级在执行任务期间可以提升优先级，甚至高于UI线程的优先级，执行完毕之后需要降低线程的优先级，避免影响UI线程的执行；

UI线程的优先级如果有需要也可以提升优先级，比如为了提升滑动阶段的流畅度，那么可以在滑动开始时将UI线程优先级提升，在滑动结束之后再回归原有的优先级；

```
object ThreadPriorityUtil {
    @UiThread
    fun exchangePriorityForUiAndPlayThread() {
        val originPriorityOfPlayThread = Process.getThreadPriority(TTLivePlayer2.currentPlayThread.threadId)
        Process.setThreadPriority(TTLivePlayer2.currentPlayThread.threadId, Process.getThreadPriority(Process.myTid()))
        Process.setThreadPriority(originPriorityOfPlayThread)
    }
}
```

相关资料：
1. [Android的离奇陷阱 — 设置线程优先级导致的微信卡顿惨案](https://mp.weixin.qq.com/s?__biz=MzAwNDY1ODY2OQ==&mid=2649287770&idx=1&sn=998eb13dd12ccee5484825e9afb29d7c&chksm=8334c8d8b44341ce0da819bbf3f6a9eb2baca4fc791cdb0cae51f9e58a65a46dbdbe83601192&cur_album_id=1884394569690103815&scene=189#wechat_redirect)
2. [理解Android线程创建流程](https://gityuan.com/2016/09/24/android-thread/)

### 线程调度优化
分析卡顿发生时的CPU使用率（CPU使用率：在足够短的时间间隔内采集两次CPU的使用信息，分别计算这个时间间隔内的CPU使用时长和CPU空闲时长，得出CPU使用率）

CPU使用率低于60%说明系统不繁忙，如果一直高于60%说明系统繁忙，此时需要分析应用进程和系统进程各自使用CPU的情况；

分析锁等待的耗时，优化锁耗时，通过减少调用（缓存调用结果）、绕过调用、读写锁、无锁等手段减少等锁耗时；

### 核心高负载任务提频
[Android平台下的CPU利用率优化](https://juejin.cn/post/7243240618788388922)
[将线程&进程运行在期望的CPU核心上](https://juejin.cn/post/7258251967956598839)

## 监控分析
### 方案一：自定义Logger+字符串匹配
通过自定义Logger并设置给主线程的Looper，用于在每次处理消息前后记录时间戳来统计消息执行耗时，通过抛一个延迟消息来打印卡顿发生时的主线程堆栈以及系统当时的一些硬件信息，如CPU、IO等；
> Android 10开始支持设置自定义Observer监控Message执行耗时，见[Android 10开始支持的另一种消息耗时监控](https://juejin.cn/post/7139741012456374279)

* 优点：实现简单
* 缺点：字符串拼接耗时，监控粒度是每个message的执行耗时，对于每个消息执行耗时都未超出阈值，但是连续多个消息的耗时之和超出阈值的情况，这种方案无法检测出来，但是这种情况下用户依然会感觉到卡顿；

针对上面这种情况，需要结合VSYNC信号来限定监控的消息，即在连续两次VSYNC信号的处理时间段内将主线程处理的消息进行监控，才能将排查范围缩小到具体的message上，其实这个思路对应的就是方案二。

方案二：基于Android渲染机制，利用Choreographer的postFrameCallback方法来不停地申请VSYNC信号，并在每次申请之后抛出延迟消息，如果延迟消息执行时VSYNC信号还未到达，则说明出现卡顿/丢帧的情况，将当前的主线程堆栈进行打印；

这种方案需要不断的申请VSYNC信号，这个动作本身会带来一定的开销，可以考虑借助业务已有的刷新逻辑插入检测任务；此外，由于耗时操作可能在打印堆栈之前已经执行完了，这种情况下，根据堆栈无法定位真正的耗时点；针对这种情况，可以考虑提高采集堆栈的频率，在固定时间段内多次采集堆栈，当固定时间到达之后如果消息还未处理完，则将多次采集的堆栈信息进行保存上传，用于卡顿现场高度还原；

方案三：通过向主线程的消息队列中插入一个消息，消息执行的逻辑是接管原有的loop方法，并在分发处理消息前后增加耗时监控逻辑；用于线下分析使用；
1. 缺点：无法检测到连续多个消息累计耗时导致卡顿的情况

方案四：在方案三的基础之上，对特定消息（比如相邻的同步屏障之间的多个消息）的执行耗时进行监控，来实现个性化的监控需求；

方案五：通过修改字节码替换所有自定义的Handler的父类，在发送消息和分发消息的方法中进行消息匹配来监控所有消息的耗时以及对应的调用堆栈，用于线上监控和问题分析；

## 参考资料
* [深入探索Android卡顿优化（上）](https://jsonchao.github.io/2020/01/26/%E6%B7%B1%E5%85%A5%E6%8E%A2%E7%B4%A2Android%E5%8D%A1%E9%A1%BF%E4%BC%98%E5%8C%96%EF%BC%88%E4%B8%8A%EF%BC%89/)
* [深入探索Android卡顿优化（下）](https://jsonchao.github.io/2020/02/05/%E6%B7%B1%E5%85%A5%E6%8E%A2%E7%B4%A2Android%E5%8D%A1%E9%A1%BF%E4%BC%98%E5%8C%96%EF%BC%88%E4%B8%8B%EF%BC%89/)
* 




