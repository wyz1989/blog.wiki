## Shuffle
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
HashShuffleManager问题 </br>
