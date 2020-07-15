## Kafka
> kafka是分布式流式处理平台，包括:<br>
1. 消息队列
2. 流数据处理
### 特性
1. 消息队列
2. 持久化存储
3. 流式处理平台
## 消息模型
1. 队列模型: 生产者消费者，队列存储消息，消息只能被当个消费者消费
2. 发布-订阅模型<br>
![kafka消息模型](https://my-blog-to-use.oss-cn-beijing.aliyuncs.com/2019-11/%E5%B9%BF%E6%92%AD%E6%A8%A1%E5%9E%8B21312.png)
## Kafka多分区(partition)和多副本的好处
1. 负载均衡
2. 备份容灾
## Zookeeper在Kafka集群中的作用
1. 元数据管理，注册Broker
2. 注册topic
3. 负载均衡
## 消息存储
> 消息存储在文件系统中，目录结构: topic名-partition_id, 如下所示:<br>
```
    | --topic1-0
    | --topic2-0
    | --topic2-1
```
> 每个目录下存放着一些segement file， segment file是kafka最小存储文件， 一个segment包括两个文件.index和.log文件；<br>

![segment file](https://snailclimb.gitee.io/javaguide/media/pictures/kafka/segment%E6%98%AFkafka%E6%96%87%E4%BB%B6%E5%AD%98%E5%82%A8%E7%9A%84%E6%9C%80%E5%B0%8F%E5%8D%95%E4%BD%8D.png)
## 消息组
> 当生产者的生产速率大于消费者消费速度时候，可以考虑通过水平扩展的方式增加消费者中的消费者。<br>
> 如果应用需要读取全量消息，那么请为该应用设置一个消费组；如果该应用消费能力不足，那么可以考虑在这个消费组里增加消费者
## partition与消费者模型
1. kafka只保证partition内消息有序，不保证消息全局有序
2. kafka只有消息过期才会删除，理论上在过期时间到达前消息都可以被重复消费
3. partition会为每个consumer记录一个消费到的位置偏移
## kafka如何保证消息有序
1. 一个topic只设计一个partition
2. 发送消息的时候指定key/partition
