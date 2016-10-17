ConcurrentHashMap是Java5中新增加的一个**线程安全**的Map集合，可以用来**替代HashTable**。对于ConcurrentHashMap是如何提高其效率的，可能大多人只是知道它**使用了多个锁代替HashTable中的单个锁**，也就是**锁分离技术（Lock Stripping）**。<br/>
实际上，ConcurrentHashMap对提高并发方面的优化，还有一些其它的技巧在里面（比如你是否知道在get操作的时候，它是否也使用了锁来保护？）。

## ConcurrentMap

> 提供其他原子 putIfAbsent、remove、replace 方法的 Map。 内存一致性效果：当存在其他并发 collection 时，将对象放入 ConcurrentMap 之前的线程中的操作 happen-before 随后通过另一线程从 ConcurrentMap 中访问或移除该元素的操作。

我们不关心ConcurrentMap中新增的接口，重点理解一下内存一致性效果中的“**happens-before**”是怎么回事。因为要想从根本上讲明白，这个是无法避开的。这又不得不从**Java存储模型**来谈起了。











原文链接：  
http://www.importnew.com/21781.html <br/>
http://www.ibm.com/developerworks/cn/java/java-lo-concurrenthashmap/