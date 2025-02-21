## 启动类型
* 冷启动：当前系统上没有应用的进程，需要先创建进程才能完成应用的启动；
* 热启动：当前系统上存在应用的进程，且Activity实例被切到后台状态的情况下的启动，比如通过按Home键将应用退到后台；
* 温启动：当前系统上存在应用的进程，且Activity实例被销毁的情况下的启动，比如通过按back键退出应用；
## 启动耗时统计
* 使用adb shell am start -W [PackageName]/[PackageName.MainActivity]可以将指定应用的启动耗时信息打印输出；
> 关注应用自身的启动耗时主要参考TotalTime的值；
> 关注应用的Activity启动耗时主要参考ThisTime的值；
> 关注系统启动应用的耗时主要参考WaitTime的值；
## 优化思路
* 异步（利用多线程并发提高CPU使用率）
* 预加载（利用空闲时间提前执行耗时任务）
* 按需加载（避免不必要的执行耗时）
* 关键Message顺序前置（避免关键生命周期回调Message被其他Message阻塞）
## 优化手段
* 启动任务框架
> 启动阶段任务分级执行：显示主界面之前必须执行的任务、显示主界面之后需要立即执行的任务、显示主界面之后可以延迟执行的任务；
> 依赖显示主界面时机的任务可通过getWindow().getDecorView().post进行处理；
* UI渲染耗时优化
> 异步inflate
> 过度绘制优化
> ViewStub按需绘制
* 解决长耗时任务抢占CPU资源导致主线程得不到调度执行
> 方案一：线程调度优化：android.os.Process.setThreadPriority(-10);
> 方案二：耗时任务打散
* 锁优化
> 调用结果缓存
> 绕过调用
> 读写锁
> 线程本地私有
> 无锁编程
* 使用工具分析启动路径上的耗时任务并评估延迟执行的可行性；
> TraceView或Method Trace以及Systrace

## 参考文章
* [App启动速度优化之耗时检测处理](https://www.jianshu.com/p/a0e242d57360)
* [启动优化-耗时与线程调度优化](https://juejin.cn/post/7011104026322288648)
* [应用启动优化手段之消息调度框架](https://juejin.cn/post/7217664665090080826)