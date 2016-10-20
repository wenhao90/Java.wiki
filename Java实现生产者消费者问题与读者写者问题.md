## 生产者消费者问题

生产者消费者问题是研究`多线程`程序时绕不开的经典问题之一，它描述是`有一块缓冲区作为仓库，生产者可以将产品放入仓库，消费者则可以从仓库中取走产品`。<br/>
解决生产者/消费者问题的方法可分为两类：

1. 采用某种机制保护生产者和消费者之间的`同步`；
2. 在生产者和消费者之间建立一个`管道`。

第一种方式有较高的效率，并且易于实现，代码的可控制性较好，属于常用的模式。第二种管道缓冲区不易控制，被传输数据对象不易于封装等，实用性不强。


## 解决方案

同步问题核心在于：`如何保证同一资源被多个线程并发访问时的完整性`。<br/>
常用的同步方法是`采用信号或加锁机制`，保证资源在任意时刻`至多被一个线程访问`。Java语言在多线程编程上实现了完全对象化，提供了对同步机制的良好支持。<br/>
在Java中一共有五种方法支持同步，其中前四个是同步方法，一个是管道方法。

+ wait()/notify()方法
+ await()/signal()方法
+ BlockingQueue阻塞队列方法
+ Semaphore方法
+ PipedInputStream/PipedOutputStream

#### wait()/notify()方法

wait()/nofity()方法是基类Object的两个方法，也就意味着所有Java类都会拥有这两个方法，这样，我们就可以为任何对象实现同步机制。

+ wait()方法：当缓冲区已满/空时，生产者/消费者线程停止自己的执行，放弃锁，使自己处于等等状态，让其他线程执行。
+ notify()方法：当生产者/消费者向缓冲区放入/取出一个产品时，向其他等待的线程发出可执行的通知，同时放弃锁，使自己处于等待状态。

各起了4个生产者，4个消费者 
```
public class Test {
    	private static Integer count = 0;
    	private final Integer FULL = 10;
    	private static String LOCK = "LOCK";

    	class Producer implements Runnable {
        		@Override
        		public void run() {
           			for (int i = 0; i < 10; i++) {
               				try {
                   					Thread.sleep(1000);
				} catch (Exception e) {
					e.printStackTrace();
				}
				synchronized (LOCK) {
					while (count == FULL) {
						try {
							System.out.println(Thread.currentThread().getName()
									+ "库存已满,停止生产");
							LOCK.wait();
						} catch (Exception e) {
							e.printStackTrace();
						}
					}
					LOCK.notifyAll();
					count++;
					System.out.println(Thread.currentThread().getName()
							+ "生产者生产，目前总共有" + count);
				}
			}
		}
	}

	class Consumer implements Runnable {
		@Override
		public void run() {
			for (int i = 0; i < 10; i++) {
				try {
					Thread.sleep(2000);
				} catch (InterruptedException e1) {
					e1.printStackTrace();
				}
				synchronized (LOCK) {
					while (count == 0) {
						try {
							System.out.println(Thread.currentThread().getName()
									+ "库存已空,开始生产");
							LOCK.wait();
						} catch (Exception e) {
							e.printStackTrace();
						}
					}
					LOCK.notifyAll();
					count--;
					System.out.println(Thread.currentThread().getName()
							+ "消费者消费，目前总共有" + count);
				}
			}
		}
	}

	public static void main(String[] args) {
		Test hosee = new Test();

		for (int i = 0; i < 4; i++) {
			Producer producer = hosee.new Producer();
			new Thread(producer).start();
		}
		for (int i = 0; i < 4; i++) {
			Consumer consumer = hosee.new Consumer();
			new Thread(consumer).start();
		}
	}
}
```


#### await() / signal()方法
#### BlockingQueue阻塞队列方法
#### Semaphore方法
#### PipedInputStream / PipedOutputStream


原文网址：https://my.oschina.net/hosee/blog/485121