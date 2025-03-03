## 反射API
* 获取当前类定义的所有public字段：xxxClazz.getFields()
* 获取当前类定义的所有字段：xxxClazz.getDeclaredField()
* 获取父类定义的所有public字段：xxxClazz.getSuperclass().getFields()
* 获取父类定义的所有字段：xxxClazz.getSuperclass().getDeclaredField()

## 反射原理
[Java反射机制](https://juejin.cn/post/6889833658669072397)

## 反射工具类
> 兼容解决Android Q版本开始的限制
```
public class ReflectorUtil {
    private static final String TAG = "DoubleReflector";

    private static Method mGetDeclaredFieldMethod;
    private static Method mGetDeclaredMethod;
    private static Method mGetDeclaredConstructorMethod;
    private static Method mForNameMethod;

    static {
        try {
            mGetDeclaredFieldMethod = Class.class.getDeclaredMethod("getDeclaredField", String.class);
            mGetDeclaredMethod = Class.class.getDeclaredMethod("getDeclaredMethod", String.class, Class[].class);
            mGetDeclaredConstructorMethod = Class.class.getDeclaredMethod("getDeclaredConstructor", Class[].class);
            mForNameMethod = Class.class.getDeclaredMethod("forName", String.class);
        } catch (Throwable e) {
            StackTraceUtils.printLogE(e.getMessage());
            StackTraceUtils.printStackTrace(e.getStackTrace())
        }
    }

    /**
     * reflect to get the specified Field from the specified clazz by the param fieldName.
     */
    public static Field getField(Class<?> clazz, String fieldName) throws Exception {
        Field field = null;
        if (SDK_INT >= Build.VERSION_CODES.Q) {
            if (mGetDeclaredFieldMethod != null) {
                field = (Field) mGetDeclaredFieldMethod.invoke(clazz, fieldName);
            }
        }

        if (field == null) {
            field = clazz.getDeclaredField(fieldName);
        }
        return field;
    }

    /**
     * reflect to get the specified Method from the specified clazz by the param methodName.
     */
    public static Method getMethod(Class<?> clazz, String methodName, Class<?>... params) throws Exception {
        Method method = null;
        if (SDK_INT >= Build.VERSION_CODES.Q) {
            if (mGetDeclaredMethod != null) {
                method = (Method) mGetDeclaredMethod.invoke(clazz, methodName, params);
            }
        }

        if (method == null) {
            method = clazz.getDeclaredMethod(methodName, params);
        }
        return method;
    }

    /**
     * reflect to get the declared Constructor from the specified clazz.
     */
    public static Constructor getConstructor(Class<?> clazz, Class<?>... params) throws Exception {
        Constructor constructor = null;
        if (SDK_INT >= Build.VERSION_CODES.Q) {
            if (mGetDeclaredConstructorMethod != null) {
                constructor = (Constructor) mGetDeclaredConstructorMethod.invoke(clazz, (Object) params);
            }
        }

        if (constructor == null) {
            constructor = clazz.getDeclaredConstructor(params);
        }
        return constructor;
    }

    /**
     * reflect to get the specified Class by the param name.
     */
    public static Class<?> getClass(String name) throws Exception {
        Class<?> clazz = null;
        if (SDK_INT >= Build.VERSION_CODES.Q) {
            if (mForNameMethod != null) {
                clazz = (Class<?>) mForNameMethod.invoke(null, name);
            }
        }

        if (clazz == null) {
            clazz = Class.forName(name);
        }
        return clazz;
    }

    public static Object readField(Object target, String fieldName)  {
        try {
            Field field = getField(target.getClass(), fieldName);
            field.setAccessible(true);
            return field.get(target);
        } catch (Throwable e) {
            e.printStackTrace();
        }
        return null;
    }

}


public class UnsafeProxy {

    private static Class sUnsafeClass;
    private static Object sUnsafe;

    static {
        try {
            sUnsafeClass = Class.forName("sun.misc.Unsafe");
            sUnsafe = getUnsafe(sUnsafeClass);
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
    }

    public static Object getUnsafe(Class<?> clazz) {
        Method method = getMethod(clazz, "getUnsafe");
        return invokeStaticMethod(method);
    }


    public static long objectFieldOffset(Field field) {
        Method method = getMethod(sUnsafeClass, "objectFieldOffset", Field.class);
        Object obj = invokeMethod(method, sUnsafe, field);
        return obj == null ? 0 : (Long) obj;
    }


    public static long putObject(Object object, long offset, Object newValue) {
        Method method = getMethod(sUnsafeClass, "putObject", Object.class, long.class, Object.class);
        Object obj = invokeMethod(method, sUnsafe, object, offset, newValue);
        return obj == null ? 0 : (Long) obj;
    }

    public static Method getMethod(Class<?> clazz, String methodName, Class<?>... values) {
        Method method = null;
        try {
            if (values != null) {
                method = clazz.getDeclaredMethod(methodName, values);
            } else {
                method = clazz.getDeclaredMethod(methodName);
            }
        } catch (NoSuchMethodException e) {
            e.printStackTrace();
        }
        return method;
    }

    public static Object invokeStaticMethod(Method method, Object... values) {
        return invokeMethod(method, null, values);
    }

    public static Object invokeMethod(Method method, Object classValue, Object... values) {
        if (method != null) {
            try {
                return method.invoke(classValue, values);
            } catch (Exception e) {
                throw new RuntimeException(e);
            }
        }
        return null;
    }
}
```

## 反射实践案例
### doFrame消息拦截分发处理

```
public class DoFrameHooker {
    private static volatile boolean isInited = false;
    private static Handler sFrameHandler;
    private static Object sFrameDisplayEventReceiver = null;
    private static Printer mPrinter;
    private static long[] frameArray;

    private static final ProxyFrameHandler mProxyFrameHandler = new ProxyFrameHandler(Looper.getMainLooper());

    public static synchronized void init(Choreographer choreographer) {
        if (isInited) {
            return;
        }
        try {
            sFrameHandler = (Handler) DoubleReflector.readField(choreographer, "mHandler");
            if (sFrameHandler == null) {
                return;
            }

            sFrameDisplayEventReceiver = DoubleReflector.readField(choreographer, "mDisplayEventReceiver");
            // 慢函数使用
            mPrinter = (Printer) DoubleReflector.readField(Looper.getMainLooper(), "mLogging");
            // 使用UnSafe强行替换
            final long offset = UnsafeProxy.objectFieldOffset(DoubleReflector.getField(Choreographer.class, "mHandler"));
            UnsafeProxy.putObject(choreographer, offset, mProxyFrameHandler);

            Object frameInfo = DoubleReflector.readField(choreographer, "mFrameInfo");
            if (frameInfo != null) {
                if (Build.VERSION.SDK_INT >= 29) {
                    frameArray = (long[]) DoubleReflector.readField(frameInfo, "frameInfo");
                } else if (Build.VERSION.SDK_INT >= 23) {
                    frameArray = (long[]) DoubleReflector.readField(frameInfo, "mFrameInfo");
                }
                if (Build.VERSION.SDK_INT >= 23) {
                    if (frameArray == null) {
                        reporter.onError(new IllegalStateException("frameArray"));
                    }
                }
            }
            isInited = true;
        } catch (Throwable e) {
            
        }
    }


    /**
     * android.view.Choreographer$FrameHandler的代理类
     */
    private static class ProxyFrameHandler extends Handler {

        private String beginStr = "<";
        private String endStr = ">";

        public ProxyFrameHandler(Looper looper) {
            super(looper);
        }

        @Override
        public boolean sendMessageAtTime(final Message msg, long uptimeMillis) {
            // 如果消息的callback是FrameDisplayEventReceiver类型，那么该消息就是doFrame消息
            if (msg.getCallback() == sFrameDisplayEventReceiver) {
                if (dispatchDoframe(msg, uptimeMillis)) {
                    return true;
                }
                // 可以定制消息发送逻辑，比如不插入队列直接调用dispatchMessage处理，或者将消息插入队列的指定位置
            }
            return super.sendMessageAtTime(msg, uptimeMillis);

        }

        // 在分发处理消息之前可以拦截并通知相关的观察者或者业务方
        private boolean dispatchDoframe(Message msg, long uptimeMillis) {
            boolean dispatched = false;
            // ...
            return dispatched;
        }

    }
}
```

### 遍历打印主线程的MessageQueue
```
object LooperHookUtil {
    private var mainLooper: Looper = Looper.getMainLooper()
    private var messageQueueClazz: Class<*>? = null
    private var mMessagesField: Field? = null
    private var messageClazz: Class<*>? = null
    private var nextField: Field? = null
    private var mQueueOfMainLooper: MessageQueue? = null
    private var FLAG_ASYNCHRONOUS: Int = 0

    init {
        try {
            mQueueOfMainLooper = DoubleReflector.readField(mainLooper, "mQueue") as MessageQueue?
            messageQueueClazz = DoubleReflector.getClass("android.os.MessageQueue")
            mMessagesField = messageQueueClazz?.getDeclaredField("mMessages")
            mMessagesField?.isAccessible = true
            messageClazz = DoubleReflector.getClass("android.os.Message")
            nextField = messageClazz?.getDeclaredField("next")
            nextField?.isAccessible = true

            DoubleReflector.getField(messageClazz,"FLAG_ASYNCHRONOUS")?.let {
                it.isAccessible = true
                FLAG_ASYNCHRONOUS = it.get(null) as Int
            }
        } catch (e: Throwable) {
            StackTraceUtils.printLogE(e.message)
            StackTraceUtils.printStackTrace(e.stackTrace)
        }
    }


    fun traverseMessageQueue() {
        try {
            val mMessages = mMessagesField?.get(mQueueOfMainLooper) as Message?
            mMessages?.let {
                var message: Message? = it
                while (message != null) {
                    val target = DoubleReflector.readField(message, "target")
                    val callback = DoubleReflector.readField(message, "callback")
                    val enqueueTimeMillis = DoubleReflector.readField(message, "when")
                    val flags = DoubleReflector.readField(message, "flags") as Int?
                    var isAsynchronous = false
                    flags?.let {
                        isAsynchronous = flags and FLAG_ASYNCHRONOUS != 0
                    }
                    if (target == null) {
                        StackTraceUtils.printLogE("this is a sync barrie and callback=$callback when=$enqueueTimeMillis isAsynchronous=$isAsynchronous")
                    } else {
                        StackTraceUtils.printLog("target=$target callback=$callback when=$enqueueTimeMillis isAsynchronous=$isAsynchronous")
                    }
                    message = nextField?.get(message) as Message?
                }
            }
        } catch (e: Throwable) {
            StackTraceUtils.printLogE(e.message)
            StackTraceUtils.printStackTrace(e.stackTrace)
        }
    }

    @SuppressLint("SoonBlockedPrivateApi", "DiscouragedPrivateApi")
    fun hookCallbackForFrameHandler() {
        val clazzOfChoreographer = Class.forName("android.view.Choreographer")
        val choreographerOfMainThread = Choreographer.getInstance()
        val mHandlerField = clazzOfChoreographer.getDeclaredField("mHandler").also {
            it.isAccessible = true
        }

        val mHandlerOfMainChoreographer = mHandlerField.get(choreographerOfMainThread)
        val clazzOfHandler = mHandlerOfMainChoreographer.javaClass.superclass
        val mCallbackField = clazzOfHandler.getDeclaredField("mCallback").also {
            it.isAccessible = true
        }

        val msgDoFrameFiled = clazzOfChoreographer.getDeclaredField("MSG_DO_FRAME").also {
            it.isAccessible = true
        }
        val msgDoScheduleVsyncFiled = clazzOfChoreographer.getDeclaredField("MSG_DO_SCHEDULE_VSYNC").also {
            it.isAccessible = true
        }
        val msgDoScheduleCallbackFiled = clazzOfChoreographer.getDeclaredField("MSG_DO_SCHEDULE_CALLBACK").also {
            it.isAccessible = true
        }
        val msgDoFrame = msgDoFrameFiled.get(choreographerOfMainThread)
        val msgDoScheduleVsync = msgDoScheduleVsyncFiled.get(choreographerOfMainThread)
        val msgDoScheduleCallback = msgDoScheduleCallbackFiled.get(choreographerOfMainThread)
        mCallbackField.set(
            mHandlerOfMainChoreographer,
            object : android.os.Handler.Callback {
                override fun handleMessage(msg: Message): Boolean {
                    when (msg.what) {
                        msgDoFrame -> {
                            StackTraceUtils.printLogI("MSG_DO_FRAME object:${msg.obj} target:${msg.target}")
                        }

                        msgDoScheduleVsync -> {
                            StackTraceUtils.printLogI("MSG_DO_SCHEDULE_VSYNC target:${msg.target} ")
                        }

                        msgDoScheduleCallback -> {
                            StackTraceUtils.printLogI("MSG_DO_SCHEDULE_CALLBACK target:${msg.target} ")
                        }

                        else -> {
                            StackTraceUtils.printLogI("other")
                        }
                    }
                    return false
                }
            },
        )
    }

}
```
### 属性动画统一调度
属性动画是统一由AnimationHandler进行统一调度和更新的，内部主要通过类型为AnimationFrameCallbackProvider的成员变量mProvider向Choreographer提交任务，保证每一帧都能对注册过的属性动画进行更新。因此，如果想要对属性动画的更新频率进行管控，那么就需要对成员变量mProvider进行反射替换。但是AnimationFrameCallbackProvider是被添加上@hide的注解的接口，因此无法静态定义其子类，所以，直接反射替换是行不通的，这种情况下，可以通过JDK动态代理在运行期进行代理类的生成，再经过反射对成员变量mProvider进行替换。

[JDK动态代理实现原理](https://juejin.cn/post/6974018412158664734)


```
public class AnimationFrameCallbackProviderHookUtil {
    private static AtomicBoolean hasInited = new AtomicBoolean(false);
    private static Class animationHandlerClazz;
    private static Method getProviderMethod;
    private static Object animationHandler;

    public static void init() {
        if (Looper.getMainLooper().getThread() == Looper.myLooper().getThread()) {
            if (hasInited.compareAndSet(false, true)) {
                try {
                    animationHandlerClazz = DoubleReflector.getClass("android.animation.AnimationHandler");
                    Method getInstanceMethod = animationHandlerClazz.getDeclaredMethod("getInstance");
                    animationHandler = getInstanceMethod.invoke(null);

                    getProviderMethod = animationHandlerClazz.getDeclaredMethod("getProvider");
                    getProviderMethod.setAccessible(true);
                    Object originProvider = getProviderMethod.invoke(animationHandler);
                    if (originProvider == null) {
                        StackTraceUtils.printLogE("originProvider is null");
                    } else {
                        StackTraceUtils.printLog("originProvider is " + originProvider.getClass().getSimpleName());
                    }

                    if (originProvider != null) {
                        StackTraceUtils.printLogW(originProvider.getClass().getSimpleName());
                        ClassLoader classLoader = originProvider.getClass().getClassLoader();
                        Class[] interfaces = originProvider.getClass().getInterfaces();
                        for (Class itf: interfaces) {
                            StackTraceUtils.printLogW(itf.getSimpleName());
                        }
                        AnimationFrameCallbackProviderHandler handler = new AnimationFrameCallbackProviderHandler(originProvider);
                        Object proxy = Proxy.newProxyInstance(classLoader, interfaces, handler);
                        final long offset = UnsafeProxy.objectFieldOffset(DoubleReflector.getField(animationHandlerClazz, "mProvider"));
                        UnsafeProxy.putObject(animationHandler, offset, proxy);
                    }

                    Object provider = getProviderMethod.invoke(animationHandler);
                    if (provider == null) {
                        StackTraceUtils.printLogE("provider is null");
                    } else {
                        StackTraceUtils.printLog("provider is " + provider.getClass().getSimpleName());
                    }
                } catch (Exception e) {
                    StackTraceUtils.printLogE(e.getMessage());
                    StackTraceUtils.printStackTrace(e.getStackTrace());
                }
            }
        } else {
            StackTraceUtils.printLogE("init on non-main thread!!!");
        }
    }

    private static class AnimationFrameCallbackProviderHandler implements InvocationHandler {
        private final Object target;

        AnimationFrameCallbackProviderHandler(Object target) {
            this.target = target;
        }

        @Override
        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
            StackTraceUtils.printLogI(method.getName() + " is invoked");
            Object result = method.invoke(target, args);
            StackTraceUtils.printLogI(method.getName() + " is invoked and return " + result);
            return result;
        }
    }
}

```
### 监控Android消息调度
[监控Android Looper调度Message的另一种姿势](https://juejin.cn/post/7139741012456374279)
