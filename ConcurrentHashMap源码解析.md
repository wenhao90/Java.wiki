ConcurrentHashMap是Java5中新增加的一个**线程安全**的Map集合，可以用来**替代HashTable**。对于ConcurrentHashMap是如何提高其效率的，可能大多人只是知道它**使用了多个锁代替HashTable中的单个锁**，也就是**锁分离技术（Lock Stripping）**。<br/>
实际上，ConcurrentHashMap对提高并发方面的优化，还有一些其它的技巧在里面（比如你是否知道在get操作的时候，它是否也使用了锁来保护？）。

## ConcurrentMap

> 提供其他原子 putIfAbsent、remove、replace 方法的 Map。 内存一致性效果：当存在其他并发 collection 时，将对象放入 ConcurrentMap 之前的线程中的操作 happen-before 随后通过另一线程从 ConcurrentMap 中访问或移除该元素的操作。

我们不关心ConcurrentMap中新增的接口，重点理解一下内存一致性效果中的“**happens-before**”是怎么回事。因为要想从根本上讲明白，这个是无法避开的。这又不得不从**Java存储模型**来谈起了。

## Java 内存模型

由于 ConcurrentHashMap 是建立在 Java 内存模型基础上的，为了更好的理解 ConcurrentHashMap，让我们首先来了解一下 Java 的内存模型。<br/>
Java 语言的内存模型由一些规则组成，这些规则**确定线程对内存的访问如何排序以及何时可以确保它们对线程是可见的**。下面我们将分别介绍 Java 内存模型的重排序，内存可见性和 happens-before 关系。 

在解释规则前，先来看一段多线程访问数据的代码例子：
```
public class Test1 {
    private int a=1, b=2;
    public void foo(){  // 线程1 
        a=3;
        b=4;
    }
    public int getA(){ // 线程2
        return a;
    }    
    public int getB(){ // 线程2
        return b;
    }
}
```
上面的代码，当线程1执行foo方法的时候，线程2访问getA和getB会得到什么样的结果？ <br/>
答案是：A B C D 都有
```
A：a=1, b=2  // 都未改变 
B：a=3, b=4  // 都改变了 
C：a=3, b=2  //  a改变了，b未改变 
D：a=1, b=4  //  b改变了，a未改变 
```
上面的A,B,C都好理解，但是D可能会出乎一些人的预料。

一些不了解JMM的同学可能会问**怎么可能 b=4语句会先于 a=3 执行**？
这是一个**多线程之间内存可见性（Visibility）顺序不一致**的问题。有两种可能会造成上面的D选项。

## 1. Java编译器的**重排序(Reording)操作**有可能导致**执行顺序和代码顺序**不一致（**重排序**）。

######关于Reording：
> Java语言规范规定了JVM要维护内部线程类似顺序化语义(within-thread as-is-serial semantics)：只要程序的最终结果等同于它在严格的顺序化环境中执行的结果，那么上述所有的行为都是允许的。

上面的话是《**Java并发编程实践**》一书中引自Java语言规范的，感觉翻译的不太好。简单的说：**假设代码有两条语句，代码顺序是语句1先于语句2执行；那么只要语句2不依赖于语句1的结果，打乱它们的顺序对最终的结果没有影响的话，那么真正交给CPU去执行时，他们的顺序可以是没有限制的**。可以允许语句2先于语句1被CPU执行，和代码中的顺序不一致。

**重排序（Reordering）**是JVM针对现代CPU的一种优化，Reordering后的指令会在性能上有很大提升。(不知道这种优化对于多核CPU是否更加明显，也或许和单核多核没有关系。)

因为我们例子中的两条赋值语句，并没有依赖关系，无论谁先谁后结果都是一样的，所以就可能有Reordering的情况，这种情况下，对于其他线程来说就可能造成了**可见性顺序不一致**的问题。

## 2.从线程工作内存写回主存时顺序无法保证（内存可见性）。

下图描述了JVM中主存和线程工作内存之间的交互：

java语言规范(JLS)中对线程和主存互操作定义了6个行为，分别为**load，save，read，write，assign和use**，这些操作行为具有**原子性**，且相互依赖，有明确的调用先后顺序。这个细节也比较繁琐，我们暂不深入追究。先简单认为线程在修改一个变量时，先拷贝入线程工作内存中，在线程工作内存修改后再写回主存(Main Memery)中。

假设例子中Reording后顺序仍与代码中的顺序一致，那么接下来呢？有意思的事情就发生在**线程把Working Copy Memery中的变量写回Main Memery的时刻**。线程1把变量写回Main Memery的过程对线程2的可见性顺序也是无法保证的。<br/>
上面的列子，a=3; b=4; 这两个语句在 Working Copy Memery中执行后，写回主存的过程对于线程2来说同样可能出现先b=4；后a=3；这样的相反顺序。

## 3.Happens-before 关系

正因为上面的那些问题，JMM中一个重要问题就是：如何让多线程之间，对象的状态对于各线程的“可视性”是顺序一致的。它的解决方式就是 **Happens-before 规则**：

JMM为所有程序内部动作定义了一个偏序关系，叫做happens-before。要想保证执行动作B的线程看到动作A的结果（无论A和B是否发生在同一个线程中），A和B之间就必须满足happens-before关系。

我们现在来看一下“Happens-before”规则都有哪些（摘自《Java并发编程实践》）：

① `**程序次序法则**：线程中的每个动作A都happens-before于该线程中的每一个动作B，其中，在程序中，所有的动作B都能出现在A之后。`<br/>
② `**监视器锁法则**：对一个监视器锁的解锁 happens-before于每一个后续对同一监视器锁的加锁。` <br/>
③ `**volatile变量法则**：对volatile域的写入操作happens-before于每一个后续对同一个域的读写操作。`<br/>
④ `**线程启动法则**：在一个线程里，对Thread.start的调用会happens-before于每个启动线程的动作。`<br/>
⑤ `**线程终结法则**：线程中的任何动作都happens-before于其他线程检测到这个线程已经终结、或者从Thread.join调用中成功返回，或Thread.isAlive返回false。`<br/>
⑥ `**中断法则**：一个线程调用另一个线程的interrupt,happens-before于被中断的线程发现中断。`<br/>
⑦ `**终结法则**：一个对象的构造函数的结束happens-before于这个对象finalizer的开始。`<br/>
⑧ `**传递性**：如果A happens-before于B，且B happens-before于C，则A happens-before于C`

我们重点关注的是②，③，这两条也是我们通常编程中常用的。<br/>
后续分析ConcurrenHashMap时也会看到使用到**锁(ReentrantLock)，Volatile，final**等手段来保证happens-before规则的。

使用锁方式实现“Happens-before”是最简单，容易理解的。


#### ReentrantLock锁
早期Java中的锁只有最基本的synchronized，它是一种互斥的实现方式。在Java5之后，增加了一些其它锁，比如**ReentrantLock**，它基本作用和synchronized相似，但提供了更多的操作方式，比如在获取锁时不必像synchronized那样只是傻等，可以**设置定时，轮询，或者中断**，这些方法使得它在获取多个锁的情况可以避免死锁操作。

而我们需要了解的是ReentrantLock的性能相对synchronized来说有很大的提高。（不过据说**Java6**后对synchronized进行了优化，两者已经接近了。）在ConcurrentHashMap中，每个hash区间使用的锁正是**ReentrantLock**。

#### Volatile修饰符
Volatile可以看做一种轻量级的锁，但又和锁有些不同。
1. 它对于多线程，不是一种互斥（mutex）关系。
2. 用volatile修饰的变量，不能保证该变量状态的改变对于其他线程来说是一种“原子化操作”。

在Java5之前，JMM对Volatile的定义是：保证读写volatile都直接发生在main memory中，线程的working memory不进行缓存。它只承诺了读和写过程的可见性，并没有对Reording做限制，所以旧的Volatile并不太可靠。在Java5之后，JMM对volatile的语义进行了增强。就是我们看到的③ volatile变量法则。

#### 原子化操作
那对于“原子化操作”怎么理解呢？看下面例子：
```
private static volatile int nextSerialNum = 0;
 
public static int generateSerialNumber(){
    return nextSerialNum++;
}
```
上面代码中对nextSerialNum使用了volatile来修饰，根据前面“Happens-Before”法则的第三条Volatile变量法则，看似不同线程都会得到一个新的serialNumber。

问题出在了 nextSerialNum++ 这条语句上，它不是一个原子化的，实际上是**read-modify-write**三项操作，这就有可能使得在线程1在write之前，线程2也访问到了nextSerialNum，造成了线程1和线程2得到一样的serialNumber。<br/>
所以，在使用Volatile时，需要注意
1. 需不需要互斥；
2. 对象状态的改变是不是原子化的。

#### final 关键字
不变模式（immutable）是多线程安全里最简单的一种保障方式。因为你拿他没有办法，想改变它也没有机会。<br/>
不变模式主要通过final关键字来限定的。在JMM中final关键字还有特殊的语义。Final域使得确保初始化安全性（initialization safety）成为可能，初始化安全性让不可变形对象不需要同步就能自由地被访问和共享。

### 经过前面的了解，下面我们用Happens-Before规则理解一个经典问题：双重检测锁(DCL)为什么在java中不适用？
```
public class LazySingleton {
    private int someField;
    private static LazySingleton instance;
    private LazySingleton(){
        this.someField = new Random().nextInt(200) + 1; // (1)
    }
    public static LazySingleton getInstance() {
        if (instance == null) {// (2)
            synchronized (LazySingleton.class) { // (3)
              if (instance == null) { // (4)
                instance = new LazySingleton(); // (5)
              }
            }
        }
        return instance; // (6)
    }
    public int getSomeField() {
        return this.someField;  // (7)
    }
}
```
我想简单的用对象创建期间的实际场景来分析一下：（注意，这种场景是我个人的理解，所看的资料也是非官方的，不完全保证正确。如果发现不对请指出。

假设线程1执行完(5)时，线程2正好执行到了(2) <br/>
看看 new LazySingleton(); 这个语句的执行过程： 它不是一个原子操作，实际是由多个步骤，我们从我们关注的角度简化一下，简单的认为它主要有2步操作好了：
1. 在内存中分配空间，并将引用指向该内存空间。
2. 执行对象的初始化的逻辑(和操作)，完成对象的构建。

此时因为线程1和线程2没有用同步，他们之间不存在“Happens-Before”规则的约束，所以在线程1创建LazySingleton对象的 1),2)这两个步骤对于线程2来说会有可能出现1)可见，2)不可见,造成了线程2获取到了一个未创建完整的lazySingleton对象引用，为后边埋下隐患。

之所以这里举到 DCL这个例子，是因为我们后边分析ConcurrentHashMap时，也会遇到相似的情况。<br/>
对于对象的创建，出于乐观考虑，两个线程之间没有用“Happens-Before规则来约束”另一个线程可能会得到一个未创建完整的对象，这种情况必须要检测，后续分析ConcurrentHashMap时再讨论。


## ConcurrentHashMap

ConcurrentHashMap 在默认并发级别会创建包含 16 个 Segment 对象的数组。每个 Segment 的成员对象 table 包含若干个散列表的桶。每个桶是由 **HashEntry** 链接起来的一个**链表**。如果键能均匀散列，每个 Segment 大约守护整个散列表中桶总数的 1/16。

我们关注的操作有：**get，put，remove** 这3个操作。

对于哈希表，Java中采用**链表**的方式来解决hash冲突的。一个HashMap的数据结构看起来类似下图：

实现了同步的HashTable也是这样的结构，它的同步使用**锁（synchronized）**来保证的，并且所有同步操作使用的是**同一个锁对象**。这样若有n个线程同时在get时，这n个线程要**串行**的等待来获取锁。

ConcurrentHashMap中对这个数据结构，针对并发稍微做了一点调整。它把区间按照**并发级别(concurrentLevel)**，分成了若干个**segment**。默认情况下内部按并发级别为16来创建。对于每个segment的容量，默认情况也是16。当然并发级别(concurrentLevel)和每个段(segment)的初始容量都是可以通过构造函数设定的。
```
public class ConcurrentHashMap<K, V> extends AbstractMap<K, V> implements ConcurrentMap<K, V>, Serializable { 
    /** 
     * 散列映射表的默认初始容量为 16，即初始默认为 16 个桶
     * 在构造函数中没有指定这个参数时，使用本参数
     */ 
    static final 	 int DEFAULT_INITIAL_CAPACITY= 16; 
    /** 
     * 散列映射表的默认装载因子为 0.75，该值是 table 中包含的 HashEntry 元素的个数与table 数组长度的比值
     * 当 table 中包含的 HashEntry 元素的个数超过了 table 数组的长度与装载因子的乘积时，将触发再散列
     * 在构造函数中没有指定这个参数时，使用本参数
     */ 
    static final float DEFAULT_LOAD_FACTOR= 0.75f; 
    /** 
     * 散列表的默认并发级别为 16。该值表示当前更新线程的估计数
     * 在构造函数中没有指定这个参数时，使用本参数
     */ 
    static final int DEFAULT_CONCURRENCY_LEVEL= 16; 
    /** 
     * segments 的掩码值
     * key 的散列码的高位用来选择具体的 segment 
     */ 
    final int segmentMask; 
    /** 
     * 偏移量
     */ 
    final int segmentShift; 
    /** 
     * 由 Segment 对象组成的数组
     */ 
    final Segment<K,V>[] segments; 
    /** 
     * 创建一个带有指定初始容量、加载因子和并发级别的新的空映射。
     */ 
    public ConcurrentHashMap(int initialCapacity, float loadFactor, int concurrencyLevel) { 
        if(!(loadFactor > 0) || initialCapacity < 0 || concurrencyLevel <= 0) 
            throw new IllegalArgumentException(); 
        if(concurrencyLevel > MAX_SEGMENTS) 
            concurrencyLevel = MAX_SEGMENTS; 
        // 寻找最佳匹配参数（不小于给定参数的最接近的 2 次幂） 
        int sshift = 0; 
        int ssize = 1; 
        while(ssize < concurrencyLevel) { 
            ++sshift; 
            ssize <<= 1; 
        } 
        segmentShift = 32 - sshift;       // 偏移量值
        segmentMask = ssize - 1;           // 掩码值 
        this.segments = Segment.newArray(ssize);   // 创建数组

        if (initialCapacity > MAXIMUM_CAPACITY) 
            initialCapacity = MAXIMUM_CAPACITY; 
        int c = initialCapacity / ssize; 
        if(c * ssize < initialCapacity) 
            ++c; 
        int cap = 1; 
        while(cap < c) 
            cap <<= 1; 

        // 依次遍历每个数组元素
        for(int i = 0; i < this.segments.length; ++i) 
            // 初始化每个数组元素引用的 Segment 对象
            this.segments[i] = new Segment<K,V>(cap, loadFactor); 
    } 

    /** 
     * 创建一个带有默认初始容量 (16)、默认加载因子 (0.75) 和 默认并发级别 (16) 的空散列映射表。
     */ 
    public ConcurrentHashMap() { 
        // 使用三个默认参数，调用上面重载的构造函数来创建空散列映射表
        this(DEFAULT_INITIAL_CAPACITY, DEFAULT_LOAD_FACTOR, DEFAULT_CONCURRENCY_LEVEL); 
    }
}
```

创建好默认的ConcurrentHashMap之后，它的结构大致如下图：


看起来只是把以前HashTable的一个hash bucket创建了16份而已。有什么特别的吗？没啥特别的。

继续看每个segment是怎么定义的：
```
static final class Segment<K,V> extends **ReentrantLock** implements Serializable
```
Segment继承了ReentrantLock，表明每个segment都可以当做一个锁。（ReentrantLock前文已经提到，不了解的话就把当做synchronized的替代者吧。这样对每个segment中的数据需要同步操作的话都是使用每个segment容器对象自身的锁来实现。只有对全局需要改变时锁定的是所有的segment。

这种做法，就称之为“**分离锁（lock striping）**”。有必要对“分拆锁”和“分离锁”的概念描述一下：

> **分拆锁(lock spliting)**就是若原先的程序中多处逻辑都采用同一个锁，但各个逻辑之间又相互独立，就可以拆(Spliting)为使用多个锁，每个锁守护不同的逻辑。 
> 分拆锁有时候可以被扩展，分成可大可小加锁块的集合，并且它们归属于相互独立的对象，这样的情况就是分离锁(lock striping)。（摘自《Java并发编程实践》）

看上去，单是这样就已经能大大提高多线程并发的性能了。还没完，继续看我们关注的get,put,remove这三个函数怎么保证数据同步的。




































原文链接：  
http://www.importnew.com/21781.html <br/>
http://www.ibm.com/developerworks/cn/java/java-lo-concurrenthashmap/