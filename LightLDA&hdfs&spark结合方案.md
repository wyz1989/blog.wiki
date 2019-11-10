## LightLDA介绍 ## 
LightLDA(https://www.dmtk.io/lightlda.html) 是微软基于DMTK（分布式机器学习计算框架）开发的大规模分布式LDA（主题模型）训练工具。LightLDA采用了数据并行和参数并行的方式，能利用少量机器训练在工业级数据上训练处主题模型。4.5千万document，80亿tokens, 1百万单词，1000个主题，4台机器半个小时可以训练出主题模型。以下是微软的性能测试结果：
## LightLDA分布式训练过程 ##
完整的LightLDA训练过程包含如下几个步骤（详细步骤参考【2】）：
- 将文档转换为libsvm格式
- 为了支持分布式计算，数据并行，需要将libsvm文件切分成n份，n等于集群节点个数。
- 利用LightLDA提供的dump_binary工具将libsvm格式数据转换为LightLDA需要的binary格式。
- 将binary转换后的分片数据分别拷贝到集群节点相同目录下。
- 启动训练过程，训练结果会分别存储在不同节点，LightLDA最终输出包括：文档-主题、词-主题结果（具体格式可以参考【3】）。
- 对最终数据进行收集并进行结果转换得到文档-主题、主题-词结果。
由上面流程可以看出，一个完整的训练过程主要工作在：
- 数据预处理: libsvm格式处理、数据分片、dump_binary操作
- 结果收集整合
## LightLDA&HDFS结合 ##
数据预处理，切分、拷贝使我们的工作变得低效。如果LightLDA能直接读写HDFS，再利用Spark的分布式处理能力对数据进行预处理及结果收集， 必然给我们工作带来效率提升。
基于这个思路，我们有了改造LightLDA源码让其支持和HDFS交互。
**DMLC-CORE**
dmlc-core(参考[4])是一个C++编写的优秀分布式机器学习库，里面就包括HDFS读写模块。因此我们将dmlc-core的能力引入LightLDA达到直接读写HDFS的目的。
**结合思路**
         首先，对dmlc-core进行编译，打出libdmlc.a静态库
         其次，对LightLDA源码进行改写，将读写本地文件的方式改成读写HDFS方式。
最后，在编译LightLDA时候，将libdmlc.a静态库链接进来，完成LightLDA和HDFS结合。
         最终LightLDA训练过程是一个和Spark&Hdfs配合的过程，如下图所示：
## LightLDA分布式集群部署 ##
LightLDA加了C++11特性，依赖gcc 5.0以上，因此首先确保机器的gcc是5以上的，如果不是请升级到gcc 5.0以上，我用的是5.5.0。通常LightLDA安装可以参考[5]。接下篇幅主要讲修改源码后支持和HDFS交互的LightLDA如何安装。
**前提条件**
- 确保系统gcc 版本在5.0以上
- 确保系统包含jdk/jre 并配置好JAVA_HOME/JRE_HOME
- 安装好hadoop客户端，并配置好HADOOP_HOME和CLASSPATH
### 4.1 Hadoop客户端安装 ### 
每个节点需要安装hadoop客户端，hadoop客户端安装可参考[6]。Fi集群hadoop用的3.1.1版本，第一次安装的hadoop客户端也是3.1.1版本，但是基于hadoop 3.1.1客户端编译的lightLDA在访问HDFS时候报错，原因是hadoop client 3.1.1版本太高，将hadoop client降版本到2.7.2 解决该问题。同时hadoop client 2.7.2并不影响访问hadoop server 3.1.1。因此我安装的是hadoop 2.7.2的客户端
**安装过程**
1. 下载hadoop包并解压
2. 配置HADOOP_HOME及CLASSPATH
CLASSPATH需要包含hadoop下的include/lib等目录，因为dmlc-core在编译的时候需要用到， 在文件/etc/profile中添加如下命令：
``` CLASSPATH=${JAVA_HOME}/lib:${JRE_HOME}/lib
CLASSPATH=${CLASSPATH}":"`find ${HADOOP_HOME}/share/hadoop | awk '{path=path":"$0}END{print path}'`"
export CLASSPATH
```
### 4.2 LightLDA源码编译 ###
修改后的源码地址: https://xxx/xxx/lightlda/tree/master
修改后的LightLDA源码编译主要包括: dmc-core编译、multiverso和LightLDA编译。为了让LightLDA和hdfs结合， 对每个模块的Makefile进行了修改。
#### 4.2.1 编译dmlc-core ####
cd dmlc-core-master/ 修改Makefile文件，添加如下代码。目的是引入读写HDFS需要的hadoop库。
执行” make -j4 USE_HDFS=1” 进行编译， 将生成的libdmlc.a静态库拷贝到lib目录。
#### 4.2.2 编译lightLDA ####
LightLDA编译参考脚本build.sh，主要对lightLDA和multiverso的Makefile进行了修改， 将依赖的libdmlc.a静态库和hadoop库引入到工程。如下所示：
配置环境变量:
将lightLDA 的bin目录和lib目录分别引入。
## 5 参考 ##
1.       https://www.dmtk.io/lightlda.html

2.       https://zhuanlan.zhihu.com/p/35271490

3.       https://www.jianshu.com/p/b7033e792718

4.       https://github.com/dmlc/dmlc-core

5.       https://www.jianshu.com/p/0d1460309a95

6.       https://blog.csdn.net/j3smile/article/details/7887826

7.       https://blog.csdn.net/hanlaipeng11/article/details/75040123

 

 

 

 

 

 

 

 

