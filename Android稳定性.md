# Android稳定性概述
## 稳定性问题分类：
* 分为Crash和ANR/SNR两类；
## 稳定性问题分析：
1. 了解稳定性问题的本质以及如何出现的
2. 稳定性问题的分析思路和工具
3. 稳定性问题的解决与防劣化
## ANR/SNR
### 本质：
### 问题场景：
1. Service启动超时：前台Service超时为20s，后台Service超时为200s；
2. BroadcastReceiver超时：前台广播超时为10s，后台广播超时为60s；
1. ContentProvider超时：10s
### 解决思路：

### 参考资料：
[理解Android ANR的触发原理](https://gityuan.com/2016/07/02/android-anr/)


[Android稳定性简述](https://gityuan.com/2016/06/19/stability_summary/)