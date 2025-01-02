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
11. 字符串常量池的理解？
12. Java异常机制与异常的分类？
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

# Java多线程
## 线程与进程
* 程序是一个可执行的代码文件；
* 进程是一个运行中的程序，操作系统管理和分配资源的最小单元；
* 线程是一段可运行的代码，操作系统中调度管理的最小单元；
* 一个进程中可包含一个或多个线程，同一进程下的多个线程之间共享进程的内存空间；

## 使用多线程的原因
* 充分利用CPU资源，通过在不同线程之间切换充分利用CPU资源；
* 并发执行任务；

## 多线程带来的问题
* 线程安全问题
* 死锁

## 多线程的使用方式
* 继承java.lang.Thread类
* 实现java.lang.Runnable接口
* 实现java.lang.Callable接口
* 线程的启动一定要调用java.lang.Thread类的start方法，直接调用run方法并没有启动线程，只是同步执行一个方法；

## 线程的停止
* 通过java.lang.Thread类的interrupt方法对线程对象进行标记，通过java.lang.Thread类的isInterrupted方法来判断线程对象是否被中断，如果被中断可以选择不执行后续的逻辑来实现线程的停止；
* 通过java.lang.Thread类的sleep方法进入睡眠状态之后，再通过java.lang.Thread类的interrupt将线程对象标记为中断会导致抛中断异常；反之，先通过java.lang.Thread类的interrupt将线程对象标记为中断后再调用sleep方法，也会导致抛中断异常；
* 注意，直接使用java.lang.Thread类的stop方法停止线程会导致线程持有的锁被释放，引发某些不可预料的异常情况发生；

## 线程间通信
### 等待通知模型
* wait/notify/notifyAll的使用
1. wait/notify/notifyAll方法是java.lang.Object类的三个方法，主要用于实现线程间的等待和通知；
2. wait/notify/notifyAll方法在被调用之前，当前所在的线程必须持有对应的锁对象，也就是即将调用wait/notify/notifyAll方法的实例对象；
3. wait方法会使当前线程释放锁并进入锁对象的阻塞队列；
4. notify/notifyAll方法则会使之前因为调用wait方法而进入阻塞队列的线程出队，并进入就绪队列并等待获取锁，但是当前线程需要继续执行直至离开同步代码块后才会释放锁；
5. wait方法会使当前线程释放锁并进入锁对象的阻塞队列，sleep方法不会使当前线程释放锁；
6. wait方法和sleep方法调用之后调用线程的interrupt方法将会抛中断异常；
* wait/notify/notifyAll的注意事项
1. 避免提前唤醒，即notify/notifyAll调用时机早于wait调用时机
2. 唤醒后需重新检查条件，即wait方法返回之后执行其他逻辑之前需要再次检查条件是否满足，避免多个线程被唤醒之后出现不满足条件并且执行了其他逻辑的情况；
* 生产者消费者模型
1. 一生产者一消费者：交替执行的效果
2. 一生产者多消费者：注意可能出现条件状态异常或假死状态，条件状态异常是指线程被唤醒后没有重新检查条件是否满足就执行后续逻辑导致出现异常情况；假死状态则是唤醒的线程可能同是生产者线程或者消费者线程；
3. 多生产者多消费者：注意可能出现假死状态，即所有线程最终进入等待状态，但一直得不到唤醒；出现假死的原因是：同类线程互相唤醒，即生产者线程唤醒生产者线程的情况多于生产者唤醒消费者的情况；

### 线程交替执行
* 方式一：通过等待通知机制实现；
* 方式二：通过java.lang.Thread类的join方法实现，比如，在线程B中调用了线程A的join方法，则线程B会同步等待线程A执行结束才会继续执行；
* 对比：
1. java.lang.Thread类的join方法基于wait方法实现同步等待，synchronized通过锁对象的监视器的进入和退出实现同步等待；
2. java.lang.Thread类的join方法释放锁，java.lang.Thread类的sleep方法不释放锁；


## 多线程安全问题
* 可见性
1. volatile关键字用于解决多线程访问共享变量的可见性问题，即多个线程之间访问同一个变量能够及时获取最新的值；
* 原子性
* Java提供了原子类比如AtomicInteger用于实现复合操作的原子化；
* 互斥性
1. synchronized关键字可以用于成员方法、代码块、静态方法，对应的锁对象分别为实例对象、指定的实例对象以及Class对象；
2. 需要同步执行的方法一定要使用synchronized关键字修饰，即使重写了父类的同步方法也需要显式使用synchronized关键字修饰；
3. 同步代码块的锁对象一般不适用String常量，因为JVM的字符创常量池会导致相同字符串常量对应同一个实例对象；


## 并发框架
* ReentrantLock：可重入锁
1. 支持尝试锁定；
2. 支持公平锁和非公平锁（synchronized只能是非公平锁）；
3. 支持多路等待通知，相比synchronized+wait/notify/notifyAll来说更加灵活，同一个锁对象可以选择性地唤醒部分线程，而不是所有线程；
* 












