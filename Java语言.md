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

13. 泛型的实现原理？
* 泛型的实现方式一般分为类型膨胀和类型擦除
* 类型膨胀会为每一种具体的泛型类型生成对应的类，泛型擦除不会为每种具体的泛型类型生成对应的类
* Java泛型采用类型擦除实现，C++泛型采用类型膨胀实现
* Java泛型主要在编译期间存在，运行时不存在泛型，提升程序的安全性
14. 常见的Java语法糖？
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

15. 反射机制的实现原理以及使用场景？
* 获取Class的途径
Class.forName("xxx")
object.getClass()
SomeClass.class

* 实现原理
运行时在方法区查找指定类的信息并进行操作；
* 使用场景
JDK动态代理、Hook、热修复框架、插件化框架等

16. 注解的实现原理？ 

17. Java是值传递还是引用传递？
值传递

18. Java的引用类型以及使用场景？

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












