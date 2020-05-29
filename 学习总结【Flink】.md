## Flink
> 有状态的分布式流式处理，特点:
1. 状态容错，分布式快照, checkpoint
2. 状态维护, 状态后端: rocksdb或者memory
3. 状态迁移, checkpoint 然后重启
4. event-time，watermark定义数据何时收集完毕

