# MVC、MVP、MVVM
## 各自解决的问题
* MVC用于解决代码管理的问题，通过分层来划分代码，M负责业务逻辑与数据处理，V负责视图展示与交互，C负责M和V之间的通信；
* MVP用于解决MVC中C层职责不明确的问题，引入P层通过接口的方式对原来的C层进行拆解，使其职责更加单一；
* MVVM用于解决MVP中P层接口膨胀和Callback过多的问题，引入VM来简化数据处理和回调处理；

## 对比分析
* MVC中，C层（Activity）即负责V层的逻辑，又负责M层的逻辑，C层（Activity）中的代码包括了V层的视图展示逻辑和交互逻辑，又包括了处理数据的逻辑；
* MVP中，P层（Presenter接口的实现层）持有V层（V层的View接口）以及M层（Model的实现），V层（Activity）只持有P层（Presenter接口），M层无需持有P层或V层，但是需要P层传入callback用于更新V层的视图；
* MVVM中，VM层持有M层，V层持有VM层，M层与V层通过观察者模式实现通信，实现数据驱动视图的效果；

![image](https://github.com/user-attachments/assets/af186a0f-d1ed-41ed-8002-64c76af186be)


## 适用场景
* MVC只适用于规模较小（页面少且不复杂）的项目；
* MVP适用于规模中等的项目；
* MVVM适用于大型项目；