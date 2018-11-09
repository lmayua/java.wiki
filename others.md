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