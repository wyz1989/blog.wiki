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
## 乐观锁和悲观锁
1. 悲观锁：总认为数据会被修改，读写都要先上锁；synchronized和ReentrantLock等
2. 乐观锁：认为数据不会被轻易修改，只在要更新数据的时候上锁，适用于大量读的场景
## 乐观锁实现机制
1. 版本号机制: 修改的时候要保证修改version值大于库中的version值；
2. CAS(比较和替换)：说白了就是读取的时候先记录原始值，再更新的时候先用原始值和内存地址的值进行比较，如果没有变化，说明没有被修改，则修改内存值；比较和替换是原子操作；
## 反射机制
> 动态获取类的方法和属性；参考链接: https://github.com/Snailclimb/JavaGuide/blob/master/docs/java/basic/reflection.md
## 线程池
### 结构图
![线程池](https://camo.githubusercontent.com/00b60348bd119016dd09c1d71d0bf44950172719/68747470733a2f2f696d67636f6e766572742e6373646e696d672e636e2f6148523063446f764c3231354c574a73623263746447387464584e6c4c6d397a6379316a626931695a576c716157356e4c6d467361586c31626d4e7a4c6d4e76625338784f4330314c544d774c7a67304f44497a4d7a4d774c6d70775a773f782d6f73732d70726f636573733d696d6167652f666f726d61742c706e67)
### 线程池执行逻辑图
![执行过程](https://camo.githubusercontent.com/cf627f637b4c678cd77b815fbea8789dd3158b0c/68747470733a2f2f6d792d626c6f672d746f2d7573652e6f73732d636e2d6265696a696e672e616c6979756e63732e636f6d2f323031392d372f2545352539422542452545382541372541332545372542412542462545372541382538422545362542312541302545352541452539452545372538452542302545352538452539462545372539302538362e706e67)
### 参考链接
1. https://github.com/Snailclimb/JavaGuide/blob/master/docs/java/Multithread/java%E7%BA%BF%E7%A8%8B%E6%B1%A0%E5%AD%A6%E4%B9%A0%E6%80%BB%E7%BB%93.md
## 线程死锁条件及解决方法
### 死锁条件
1. 互斥条件
2. 请求与保持
3. 不剥夺条件
4. 循环等待
### 破坏死锁
1. 破坏互斥（不行）
2. 破坏请求与保持：一次申请资源
3. 破坏不剥夺条件：占用一定资源的线程进一步申请资源， 如果申请不到则主动释放占用的资源
4. 破坏循环等待：按一定顺序申请和释放资源
### BigDecimal
> 封装浮点型，然后进行比较操作
```
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("0.9");
BigDecimal c = new BigDecimal("0.8");
BigDecimal x = a.subtract(b);// 0.1
BigDecimal y = b.subtract(c);// 0.1
System.out.println(x.equals(y));// true 
```
#### BigDecimal 注意
1. 避免直接将double转换为BigDecimal，存在精度丢失风险；String转换为BigDecimal。
```
BigDecimal a = new BigDecimal("0.1");
BigDecimal b = new BigDecimal.valueOf(0.1);
```
### Arrays.asList注意事项
1. 传递的数组必须是对象数组，而不是基础类型数组
```
int[] myArray = { 1, 2, 3 };
List myList = Arrays.asList(myArray);
System.out.println(myList.size());//1
System.out.println(myList.get(0));//数组地址值
System.out.println(myList.get(1));//报错：ArrayIndexOutOfBoundsException
int [] array=(int[]) myList.get(0);
System.out.println(array[0]);//1
```
2. 使用集合的add、remove、clear 会抛出异常。原因是Arrays.asList是个适配器模式，转换后数据仍然是数组，且返回的并不是java.util.ArrayList，而是java.util.Arrays的一个内部类，这个内部类没有重写集合的修改方法；
```
List myList = Arrays.asList(1, 2, 3);
myList.add(4);//运行时报错：UnsupportedOperationException
myList.remove(1);//运行时报错：UnsupportedOperationException
myList.clear();//运行时报错：UnsupportedOperationException
```
#### 正确转换为list的方式
1. java1.8
```
Integer [] myArray = { 1, 2, 3 };
List myList = Arrays.stream(myArray).collect(Collectors.toList());
//基本类型也可以实现转换（依赖boxed的装箱操作）
int [] myArray2 = { 1, 2, 3 };
List myList = Arrays.stream(myArray2).boxed().collect(Collectors.toList());
```
2. 简单方法
```
List list = new ArrayList<>(Arrays.asList("a", "b", "c"))
```
### JVM
1. 方法区
2. 堆区
3. 虚拟机栈
4. 程序计数器
5. 本地方法区
#### 程序计数器
1. 字节码解析器通过改变程序计数器来依次读取下一条指令，控制代码执行流程
2. 多线程时候，记录当前线程执行的位置，便于切换回来的时候知道从哪条指令开始执行
#### 虚拟机栈
> 方法调用的时候涉及到栈帧压入和弹出，栈帧分配就在虚拟机栈。栈帧: 局部变量表、操作数栈、动态链接、方法出口信息; <br>
> StackOverFlowError: 栈深度超出JVM运行的最大深度<br>
> OutOfMemoryError: 虚拟机栈内存耗尽
#### 堆区
1. JDK 7以前
> 新生代（eden,from survivor, to survivor）<br>
> 老年代 <br>
> 持久代 <br>
![堆模型](https://my-blog-to-use.oss-cn-beijing.aliyuncs.com/2019-11/JVM%E5%A0%86%E5%86%85%E5%AD%98%E7%BB%93%E6%9E%84-JDK7.jpg)
2. JDK 8
> 新生代 <br>
> 老年代 <br>
> 元空间 <br>
![堆模型JDK8](https://my-blog-to-use.oss-cn-beijing.aliyuncs.com/2019-11/JVM%E5%A0%86%E5%86%85%E5%AD%98%E7%BB%93%E6%9E%84-jdk8.jpg)
#### 运行时常量池
1. 字面量
2. 符号引用
![运行时常量池](http://my-blog-to-use.oss-cn-beijing.aliyuncs.com/18-9-14/26038433.jpg)
#### 参考链接
> java变量所处内存区域: https://juejin.im/post/5b7d69e4e51d4538ca5730cb
### Java对象创建过程
![对象创建过程](https://my-blog-to-use.oss-cn-beijing.aliyuncs.com/2019-6/Java%E5%88%9B%E5%BB%BA%E5%AF%B9%E8%B1%A1%E7%9A%84%E8%BF%87%E7%A8%8B.png)
1. 类加载检查
> 查找常量池中是否能定位到类的符号引用，并检查符号引用指向的类是否被加载。
2. 分配内存
> 两种分配内存方式: 指针碰撞、空闲列表
![https://my-blog-to-use.oss-cn-beijing.aliyuncs.com/2019-6/%E5%86%85%E5%AD%98%E5%88%86%E9%85%8D%E7%9A%84%E4%B8%A4%E7%A7%8D%E6%96%B9%E5%BC%8F.png](分配内存方式)
3. 初始化0值
4. 设置对象头
> 对象头: 对象的hash码、对象的gc年龄、对象属于哪个类的实例、类型指针（指向类元数据指针）
5. 执行init方法
#### 对象的访问定位
1. 直接指针
2. 句柄
### Java类生命周期
> 加载->连接(验证、准备、解析)->初始化->使用->卸载 <br>
> 参考链接:  https://github.com/Snailclimb/JavaGuide/blob/master/docs/java/jvm/%E7%B1%BB%E5%8A%A0%E8%BD%BD%E8%BF%87%E7%A8%8B.md
#### 加载
1. 根据完整名定义二进制字节流
2. 将字节流所代表的静态存储结构转换为方法区运行时数据结构
3. 在内存中创建class对象，作为数据访问入口
#### 验证
1. 文件格式验证-元数据验证-字节码验证-符号引用验证
#### 准备
1. 静态变量赋予0值
#### 解析
1. 解析阶段是虚拟机将常量池内的符号引用替换为直接引用的过程，也就是得到类或者字段、方法在内存中的指针或者偏移量
#### 初始化
1. 调用构造函数
#### 使用
#### 卸载
> 类卸载满足条件：1) 类实例都被gc 2）类没有被引用 3）类加载器实例被GC；
### Java类结构
> https://github.com/Snailclimb/JavaGuide/blob/master/docs/java/jvm/%E7%B1%BB%E6%96%87%E4%BB%B6%E7%BB%93%E6%9E%84.md
###参考链接
1. 【JVM】 https://github.com/Snailclimb/JavaGuide/blob/master/docs/java/jvm/%5B%E5%8A%A0%E9%A4%90%5D%E5%A4%A7%E7%99%BD%E8%AF%9D%E5%B8%A6%E4%BD%A0%E8%AE%A4%E8%AF%86JVM.md
### 自定义序列化和反序列化
- 以HashSet源码为例
1. 需要实现Serializable接口
```
public class HashSet<E> extends AbstractSet<E> implements Set<E>, Cloneable, Serializable {
....
}
```
2. 需要重写writeObject和readObject
```
    private void writeObject(ObjectOutputStream s) throws IOException {
        s.defaultWriteObject();
        s.writeInt(this.map.capacity());
        s.writeFloat(this.map.loadFactor());
        s.writeInt(this.map.size());
        Iterator var2 = this.map.keySet().iterator();

        while(var2.hasNext()) {
            E e = var2.next();
            s.writeObject(e);
        }

    }

    private void readObject(ObjectInputStream s) throws IOException, ClassNotFoundException {
        s.defaultReadObject();
        int capacity = s.readInt();
        if (capacity < 0) {
            throw new InvalidObjectException("Illegal capacity: " + capacity);
        } else {
            float loadFactor = s.readFloat();
            if (loadFactor > 0.0F && !Float.isNaN(loadFactor)) {
                int size = s.readInt();
                if (size < 0) {
                    throw new InvalidObjectException("Illegal size: " + size);
                } else {
                    capacity = (int)Math.min((float)size * Math.min(1.0F / loadFactor, 4.0F), 1.07374182E9F);
                    this.map = (HashMap)(this instanceof LinkedHashSet ? new LinkedHashMap(capacity, loadFactor) : new HashMap(capacity, loadFactor));

                    for(int i = 0; i < size; ++i) {
                        E e = s.readObject();
                        this.map.put(e, PRESENT);
                    }

                }
            } else {
                throw new InvalidObjectException("Illegal load factor: " + loadFactor);
            }
        }
    }
```
### 可重入锁
> 广义上的可重入锁指的是可重复可递归调用的锁，在外层使用锁之后，在内层仍然可以使用，并且不发生死锁（前提得是同一个对象或者class），这样的锁就叫做可重入锁。ReentrantLock和synchronized都是可重入锁
### 自旋锁
> 单线程获取锁的时候，如果锁被占用，则循环等待；<br> 
> 缺点: <br>
1. 不公平，线程饥饿
2. 循环等待cpu有可能飙升
> 优点: <br>
1. 始终在用户态，线程active，不用用户态和内核态来回切换，速度快
```

public class SpinLock {
    private AtomicReference<Thread> cas = new AtomicReference<Thread>();
    public void lock() {
        Thread current = Thread.currentThread();
        // 利用CAS
        while (!cas.compareAndSet(null, current)) {
            // DO nothing
        }
    }
    public void unlock() {
        Thread current = Thread.currentThread();
        cas.compareAndSet(current, null);
    }
}
```
#### TicketLock解决不公平问题
```
public class TicketLockV2 {
    /**
     * 服务号
     */
    private AtomicInteger serviceNum = new AtomicInteger();
    /**
     * 排队号
     */
    private AtomicInteger ticketNum = new AtomicInteger();
    /**
     * 新增一个ThreadLocal，用于存储每个线程的排队号
     */
    private ThreadLocal<Integer> ticketNumHolder = new ThreadLocal<Integer>();
    public void lock() {
        int currentTicketNum = ticketNum.incrementAndGet();
        // 获取锁的时候，将当前线程的排队号保存起来
        ticketNumHolder.set(currentTicketNum);
        while (currentTicketNum != serviceNum.get()) {
            // Do nothing
        }
    }
    public void unlock() {
        // 释放锁，从ThreadLocal中获取当前线程的排队号
        Integer currentTickNum = ticketNumHolder.get();
        serviceNum.compareAndSet(currentTickNum, currentTickNum + 1);
    }
}
```
### Vecotr/ArrayList/LinkedList区别
1. 三者都是实现了List接口
2. arrayList数据结构是数组，支持随机访问，线程不安全
3. LinkedList数据结构是双向链表，线程不安全
4. vector数据结构是数组，支持随机访问，通过synchronized关键字作用于方法的方式实现线程安全
### HashMap/HashTable/LinkedHashMap/TreeMap
1. 都是实现了Map接口
2. HashMap 1.8以后数据结构: 数组+链表+红黑树， 线程不安全
3. HashTable 数据结构: 数组+链表， 通过synchronized实现线程安全
4. LinkedHashMap 继承HashMap 数据结构: 数组+链表+红黑树，同时维护双向链表，保证插入顺序；参考链接: https://www.imooc.com/article/22931
5. TreeMap 数据结构：红黑树, 实现了SortedMap 使得TreeMap有能按照key排序的能力，默认是升序
### HashSet/LinkedHashSet/TreeSet
1. 三者都实现了Set接口
2. HashSet底层是HashMap实现
3. LinkedHashSet是HashSet的子类
4. TreeSet底层是红黑树实现，底层是TreeMap
### ConcurrentHashMap
1. jdk 1.7以前用分段锁来保证线程安全
2. jdk 1.8后采用 CAS 和 synchronized 来保证线程安全，数据结构和HashMap类似，只锁红黑树或者Node链表的首节点，来保证线程安全
### 装箱和拆箱
> 装箱:将基础类型转换封装类型，如通过调用Integer.valueOf实现；拆箱:将封装类型转换为基础类型，如通过Integer.intValue实现。
```
public class Main {
    public static void main(String[] args) {
         
        Integer i = 10;
        int n = i;
    }
}
```
> 参考链接: https://www.cnblogs.com/dolphin0520/p/3780005.html
## 双亲委派机制
> 当一个类收到加载类请求时，不会立马去自己加载，而是委派给父类加载，如果父类不能处理，则自己加载；
## 类加载器
1. 启动类加载器：加载系统核心类
2. 扩展类加载器：加载java扩展类
3. 系统类加载器：通过classpath去加载java类
4. 用户自定义加载器
## TODO
1. MESI(缓存一致性协议)
> volatile 保证线程可见性，8大原子操作，缓存一致性，总线嗅探，总线嗅探到变量被修改，那么其他线程对于该变量的使用缓存失效；
2. AQS
> state, CLH变体队列，LockSupport.park和LockSupport.unpark
3. 
