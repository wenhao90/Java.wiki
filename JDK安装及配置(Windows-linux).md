我采用的是jdk7,到网址 http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html下载需要的Windows/Linux版

Windows版安装及配置

1.安装
安装很简单,点击下载的.exe文件,傻瓜式操作,点击'下一步'直至完成安装。
安装时可将JDK安装到其他路劲,例如E:\dev\java

值得注意的是到如下如步骤时可不安装公用JRE(注①)
        


  
2.环境配置

a)配置JAVA_HOME,如图所示,在系统环境变量-->系统变量中添加环境变量JAVA_HOME,变量值未JDK安装路径

         
     
b) 配置Path,将%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;加入变量值末尾(注②)

3.验证
到cmd中分别输入java -version,javac -version看是否有详细信息输出
               

如果显示如下错误,则表示配置错误,请重新检查配置(JDK5以下版本需要安装CLASS_PATH,具体请度娘)


至此安装成功！！！具体图示安装配置可参考http://jingyan.baidu.com/article/6dad5075d1dc40a123e36ea3.html


注①: 如果安装公共JRE,系统会出现两个JRE,另一个为JAVA_HOME/jre。两个jre的功用完全一致。不同的是JDK自带的工具需要本身的jre去执行。
注②: 安装公共JRE不配置,去cmd输入java命令不会报错,而不安装则会报错是因为安装外部jre的时候往System32文件copy了java.exe文件，然而并没有copy javac.exe文件,所以如果直接输入javac命令会报错。在Windows中System32文件和Path配置功能相同,配置的对象可以缺省文件路径，也是为什么要配置Path的原因。不配置Path,这样访问可是可以的


问题:jdk\bin中的java.exe和jre\bin中的java.exe有什么区别,还是jdk\bin中的java.exe在调用时会调用jre\bin中的java.exe?



Linux的安装配置

1.安装虚拟机 下载VMWare 或者搜索最新版本的软件直接下载安装
2.安装Linux系统 下载Ubuntu镜像文件并安装
3.安装java jdk
