# Activity的启动模式有几种？分别有什么特点？
* standard：每次启动都会创建一个新的Activity实例
* singleTop：Activity栈顶复用，如果栈顶已经存在对应的Activity实例，则不会再次创建
* singleTask：Activity栈内单例，如果栈内已经存在对应的Activity实例，则直接将其上方的Activity实例依次弹出，使其位于栈顶
* singleInstance：全局单例，单独创建一个Activity栈用于管理创建的Activity实例

# Activity的生命周期有哪些回调？每个回调代表什么？
* 生命周期回调：onCreate/onStart/onResume/onPause/onStop/onDestroy/onRestart/onNewIntent；
* onCreate/onDestroy：表示Activity实例已经创建或即将销毁；
* onStart/onStop：表示Activity实例是否处于前台，onStart表示处于前台，onStop表示处于后台；
* onResume/onPause：表示Activity实例是否可见，onResume表示可见，onPause表示不可见；
* onNewIntent：只有当Activity的启动模式为singleTop时，重新启动位于栈顶的Activity实例时会调用其onNewIntent方法并传递新的intent；

# Service的分类以及应用场景？

# BroadcastReceiver的注册方式以及区别？

# SharedPreference的实现原理？是否支持跨进程？跨进程读写有什么问题？

# RecyclerView缓存机制？
[让你彻底掌握RecycleView的缓存机制](https://www.jianshu.com/p/3e9aa4bdaefd)


# Android消息机制
## 思维导图
1. 消息机制中的组成部分及其之间的关系
2. 消息机制中的线程阻塞和唤醒
3. 消息机制中的消息类型及其使用场景
4. 消息机制中的消息分发处理流程及其扩展点
5. 消息机制中的空闲任务处理
6. 消息机制在Android系统源码中的使用场景


## 消息机制的组成
* Looper：循环获取消息，无消息时阻塞当前线程
* MessageQueue：存储消息，插入和获取消息时通过synchronized关键字实现线程安全
* Message：信息载体，存储消息的处理者（Handler实例）、处理时间戳、消息类型等
* Handler：上层业务使用的接口，实现消息的发送和分发处理逻辑
* ThreadLocal：线程本地存储，将Looper、MessageQueue实现为线程私有（Choreographer也是线程私有的）

## 消息机制的底层实现
* 线程如何阻塞与唤醒
1. 通过JNI来桥接Java层与native层，在native层通过epoll+eventFd实现线程的阻塞与唤醒；Java层通过JNI调用到native层，完成线程的超时阻塞和唤醒；
2. Java层的消息队列通常用于业务消息的存储，native层的消息队列通常用于系统消息的存储；

* 消息如何存储和获取
1. MessageQueue内部基于单向链表实现，消息的插入顺序与消息的执行时间戳有关，按执行时间戳升序排序；
2. MessageQueue内部维护了消息的插入逻辑，消息的插入可能会唤醒线程；
3. MessageQueue内部维护了消息的获取逻辑，包括无同步屏障时的消息获取（同步消息）和有同步屏障时的消息获取（异步消息），消息的获取可能会阻塞线程，获取到的消息的执行时间戳一定是小于等于当前时间戳的；

* 同步屏障与异步消息
1. 同步屏障是没有target的消息，同步屏障的插入不会唤醒线程，同步屏障的移除可能会唤醒线程；
2. 同步屏障之后的异步消息优先于同步消息得到处理，异步消息处理之后需要及时移除同步屏障，否则会导致同步消息一直无法处理；
3. 同步屏障与异步消息在Android UI渲染机制中有所使用，目的是为了当VSYNC信号到达之后快速处理UI绘制任务的异步消息；

* 空闲任务处理机制
1. 空闲任务是利用消息队列中无消息可处理的时间来执行一些任务，一般用于启动优化；
2. 空闲任务的处理只会在每一次next方法调用的首次循环中才可能执行，这样实现的原因是为了避免循环处理空闲任务导致消息队列中的消息一直无法被处理；

### 消息的发送
* 普通消息的发送
正常情况下，业务开发使用的基本都是同步消息，结合业务或优化的目标可以选择将同步消息插入消息队列的不同位置（实现延迟执行消息或立即执行消息）
* 同步屏障的发送
1. 正常情况下，同步屏障用于Android渲染机制中调度和分发处理VSYNC信号，用于保证位于同步屏障之后的异步消息优先于同步消息被处理（即使异步消息在同步消息之后）
2. 相比普通消息，同步屏障消息的target字段为null，而普通消息的target字段存储了发送消息的Handler实例；
头脑风暴：
1. 同步屏障插入队列是否会唤醒线程？
不会唤醒
2. 同步屏障插入消息队列后，是否存在同步消息位于其前面影响后续VSYNC信号的及时处理？如果存在这种情况，如何解决？能否通过在消息队列头部补插异步消息来解决这个问题？
存在，可以在队列头部插入同步屏障来解决该问题，但是需要在处理完异步消息之后将系统插入的同步屏障消息移除；
> 同步屏障的移除
当异步消息得到处理之后一般会移除同步屏障，移除同步屏障之后，如果同步屏障之后没有消息或者存在超时消息会唤醒线程；
> 异步消息的发送
通常情况下，业务开发不会发送异步消息，除非通过反射的方式实现，尽量避免这种情况出现，毕竟异步消息优先用于UI渲染工作；

### 消息的分发处理
* Looper创建之后并调用loop方法进入获取消息的死循环（循环调用MessageQueue#next方法），当获取到可执行的消息时将会通过消息的target字段对消息进行分发处理；
* Handler的dispatchMessage方法实现了消息的处理，处理逻辑为：callback > mCallback#handleMessage > Handler#handleMessage；
* Handler的mCallback一般用于插件化，将插件组件替换为目标组件后，执行Handler#handleMessage；

### 空闲任务处理
* 空闲任务的处理时机
每次next方法调用之后没有获取到可执行的消息时，尝试处理空闲任务，处理完之后，直至下次调用next方法后才可能会再次处理；
* 是否会导致消息队列中的消息一直得不到处理？
不会，每次循环获取消息时只会处理一次空闲任务，处理之后直到某个消息被处理之后，才可能再次处理空闲任务；
* 空闲任务是否可能一直得不到执行？
可能，当消息队列的队首消息是同步屏障时，将无法处理空闲任务，如果在每次绘制过程中，都触发新的绘制流程，将会导致消息队列的队首消息一直是同步屏障，最终导致无法执行空闲任务；

# Android View绘制原理
## View的绘制时机
1. 启动Activity后的首次绘制
首先，通过反射创建Activity实例，接着调用`Activity#attach`方法来创建PhoneWindow，并将Activity实例设置为PhoneWindow的各种callback来进行关联；
接着，依次调用Activity的onCreate和onStart方法，而一般情况下，Activity的onCreate中会调用`Activity#setContentView`方法设置根布局，此时会创建DecorView；
然后，调用Activity的onResume方法，之后会调用`WindowManager#addView`方法为其创建ViewRootImpl实例，并将DecorView与ViewRootImpl进行关联存储；
然后，调用`ViewRootImpl#setView`方法，随之调用的是requestLayout方法，在该方法中会向主线程的消息队列中插入同步屏障，并向Choreographer实例中提交一个绘制任务，并请求VSYNC信号；
最后，当VSYNC信号到达时，调用`ViewRootImpl#performTraversals`开始测量、布局以及绘制，最终将新的一帧数据提交到SurfaceFlinger进程进行合成渲染；

2. 调用View的API触发绘制
刷新UI之后最终都会调用View的invalidate方法或者requestLayout方法：
* View#invalidate会依次调用其父View的方法，直到调用到ViewRootImpl的invalidate方法，而ViewRootImpl内部会向Choreographer提交Animation类型的任务并监听VSYNC信号；
* View#requestLayout会依次调用其父View的方法，直到调用到ViewRootImpl的requestLayout方法，而ViewRootImpl内部会向Choreographer提交Traversal类型的任务并监听VSYNC信号；
* View#invalidate不会向消息队列中插入同步屏障，因此不会影响空闲任务的处理；View#requestLayout会向消息队列中插入同步屏障；

## View的绘制流程
1. 测量过程：通过performMeasure自上而下的分发测量过程，然后自下而上地依次确认子View、父View的测量宽高；
* 测量规格MeasureSpec
MeasureSpec分为根View即DecorView的MeasureSpec和其他View的MeasureSpec，这两种MeasureSpec的生成逻辑不同；
> DecorView的MeasureSpec：由窗口的宽高和自身的布局决定，MATCH_PARENT和具体值对应EXACTLY，WARP_CONTENT对应AT_MOST;
> 其他View的MeasureSpec：由父View的MeasureSpec和自身的布局一同决定；MATCH_PARENT对应sepcMode、WARP_CONTENT对应AT_MOST，具体值对应EXACTLY；

* padding与margin
自定义View时需要处理padding属性，margin属性是父View生成MeasureSpec时考虑的；

* wrap_content
自定义View时需要处理wrap_content模式，即在onMeasure方法中根据业务逻辑自行确定对应的大小；

2. 布局过程：通过performLayout自上而下地分发布局过程，然后自上而下地根据测量宽高确定父View、子View自身的上下左右四个坐标；

3. 绘制过程：通过performDraw自上而下地分发绘制过程，

# Android 动画实现原理
## View动画实现原理
[View动画主流程分析](https://github.com/xfhy/Android-Notes/blob/master/Blogs/Android/%E7%B3%BB%E7%BB%9F%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90/View%E5%8A%A8%E7%94%BB%E4%B8%BB%E6%B5%81%E7%A8%8B%E5%85%A8%E8%A7%A3%E6%9E%90.md)
整体流程如下图所示：

* View动画的主要实现类：View、ViewRootImpl以及Choreographer；
* View动画通过调用invalidate方法自底向上调用父View的onDescendantInvalidated方法，直至DecorView的父View即ViewRootImpl，调用其invalidate方法，最终调用scheduleTraversals插入同步屏障后再提交一个Traversal类型的任务，最后请求监听VSYNC信号；
* View动画的更新逻辑是在绘制步骤中的，不会导致重新测量、布局，而Traversal类型任务的提交会向消息队列中插入同步屏障，这是和属性动画不同的地方；
* View动画只是处理了View的内容，不会改变View的属性，因此View动画不会影响View的点击响应位置；
* Animation#setFillAfter方法用于设置是否在动画结束之后保持动画，保持动画会在动画结束之后，View的内容依然保持在最后动画的位置，否则将会回到动画前的样子；主要是在动画结束时根据这个标志位进行判断，是否需要清空动画相关的信息并重新绘制一次；

## 属性动画实现原理
[属性动画实现原理解析](https://www.cnblogs.com/dasusu/p/8595422.html)：
整体流程如下图所示：

* 属性动画的主要实现类：ValueAnimator、AnimationHandler、MyFrameCallbackProvider以及Choreographer；
* AnimationHandler是全局单例的，用于管理所有属性动画的回调，并在VSYNC信号到达之后回调各个动画实现的回调；
* MyFrameCallbackProvider作为AnimationHandler的成员变量也是全局单例的，内部持有Choreographer实例，用于提交动画类型的任务并请求监听VSYNC信号；
* Choreographer负责提交动画类型的任务并请求监听VSYNC信号，注意：和View动画不同，提交动画类型的任务不会向消息队列中插入同步屏障，因此不会导致消息队列中的空闲任务得不到执行；


# Android 触摸事件分发机制


# 应用启动流程
[Android应用启动全流程解析](https://www.jianshu.com/p/37370c1d17fc)
## 屏幕触摸事件处理流程
* SystemServer进程的InputReader和InputDispatcher两个native线程负责读取和分发屏幕触摸事件，通过Launcher进程与SystemServer进程之间的Socket通信完成触摸事件的分发；
* Launcher进程收到触摸事件之后在View树上分发处理，最终识别为点击事件，并通过Binder调用到SystemServer进程的AMS对目标应用的Activity进行启动；

## Activity启动流程
* SystemServer进程首先通过AMS判断当前resume的Activity是不是目标应用进程，不是的话，通过Binder调用到Launcher进程对Activity进行pause；
* Launcher进程完成Activity的pause之后，通过Binder调用到SystemServer进程继续启动目标应用的Activity；
* SystemServer进程判断目标应用的进程还未创建后，通过Socket通信请求Zygote进程fork创建目标应用的进程；
 
## 应用进程创建和启动
* Zygote进程通过fork的方式创建目标应用的进程之后，完成以下工作：
> 关闭Socket地址
> 设置Java异常处理器
> JNI调用到native层创建Binder线程池
> 反射执行ActivityThread#main方法

## 主线程消息循环启动
* 创建主线程的Looper实例，创建ActivityThread实例，并调用其attach方法，之后调用Looper#loop方法开启主线程的消息循环；
* ActivityThread#attach方法通过Binder调用到SystemServer进程将应用进程的IApplicationThread进行保存，用于后续与应用进程之间的Binder通信；

## Application以及Activity组件创建
* SystemServer进程通过IApplicationThread发起Binder通信，应用进程开始创建Application实例，并调用其onCreate方法；
* SystemServer进程继续启动目标应用进程的Activity组件，通过IApplicationThread调用到目标应用进程，进行Activity实例的反射创建，并调用其attach方法；
* Activity#attach方法会创建PhoneWindow实例，并为其创建WindowManager实例；
* 接着调用Activity的onCreate方法和onStart方法，onCreate方法一般会调用setContentView来创建根视图DecorView，并填充根布局；
* 然后调用了Activity的onResume方法，onResume方法之后会通过WindowManager#addView来为View和Window进行关联，其中会创建ViewRootImpl实例；
* 最后调用ViewRootImpl的setView方法，setView方法会调用到Choreographer实例的requestLayout方法，向消息队列中插入同步屏障，提交绘制任务并请求监听VSYNC信号；

## UI绘制流程
* 测量
* 申请Surface
* 布局
* 绘制

## 软件/硬件渲染
* 软件渲染：CPU绘制、全量绘制
* 硬件渲染：GPU绘制、ThreadedRender、RenderNode、按需绘制


## SurfaceFlinger进程合成送显

# Android应用启动优化
[常见的启动优化思路](https://mp.weixin.qq.com/s/wQCfsofy10PUUC_D3F8ZJA)












