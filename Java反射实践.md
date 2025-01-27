## 反射API
* 获取当前类定义的所有public字段：xxxClazz.getFields()
* 获取当前类定义的所有字段：xxxClazz.getDeclaredField()
* 获取父类定义的所有public字段：xxxClazz.getSuperclass().getFields()
* 获取父类定义的所有字段：xxxClazz.getSuperclass().getDeclaredField()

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
            Log.e(TAG, e.)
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
```

## 反射实践案例
### doFrame消息拦截分发处理

```
val clazzOfChoreographer = Class.forName("android.view.Choreographer")
val mHandlerField = clazzOfChoreographer.getDeclaredField("mHandler")
mHandlerField?.isAccessible = true
val choreographerOfMainThread = Choreographer.getInstance()
```

### 遍历打印MessageQueue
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
}
```
