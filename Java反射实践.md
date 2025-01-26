## 反射API
### 反射工具类
> 兼容解决Android Q版本开始的限制

`public class ReflectorUtil {`
    `private static final String TAG = "DoubleReflector";`

    `private static Method mGetDeclaredFieldMethod;`
    `private static Method mGetDeclaredMethod;`
    `private static Method mGetDeclaredConstructorMethod;`
    `private static Method mForNameMethod;`

    `static {`
        `try {`
            `mGetDeclaredFieldMethod = Class.class.getDeclaredMethod("getDeclaredField", String.class);`
            `mGetDeclaredMethod = Class.class.getDeclaredMethod("getDeclaredMethod", String.class, Class[].class);`
            `mGetDeclaredConstructorMethod = Class.class.getDeclaredMethod("getDeclaredConstructor", Class[].class);`
            `mForNameMethod = Class.class.getDeclaredMethod("forName", String.class);`
        `} catch (Throwable e) {`
            `Log.e(TAG, e.)`
        `}`
    `}`

    `/**`
     `* reflect to get the specified Field from the specified clazz by the param fieldName.`
     `*/`
    `public static Field getField(Class<?> clazz, String fieldName) throws Exception {`
        `Field field = null;`
        `if (SDK_INT >= Build.VERSION_CODES.Q) {`
            `if (mGetDeclaredFieldMethod != null) {`
                `field = (Field) mGetDeclaredFieldMethod.invoke(clazz, fieldName);`
            `}`
        `}`

        `if (field == null) {`
            `field = clazz.getDeclaredField(fieldName);`
        `}`
        `return field;`
    `}`

    `/**`
     `* reflect to get the specified Method from the specified clazz by the param methodName.`
     `*/`
    `public static Method getMethod(Class<?> clazz, String methodName, Class<?>... params) throws Exception {`
        `Method method = null;`
        `if (SDK_INT >= Build.VERSION_CODES.Q) {`
            `if (mGetDeclaredMethod != null) {`
                `method = (Method) mGetDeclaredMethod.invoke(clazz, methodName, params);`
            `}`
        `}`

        `if (method == null) {`
            `method = clazz.getDeclaredMethod(methodName, params);`
        `}`
        `return method;`
    `}`

    `/**`
     `* reflect to get the declared Constructor from the specified clazz.`
     `*/`
    `public static Constructor getConstructor(Class<?> clazz, Class<?>... params) throws Exception {`
        `Constructor constructor = null;`
        `if (SDK_INT >= Build.VERSION_CODES.Q) {`
            `if (mGetDeclaredConstructorMethod != null) {`
                `constructor = (Constructor) mGetDeclaredConstructorMethod.invoke(clazz, (Object) params);`
            `}`
        `}`

        `if (constructor == null) {`
            `constructor = clazz.getDeclaredConstructor(params);`
        `}`
        `return constructor;`
    `}`

    `/**`
     `* reflect to get the specified Class by the param name.`
     `*/`
    `public static Class<?> getClass(String name) throws Exception {`
        `Class<?> clazz = null;`
        `if (SDK_INT >= Build.VERSION_CODES.Q) {`
            `if (mForNameMethod != null) {`
                `clazz = (Class<?>) mForNameMethod.invoke(null, name);`
            `}`
        `}`

        `if (clazz == null) {`
            `clazz = Class.forName(name);`
        `}`
        `return clazz;`
    `}`

    `public static Object readField(Object target, String fieldName)  {`
        `try {`
            `Field field = getField(target.getClass(), fieldName);`
            `field.setAccessible(true);`
            `return field.get(target);`
        `} catch (Throwable e) {`
            `e.printStackTrace();`
        `}`
        `return null;`
    `}`
`}`



* 获取当前类定义的所有public字段

`val clazzOfChoreographer = Class.forName("android.view.Choreographer")`
`val mHandlerField = clazzOfChoreographer.getDeclaredField("mHandler")`
`mHandlerField?.isAccessible = true`
`val choreographerOfMainThread = Choreographer.getInstance()`

* 获取当前类定义的所有字段：xxxClazz.getDeclaredField()
* 获取父类定义的所有public字段：xxxClazz.getSuperclass().getFields()
* 获取父类定义的所有字段：xxxClazz.getSuperclass().getDeclaredField()
* 修改final字段：String类型的字段如果使用字符串常量初始化则无法修改，因为Java虚拟机会在调用点进行常量替换；（解决方法：将字段的初始化修改为表达式求值）
* 修改final静态字段：无法直接修改，必须先将其Modifier.FINAL重置之后才能赋值，赋值完之后再设置回Modifier.FINAL；
* 
[反射修改变量/常量](https://www.cnblogs.com/noKing/p/9038234.html)

## 实践案例
### 案例一：监控UI渲染任务调度
Android系统为每个应用进程提供了Choreographer来调度VSYNC信号以及UI渲染任务，一般来说，UI渲染任务都是在接收到系统进程发送的VSYNC信号之后被发送到主线程的消息队列中进行执行的。每个Choreographer实例中维护了一个FrameHandler类型的数据成员来完成这个UI渲染任务的调度，FrameHandler继承自Handler类，因此，本案例通过反射修改FrameHandler实例中的Callback类型的成员变量，这样就可以在分发处理消息的时候进行拦截。

`
final Callback mCallback;
`