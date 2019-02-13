Java对象命名：
  
  PO (persistant object) 持久对象  
  最形象的理解就是一个PO就是数据库中的一条记录。  
  
  BO (business object) 业务对象  
  
  VO (value object) 值对象  
  ViewObject表现层对象，主要对应界面显示的数据对象。对于一个WEB页面，或者SWT、SWING的一个界面，用一个VO对象对应整个界面的值。  
  
  DTO (Data Transfer Object) 数据传输对象  
  主要用于远程调用等需要大量传输对象的地方  
  
  POJO (plain ordinary java object) 简单java对象  
  中间对象，也是我们最常打交道的对象；一个POJO持久化以后就是PO；直接用它传递、传递过程中就是DTO；直接用来对应表示层就是VO  
  
  DAO (data access object) 数据访问对象  
  主要用来封装对数据库的访问。通过它可以把POJO持久化为PO，用PO组装出来VO、DTO


***
[令牌桶限流器](https://blog.csdn.net/tianyaleixiaowu/article/details/74942021)

***
RamUsageEstimator

***
在软件系统的设计阶段，架构设计、概要设计和详细设计阐述了一个系统的设计和实现过程。从系统分解为层次、层次内的模块以及相互的接口、模块分解为对象以及对象的接口、实现这些对象接口的方法。但每个阶段都有自己独特的一部分。

架构设计重点在于将系统分层并产生层次内的模块、阐明模块之间的关系。主要工作是根据架构分析和设计思想产生系统的架构图，并对架构图进行描述，说明分层的原因、层次的职责，并根据架构图绘制系统的物理部署图，描述系统的部署体系。根据架构图进行模块的划分并阐明模块划分的理由，绘制模块物理图以及模块依赖图。

概要设计重点在于将模块分解为对象并阐明对象之间的关系，引用架构设计说明书中的模块图，并阐述对于模块进行设计的大致思路。主要工作是根据该模块的职责对模块进行概要设计(分解模块为对象、描述对象的职责以及声明对象之间的接口)，绘制模块的对象图、对象间的依赖图以及模块主要功能的序列图，分别加以描述并相应的描述模块异常的处理方法。如果需要并描述数据视图。

详细设计重点在于对模块进行实现，将模块的对象分解为属性和方法，并阐述如何实现。主要工作视根据模块概要设计详细描述对于模块内对象的实现，包括对象的职责、属性、方法、对象内功能的流程图、对象关联的类、对象的异常。(需要绘制的主要为类图)

概括的说，架构解决系统核心用例以及关键性需求的设计，形成抽象的基础结构，划分模块、形成模块接口。概要解决模块以及模块接口的实现，形成模块中核心对象以及对象的接口定义。详细解决模块中具体对象的实现以及对象接口的实现。


***
[log4j引发的线程卡死](https://www.cnblogs.com/softidea/p/4242528.html)

Found one Java-level deadlock:
=============================
"client.worker-thread-4":
  waiting to lock monitor 0x00007f0f3c0010f8 (object 0x00000000bcd1ba60, a java.io.PrintStream),
  which is held by "pool-5-thread-2"
"pool-5-thread-2":
  waiting to lock monitor 0x00007f0f94025578 (object 0x00000000bcd1db10, a org.apache.log4j.ConsoleAppender),
  which is held by "client.worker-thread-4"

Java stack information for the threads listed above:
===================================================
"client.worker-thread-4":
	at java.io.PrintStream.write(PrintStream.java:478)
	- waiting to lock <0x00000000bcd1ba60> (a java.io.PrintStream)
	at org.jboss.stdio.StdioContext$DelegatingPrintStream.write(StdioContext.java:264)
	at sun.nio.cs.StreamEncoder.writeBytes(StreamEncoder.java:221)
	at sun.nio.cs.StreamEncoder.implFlushBuffer(StreamEncoder.java:291)
	at sun.nio.cs.StreamEncoder.implFlush(StreamEncoder.java:295)
	at sun.nio.cs.StreamEncoder.flush(StreamEncoder.java:141)
	- locked <0x00000000bcd1dac0> (a java.io.OutputStreamWriter)
	at java.io.OutputStreamWriter.flush(OutputStreamWriter.java:229)
	at org.apache.log4j.helpers.QuietWriter.flush(QuietWriter.java:59)
	at org.apache.log4j.WriterAppender.subAppend(WriterAppender.java:324)
	at org.apache.log4j.WriterAppender.append(WriterAppender.java:162)
	at org.apache.log4j.AppenderSkeleton.doAppend(AppenderSkeleton.java:251)
	- locked <0x00000000bcd1db10> (a org.apache.log4j.ConsoleAppender)
	at org.apache.log4j.JBossAppenderHandler.doPublish(JBossAppenderHandler.java:42)
	at org.jboss.logmanager.ExtHandler.publish(ExtHandler.java:79)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:296)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:304)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:304)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:304)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:304)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:304)
	at org.jboss.logmanager.Logger.logRaw(Logger.java:721)
	at org.jboss.logmanager.Logger.warning(Logger.java:457)
	at com.caucho.hessian.io.SerializerFactory.getDeserializer(SerializerFactory.java:669)
	at com.caucho.hessian.io.SerializerFactory.getObjectDeserializer(SerializerFactory.java:577)
	at com.caucho.hessian.io.SerializerFactory.getObjectDeserializer(SerializerFactory.java:553)
	at com.caucho.hessian.io.Hessian2Input.readObjectDefinition(Hessian2Input.java:2154)
	at com.caucho.hessian.io.Hessian2Input.readObject(Hessian2Input.java:2091)
	at com.caucho.hessian.io.Hessian2Input.readObject(Hessian2Input.java:1641)
	at com.caucho.hessian.io.UnsafeDeserializer$ObjectFieldDeserializer.deserialize(UnsafeDeserializer.java:417)
	at com.caucho.hessian.io.UnsafeDeserializer.readObject(UnsafeDeserializer.java:239)
	at com.caucho.hessian.io.UnsafeDeserializer.readObject(UnsafeDeserializer.java:150)
	at com.caucho.hessian.io.Hessian2Input.readObjectInstance(Hessian2Input.java:2188)
	at com.caucho.hessian.io.Hessian2Input.readObject(Hessian2Input.java:1695)
	at com.caucho.hessian.io.Hessian2Input.readObject(Hessian2Input.java:1679)
	at com.suning.rsf.serialization.hessian.HessianObjectInput.readObject(HessianObjectInput.java:28)
	at com.suning.rsf.serialization.hessian.HessianSerializer.deserialize(HessianSerializer.java:36)
	at com.suning.rsf.protocol.tcp.AbstractResultCoder.decode(AbstractResultCoder.java:33)
	at com.suning.framework.commons.net.tcp.netty.NettyTcpMessageDecoder.decode(NettyTcpMessageDecoder.java:48)
	at io.netty.handler.codec.LengthFieldBasedFrameDecoder.decode(LengthFieldBasedFrameDecoder.java:343)
	at io.netty.handler.codec.ByteToMessageDecoder.decodeRemovalReentryProtection(ByteToMessageDecoder.java:489)
	at io.netty.handler.codec.ByteToMessageDecoder.callDecode(ByteToMessageDecoder.java:428)
	at io.netty.handler.codec.ByteToMessageDecoder.channelRead(ByteToMessageDecoder.java:265)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:362)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:348)
	at io.netty.channel.AbstractChannelHandlerContext.fireChannelRead(AbstractChannelHandlerContext.java:340)
	at io.netty.channel.DefaultChannelPipeline$HeadContext.channelRead(DefaultChannelPipeline.java:1359)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:362)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:348)
	at io.netty.channel.DefaultChannelPipeline.fireChannelRead(DefaultChannelPipeline.java:935)
	at io.netty.channel.nio.AbstractNioByteChannel$NioByteUnsafe.read(AbstractNioByteChannel.java:134)
	at io.netty.channel.nio.NioEventLoop.processSelectedKey(NioEventLoop.java:645)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeysOptimized(NioEventLoop.java:580)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeys(NioEventLoop.java:497)
	at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:459)
	at io.netty.util.concurrent.SingleThreadEventExecutor$5.run(SingleThreadEventExecutor.java:858)
	at java.lang.Thread.run(Thread.java:745)
"pool-5-thread-2":
	at org.apache.log4j.AppenderSkeleton.doAppend(AppenderSkeleton.java:231)
	- waiting to lock <0x00000000bcd1db10> (a org.apache.log4j.ConsoleAppender)
	at org.apache.log4j.JBossAppenderHandler.doPublish(JBossAppenderHandler.java:42)
	at org.jboss.logmanager.ExtHandler.publish(ExtHandler.java:79)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:296)
	at org.jboss.logmanager.LoggerNode.publish(LoggerNode.java:304)
	at org.jboss.logmanager.Logger.logRaw(Logger.java:721)
	at org.jboss.logmanager.Logger.log(Logger.java:506)
	at org.jboss.stdio.AbstractLoggingWriter.write(AbstractLoggingWriter.java:71)
	- locked <0x00000000bcdb2d48> (a java.lang.StringBuilder)
	at org.jboss.stdio.WriterOutputStream.finish(WriterOutputStream.java:143)
	at org.jboss.stdio.WriterOutputStream.flush(WriterOutputStream.java:164)
	- locked <0x00000000bcdb3010> (a sun.nio.cs.UTF_8$Decoder)
	at java.io.PrintStream.write(PrintStream.java:482)
	- locked <0x00000000bcd1ba60> (a java.io.PrintStream)
	at sun.nio.cs.StreamEncoder.writeBytes(StreamEncoder.java:221)
	at sun.nio.cs.StreamEncoder.implFlushBuffer(StreamEncoder.java:291)
	at sun.nio.cs.StreamEncoder.flushBuffer(StreamEncoder.java:104)
	- locked <0x00000000bcdb3068> (a java.io.OutputStreamWriter)
	at java.io.OutputStreamWriter.flushBuffer(OutputStreamWriter.java:185)
	at java.io.PrintStream.newLine(PrintStream.java:546)
	- locked <0x00000000bcd1ba60> (a java.io.PrintStream)
	at java.io.PrintStream.println(PrintStream.java:807)
	- locked <0x00000000bcd1ba60> (a java.io.PrintStream)
	at org.jboss.stdio.StdioContext$DelegatingPrintStream.println(StdioContext.java:474)
	at com.suning.orw.risk.service.impl.RiskLevelSumTask.call(RiskLevelSumTask.java:67)
	at com.suning.orw.risk.service.impl.RiskLevelSumTask.call(RiskLevelSumTask.java:32)
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at java.lang.Thread.run(Thread.java:745)

Found 1 deadlock.
