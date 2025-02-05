# 内存优化
## Android系统的内存管理
* 根据对应用进程进行分类来进行内存管理，应用进程分为：前台进程、可见进程、服务进程、后台进程、空进程（优先级从高到低）
* 后台进程通过LRU缓存进行内存管理，最近被使用的应用进程的内存最后被回收；
## 进程内的内存管理
* Dalvik和ART
## 分析工具
* Memory Monitor
* Memory Allocation Tracker
* MAT
* LeakCanary


# 优化思路
## 空间换时间
### 缓存
* View缓存：RecycleView、ViewHolder
* Message缓存：Handler机制中的Message缓存池
* 线程池统一：复用已创建的线程
* 数据结构选型：Map/Set查找速度快

### 同步转异步
* 主线程耗时任务异步化


### 按需加载/创建
* ViewStub：对部分布局进行按需inflate
* Wrapper：对创建耗时的对象进行组合，延迟至实际访问对象时再创建
* 








































