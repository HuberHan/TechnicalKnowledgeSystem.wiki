Choreographer是Android中用于UI渲染的核心类，在整个渲染显示系统中扮演承上启下的角色，承上主要是负责VSYNC信号到达App进程之后接收和处理各种更新消息或者回调，启下主要是负责请求SystemServer进程调度和接收VSYNC信号。一般来说，业务开发过程中不需要接触Choreographer，但是在一些性能优化的场景下，可能会利用Choreographer机制来实现一些优化的目的。

比如，想要将某个主线程任务提前至绘制之前完成，或者想要将某个主线程任务延迟至绘制之后完成，这个时候就需要借助Choreographer来实现对应的功能了。而Choreographer是系统类，并且是线程私有的，因此我们可以通过反射来调用Choreographer的方法，进而实现优化的目的。

```
object ChoreographerUtil {
    private var CALLBACK_COMMIT = 4
    private const val CALLBACK_INPUT = 0 // Choreographer.CALLBACK_INPUT

    private var mainChoreographer: Choreographer? = null
    private var postCallbackDelayedMethod: Method? = null
    private val commitCallback = Runnable {}

    private var hasInit = AtomicBoolean()

    fun init() {
        if (Thread.currentThread() != Looper.getMainLooper().thread) {
            return
        }
        if (hasInit.compareAndSet(false, true)) {
            postCallbackDelayedMethod = getMethodPostCallbackDelayed()

            mainChoreographer = Choreographer.getInstance()

            // 尝试反射调用，如果反射失败，说明CALLBACK_COMMIT的值不对，调整后再次重试，但是随着Android版本升级需要确认CALLBACK_COMMIT的取值范围是否有调整
            while (CALLBACK_COMMIT >= 0) {
                try {
                    postCallbackDelayedMethod!!.invoke(
                        mainChoreographer,
                        CALLBACK_COMMIT,
                        commitCallback,
                        null,
                        0
                    )
                    break
                } catch (e: Exception) {
                    if (CALLBACK_COMMIT == 0) {
                        postCallbackDelayedMethod = null
                    }
                    CALLBACK_COMMIT--
                }
            }
        }
    }

    fun postOnCommit(runnable: Runnable): Boolean {
        if (!hasInit.get() || postCallbackDelayedMethod == null) {
            return false
        }

        var result = false
        try {
            postCallbackDelayedMethod!!.invoke(
                mainChoreographer,
                CALLBACK_COMMIT,
                runnable,
                null,
                0
            )
            result = true
        } catch (e: Throwable) {
            StackTraceUtils.printStackTrace("postOnCommit occurs exception: " + e.message)
        }
        return result
    }

    /**
     * Posts a callback to run on the next frame
     */
    fun postOnCommitToNextFrame(runnable: Runnable): Boolean {
        if (!hasInit.get() || postCallbackDelayedMethod == null) {
            return false
        }
        var result = false
        try {
            val runnableForInput = Runnable {
                postCallbackDelayedMethod?.invoke(mainChoreographer, CALLBACK_COMMIT, runnable, null, 0)
            }

            postCallbackDelayedMethod?.let {
                it.invoke(mainChoreographer, CALLBACK_INPUT, runnableForInput, null, 0)
                result = true
            }
        } catch (t: Throwable) {
            StackTraceUtils.printStackTrace("postOnCommitToNextFrame occurs exception: " + t.message)
        }
        return result
    }


    @SuppressLint("SoonBlockedPrivateApi")
    private fun getMethodPostCallbackDelayed(): Method? {
        return try {
            val clazz = Class.forName("android.view.Choreographer")
            val method: Method? = clazz.getDeclaredMethod(
                "postCallbackDelayed",
                Int::class.javaPrimitiveType,
                Runnable::class.java,
                Any::class.java,
                Long::class.javaPrimitiveType
            )
            method?.isAccessible = true
            method
        } catch (e: Throwable) {
            null
        }
    }
}
```



### 应用启动/首帧优化
[应用启动优化手段之消息调度框架](https://juejin.cn/post/7217664665090080826)
