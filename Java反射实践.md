## 反射API
* 获取当前类定义的所有public字段：xxxClazz.getFields()
* 获取当前类定义的所有字段：xxxClazz.getDeclaredField()
* 获取父类定义的所有public字段：xxxClazz.getSuperclass().getFields()
* 获取父类定义的所有字段：xxxClazz.getSuperclass().getDeclaredField()

## 实践案例
### 案例一：监控UI渲染任务调度
Android系统为每个应用进程提供了Choreographer来调度VSYNC信号以及UI渲染任务，一般来说，UI渲染任务都是在接收到系统进程发送的VSYNC信号之后被发送到主线程的消息队列中进行执行的。每个Choreographer实例中维护了一个FrameHandler类型的数据成员来完成这个UI渲染任务的调度，FrameHandler继承自Handler类，因此，本案例通过反射修改FrameHandler实例中的Callback类型的成员变量，这样就可以在分发处理消息的时候进行拦截。

`
final Callback mCallback;
`