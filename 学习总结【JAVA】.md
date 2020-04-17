## JDK 1.7 和JDK 1.8区别
1. lambda 表达式
2. 多重注解
3. default 修饰方法
4. Optional类防止空指针异常
5. IO升级
6. ConcurrentHashMap 升级
### 参考链接
1. https://www.cnblogs.com/aspirant/p/8617201.html
2. https://www.cnblogs.com/aspirant/p/8630283.html
3. https://www.cnblogs.com/aspirant/p/8623864.html
## 各种Map
1. HashMap 线程不安全，不支持线程同步，多线程同时写的时候不安全
2. HashTable 支持线程同步，但是每个时刻只能运行一个线程写，效率慢
3. LinkedHashMap 保存记录插入顺序
4. TreeMap key,value均不为空，切有序，可自定义顺序
## NIO和IO区别
| IO |	NIO |
| :---: | :---: |
|面向流 |	面向缓冲 |
| 阻塞IO |	非阻塞IO |
| 无 |	选择器 |
## IO复用(C++)
1. select
2. poll
3. epoll
> https://blog.csdn.net/qq_25004041/article/details/72303096