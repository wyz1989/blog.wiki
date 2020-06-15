## ElasticSearch选举master
1. 通过ZenDiscovery模块实现，包括ping和unicast两部分
2. 节点对所知道的节点排序，然后选择top 1作为候选master
3. 如果某个节点超过的投票超过半数，且它自己选自己则成为master
## 索引文档过程
![索引文档过程](https://upload-images.jianshu.io/upload_images/3709321-2084bd0268a42ae1.jpeg?imageMogr2/auto-orient/strip|imageView2/2/format/webp)
## 更新删除过程
1. 磁盘中每个段都有一个.del文件，当删除请求到达的时候，对应文档会在.del文件中标记为删除，查询时候还能被检索到，只是会被过滤掉，当段合并的时候才会将文档删除；
2. 文档索引时候会给一个版本号，更新的时候旧的文档版本在.del文件中被标记为删除，新的版本建到新段中；