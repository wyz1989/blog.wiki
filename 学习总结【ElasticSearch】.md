## ElasticSearch选举master
1. 通过ZenDiscovery模块实现，包括ping和unicast两部分
2. 节点对所知道的节点排序，然后选择top 1作为候选master
3. 如果某个节点超过的投票超过半数，且它自己选自己则成为master