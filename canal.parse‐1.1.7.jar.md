使用说明

1、canal.parse-1.1.7.jar下载: https://github.com/user-attachments/files/17472031/canal.parse-1.1.7.jar.zip , 本jar的build环境为: Java-1.8.0_221；如有需要，请使用本项目下的分支 feature/canal-1.1.7-hotfix-lyfing2410 build `parse` 模块即可，会得到jar包: canal.parse-1.1.7.jar


2、消费位点，需要设置journalName + position + timestamp即可，timestamp最好设置为Binlog开始时间前1小时，以下为ZK中的设置示例：
```
get /otter/canal/destinations/template_dest/1001/cursor

# set上述key的value示例，需设置journalName + position + timestamp，但要保证journalName文件在OSS上存在，OSS列表请前往阿里云RDS实例详情页 > 备份恢复 > 基础备份列表 > 日志备份 中查看

{"@type":"com.alibaba.otter.canal.protocol.position.LogPosition","identity":{"slaveId":-1,"sourceAddress":{"address":"rm-bp1v****ab60.mysql.rds.aliyuncs.com","port":3306}},"postion":{"gtid":"","included":false,"journalName":"mysql-bin.003515","position":4,"timestamp":1234567890000}}
```

另外，在调试阶段可以考虑修改conf/logback.xml中的日志等级为INFO，可以看到更多日志信息。