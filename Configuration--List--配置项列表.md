






# 配置列表
|项名                              |描述                                   |默认值                               |
| ---------------------------------| -------------------------------------| -----------------------------------|
|username                          |JDBC用户名                             |空                                  |
|password                          |JDBC密码                               |空                                  |
|jdbcUrl                           |JDBC连接URL                            |空                                  |
|driverClassName                   |JDBC驱动类名                            |空                                  |
|poolName	                   |池名，如果未赋值则会自动产生一个           |空                                  |
|fairMode                          |是否使用公平模式                         |false（竞争模式）                     | 
|initialSize                       |连接池初始大小                           |0                                   |
|maxActive                         |连接池最大个数                           |10                                  | 
|borrowSemaphoreSize               |信号量许可大小                           |min(最大连接数/2,CPU核心数）          |
|defaultAutoCommit                 |连接上的AutoComit默认值                  |true                                |
|defaultTransactionIsolationCode   |事物隔离代码，未设置时则从第一个连接上读取 |-999                               |
|defaultCatalog                    |Catalog默认值                           |空                                  |
|defaultSchema                     |Schema默认值                            |空                                  |
|defaultReadOnly                   |ReadOnly默认值                          |默认false                           |
|maxWait                           |连接借用等待最大时间(毫秒)                |8000                                |
|idleTimeout                       |连接闲置最大时间(毫秒)                    |18000                               |  
|holdTimeout                       |连接被持有不用最大允许时间(毫秒)           |18000                               |  
|connectionTestSql                 |连接有效性测试SQL语句                     |SELECT 1                            |  
|connectionTestTimeout             |连接有效性测试超时时间(秒)                 |3                                   |  
|connectionTestInterval            |连接测试的间隔时间(毫秒)                   |500                                 |  
|forceCloseUsingOnClear            |是否直接关闭使用中连接                     |false                               |
|delayTimeForNextClear             |延迟清理的时候时间（毫秒）                 |3000                                |                   
|idleCheckTimeInterval             |闲置扫描线程间隔时间(毫秒)                 |6000                                |
|connectionFactoryClassName        |自定义的JDBC连接工作类名                   |空                                  |
|enableJmx                         |JMX监控支持开关                           |false                               | 
|enableConfigLog                   |是否打印配置信息                           |false                               | 
|enableRuntimeLog                  |是否打印运行时日志                         |false                               | 
