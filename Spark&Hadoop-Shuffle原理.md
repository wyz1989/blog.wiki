## Shuffle 简介
Shuffle是联系Map和Reduce的桥梁，每个Map根据reduce个数，会输出结果数据， 是shuffle write的过程；reduce从相应的map结果中fetch自己需要的数据就是shuffle read的过程。shuffle是不断的磁盘io的过程， shuffle效率高低影响任务执行的效率。
## Hadoop MapReduce Shuffle
如下图所示是mapreduce的数据流图
![MapReduce数据流图](https://www.2cto.com/uploadfile/Collfiles/20171206/20171206093240327.png)
### Map Shuffle过程
Map的主要过程包括
- input 根据split数据（part）运行map任务
- partition 每个map任务都有一个输出缓冲区
- spill 当输出缓冲区不够的时候， 数据就spill out 到磁盘
- merge map任务将临时数据合并成最终的输出， 提供给reduce fetch
注意为了给reduce能够快速fetch到属于自己的数据， map在输出数据的时候，会对数据根据key进行hash， 映射到不同的数据块
### Reduce Shuffle过程
- copy 拉去对应数据
- merge 因为一个reduce会从不同的map拉去属于自己的数据， 会将所有数据进行merge
- sort 将merge的结果sort
- reduce reduce任务计算
- output 输出结果
## Spark Shuffle
### ShuffleManager
ShuffleManager 负责Shuffle过程的管理。 根据ShuffleManager机制不同，shuffle可以分为, HashShuffleManager和SortShuffleManager.
#### HashShuffleManager
HashShuffleManager 整个shuffle流图如下图所示：
![HashShuffleManager](http://www.2cto.com/uploadfile/Collfiles/20171206/20171206093241330.png)
HashShuffleManager 的特点是每一个task都会生成与reduce task个数相同的小文件。假设我前一个stage有50个task, 后一个stage有100个task，那么整个过程需要生成50*100=5000个小文件。 </br>
##### HashShuffleManager问题
- 小文件太多，频繁IO操作，效率低下
- OOM风险，原因是读写文件，JVM需要维护大量文件句柄信息，很有可能造成OOM。
#### 优化HashShuffleManager
针对HashShuffleManager 小文件多的问题， 可以开启文件合并参数，spark.shuffle.consolidateFiles。 改方式的思想就是在同一个core执行的task复用buffer， 从而减少文件个数。 如stage 1共有50个task, stage 2共有100个task。 共有10个executor 每个executor的core配置为1， 那么对于stage 1 每个core会运行5个task， 这5个task 会共有buffer进行文件输出， 那么一个core最终输出100个文件， 10个executor最终输出1000个文件， 小于之前的5000个文件。 具体数据流图，如下图所示：
![优化HashShuffleManager](http://www.2cto.com/uploadfile/Collfiles/20171206/20171206093242331.png)
#### SortShuffleManager
SortShuffleManager 同样分为两种模式: 普通模式和 bypass模式  </br>
##### 普通模式
![SortShuffleManager普通模式](http://www.2cto.com/uploadfile/Collfiles/20171206/20171206093243333.png) </br>
** 普通模式特点 ** </br>
1. 引入5M的内存数据结构
2. 排序，当内存数据结构超过阈值，会对数据进行排序
3. 溢写到磁盘的时候，会先写到缓冲区，减少磁盘IO次数
4. 最终一个task会产生一个大的文件和一个索引文件、索引文件会告诉后面的reduce task 需要的数据的start offset和end offset位置。 </br>
##### Bypass模式
** 触发bypass模式的条件 ** </br>
- shuffle map task数量小于spark.shuffle.sort.bypassMergeThreshold参数的值。
- 不是聚合类的shuffle算子(比如reduceByKey)。 </br>
数据流图如下所示：
![Bypass模式](http://www.2cto.com/uploadfile/Collfiles/20171206/20171206093243333.png) 
 bypass的模式一个特点就是不需要排序操作。
## 参考链接
- https://www.cnblogs.com/itboys/p/9226479.html
