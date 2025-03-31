# 基础概念
1. JDK、JRE以及JVM的关系？
2. 平台无关性的基石是什么？
3. 自动装箱与自动拆箱的实现原理？
4. 包装类型的缓存机制？
5. 面相对象编程的三大特征？
6. 接口与抽象类的异同点？
7. 浅拷贝与深拷贝的实现？
8. ==与equals方法的区别？
9. hashCode方法与equals方法的关系？
10. String/StringBuilder/StringBuffer的区别？
* String类的内部是通过final修饰的字符数组/byte数组实现数据存储的，在创建之后数组不能更换，此外String类是final修饰的类，不可以继承；
* StringBuilder/StringBuffer类的内部是通过字符数组实现数据存储的，相比String类而言，StringBuilder/StringBuffer类的字符数组不是final修饰的，因此可以动态更换；
* StringBuffer、String是线程安全的，StringBuffer是通过synchronized关键字修饰方法实现的线程安全，String是通过final修饰类实现的线程安全；StringBuilder不是线程安全的；
* 操作耗时：StringBuffer > StringBuffer > String；
11. 字符串常量池的理解？String的intern方法的作用？
* Java虚拟机内存中的一块存储区域，创建String对象之前会先检查字符串常量池，如果存在相同的字符串那么直接返回；JDK 1.6及之前的版本是在方法区，JDK 1.7开始是在堆内存；
* String的intern方法会从字符串常量池中查询字符串是否已存在，如果不存在会将创建的字符串放入字符串常量池，然后返回字符串；

12. 编译器对String操作做了哪些优化？
* 使用+进行拼接的字符串是转换成StringBuilder进行拼接得到的；
* 字符串常量之间通过+拼接是直接生成拼接之后的字符串常量的；

13. Java异常机制与异常的分类？
* Java异常机制是通过抛出异常实现程序控制流的非正常转移，抛出异常分为显式抛异常和隐式抛异常，显式抛异常一般是应用程序中通过throw关键字抛出异常，隐式抛异常是Java虚拟机在执行过程中遇到无法继续执行的异常状态时抛出异常，比如常见的NullPointerException。
* Java异常都是Throwable类的子类，Throwable类有两个直接子类：Error类和Exception类，Error一般是程序无法恢复正常执行状态时抛出，Exception分为两种：受检异常和非受检异常，受检异常必须显式声明或捕获（否则编译器会报错），非受检异常则是继承自RuntimeException的类。
* Java异常一般通过try-catch-finally的语句块来进行捕获处理，try语句块标记了需要进行异常监控的代码，catch语句块是异常处理器，当异常类型是catch语句块指明的类型时将会执行catch语句块，catch语句块中依旧可以抛异常，但是无论try语句块和catch语句块是否出现异常，最终finally语句块都会执行。
* Java异常的实现原理
首先，在编译生成的字节码中，会为每个方法创建一个异常表，异常表的每个条目对应一个异常处理器即catch语句块，条目包括from指针、to指针、target指针以及捕获的异常类型，from指针和to指针分为对应try语句块代码的开始和结束位置，target指针对应catch语句块的开始位置。

其次，当代码执行过程中出现异常时，Java虚拟机将根据出现异常的字节码对应索引从异常表中查找，如果异常代码位于某个条目的from指针和to指针之间，那么就会判断异常类型是否匹配，匹配将会根据target指针找到catch语句块的代码入口开始执行；如果在异常表中没有查找到，那么将会遍历当前线程的Java方法栈中的其他栈帧，直到找到可以处理异常的异常处理器，如果最终还是没有找到，那么将会交由默认的异常处理器进行处理。

最后，无论是否执行catch语句块的代码，最终都会执行finally语句块的代码，这是因为在字节码中会在正常执行和异常执行的出口处追加finally代码块的入口地址。
* Java异常实例的构造
当发生异常时会构建Java异常实例，实例的构造需要遍历当前线程的Java方法栈中的所有栈帧，将每个栈帧所指向的方法的名字、方法所在的类名、文件名、以及在代码中的第几行触发该异常等信息进行组装，用于生成异常堆栈。


14. 泛型的实现原理？
* 泛型的实现方式一般分为类型膨胀和类型擦除，类型膨胀会为每一种具体的泛型类型生成对应的类，泛型擦除不会为每种具体的泛型类型生成对应的类。
* Java泛型采用类型擦除实现，C++泛型采用类型膨胀实现，Java泛型主要在编译期间存在，运行时不存在泛型，主要用于提升程序的安全性和可扩展性；
* Java泛型的使用分为：泛型类、泛型接口、泛型方法，泛型用在类和接口上可以实现无需定义多个类的工厂方法模式。

15. 注解的实现原理？ 
* Java注解是在Java 5开始引入的，主要用于为类、方法、字段以及参数等Java结构提供额外信息；
* Java注解根据有无成员变量分为标记注解和元数据注解，标记注解如@Override；
* Java元注解就是自定义注解中使用的注解，主要分为@Retention、@Target、@Inherited、@Documented、@Repeatable；
* Java注解根据生命周期（@Retention）不同分为编译时注解和运行时注解，编译时注解一般配合注解处理器APT使用，运行时注解需要配合反射在运行时解析使用；
* 编译期注解的运行原理:Java编译的流程会先对Java源文件进行解析并生成抽象语法树，接着调用已注册的注解处理器，然后生成字节码。在注解处理器的执行过程中如果生成了新的Java源文件，那么会再次进入Java源文件的解析过程。

16. 反射机制的实现原理以及使用场景？
* 获取Class的途径
Class.forName("xxx")
object.getClass()
SomeClass.class

* 实现原理
运行时在方法区查找指定类的信息并进行操作；
* 使用场景
JDK动态代理、Hook、热修复框架、插件化框架等


17. 常见的Java语法糖？
[字节码文件在线反编译](http://www.javadecompilers.com/)
* 自动装箱/拆箱
编译器将自动装箱/拆箱的代码转换为包装类的方法来实现
* 泛型
Java泛型采用类型擦除实现，因此泛型在编译期间存在，运行时不存在泛型；
如果对包含泛型的参数列表的方法进行重载，需要注意泛型会被擦除，因此重载会失败；
* 变长参数
通过将包含变长参数的方法的调用中的实参转换为数组，传递给方法的形参（形参类型转换为数组类型）
* for-each
编译器将for-each代码转换为普通的for循环以及迭代器来实现；
* lambda表达式
编译器为lambda表达式生成一个静态函数，并传递给底层的函数进行调用；
* 枚举
* 内部类
编译器会将内部类编译成一个单独的class文件，文件名为（外部类名）$（内部类名后）；
内部类会持有外部类的引用，静态内部类不会持有外部类的引用；


18. Java是值传递还是引用传递？
值传递

19. Java的引用类型以及使用场景？

# Java集合
1. Java集合框架分为Collection和Map两大类，Collection又分为List、Set以及Queue三大类；
2. List、Set、Queue以及Map各自的特点？
* List顺序存储元素，元素可重复、可为null；
* Set存储的元素不可重复；
* Queue存储的元素可重复，且支持按照插入顺序对元素的位置进行维护；
* Map存储键值对，键是无序、不可重复的，值是无序、可重复的；
3. List、Set、Queue以及Map的主要实现类？
* List的实现类包括ArrayList、Vector以及LinkedList，LinkedList底层是链表结构，ArrayList、Vector底层是数组，Vector是线程安全的；
* Set的实现类包括HashSet、LinkedHashSet以及TreeSet，HashSet基于HashMap实现，LinkedHashSet基于LinkedHashMap实现，TreeSet是自平衡的排序二叉树；
* Queue的实现类包括PriorityQueue、DelayQueue以及ArrayDeque，PriorityQueue底层是基于数组实现的小顶堆；
* Map的实现类包括HashMap、HashTable，HashTable是线程安全的；
4. HashMap的实现？
* 底层基于数组+链表的结构进行实现，链表用于解决哈希冲突（拉链法）；
* JDK 1.8开始当链表长度大于8时会将链表转为红黑树（转换的前提是数组长度不小于64），提升查找速度；
5. ArrayList和LinkedList的差异？
* ArrayList底层采用可变数组存储元素，LinkedList底层采用链表结构存储元素；
* ArrayList顺序存储元素，支持随机访问元素；LinkedList非顺序存储元素，不支持随机访问元素；
* ArrayList访问元素效率高，LinkedList访问元素效率低；
* ArrayList插入、删除元素效率低，LinkedList插入、删除元素效率高；
* ArrayList内存占用相对较少，LinkedList需要维护前后元素的地址，占用内存相对较多；
6. PriorityQueue的实现？
* PriorityQueue底层是基于数组实现的二叉堆（小顶堆）；
* PriorityQueue可以用于求第K大或第K小的数、堆排序以及带权图的遍历等问题；
7. BlockingQueue有哪些实现类？
* BlockingQueue用于生产者消费者模型，比如线程池；
* BlockingQueue的子类有ArrayBlockingQueue（基于数组的有界队列）、LinkedBlockingQueue（基于单链表的有界/无界队列）、PriorityBlockingQueue（按优先级排序的无界队列）、SynchronousQueue（不存储元素的队列）、DelayQueue（支持延迟获取的队列）












