ConcurrentHashMap是Java5中新增加的一个`线程安全`的Map集合，可以用来替代*HashTable*。对于ConcurrentHashMap是如何提高其效率的，可能大多人只是知道它`使用了多个锁代替HashTable中的单个锁`，也就是`锁分离技术（Lock Stripping）`。

实际上，ConcurrentHashMap对提高并发方面的优化，还有一些其它的技巧在里面（*比如你是否知道在get操作的时候，它是否也使用了锁来保护？*）。


## ConcurrentMap接口

![ConcurrentMap](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/2.JPG)

> 提供其他*原子putIfAbsent、remove、replace* 方法的Map。 内存一致性效果：当存在其他并发 collection 时，将对象放入 ConcurrentMap 之前的线程中的操作 happen-before 随后通过另一线程从 ConcurrentMap 中访问或移除该元素的操作。

我们不关心ConcurrentMap中新增的接口，重点理解一下内存一致性效果中的“*happens-before*”是怎么回事。因为要想从根本上讲明白，这个是无法避开的。这又不得不从*Java内存模型*来谈起了。


## Java 内存模型

由于 ConcurrentHashMap 是建立在 Java 内存模型基础上的，为了更好的理解 ConcurrentHashMap，让我们首先来了解一下 Java 的内存模型。

> Java 语言的内存模型由一些规则组成，这些规则`确定线程对内存的访问如何排序以及何时可以确保它们对线程是可见的`

下面我们将分别介绍 Java 内存模型的重排序，内存可见性和 happens-before 关系。 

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
答案是：**A B C D 都有**
```
A：a=1, b=2  // 都未改变 
B：a=3, b=4  // 都改变了 
C：a=3, b=2  //  a改变了，b未改变 
D：a=1, b=4  //  b改变了，a未改变 
```
上面的A,B,C都好理解，但是D可能会出乎一些人的预料。

一些不了解JMM的同学可能会问`怎么可能 b=4语句会先于 a=3 执行`？<br/>
这是一个`多线程之间内存可见性（Visibility）顺序不一致`的问题。有两种可能会造成上面的D选项。

### 1. 重排序

> Java编译器的重排序(Reording)操作有可能导致执行顺序和代码顺序不一致

#### 关于Reording

> Java语言规范规定了JVM要维护内部线程类似顺序化语义(within-thread as-is-serial semantics)：只要程序的最终结果等同于它在严格的顺序化环境中执行的结果，那么上述所有的行为都是允许的

上面的话是《*Java并发编程实践*》一书中引自Java语言规范的，感觉翻译的不太好。简单的说：`假设代码有两条语句，代码顺序是语句1先于语句2执行；那么只要语句2不依赖于语句1的结果，打乱它们的顺序对最终的结果没有影响的话，那么真正交给CPU去执行时，他们的顺序可以是没有限制的`。可以允许语句2先于语句1被CPU执行，和代码中的顺序不一致。

重排序（Reordering）是JVM针对现代CPU的一种优化，Reordering后的指令会在性能上有很大提升。(不知道这种优化对于多核CPU是否更加明显，也或许和单核多核没有关系。)

因为我们例子中的两条赋值语句，并没有依赖关系，无论谁先谁后结果都是一样的，所以就可能有Reordering的情况，这种情况下，对于其他线程来说就可能造成了`可见性顺序不一致`的问题。

### 2. 内存可见性: 从线程工作内存写回主存时顺序无法保证。

下图描述了JVM中主存和线程工作内存之间的交互：

![内存交互](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/3.jpg)
![内存交互](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/3.jpg)

java语言规范(JLS)中对线程和主存互操作定义了6个行为，分别为*load，save，read，write，assign和use*，这些操作行为`具有原子性，且相互依赖，有明确的调用先后顺序`。这个细节也比较繁琐，我们暂不深入追究。先简单认为线程在修改一个变量时，先拷贝入线程工作内存中，在线程工作内存修改后再写回主存(Main Memery)中。

假设例子中Reording后顺序仍与代码中的顺序一致，那么接下来呢？有意思的事情就发生在`线程把Working Copy Memery中的变量写回Main Memery的时刻`。线程1把变量写回Main Memery的过程对线程2的可见性顺序也是无法保证的。

上面的列子，a=3; b=4; 这两个语句在 Working Copy Memery中执行后，写回主存的过程对于线程2来说同样可能出现先b=4；后a=3；这样的相反顺序。

### 3. Happens-before 关系

正因为上面的那些问题，JMM中一个重要问题就是：`如何让多线程之间，对象的状态对于各线程的“可视性”是顺序一致的`。<br/>
它的解决方式就是 `Happens-before 规则`：

JMM为所有程序内部动作定义了一个*偏序关系*，叫做 *happens-before*。要想保证执行动作B的线程看到动作A的结果（无论A和B是否发生在同一个线程中），A和B之间就必须满足happens-before关系。

我们现在来看一下“Happens-before”规则都有哪些（摘自《Java并发编程实践》）：

1. *程序次序法则*：线程中的每个动作A都happens-before于该线程中的每一个动作B，其中，在程序中，所有的动作B都能出现在A之后。
2. *监视器锁法则*：对一个监视器锁的解锁 happens-before于每一个后续对同一监视器锁的加锁。
3. *volatile变量法则*：对volatile域的写入操作happens-before于每一个后续对同一个域的读写操作。
4. *线程启动法则*：在一个线程里，对Thread.start的调用会happens-before于每个启动线程的动作。
5. *线程终结法则*：线程中的任何动作都happens-before于其他线程检测到这个线程已经终结、或者从Thread.join调用中成功返回，或Thread.isAlive返回false。
6. *中断法则*：一个线程调用另一个线程的interrupt, happens-before于被中断的线程发现中断。
7. *终结法则*：一个对象的构造函数的结束happens-before于这个对象finalizer的开始。
8. *传递性*：如果A happens-before于B，且B happens-before于C，则A happens-before于C

我们重点关注的是2，3，这两条也是我们通常编程中常用的。<br/>
后续分析ConcurrenHashMap时也会看到使用到`锁(ReentrantLock)，Volatile，final`等手段来保证happens-before规则的。

#### ReentrantLock锁

使用加锁方式实现“Happens-before”是最简单，容易理解的。

![Happens-before加锁方式](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/4.jpg)

早期Java中的锁只有最基本的synchronized，它是一种互斥的实现方式。在Java5之后，增加了一些其它锁，比如 *ReentrantLock*，它基本作用和synchronized相似，但提供了更多的操作方式，比如在获取锁时不必像synchronized那样只是傻等，可以`设置定时，轮询，或者中断`，这些方法使得它在获取多个锁的情况可以避免死锁操作。

而我们需要了解的是ReentrantLock的性能相对synchronized来说有很大的提高。（不过据说*Java6*后对synchronized进行了优化，两者已经接近了。）在ConcurrentHashMap中，每个hash区间使用的锁正是`ReentrantLock`。

#### Volatile修饰符

Volatile可以看做一种轻量级的锁，但又和锁有些不同。  

1. 它对于多线程，不是一种互斥（mutex）关系
2. 用volatile修饰的变量，不能保证该变量状态的改变对于其他线程来说是一种“*原子化操作*”。

在Java5之前，JMM对Volatile的定义是：保证读写volatile都直接发生在main memory中，线程的working memory不进行缓存。它只承诺了读和写过程的可见性，并没有对Reording做限制，所以旧的Volatile并不太可靠。在Java5之后，JMM对volatile的语义进行了增强。就是我们看到的volatile变量法则。

#### 原子化操作

那对于“原子化操作”怎么理解呢？看下面例子：
```
private static volatile int nextSerialNum = 0;
 
public static int generateSerialNumber(){
    return nextSerialNum++;
}
```
上面代码中对nextSerialNum使用了volatile来修饰，根据前面“Happens-Before”法则的第三条Volatile变量法则，看似不同线程都会得到一个新的serialNumber。

问题出在了 nextSerialNum++ 这条语句上，它不是一个原子化的，实际上是**read-modify-write**三项操作，这就有可能使得在线程1在write之前，线程2也访问到了nextSerialNum，造成了线程1和线程2得到一样的serialNumber。

所以，在使用Volatile时，需要注意 
 
1. 需不需要互斥
2. 对象状态的改变是不是原子化的

#### final 关键字

不变模式（immutable）是多线程安全里最简单的一种保障方式。因为你拿他没有办法，想改变它也没有机会。<br/>
不变模式主要通过 *final关键字*来限定的。在JMM中final关键字还有特殊的语义。Final域使得确保初始化安全性（initialization safety）成为可能，初始化安全性让不可变形对象不需要同步就能自由地被访问和共享。

### 双重检测锁(DCL)问题

经过前面的了解，下面我们用Happens-Before规则理解一个经典问题：双重检测锁(DCL)为什么在java多线程中不适用？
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

`假设线程1执行完(5)时，线程2正好执行到了(2)` <br/>
看看 new LazySingleton(); 这个语句的执行过程： 它不是一个原子操作，实际是由多个步骤，我们从我们关注的角度简化一下，简单的认为它主要有2步操作好了：  

1. 在内存中分配空间，并将引用指向该内存空间。
2. 执行对象的初始化的逻辑(和操作)，完成对象的构建。

此时因为线程1和线程2没有用同步，他们之间不存在“Happens-Before”规则的约束，所以在线程1创建LazySingleton对象的 1),2)这两个步骤对于线程2来说会有可能出现1)可见，2)不可见,造成了线程2获取到了一个未创建完整的lazySingleton对象引用，为后边埋下隐患。

具体问题可查看[双重检查加锁单例模式](http://blog.csdn.net/u013673976/article/details/43819425)

之所以这里举到 DCL这个例子，是因为我们后边分析ConcurrentHashMap时，也会遇到相似的情况。<br/>
对于对象的创建，出于乐观考虑，两个线程之间没有用“Happens-Before规则来约束”另一个线程可能会得到一个未创建完整的对象，这种情况必须要检测，后续分析ConcurrentHashMap时再讨论。


## ConcurrentHashMap

![ConcurrentHashMap](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/1.JPG)

ConcurrentHashMap 在默认并发级别会创建包含 16 个 Segment 对象的数组。每个 Segment 的成员对象 table 包含若干个散列表的桶。每个桶是由 *HashEntry* 链接起来的一个*链表*。如果键能均匀散列，每个 Segment 大约守护整个散列表中桶总数的 1/16。

插入数据后ConcurrentHashMap 的结构大致为：

![ConcurrentHashMap简单结构](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/5.jpg)

我们关注的操作有：`get，put，remove` 这3个操作。

对于哈希表，Java中采用`链表`的方式来解决hash冲突的。一个HashMap的数据结构看起来类似下图：

![HashMap结构](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/6.jpg)

实现了同步的HashTable也是这样的结构，它的同步使用 *锁（synchronized）*来保证的，并且所有同步操作使用的是`同一个锁对象`。这样若有n个线程同时在get时，这n个线程要 *串行*的等待来获取锁。

ConcurrentHashMap中对这个数据结构，针对并发稍微做了一点调整。它把`区间按照并发级别(concurrentLevel)，分成了若干个segment。默认情况下内部按并发级别为16来创建`。对于每个segment的容量，默认情况也是16。当然并发级别(concurrentLevel)和每个段(segment)的初始容量都是可以通过构造函数设定的。
```
public class ConcurrentHashMap<K, V> extends AbstractMap<K, V> 
    implements ConcurrentMap<K, V>, Serializable { 
    / 
     * 散列映射表的默认初始容量为 16，即初始默认为 16 个桶
     * 在构造函数中没有指定这个参数时，使用本参数
     */ 
    static final 	 int DEFAULT_INITIAL_CAPACITY= 16; 
    /
     * 散列映射表的默认装载因子为 0.75，
     * 该值是 table 中包含的 HashEntry 元素的个数与table 数组长度的比值
     * 当 table 中包含的 HashEntry 元素的个数超过了 table 数组的长度与装载因子的乘积时
     * 将触发再散列
     * 在构造函数中没有指定这个参数时，使用本参数
     */ 
    static final float DEFAULT_LOAD_FACTOR= 0.75f; 
    / 
     * 散列表的默认并发级别为 16。该值表示当前更新线程的估计数
     * 在构造函数中没有指定这个参数时，使用本参数
     */ 
    static final int DEFAULT_CONCURRENCY_LEVEL= 16; 
    /
     * segments 的掩码值
     * key 的散列码的高位用来选择具体的 segment 
     */ 
    final int segmentMask; 
    / 
     * 偏移量
     */ 
    final int segmentShift; 
    / 
     * 由 Segment 对象组成的数组
     */ 
    final Segment<K,V>[] segments; 
    / 
     * 创建一个带有指定初始容量、加载因子和并发级别的新的空映射。
     */ 
    public ConcurrentHashMap(int initialCapacity, float loadFactor, 
        int concurrencyLevel) { 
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

    /
     * 创建一个带有默认初始容量 (16)、默认加载因子 (0.75) 和 默认并发级别 (16) 的空散列映射表。
     */ 
    public ConcurrentHashMap() { 
        // 使用三个默认参数，调用上面重载的构造函数来创建空散列映射表
        this(DEFAULT_INITIAL_CAPACITY, DEFAULT_LOAD_FACTOR, DEFAULT_CONCURRENCY_LEVEL); 
    }
}
```

创建好默认的ConcurrentHashMap之后，它的结构大致如下图：

![ConcurrentHashMap结构](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/7.jpg)

看起来只是把以前HashTable的一个hash bucket创建了16份而已。有什么特别的吗？没啥特别的。

继续看每个segment是怎么定义的：
```
static final class Segment<K,V> extends ReentrantLock implements Serializable
```
`Segment继承了ReentrantLock，表明每个segment都可以当做一个锁`。（ReentrantLock前文已经提到，不了解的话就把当做synchronized的替代者吧。这样对每个segment中的数据需要同步操作的话都是使用每个segment容器对象自身的锁来实现。只有对全局需要改变时锁定的是所有的segment。

这种做法，就称之为“`分离锁（lock striping）`”。有必要对“分拆锁”和“分离锁”的概念描述一下（摘自《Java并发编程实践》）：

+ *分拆锁(lock spliting)*就是若原先的程序中多处逻辑都采用同一个锁，但各个逻辑之间又相互独立，就可以拆(Spliting)为使用多个锁，每个锁守护不同的逻辑。 

+ 分拆锁有时候可以被扩展，分成可大可小加锁块的集合，并且它们归属于相互独立的对象，这样的情况就是 *分离锁(lock striping)*。

看上去，单是这样就已经能大大提高多线程并发的性能了。还没完，继续看我们关注的get,put,remove这三个函数怎么保证数据同步的。


### get()方法

```
public V get(Object key) {
    int hash = hash(key); // throws NullPointerException if key null
    return segmentFor(hash).get(key, hash);
}
```
它`没有使用同步`控制，交给segment去找，再看Segment中的get方法：
```
//Count 变量的声明
transient volatile int count;
```
```
V get(Object key, int hash) {
    if (count != 0) { // read-volatile // ①
        HashEntry<K,V> e = getFirst(hash); 
        while (e != null) {
            if (e.hash == hash && key.equals(e.key)) {
                V v = e.value;
                if (v != null)  // ② 注意这里
                    return v;
                 return readValueUnderLock(e); // recheck
            }
            e = e.next;
         }
     }
    return null;
}
```
它也`没有使用锁`来同步，只是判断获取的entry的value是否为null，`为null时才使用加锁的方式再次去获取`。

这个实现很微妙，没有锁同步的话，靠什么保证同步呢？我们一步步分析。

协调读 - 写线程间的内存可见性的示意图：

![协调读 - 写线程间的内存可见性](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/10.jpg)

第一步，先判断一下 count != 0；count变量`表示segment中存在entry的个数`。如果为0就不用找了。<br/>
假设这个时候恰好另一个线程put或者remove了这个segment中的一个entry，会不会导致两个线程看到的count值不一致呢？<br/>
看一下count变量的定义： `transient volatile int count;`<br/>
它使用了volatile来修改。我们前文说过，Java5之后，JMM实现了对volatile的保证：对volatile域的写入操作happens-before于每一个后续对同一个域的读写操作。<br/>
所以，每次判断count变量的时候，即使恰好其他线程改变了segment也会体现出来。<br/>

第二步，获取到要该key所在segment中的索引地址，如果该地址有相同的hash对象，顺着链表一直比较下去找到该entry。当找到entry的时候，先做了一次比较： if(v != null) 在注释 ② 的地方。这是为何呢？

考虑一下，如果这个时候，另一个线程恰好新增/删除了entry，或者改变了entry的value，会如何？

先看一下HashEntry类结构。<br/>
HashEntry 类的定义
```
static final class HashEntry<K,V> {
    final K key;
    final int hash;
    volatile V value;
    final HashEntry<K,V> next;
    。。。
}
```
除了 value，其它成员都是final修饰的，也就是说value可以被改变，其它都不可以改变，包括指向下一个HashEntry的next也不能被改变。（那删除一个entry时怎么办？后续会讲到。）

#### 1.在get代码的①和②之间，另一个线程新增了一个entry

如果另一个线程新增的这个entry又恰好是我们要get的，这事儿就比较微妙了。

下图大致描述了put 一个新的entry的过程。

![put 一个新的entry](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/8.jpg)

因为每个HashEntry中的next也是final的，`没法对链表最后一个元素增加一个后续entry`, 所以新增一个entry的实现方式只能`通过头结点来插入`了。

newEntry对象是通过 new HashEntry(K k , V v, HashEntry next) 来创建的。如果另一个线程刚好new 这个对象时，当前线程来get它。因为没有同步，就可能会出现当前线程得到的newEntry对象是一个没有完全构造好的对象引用。

回想一下我们之前讨论的DCL的问题，这里也一样，没有锁同步的话，new 一个对象对于多线程看到这个对象的状态是没有保障的，这里同样`有可能一个线程new这个对象的时候还没有执行完构造函数就被另一个线程得到这个对象引用`。<br/>
所以才需要判断一下：if (v != null) 如果确实是一个不完整的对象，则`使用锁的方式再次get一次`。

有没有可能会put进一个value为null的entry？ 不会的，已经做了检查，这种情况会抛出异常，所以 ②处的判断完全是出于对多线程下访问一个new出来的对象的状态检测。

#### 2.在get代码的①和②之间，另一个线程修改了一个entry的value

value是用volitale修饰的，可以保证读取时获取到的是修改后的值。

#### 3.在get代码的①之后，另一个线程删除了一个entry

假设我们的链表元素是：e1-> e2 -> e3 -> e4 我们要删除 e3这个entry，因为HashEntry中next的不可变，所以我们无法直接把e2的next指向e4，而是`将要删除的节点之前的节点复制一份，形成新的链表`。

它的实现大致如下图所示：

![删除数据](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/9.jpg)

如果我们get的也恰巧是e3，可能我们顺着链表刚找到e1，这时另一个线程就执行了删除e3的操作，而我们线程还会继续沿着旧的链表（删除时会将删除节点之前的数据复制一份到新的HashEntry中）找到e3返回。这里没有办法实时保证了。

我们第①处就判断了count变量，它保障了在 ①处能看到其他线程修改后的。①之后到②之间，如果再次发生了其他线程再删除了entry节点，就没法保证看到最新的了。

不过这也没什么关系，即使我们返回e3的时候，它被其他线程删除了，暴漏出去的e3也不会对我们新的链表造成影响。

这其实是一种乐观设计，设计者`假设 ①之后到②之间 发生被其它线程增、删、改的操作可能性很小`，所以不采用同步设计，而是采用了事后（其它线程这期间也来操作，并且可能发生非安全事件）弥补的方式。<br/>
而因为其他线程的“改”和“删”对我们的数据都不会造成影响，所以只有对“新增”操作进行了安全检查，就是②处的非null检查，如果确认不安全事件发生，则采用加锁的方式再次get。

这样做减少了使用互斥锁对并发性能的影响。可能有人怀疑remove操作中复制链表的方式是否代价太大，这里我没有深入比较，不过既然Java5中这么实现，我想new一个对象的代价应该已经没有早期认为的那么严重。

> 我们还需要知道一点，ConcurrentHashMap的迭代器不是Fast-Fail的方式，所以在迭代的过程中别其他线程添加/删除了元素，不会抛出异常，也不
能体现出元素的改动。但也没有关系，因为每个entry的成员除了value都是final修饰的，暴漏出去也不会对其他元素造成影响。

### put()方法

> 对于put和remove操作，是使用锁同步(用分离锁实现多个线程间的并发写操作)来进行的，不过是用的ReentrantLock而不是synchronized，性能上要更高一些。

在 ConcurrentHashMap 中，线程对映射表做读操作时，一般情况下不需要加锁就可以完成，对容器做结构性修改的操作才需要加锁。下面以 put 操作为例说明对 ConcurrentHashMap 做结构性修改的过程。

首先，根据 key 计算出对应的 hash 值：
```
public V put(K key, V value) { 
    if (value == null)          //ConcurrentHashMap 中不允许用 null 作为映射值
        throw new NullPointerException(); 
    int hash = hash(key.hashCode());        // 计算键对应的散列码
    // 根据散列码找到对应的 Segment 
    return segmentFor(hash).put(key, hash, value, false); 
 }
```
然后，根据 hash 值找到对应的Segment 对象：
```
/` 
 * 使用 key 的散列码来得到 segments 数组中对应的 Segment 
 */ 
final Segment<K,V> segmentFor(int hash) { 
    // 将散列值右移 segmentShift 个位，并在高位填充 0 
    // 然后把得到的值与 segmentMask 相“与”
    // 从而得到 hash 值对应的 segments 数组的下标值
    // 最后根据下标值返回散列码对应的 Segment 对象
    return segments[(hash >>> segmentShift) & segmentMask]; 
 }
```
最后，在这个 Segment 中执行具体的 put 操作：
```
V put(K key, int hash, V value, boolean onlyIfAbsent) { 
    lock();  // 加锁，这里是`锁定某个 Segment 对象而非整个 ConcurrentHashMap` 
    try { 
        int c = count; 
        if (c++ > threshold)     // 如果超过再散列的阈值
            rehash();              // 执行再散列，table 数组的长度将扩充一倍

        HashEntry<K,V>[] tab = table; 
        // 把散列码值与 table 数组的长度减 1 的值相“与”
        // 得到该散列码对应的 table 数组的下标值
        int index = hash & (tab.length - 1); 
        // 找到散列码对应的具体的那个桶
        HashEntry<K,V> first = tab[index]; 

        HashEntry<K,V> e = first; 
        while (e != null && (e.hash != hash || !key.equals(e.key))) 
            e = e.next; 
        
        V oldValue; 
        if (e != null) {            // 如果键 / 值对以经存在
            oldValue = e.value; 
            if (!onlyIfAbsent) 
                e.value = value;    // 设置 value 值
        } else {                        // 键 / 值对不存在 
            oldValue = null; 
            ++modCount;         // 要添加新节点到链表中，所以 modCont 要加 1  
            // 创建新节点，并添加到链表的头部 
            tab[index] = new HashEntry<K,V>(key, hash, first, value); 
            count = c;               // 写 count 变量
        } 
        return oldValue; 
    } finally { 
        unlock();                     // 解锁
    }
}
```
注意：这里的加锁操作是针对（键的 hash 值对应的）某个具体的 `Segment`，`锁定的是该 Segment 而不是整个 ConcurrentHashMap`。因为插入键 / 值对操作只是在这个 Segment 包含的某个桶中完成，不需要锁定整个ConcurrentHashMap。此时，其他写线程对另外 15 个Segment 的加锁并不会因为当前线程对这个 Segment 的加锁而阻塞。同时，所有读线程几乎不会因本线程的加锁而阻塞（除非读线程刚好读到这个 `Segment 中某个 HashEntry 的 value 域的值为 null`，此时需要加锁后重新读取该值）。

相比较于 HashTable 和由同步包装器包装的 HashMap每次只能有一个线程执行读或写操作，ConcurrentHashMap 在并发访问性能上有了质的提高。在理想状态下，ConcurrentHashMap 可以支持 16 个线程执行并发写操作（如果并发级别设置为 16），及任意数量线程的读操作。

### 用 HashEntery 对象的不变性来降低读操作对加锁的需求

在代码清单“HashEntry 类的定义”中我们可以看到，HashEntry 中的 `key，hash，next` 都声明为 *final 类型*。这意味着，不能把节点添加到链接的中间和尾部，也不能在链接的中间和尾部删除节点。这个特性可以保证：在访问某个节点时，这个节点之后的链接不会被改变。这个特性可以`大大降低处理链表时的复杂性`。

同时，HashEntry 类的 value 域被声明为 Volatile 型，Java 的内存模型可以保证：某个写线程对 value 域的写入马上可以被后续的某个读线程“看”到。在 ConcurrentHashMap 中，`不允许用 null 作为键和值`，当读线程读到某个 HashEntry 的 value 域的值为 null 时，便知道产生了冲突——发生了重排序现象，需要加锁后重新读入这个 value 值。这些特性互相配合，使得读线程即使在不加锁状态下，也能正确访问 ConcurrentHashMap。

下面我们分别来分析线程写入的两种情形：对散列表做`非结构性修改`的操作和对散列表做`结构性修改`的操作。

1.*非结构性修改操作*：只是更改某个 HashEntry 的 value 域的值。  

由于对 Volatile 变量的写入操作将与随后对这个变量的读操作进行同步。当一个写线程修改了某个 HashEntry 的 value 域后，另一个读线程读这个值域，Java 内存模型能够保证读线程读取的一定是更新后的值。所以，写线程对链表的非结构性修改能够被后续不加锁的读线程“看到”。

2.*结构性修改操作：实质上是对某个桶指向的链表做结构性修改。

如果能够确保：在读线程遍历一个链表期间，写线程对这个链表所做的结构性修改不影响读线程继续正常遍历这个链表。那么写/读线程之间就可以安全并发访问这个 ConcurrentHashMap。

> 从上面的代码清单“在 Segment 中执行具体的 put 操作”中，我们可以看出：put 操作如果需要插入一个新节点到链表中时, 会在链表头部插入这个新节点。此时，链表中的原有节点的链接并没有被修改。也就是说：`插入新健 / 值对到链表中的操作不会影响读线程正常遍历这个链表`。

### remove()方法

下面来分析 remove 操作，先让我们来看看 remove 操作的源代码实现。
```
V remove(Object key, int hash, Object value) {
    lock();
    try {
        int c = count - 1;
        HashEntry<K,V>[] tab = table;
        int index = hash & (tab.length - 1);
        HashEntry<K,V> first = tab[index];
        HashEntry<K,V> e = first;
        while (e != null && (e.hash != hash || !key.equals(e.key)))
            e = e.next;

        V oldValue = null;
        if (e != null) {
            V v = e.value;
            if (value == null || value.equals(v)) {
                oldValue = v;
                // All entries following removed node can stay
                // in list, but all preceding ones need to be
                // cloned.
                ++modCount;
                HashEntry<K,V> newFirst = e.next;
                for (HashEntry<K,V> p = first; p != e; p = p.next)
                    newFirst = new HashEntry<K,V>(p.key, p.hash, newFirst, p.value);
                    
                tab[index] = newFirst;
                count = c; // write-volatile
            }
        }
        return oldValue;
    } finally {
        unlock();
    }
}
```
和 get 操作一样，首先`根据散列码找到具体的链表；然后遍历这个链表找到要删除的节点；最后把待删除节点之后的所有节点原样保留在新链表中，把待删除节点之前的每个节点克隆到新链表中`。

下面通过图例来说明 remove 操作。假设写线程执行 remove 操作，要删除链表的 C 节点，另一个读线程同时正在遍历这个链表。

执行删除之前的原链表：

![删除之前的原链表](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/12.jpg)

执行删除之后的新链表：

![删除之后的新链表](https://github.com/wenhao90/Java/blob/master/images/ConcurrentHashMap_srouce/13.jpg)

从上图可以看出，删除节点 C 之后的所有节点原样保留到新链表中；删除节点 C 之前的每个节点被克隆到新链表中，注意：`它们在新链表中的链接顺序被反转了。`<br/>
在执行 remove 操作时，原始链表并没有被修改，也就是说：`读线程不会受同时执行 remove 操作的并发写线程的干扰。`<br/>

> 综合上面的分析我们可以看出，写线程对某个链表的结构性修改不会影响其他的并发读线程对这个链表的遍历访问。


## ConcurrentHashMap 实现高并发的总结

#### 基于通常情形而优化

在实际的应用中，散列表一般的应用场景是：`除了少数插入操作和删除操作外，绝大多数都是读取操作`，而且读操作在大多数时候都是成功的。正是基于这个前提，ConcurrentHashMap 针对读操作做了大量的优化。通过 `HashEntry 对象的不变性`和用 `volatile 型变量协调线程间的内存可见性`，使得大多数时候，读操作不需要加锁就可以正确获得值。这个特性使得 ConcurrentHashMap 的并发性能在分离锁的基础上又有了近一步的提高。

#### 总结

`ConcurrentHashMap 是一个并发散列映射表的实现，它允许完全并发的读取，并且支持给定数量的并发更新。`

相比于 *HashTable* 和用同步包装器包装的 *HashMap(Collections.synchronizedMap(new HashMap()))*，ConcurrentHashMap 拥有更高的并发性。在 HashTable 和由同步包装器包装的 HashMap 中，使用一个*全局的锁*来同步不同线程间的并发访问。`同一时间点，只能有一个线程持有锁，也就是说在同一时间点，只能有一个线程能访问容器`。这虽然保证多线程间的安全并发访问，但同时也导致对容器的访问变成 *串行化*的了。

在使用锁来协调多线程间并发访问的模式下，减小对锁的竞争可以有效提高并发性。有两种方式可以减小对锁的竞争：

1. 减小请求同一个锁的频率
2. 减少持有锁的时间

ConcurrentHashMap 的高并发性主要来自于三个方面

1. 用分离锁减小了请求同一个锁的频率,实现多个线程间的更深层次的共享访问。
2. 用 HashEntery 对象的不变性来降低执行读操作的线程在遍历链表期间对加锁的需求。
3. 通过对同一个 Volatile 变量的写/读访问，协调不同线程间写/读操作的内存可见性。


原文链接：  
http://www.importnew.com/21781.html <br/>
http://www.ibm.com/developerworks/cn/java/java-lo-concurrenthashmap/