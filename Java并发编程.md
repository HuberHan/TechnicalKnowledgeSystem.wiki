# Java多线程基础
![image](https://github.com/user-attachments/assets/036b0a92-ba24-4104-a0e7-e0dfc40b38c1)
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
1. 支持尝试性锁定、超时锁定和中断异常锁定（synchronized只能是阻塞获取、默认不响应中断？）；
2. 支持公平锁和非公平锁（synchronized只能是非公平锁）；
3. 支持多路等待通知（相比synchronized+wait/notify/notifyAll来说更加灵活，同一个锁对象可以选择性地唤醒部分线程，而不是所有线程）；
4. 支持await响应和不响应线程中断（synchronized不支持，默认不响应中断？）
5. 支持更多获取锁信息的API（相比synchronized来说可监控的信息更丰富）；
* ReentrantReadWriteLock：可重入读写锁
1. 支持读写锁分离，允许多个线程获取到读锁，但是只能有一个线程获取到写锁，写锁获取之后，读锁不可获取；
2. 
* 


# Java多线程进阶
![image](https://github.com/user-attachments/assets/b0ae74c9-2e65-4875-829d-05ce95dc6669)
## 单例模式
* 线程安全问题：懒汉模式/按需创建在多线程场景下会创建多个实例的问题
* 线程安全的单例模式：
1. 饿汉模式：静态成员变量初始化时创建，利用类加载过程的线程安全来保证只有一个实例被创建；
2. DCL模式：通过volatile和synchronized同步代码块来实现线程安全的按需创建实例；
3. 静态内部类：通过将单例放在静态内部类的静态成员变量来创建；
4. 枚举类：通过枚举类实现线程安全的单例模式

## 线程的状态流转
* 线程状态
1. NEW：线程对象创建完还未调用start方法
2. RUNNABLE：调用start方法之后还未执行完
3. BLOCKED：获取监视器失败之后
4. WAITING：调用wait/join/park等方法后
5. TIMED_WAITING：调用sleep/wait/join/park等方法后
6. TERMINATED：线程执行结束

## 线程优先级
* 

## 线程异常处理
* 单个线程设置异常处理器：setUncaughtExceptionHandler（Thread类的成员方法）
* 所有线程设置异常处理器：setDefaultUncaughtExceptionHandler（Thread类的静态方法）



