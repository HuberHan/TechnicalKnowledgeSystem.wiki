
## 同步屏障消息前置优化
### 作用
* 通过将同步屏障在消息队列中的位置进行提前，避免绘制任务被其他同步消息阻塞，缓解丢帧问题的严重程度；

### 适用场景
* 冷启动首刷耗时优化；
* 视频或者直播首帧渲染提速；

### 代码实现
```
object LooperHookUtil {
    private var mainLooper: Looper = Looper.getMainLooper()
    private var messageQueueClazz: Class<*>? = null
    private var messagesField: Field? = null
    private var messageClazz: Class<*>? = null
    private var nextField: Field? = null
//    private var whenField: Field? = null
    private var queueOfMainLooper: MessageQueue? = null
    private var flagAsynchronous: Int = 0
    private var sFrameDisplayEventReceiver: Any? = null

    private val hasInited = AtomicBoolean(false)

    private val mainHandler = Handler(Looper.getMainLooper())

    fun init() {
        if (hasInited.compareAndSet(false, true)) {
            try {
                sFrameDisplayEventReceiver = DoubleReflector.readField(Choreographer.getInstance(), "mDisplayEventReceiver")
//                StackTraceUtils.printLogI("sFrameDisplayEventReceiver=$sFrameDisplayEventReceiver on ${Thread.currentThread().name}")
                queueOfMainLooper = DoubleReflector.readField(mainLooper, "mQueue") as MessageQueue?
                messageQueueClazz = DoubleReflector.getClass("android.os.MessageQueue")
                messagesField = messageQueueClazz?.getDeclaredField("mMessages")
                messagesField?.isAccessible = true
                messageClazz = DoubleReflector.getClass("android.os.Message")
                nextField = messageClazz?.getDeclaredField("next")
                nextField?.isAccessible = true
//                whenField = messageClazz?.getDeclaredField("when")
//                whenField?.isAccessible = true

                DoubleReflector.getField(messageClazz, "FLAG_ASYNCHRONOUS")?.let {
                    it.isAccessible = true
                    flagAsynchronous = it.get(null) as Int
                }
            } catch (e: Throwable) {
//                StackTraceUtils.printLogE(e.message)
//                StackTraceUtils.printStackTrace(e.stackTrace)
            }
        }
    }

    fun syncToMoveSyncBarrierToHead() {
        if (!hasInited.get()) {
            init()
        }

        queueOfMainLooper?.let {
            synchronized(it) {
                moveSyncBarrierToHead(false)
            }
        }
    }

    private fun moveSyncBarrierToHead(isDebug: Boolean = false) {
        try {
            var canMove = false
            var syncBarrier: Message? = null

            var preMessage: Message? = null
            val messages = messagesField?.get(queueOfMainLooper) as Message?
            messages?.let {
                if (isDebug) {
//                    StackTraceUtils.printLogI(">>>>>>>>>>>>>>>>>>>>>>>>>>>>> begin to print all messages before move <<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
                    syncToTraverseMessageQueue()
                }
                var message: Message? = it
                while (message != null) {
                    val target = DoubleReflector.readField(message, "target")
                    if (target == null) {
                        syncBarrier = message
                    } else {
                        val flags = DoubleReflector.readField(message, "flags") as Int?
                        var isAsynchronous = false
                        flags?.let {
                            isAsynchronous = flags and flagAsynchronous != 0
                        }
                        if (isAsynchronous) {
                            val callback = DoubleReflector.readField(message, "callback")
                            if (callback == sFrameDisplayEventReceiver) {
                                canMove = true
                            }
                        }
                    }
                    if (canMove && syncBarrier != null) {
                        break
                    }
                    preMessage = message
                    message = nextField?.get(message) as Message?
                }
            }
            syncBarrier?.let {
                if (canMove) {
                    queueOfMainLooper?.let { messageQueue ->
                        synchronized(messageQueue) {
                            if (syncBarrier != messages) {
                                val next = nextField?.get(syncBarrier) as Message?
                                nextField?.set(preMessage, next)
                                nextField?.set(syncBarrier, messages)
                                messagesField?.set(queueOfMainLooper, syncBarrier)
//                                whenField?.set(syncBarrier, -1)
                                // trigger the looper of the main thread
                                mainHandler.sendEmptyMessageAtTime(-1, -1)
                            }
                        }
                    }
                    if (isDebug) {
//                        StackTraceUtils.printLogI(">>>>>>>>>>>>>>>>>>>>>>>>>>>>> begin to print all messages after move <<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
                        syncToTraverseMessageQueue()
                    }
                }
            }
        } catch (e: Throwable) {
            // ignore
        }
    }

    private fun syncToTraverseMessageQueue(moveToHead: Boolean = false) {
        queueOfMainLooper?.let {
            synchronized(it) {
                traverseMessageQueue(moveToHead)
            }
        }
    }

    private fun traverseMessageQueue(moveToHead: Boolean = false) {
        if (!hasInited.get()) {
            init()
        }
        try {
            var canMove = false
            var preMessage: Message? = null
            var syncBarrier: Message? = null
            val messages = messagesField?.get(queueOfMainLooper) as Message?
            messages?.let {
//                StackTraceUtils.printLogI(">>>>>>>>>>>>>>>>>>>>>>>>>>>>> begin to print all messages <<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
                var message: Message? = it
                while (message != null) {
                    val target = DoubleReflector.readField(message, "target")
                    val callback = DoubleReflector.readField(message, "callback")
                    val enqueueTimeMillis = DoubleReflector.readField(message, "when")
                    val arg1 = DoubleReflector.readField(message, "arg1")
                    val flags = DoubleReflector.readField(message, "flags") as Int?
                    var isAsynchronous = false
                    flags?.let {
                        isAsynchronous = flags and flagAsynchronous != 0
                    }
                    if (target == null) {
//                        StackTraceUtils.printLogE("this is a sync barrier and callback=$callback arg1=$arg1 when=$enqueueTimeMillis")
                        syncBarrier = message
                        if (moveToHead) {
                            break
                        }
                    } else if (isAsynchronous) {
                        if (sFrameDisplayEventReceiver == callback) {
                            canMove = true
//                            StackTraceUtils.printLogW("this is a asynchronous msg for doFrame and callback=$callback arg1=$arg1 when=$enqueueTimeMillis")
                        } else {
//                            StackTraceUtils.printLogW("this is a asynchronous msg and callback=$callback arg1=$arg1 when=$enqueueTimeMillis")
                        }
                    } else {
//                        StackTraceUtils.printLog("target=$target callback=$callback when=$enqueueTimeMillis")
                    }
                    preMessage = message
                    message = nextField?.get(message) as Message?
                }
//                StackTraceUtils.printLogI(">>>>>>>>>>>>>>>>>>>>>>>>>>>>> end to print all messages <<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
            }
            syncBarrier?.let {
                if (moveToHead && canMove) {
                    if (syncBarrier != messages) {
//                        StackTraceUtils.printLogI("move the sync barrier to the head of message queue")
                        val next = nextField?.get(syncBarrier) as Message?
                        nextField?.set(preMessage, next)
                        nextField?.set(syncBarrier, messages)
                        messagesField?.set(queueOfMainLooper, syncBarrier)
                        traverseMessageQueue()
                    }
                }
            }

        } catch (e: Throwable) {
//            StackTraceUtils.printLogE(e.message)
//            StackTraceUtils.printStackTrace(e.stackTrace)
        }
    }
}
```

### 相关资料
* [应用启动优化手段之消息调度框架](https://juejin.cn/post/7217664665090080826)
* [Android应用启动全流程分析](https://www.jianshu.com/p/37370c1d17fc)