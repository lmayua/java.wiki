## java.util.HashMap
1.基于数组和链表  
&nbsp;&nbsp;&nbsp;整体基于数组，每个数组中的元素为链表，链表中存放key的hash值相同，但value不同的数据  
2.基于hash分布  
&nbsp;&nbsp;&nbsp;数组下标与key的hash值相关（下标=key的hash值和数组大小的'与'运算结果），可以实现快速查询  
3.自动扩容和重构  
&nbsp;&nbsp;&nbsp;当数据的大小 > 数据容量 * 加载因子时，自动扩容，并重新分布  