## 算法
* 根搜索算法  
   -> 标记-清除算法（Concurrent Mark Sweep, CMS）  
   -> 复制算法（Copying）  
   -> 标记-整理算法（Mark-Compact）  
* 分代收集算法

***
## 收集器
* Serial收集器：

* ParNew收集器(Serial收集器的多线程版本，一般和CMS配合使用，作为新生代的收集器)：

* Parallel Scavenge收集器：

* Serial Old收集器：

* CMS收集器（JDK1.5，一般作为老年代收集器）：  
  初始标记（CMS initial mark）：标记一下GC Roots能直接关联到的对象，速度很快，(stop the world)  
  并发标记（CMS concurrent mark）：进行GC RootsTracing的过程，垃圾收集器遍历旧空间中的对象图标记活动对象，和用户线程并发  
  重新标记（CMS remark）：修正并发标记期间因用户程序继续运作而导致标记产生变动的那一部分对象的标记记录，(stop the world)  
  并发清除（CMS concurrent sweep）并发清除未标记的不可达对象，和用户线程并发  
  
  缺陷：  
  1.CPU资源敏感  
  2.无法处理浮动垃圾，可能出现“Concurrent Mode Failure”失败而导致另一次Full GC的产生  
  3.会产生大量空间碎片  
  -XX:+UseCMSCompactAtFullCollection: FullGC时开启内存碎片的合并整理过程开关（默认开启）  
  -XX:+CMSFullGCsBeforeCompaction: 设置执行多少次不压缩的Full GC后，跟着来一次带压缩的（默认0）  

      常用参数：
      -XX:+UseCMSCompactAtFullCollection: FullGC时开启内存碎片的合并整理过程开关（默认开启）
      -XX:+CMSFullGCsBeforeCompaction: 设置执行多少次不压缩的Full GC后，跟着来一次带压缩的（默认0）
      
      -XX:+CMSScavengeBeforeRemark 新生代在remark之前强制进行CMS GC（可以大量减少remark需要处理的内存数量）
      -XX:+PretenuerSizeThreshold 新生代进入年老代“大对象”的大小阈值，新生代的大对象会直接放入年老代
      
      -XX:+ParallelGCThreads=n 并行收集器的线程数，最好配置与处理器数目相等
      -XX:CMSInitiatingOccupancyFraction=70 是指设定CMS在对内存占用率达到70%的时候开始GC(因为CMS会有浮动垃圾,所以一般都较早启动GC)
      -XX:+UseCMSInitiatingOccupancyOnly 只是用设定的回收阈值(上面指定的70%),如果不指定,JVM仅在第一次使用设定值,后续则自动调整  

* G1收集器（garbage-first，JDK1.7）  
  初始标记（Initial Marking）：标记一下GC Roots能直接关联到的对象，并且修改TAMS（Next Top at Mark Start）的值，让下一阶段用户程序   
  并发运行时，能在正确可用的Region中创建新对象，这阶段需要停顿线程，但耗时很短  
  并发标记（Concurrent Marking）：从GC Root开始对堆中对象进行可达性分析，找出存活的对象，这阶段耗时较长，但可与用户程序并发执行  
  最终标记（Final Marking）：为了修正在并发标记期间因用户程序继续运作而导致标记产生变动的那一部分标记记录，这阶段需要停顿线程，但是可并行执行  
  筛选回收（Live Data Counting and Evacuation）：首先对各个Region的回收价值和成本进行排序，根据用户所期望的GC停顿时间来制定回收计划  
  
  特点：  
  并行与并发：与CMS类似，短暂停顿，并发执行  
  分代收集：区分新生代、老年代，新生代中区分Eden和Survivor  
  空间整合：内存分为多个1~32M大小的Region，整体使用“标记-整理”算法，局部（两个Region之间）使用“复制”算法，不会产生空间碎片  
  可预测的停顿：可以配置回收最大不超过多少毫秒  

    配置：
    
      -XX:G1HeapRegionSize=n
      -XX:MaxGCPauseMillis=n : 回收最大时间
      -XX:G1NewSizePercent=n : 年轻代最小使用空间比率，默认Java堆内存的5%
      -XX:G1MaxNewSizePercent=n : 年轻代最大使用空间比率，默认Java堆内存的6%
      -XX:ParallelGCThreads=n : 设置STW工作线程值
      -XX:ConcGCThreads=n : 并行标记线程数
      -XX:InitiatingHeapOccupancyPercent=n : 占用区域的百分比，超过此百分比将触发GC操作，默认45%
      -XX:NewRatio=n : 年轻代与老年代的比率，默认2
      -XX:SurvivorRatio=n : 设置Eden与Survivor比率，默认8
      -XX:MaxTenuringThreshold=n : 新生代保存到老年代的岁数
      -XX:G1ReservePercent=n : 预留空间的空闲百分比，以降低目标空间的溢出风险，默认为10%
      
      示例：-Xmx3072m -Xms3072m -XX:+UseG1GC -XX:+PrintGCDetails


***
## GC日志：

  **Allocation Failure**: eden给新对象申请空间，但是eden剩余的合适空间不够所需的大小导致的minor gc  
  **Full GC**: Full GC${时间戳}:[${收集器名称}:GC前内存大小->GC后内存大小(总内存大小),GC耗时],[...]; 如果是通过调用System.gc()方式，则显示Full GC (System.gc()): ....  
 