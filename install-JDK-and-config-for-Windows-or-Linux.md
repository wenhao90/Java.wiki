我采用的是 *jdk7*,可从[官网](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html), 下载需要的Windows/Linux版JDK。

## Windows版安装及配置

1.安装
安装很简单,点击下载的.exe文件,傻瓜式操作,点击'下一步'直至完成安装。  
安装时可将JDK安装到`其他路径`,例如 E:\dev\java <br/>

> 值得注意的是到如下如步骤时可`不安装公用JRE`(注①)

![不安装公共JRE](https://github.com/wenhao90/Java/blob/master/images/jdk%26java_run/3.jpg)

2.环境配置  

a. 配置`JAVA_HOME`,如图所示,在`系统环境变量`-->`系统变量`中添加`环境变量`JAVA_HOME,变量值指定JDK安装路径

![配置环境变量](https://github.com/wenhao90/Java/blob/master/images/jdk%26java_run/4.jpg)
         
b. 配置`Path`,将`%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;`加入变量值末尾(注②)

3.验证
到cmd中分别输入`java -version`,`javac -version`,看是否有详细信息输出

![验证java命令](https://github.com/wenhao90/Java/blob/master/images/jdk%26java_run/5.jpg)               

如果显示如下错误,则表示配置错误,请重新检查配置(JDK5以下版本需要安装CLASS_PATH,具体请度娘)

![验证java命令报错](https://github.com/wenhao90/Java/blob/master/images/jdk%26java_run/6.jpg)               

至此安装成功！！！<br/>
具体图示安装配置可参考[百度经验内容](http://jingyan.baidu.com/article/6dad5075d1dc40a123e36ea3.html)

注：
+ 注①: 如果安装公共JRE,系统会出现两个JRE,另一个为JAVA_HOME/jre。两个jre的功用完全一致。不同的是JDK自带的工具需要本身的jre去执行。
+ 注②: 安装公共JRE不配置,去cmd输入java命令不会报错,而不安装则会报错,是因为`安装公共jre的时候往System32文件copy了java.exe文件`，然而并没有copy javac.exe文件,所以如果直接输入javac命令会报错。在Windows中System32文件和Path配置功能相同,配置的对象可以缺省文件路径，也是为什么要配置Path的原因。不配置Path,这样访问可是可以的。

    ![另一种访问](https://github.com/wenhao90/Java/blob/master/images/jdk%26java_run/7.jpg) 


## Linux的安装配置

1. 安装虚拟机   

[下载VMWare虚拟机](https://www.baidu.com/link?url=i73XzTrFFHKPOObEYBsodfoFGLhgTK2UuLJutV6G39H5hplXKocvXl0_Kj7Z5hHiPuSYVYXv6ivZKNKIx6Fe7kky4LvzTdJcD_dVZ00QRS_&wd=&eqid=d1abea40000aab7200000005578cf00a)或者搜索最新版本的软件直接下载安装

2. 安装Linux系统  

[下载Ubuntu镜像文件并安装](http://jingyan.baidu.com/article/14bd256e0ca52ebb6d26129c.html)

3. 安装java jdk

[参考百度经验](http://jingyan.baidu.com/article/ab0b56308966acc15afa7d18.html)