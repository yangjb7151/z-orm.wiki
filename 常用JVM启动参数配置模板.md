Welcome to the z-orm wiki!



一、背景
目前我们的各个java项目的配置参数不一致，所以提出一些常用模板方便各个项目使用

二、模板
用途	适用JDK版本	JVM参数	备注
2核4G ECS	1.8	
-server -Xss256k -Xms1024m -Xmx2048m -XX:MaxMetaspaceSize=256m -XX:+HeapDumpOnOutOfMemoryError 
-XX:HeapDumpPath=$log_dir -XX:ErrorFile=$log_dir/jvm_err.log -XX:+UseParNewGC -XX:+UseConcMarkSweepGC 
-XX:ConcGCThreads=$cpu_core -XX:ParallelGCThreads=$cpu_core -XX:+ScavengeBeforeFullGC -XX:+CMSScavengeBeforeRemark 
-XX:+CMSParallelRemarkEnabled -XX:CMSInitiatingOccupancyFraction=70
-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=50M -verbose:gc -XX:+PrintHeapAtGC -XX:+PrintGCDetails
 -XX:+PrintGCDateStamps -XX:+PrintGCTimeStamps -XX:+PrintGCApplicationStoppedTime -Xloggc:$log_dir/gc.log
适用于业务端微服务等, 其中$log_dir
表示的是存放GClog的目录。如果加载的
类很多时，可以适当调大
MaxMetaspaceSize









三、常用的JVM参数说明
参数	说明	JDK	默认值	备注
-server	以server方式启动jvm，还有一个client	

一个重吞吐量，一个重停顿时间
-Xss	每个线程的堆栈大小	

JDK5.0以后每个线程堆栈大小为1M,以前每个线程堆栈大小为256K.更具应用的线程所需内存大小进行 调整.在相同物理内存下,减小这个值能生成更多的线程.但是操作系统对一个进程内的线程数还是有限制的,不能无限生成,经验值在3000~5000左右
一般小的应用， 如果栈不是很深， 应该是128k够用的 大的应用建议使用256k。这个选项对性能影响比较大，需要严格的测试。
和threadstacksize选项解释很类似,官方文档似乎没有解释,在论坛中有这样一句话:"”
-Xss is translated in a VM flag named ThreadStackSize”
一般设置这个值就可以了。
-Xms	初始堆大小	
物理内存的1/64(<1GB)	默认(MinHeapFreeRatio参数可以调整)空余堆内存小于40%时，JVM就会增大堆直到-Xmx的最大限制
-Xmx	最大堆大小	
物理内存的1/4(<1GB)	默认(MaxHeapFreeRatio参数可以调整)空余堆内存大于70%时，JVM会减少堆直到 -Xms的最小限制
-XX:MaxMetaspaceSize	JDK8里的Metaspace	8	没有限制	
-XX:+HeapDumpOnOutOfMemoryError	当JVM发生OOM时，自动生成DUMP文件，与XX:HeapDumpPath合用	


-XX:HeapDumpPath	生成DUMP文件的路径	


-XX:ErrorFile	崩溃时生成的错误日志	
java运行的当前目录	
-XX:+UseParNewGC	设置年轻代为并行收集	

可与CMS收集同时使用
JDK5.0以上,JVM会根据系统配置自行设置,所以无需再设置此值
-XX:+UseConcMarkSweepGC	使用CMS内存收集	

配置这个以后,-XX:NewRatio=4的配置失效了,原因不明.所以,此时年轻代大小最好用-Xmn设置
-XX:ConcGCThreads	gc并行线程数	

早期JVM版本也叫-XX:ParallelCMSThreads，定义并发CMS过程运行时的线程数
-XX:ParallelGCThreads	计算默认的并行CMS线程数	

ConcGCThreads = (ParallelGCThreads + 3)/4
-XX:+ScavengeBeforeFullGC	Full GC前调用YGC	


-XX:+CMSScavengeBeforeRemark	在执行CMS remark之前进行一次youngGC	

能有效降低remark的时间
-XX:+CMSParallelRemarkEnabled	降低标记停顿	


-XX:CMSInitiatingOccupancyFraction	使用cms作为垃圾回收
使用70％后开始CMS收集	


-XX:+UseGCLogFileRotation	启用GC日志文件的自动转储	


-XX:NumberOfGCLogFiles	GC日志文件的循环数目	


-XX:GCLogFileSize	GC日志文件的大小	


-verbose:gc	输出虚拟机中GC的详细情况	


-XX:+PrintHeapAtGC	打印GC前后的详细堆栈信息	


-XX:+PrintGCDetails	输出GC的详细日志	


-XX:+PrintGCDateStamps	输出gc的触发时间	


-XX:+PrintGCTimeStamps	输出gc的触发时间	


-XX:+PrintGCApplicationStoppedTime	打印垃圾回收期间程序暂停的时间	


-Xloggc	把相关日志信息记录到文件	



四、参考资料

