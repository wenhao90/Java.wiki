## 生产者消费者问题介绍

![生产者消费者问题](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/1.gif)

生产者消费者问题是研究*多线程程序*时绕不开的经典问题之一，它描述是`有一块缓冲区作为仓库，生产者可以将产品放入仓库，消费者则可以从仓库中取走产品`。

先来看看生产者消费者模型的特点： 

1. 同一时间内只能有一个生产者生产 
2. 同一时间内只能有一个消费者消费 
3. 生产者生产的同时消费者不能消费 
4. 消费者消费的同时生产者不能生产
5. 共享空间空时消费者不能继续消费 
6. 共享空间满时生产者不能继续生产

解决生产者消费者问题的方法可分为两类：

1. 采用某种机制保护生产者和消费者之间的*同步*；
2. 在生产者和消费者之间建立一个*管道*。

第一种方式有较高的效率，并且易于实现，代码的可控制性较好，属于常用的模式。第二种管道缓冲区不易控制，被传输数据对象不易于封装等，实用性不强。


## 解决方案

> 同步问题核心在于：如何保证同一资源被多个线程并发访问时的完整性。

常用的同步方法是`采用信号或加锁机制，保证资源在任意时刻至多被一个线程访问`。Java语言在多线程编程上实现了完全对象化，提供了对同步机制的良好支持。

在Java中一共有五种方法支持同步，其中前四个是同步方法，一个是管道方法。

+ wait()/notifyAll()方法
+ await()/signalAll()方法
+ BlockingQueue阻塞队列方法
+ Semaphore方法
+ PipedInputStream/PipedOutputStream

#### wait()/notifyAll()方法

wait()/nofity()方法是基类Object的两个方法，也就意味着所有Java类都会拥有这两个方法，这样，我们就可以为任何对象实现同步机制。

+ wait()方法：当缓冲区已满/空时，生产者消费者线程停止自己的执行，放弃锁，使自己处于等等状态，让其他线程执行。
+ notifyAll()方法：当生产者消费者向缓冲区放入/取出一个产品时，向其他等待的线程发出可执行的通知，同时放弃锁，使自己处于等待状态。

使用wait()/notifyAll()方法实现的代码如下：

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/2.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/3.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/5.JPG)

代码简介：

+ 使用synchronized进行同步, 值的注意的是，不能使用两个锁去锁住数据区(仓库)，因为同一时间只有一个能操作仓库 
+ 生产者生产时先检查仓库是否已满, 如果满, 则生产线程进入等待状态 
+ 消费者消费时先检查仓库是否已空, 如果空, 则消费线程进入等待状态

> 需要注意的是，用什么加锁就用什么notify和wait，实例中使用的是LOCK

#### await()/signalAll()方法

首先，我们先来看看await()/signalAll()与wait()/notifyAll()的区别：

1. wait()和notifyAll()必须在synchronized的代码块中使用，因为只有在获取当前对象的锁时才能进行这两个操作，否则会报异常，而await()和signal()一般与Lock()配合使用。
2. wait是Object的方法，而await只有部分类有，如Condition。
3. await()/signalAll()和新引入的锁定机制Lock直接挂钩，具有更大的灵活性。

###### 对synchronized的改进

那么为什么有了synchronized还要提出Lock呢？

synchronized并不完美，它有一些功能性的限制。比如它`无法中断一个正在等候获得锁的线程，也无法通过投票得到锁，如果不想等下去，也就没法得到锁。synchronized还要求锁的释放只能在与获得锁所在的堆栈帧相同的堆栈帧中进行`，多数情况下，这没问题（而且与异常处理交互得很好），但是，确实存在一些非块结构的锁定更合适的情况。

###### ReentrantLock 类

*java.util.concurrent.lock* 中的 Lock 框架是锁定的一个抽象，它允许把锁定的实现作为 Java 类，而不是作为语言的特性来实现(更加面向对象)。这就为 Lock 的多种实现留下了空间，各种实现可能有不同的调度算法、性能特性或者锁定语义。 

ReentrantLock 类实现了 Lock ，它拥有与 synchronized 相同的并发性和内存语义，但是`添加了类似锁投票、定时锁等候和可中断锁等候`的一些特性。此外，它还提供了在激烈争用情况下更佳的性能。（换句话说，当许多线程都想访问共享资源时，JVM 可以花更少的时候来调度线程，把更多时间用在执行线程上。）

ReentrantLock 意味着什么呢？简单来说，它`有一个与锁相关的获取计数器，如果拥有锁的某个线程再次得到锁，那么获取计数器就加1，然后锁需要被释放两次才能获得真正释放(重入锁)`。这模仿了 synchronized 的语义；如果线程进入由线程已经拥有的监控器保护的 synchronized 块，就允许线程继续进行，当线程退出第二个（或者后续） synchronized 块的时候，不释放锁，只有线程退出它进入的监控器保护的第一个synchronized 块时，才释放锁。

简单解释下重入锁：
```
public class Child extends Father implements Runnable{
    	final static Child child = new Child();//为了保证锁唯一
    
    	public static void main(String[] args) {
        		for (int i = 0; i < 50; i++) {
            			new Thread(child).start();
        		}
	    }

    	public synchronized void doSomething() {
    		    System.out.println("1child.doSomething()");
        		doOtherThing(); // 调用自己类中其他的synchronized方法
    	}

    	private synchronized void doOtherThing() {
    		    super.doSomething(); // 调用父类的synchronized方法
        		System.out.println("3child.doAnotherThing()");
	    }

    	@Override
    	public void run() {
        		child.doSomething();
    	}
}

class Father {
    	public synchronized void doSomething() {
        		System.out.println("2father.doSomething()");
	    }
}
```
上述代码的锁都是child对象，当执行child.doSomething时，该线程获得child对象的锁，在doSomething方法内执行doAnotherThing时再次请求child对象的锁，因为synchronized是重入锁，所以可以得到该锁，继续在doAnotherThing里执行父类的doSomething方法时第三次请求child对象的锁，同理可得到，如果不是重入锁的话，那这后面这两次请求锁将会被一直阻塞，从而导致死锁。

在查看下面代码示例时，可以看到 Lock 和 synchronized 有一点明显的区别 —— `lock 必须在 finally 块中释放`。否则，如果受保护的代码将抛出异常，锁就有可能永远得不到释放！这一点区别看起来可能没什么，但是实际上，它极为重要。忘记在 finally 块中释放锁，可能会在程序中留下一个定时炸弹，当有一天炸弹爆炸时，您要花费很大力气才有找到源头在哪。而`使用synchronized，JVM 将确保锁会获得自动释放`。
```
Lock lock = new ReentrantLock();
lock.lock();
try { 
  // update object state
}finally {
  lock.unlock(); 
}
```
除此之外，与目前的 synchronized 实现相比，`争用下的 ReentrantLock 实现更具可伸缩性`。（在未来的 JVM 版本中，synchronized 的争用性能很有可能会获得提高。）这意味着当许多线程都在争用同一个锁时，使用 ReentrantLock 的总体开支通常要比 synchronized 少得多。

###### 什么时候选择用 ReentrantLock 代替 synchronized

在 Java1.5 中，synchronized 是性能低效的。因为这是一个重量级操作，需要调用操作接口，导致有可能加锁消耗的系统时间比加锁以外的操作还多。相比之下使用 Java 提供的 Lock 对象，性能更高一些。但是到了 Java1.6，发生了变化。synchronized 在语义上很清晰，可以进行很多优化，有`适应自旋，锁消除，锁粗化，轻量级锁，偏向锁`等等。导致在 Java1.6 上 synchronized 的性能并不比 Lock 差。官方也表示，他们也更支持 synchronized，在未来的版本中还有优化余地。

所以在确实需要一些 synchronized 所没有的特性的时候，比如`时间锁等候、可中断锁等候、无块结构锁、多个条件变量或者锁投票`使用ReentrantLock。ReentrantLock 还具有可伸缩性的好处，应当在高度争用的情况下使用它，但是请记住，大多数 synchronized 块几乎从来没有出现过争用，所以可以把高度争用放在一边。

我建议用 synchronized 开发，直到确实证明 synchronized 不合适，而不要仅仅是假设如果使用 ReentrantLock “性能会更好”。请记住，这些是供高级用户使用的高级工具。（而且，真正的高级用户喜欢选择能够找到的最简单工具，直到他们认为简单的工具不适用为止。）。一如既往，首先要把事情做好，然后再考虑是不是有必要做得更快。

###### ReentrantLock实现生产者消费者问题

代码如下

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/6.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/7.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/8.JPG)

代码简介：

+ 使用ReentrantLock和Condition进行同步, 其中ReentrantLock为生产者消费者公用, 意味这同一时间只有一个能存在, 符合模型特点
+ 将仓库空和满分为两个不同的条件(condition), 达到条件时线程阻塞
+ 生产者生产时先检查仓库是否已满, 如果满, 则生产线程进入等待状态 
+ 消费者消费时先检查仓库是否已空, 如果空, 则消费线程进入等待状态

#### BlockingQueue阻塞队列方法

BlockingQueue是JDK5.0的新增内容，它是一个已经在`内部实现了同步的队列`，实现方式采用的是我们await()/signal()方式。它可以在生成对象时指定容量大小。

它用于阻塞操作的是put()和take()方法：

+ put()方法：类似于我们上面的生产者线程，容量达到最大时，自动阻塞。
+ take()方法：类似于我们上面的消费者线程，容量为0时，自动阻塞。

代码如下：

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/9.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/10.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/11.JPG)

代码简介：

+ BlockingQueue是有界阻塞队列, 初始化后大小不可变, 自带阻塞功能, 同步功能
+ 如果队列已满, 将当前插入线程等待(当然还有其他用法)
+ 如果队列已空, 将当前取值线程等待

其实这个BlockingQueue比较难用代码来演示，因为`put()与take()方法无法与输出语句保证同步`，所以在输出结果上你会发现不匹配。
当然你可以自己去实现BlockingQueue(BlockingQueue是用await()/signal() 实现的)。

例如：当缓冲区已满，生产者在put()操作时，put()内部调用了await()方法，放弃了线程的执行，然后消费者线程执行，调用take()方法，take()内部调用了signal()方法，通知生产者线程可以执行，致使在消费者的println()还没运行的情况下生产者的println()先被执行，所以有了输出不匹配的情况。

对于BlockingQueue大家可以放心使用，这可不是它的问题，只是在它和别的对象之间的同步有问题。

#### Semaphore方法

Semaphore 信号量，就是一个设置好的令牌。也许有1个，也许有10个或更多，谁拿到令牌(acquire)就可以去执行了，如果没有令牌则需要等待。  
执行完毕，一定要归还(release)令牌，否则令牌会被很快用光，别的线程就无法获得令牌而执行下去了。

代码实现：

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/12.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/13.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/14.JPG)

代码简介：

设置3个信号：
+ 1. 空位置EMPTY：初始10, 当EMPTY为10时, 标识仓库为空, 生产一个产品, 此信号减1
+ 2. 满位置FULL：初始0, 当FULL为0时, 标识仓库为空, 生产一个产品, 此信号加1
+ 3. 互斥量MUTEX：根据模型的特点同一时间只能有一个线程访问共享区, 因此需要互斥

其中 EMPTY和FULL一一对应, EMPTY加1，FULL久必须加1，反之亦然。

注意notFull.acquire()与mutex.acquire()的位置不能互换，如果先得到互斥锁再发生等待，会造成死锁。

#### PipedInputStream/PipedOutputStream

这个类位于 *java.io*包中，是解决同步问题的最简单的办法，一个线程将数据写入管道，另一个线程从管道读取数据，这样便构成了一种生产者/消费者的缓冲区编程模式。PipedInputStream/PipedOutputStream只能用于多线程模式，用于单线程下可能会引发死锁。

代码实现：

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/15.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/15.JPG)

![](https://github.com/wenhao90/Java/blob/master/images/producer_consumer/17.JPG)

代码简介：

使用PipedInputStream读入, 使用PipedOutputStream写出, PipedInputStream与PipedOutputStream一一对应 <br/>
与阻塞队列一样，由于read()/write()方法与输出方法不一定同步，输出结果方面会发生不匹配现象。


原文网址：https://my.oschina.net/hosee/blog/485121