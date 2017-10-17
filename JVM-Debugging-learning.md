Java 堆： 新生代， 老年代。 再细致一点分的话eden空间 from survivor, to survivor空间。
如果这些空间用完则抛出outofmemory error.

方法区： 存储类信息，常量，静态变量。 方法区的空间是永久代。 只针对hotspot虚拟机
永久代上限设置： -XX:MaxPermSize
方法区内存满的话 也抛出outofmemory error.

运行时常量池: string.intern()

You can specify an alternative file name or directory with the -XX:HeapDumpPath= option


question:
ali 怎么生成dump文件。
ali 用什么工具来分析dump文件（jhat visual vm, eclipse memory analyzer）

jstack 的应用
http://www.jianshu.com/p/6690f7e92f27

jps 查看java 进程

jmap dump file

很好的full gc解决方法
http://blog.csdn.net/endlu/article/details/51144739


