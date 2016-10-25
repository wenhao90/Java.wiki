## 线程池的基本使用

#### 为什么需要线程池

平时的业务中，如果要使用多线程，那么我们会在业务开始前创建线程，业务结束后，销毁线程。但是对于业务来说，线程的创建和销毁是与业务本身无关的，只关心线程所执行的任务。因此希望把尽可能多的cpu用在执行任务上面，而不是用在与业务无关的线程创建和销毁上面。而线程池则解决了这个问题，线程池的作用就是`将线程进行复用`。

#### JDK为我们提供了哪些支持




JDK中的相关类图如上图所示。

其中要提到的几个特别的类。

+ Callable类和Runable类相似，但是区别在于Callable有返回值。
+ ThreadPoolExecutor是线程池的一个重要实现。
+ 而Executors是一个工厂类。

#### 线程池的使用

###### 线程池的种类

+ newFixedThreadPool 固定数量的线程池，线程池中的线程数量是固定的，不会改变
+ newSingleThreadExecutor 单一线程池，线程池中只有一个线程
+ newCachedThreadPool 缓存线程池，线程池中的线程数量不固定，会根据需求的大小进行改变
+ newScheduledThreadPool 计划任务调度的线程池，用于执行计划任务，比如每隔5分钟怎么样

```
public static ExecutorService newFixedThreadPool(int nThreads) {
        return new ThreadPoolExecutor(nThreads, nThreads,
                                      0L, TimeUnit.MILLISECONDS,
                                      new LinkedBlockingQueue<Runnable>());
}
 
public static ExecutorService newSingleThreadExecutor() {
        return new FinalizableDelegatedExecutorService
            (new ThreadPoolExecutor(1, 1,
                                    0L, TimeUnit.MILLISECONDS,
                                    new LinkedBlockingQueue<Runnable>()));
}
 
public static ExecutorService newCachedThreadPool() {
        return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                      60L, TimeUnit.SECONDS,
                                      new SynchronousQueue<Runnable>());
}

public static ScheduledExecutorService newScheduledThreadPool(int corePoolSize) {
        return new ScheduledThreadPoolExecutor(corePoolSize);
}
```
从方法上来看，显然 FixedThreadPool，SingleThreadExecutor，CachedThreadPool都是ThreadPoolExecutor的不同实例(ScheduledExecutorService 也是, 最终会调用同一个构造方法)，只是参数不同。

下面来看一下ThreadPoolExecutor的构造方法
```
public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue) {
        this(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue,
             Executors.defaultThreadFactory(), defaultHandler);
}
```
+ corePoolSize 线程池中核心线程数的数目
+ maximumPoolSize 线程池中最多能容纳多少个线程
+ keepAliveTime 当现在线程数目大于corePoolSize时，超过keepAliveTime时间后，多出corePoolSize的那些线程将被终结。
+ unit keepAliveTime的单位
+ workQueue 当任务数量很大，线程池中线程无法满足时，提交的任务会被放到阻塞队列中，线程空闲下来则会不断从阻塞队列中取数据。

这样在来看上面所说的FixedThreadPool，它的线程的`核心数目和最大容纳数目都是一样`的，以至于在工作期间，并不会创建和销毁线程。当任务数量很大，线程池中的线程无法满足时，任务将被保存到LinkedBlockingQueue中，而LinkedBlockingQueue的大小是Integer.MAX_VALUE。这就意味着，任务不断地添加，会使内存消耗越来越大。

而CachedThreadPool则不同，它的`核心线程数量是0，最大容纳数目是Integer.MAX_VALUE`，它的阻塞队列是SynchronousQueue，这是一个特别的队列，它的大小是0。由于核心线程数量是0，所以必然要将任务添加到SynchronousQueue中，这个队列只有一个线程在从中添加数据，同时另一个线程在从中获取数据时，才能成功。独自往这个队列中添加数据会返回失败。当返回失败时，则线程池开始扩展线程，这就是为什么CachedThreadPool的线程数目是不固定的。`当60s该线程仍未被使用时，线程则被销毁`。

#### 线程池使用的小例子

###### 简单线程池
```
public class ThreadPoolDemo {
    public static class MyTask implements Runnable {
        @Override
        public void run() {
            System.out.println(System.currentTimeMillis() + "Thread ID:"
                    + Thread.currentThread().getId());
            try {
                Thread.sleep(1000);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
 
    public static void main(String[] args) {
        MyTask myTask = new MyTask();
        ExecutorService es = Executors.newFixedThreadPool(5);
        for (int i = 0; i < 10; i++) {
            es.submit(myTask);
        }
    }
}
```
由于使用的newFixedThreadPool(5)，但是启动了10个线程，所以每次执行5个，并且 可以很明显的看到线程的复用，ThreadId是重复的，也就是前5个任务和后5个任务都是同一批线程去执行的。

这里用的是
```
es.submit(myTask);
```
还有一种提交方式：
```
es.execute(myTask);
```
> 区别在于submit()会返回一个Future对象, 而execute()没有返回值

###### ScheduledThreadPool
```
public class ThreadPoolDemo {
    public static void main(String[] args) {
        ScheduledExecutorService ses = Executors.newScheduledThreadPool(10);
        //如果前面的任务还未完成，则调度不会启动。
        ses.scheduleWithFixedDelay(new Runnable() {
            @Override
            public void run() {
                try {
                    Thread.sleep(1000);
                    System.out.println(System.currentTimeMillis()/1000);
                } catch (Exception e) {
                    // TODO: handle exception
                }
 
            }
        }, 0, 2, TimeUnit.SECONDS);//启动0秒后执行，然后周期2秒执行一次
    }
}
```
输出结果为
```
1454832514
1454832517
1454832520
1454832523
1454832526
```
由于任务执行需要1秒，任务调度必须等待前一个任务完成。也就是这里的每隔2秒的意思是，前一个任务完成后2秒再开启新的一个任务，所以输出结果间隔为3秒。


## 扩展和增强线程池

#### 回调接口
线程池中有一些回调的api来给我们提供扩展的操作。
```
ExecutorService es = new ThreadPoolExecutor(5, 5, 0L, TimeUnit.SECONDS,
        new LinkedBlockingQueue<Runnable>()){
               @Override
               protected void beforeExecute(Thread t, Runnable r) {
                   System.out.println("准备执行");
               }
               @Override
               protected void afterExecute(Runnable r, Throwable t) {
                   System.out.println("执行完成");
               }
               @Override
               protected void terminated() {
                   System.out.println("线程池退出");
               }
};
```
我们可以通过实现ThreadPoolExecutor的子类去覆盖ThreadPoolExecutor的beforeExecute，afterExecute，terminated方法来实现在线程执行前后，线程池退出时的日志管理或其他操作

#### 拒绝策略
