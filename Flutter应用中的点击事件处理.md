整体流程如下：
1. 原生系统接收触摸事件（Android系统上的MotionEvent）；
2. Flutter引擎的原生层（Android系统上的FlutterView）将原生事件（Android系统上的MotionEvent）转换为Flutter统一的PointerEvent；
3. Flutter引擎将PointerEvent放入根isolate对应的事件队列，等待Flutter框架调度处理；
4. Flutter框架将PointerEvent沿着根RenderObject（RenderView，对应整个屏幕区域），自上而下地遍历RenderObject树；
5. 在深度遍历过程中，对遍历到的RenderObject执行hitTest方法以判断PointerEvent是否落在自身的区域内，是则将自身放入HitTestResult，不是则不放；
6. 遍历完RenderObject树之后，对HitTestResult中的RenderObject进行自下而上（即先子View后父View）尝试消费PointerEvent，类似向上冒泡的过程；

对比原生应用分析以下问题：
1. HitTestResult是如何确定的；
2. 手势处理是如何实现的；
3. 滑动冲突是如何解决的；