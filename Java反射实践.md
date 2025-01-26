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
### UI渲染流程Hook

```
val clazzOfChoreographer = Class.forName("android.view.Choreographer")
val mHandlerField = clazzOfChoreographer.getDeclaredField("mHandler")
mHandlerField?.isAccessible = true
val choreographerOfMainThread = Choreographer.getInstance()
```