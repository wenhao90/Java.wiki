## 读者写者问题

读者写者问题（Readers-Writers problem）也是一个经典的并发程序设计问题，是经常出现的一种同步问题。计算机系统中的数据（文件、记录）常被多个进程共享，但其中某些进程可能只要求读数据（称为读者Reader）；另一些进程则要求修改数据（称为写者Writer）。

就共享数据而言，Reader和Writer是两组并发进程共享一组数据区，要求：

1. 允许多个读者同时执行读操作；
2. 不允许读者、写者同时操作；
3.不允许多个写者同时操作。

Reader和Writer的同步问题分为`读者优先、弱写者优先（公平竞争）和强写者优先`三种情况，它们的处理方式不同。

首先我们都只考虑公平竞争的情况下，看看Java有哪些方法可以实现读者写者问题


#### 读写锁(ReentrantReadWriteLock)实现

ReentrantReadWriteLock会使用两把锁来解决问题，一个读锁，一个写锁

线程进入读锁的前提条件：

1. 没有其他线程的写锁，
2. 没有写请求或者有写请求，但调用线程和持有锁的线程是同一个

线程进入写锁的前提条件：

1. 没有其他线程的读锁
2. 没有其他线程的写锁

说到ReentrantReadWriteLock，首先要做的是与ReentrantLock划清界限。它和后者都是单独的实现，彼此之间没有继承或实现的关系。然后就是总结这个锁机制的特性了： 

1. 重入方面其内部的WriteLock可以获取ReadLock，但是反过来ReadLock想要获得WriteLock则永远都不要想。 
2. WriteLock可以降级为ReadLock，顺序是：先获得WriteLock再获得ReadLock，然后释放WriteLock，这时候线程将保持Readlock的持有。
3. ReadLock可以被多个线程持有并且在作用时排斥任何的WriteLock，而WriteLock则是完全的互斥。这一特性最为重要，因为对于高读取频率而相对较低写入的数据结构，使用此类锁同步机制则可以提高并发量。 
4. 不管是ReadLock还是WriteLock都支持Interrupt，语义与ReentrantLock一致。 
5. WriteLock支持Condition并且与ReentrantLock语义一致，而ReadLock则不能使用Condition，否则抛出UnsupportedOperationException异常。 

##### ReentrantReadWriteLock的两个构造函数

```
    public ReentrantReadWriteLock() {
        this(false);
    }

    /**
     * Creates a new {@code ReentrantReadWriteLock} with
     * the given fairness policy.
     *
     * @param fair {@code true} if this lock should use a fair ordering policy
     */
    public ReentrantReadWriteLock(boolean fair) {
        sync = (fair)? new FairSync() : new NonfairSync();
        readerLock = new ReadLock(this);
        writerLock = new WriteLock(this);
    }
```

fair这个参数表示是否是创建一个公平的读写锁，还是非公平的读写锁。也就是抢占式还是非抢占式。

公平和非公平：公平表示获取的锁的顺序是按照线程加锁的顺序来分配获取到锁的线程时最先加锁的线程，是按照FIFO的顺序来分配锁的；非公平表示获取锁的顺序是无需的，后来加锁的线程可能先获得锁，这种情况就导致某些线程可能一直没获取到锁。

公平锁为啥会影响性能，从code上来看看公平锁仅仅是多了一项检查是否在队首会影响性能，如不是，那么又是在什么地方影响的？假如是闯入的线程，会排在队尾并睡觉(parking)等待前任节点唤醒，这样势必会比非公平锁添加很多paking和unparking的操作

一般的应用场景是： 如果有多个读线程，一个写线程，而且写线程在操作的时候需要阻塞读线程，那么此时就需要使用公平锁，要不然可能写线程一直获取不到锁，导致线程饿死。

##### 锁降级

> 重入还允许从写入锁降级为读取锁，其实现方式是：先获取写入锁，然后获取读取锁，最后释放写入锁。但是，从读取锁升级到写入锁是不可能的。

```
rwl.readLock().lock();
if (!cacheValid) {
    // Must release read lock before acquiring write lock
    rwl.readLock().unlock();
    rwl.writeLock().lock();
        
    if (!cacheValid) {
        data = ...
        cacheValid = true;
    }
       
    rwl.readLock().lock();
    rwl.writeLock().unlock(); // 降级：先获取读锁再释放写锁
}
```

##### 代码实现

![]()

#### 信号量(Semaphore)实现

在[Java realization of producer consumer problem](https://github.com/wenhao90/Java/wiki/Java-realization-of-producer-consumer-problem)中介绍了Semaphore的知识

![]()

![]()

单纯使用信号量不能解决读者与写者问题，必须引入计数器count（可以用CountDownLatch代替）对读进程计数；<br/> 
count与wmutex结合使用，使读读能同时进行，读写排斥。

count为0时表示读进程开始，此时写进程阻塞（wmutex被读进程获取），当count不为0时，表示有多个读进程，就不用操作 wmutex了，因为第一个读进程已经获得了 wmutex。<br/>
count表示有多少个读进程在读，每次有一个就+1，读完了-1，当count==0时，表示读进程都结束了。此时 wmutex释放，写进程才有机会获得wmutex。为了使读进程不要一直占有 wmutex，最好让读进程sleep一下，让写进程有机会获得wmutex，使效果更明显。
