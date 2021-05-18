在连接池领域，光连接池是当之无愧的网红连接池，它有三点知名度非常高：

* 柱状性能图   
* 5秒超时论 
* 与温少论剑

对于第2点，这里有一篇Brett写的文章（[https://github.com/brettwooldridge/HikariCP/wiki/Bad-Behavior:-Handling-Database-Down](https://github.com/brettwooldridge/HikariCP/wiki/Bad-Behavior:-Handling-Database-Down)），大体的意思是：针对数据库down机的情况做了一种测试，参与测试的池库有： HikariCP ， Dbcp2 ， C3P0 ， Vibur，测试结果是光连接池在数据库挂掉的情况下，能5秒反应过来，其他几个池情况不理想，最后给出了评级列表。今天我也造了一段测试性代码（[https://github.com/Chris2018998/BeeCP/blob/master/doc/performance/DbDownTest.java.java](https://github.com/Chris2018998/BeeCP/blob/master/doc/performance/DbDownTest.java.java)）


**1: 5秒超时测试截图**

![](https://github.com/Chris2018998/BeeCP/blob/master/doc/performance/dbDownTest5000.png)

**2: 20秒超时测试截图**

![](https://github.com/Chris2018998/BeeCP/blob/master/doc/performance/dbDownTest20000.png)


此文章仅用于学习交流，并无贬低光连接池的意图（我一直敬仰Brett）


