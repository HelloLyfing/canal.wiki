使用说明

1）本jar的build环境为: Java-1.8.0_221；如有需要，请使用 feature/canal-1.1.7-hotfix-lyfing2410 分支build parse 模块即可，会得到jar包: canal.parse-1.1.7.jar

2) 消费位点，仅需要设置journalName + position即可，以下为ZK中的设置示例
```
get /otter/canal/destinations/template_dest/1001/cursor

# set上述key的value示例,仅需设置journalName + position即可

{"@type":"com.alibaba.otter.canal.protocol.position.LogPosition","identity":{"slaveId":-1,"sourceAddress":{"address":"rm-bp1v****ab60.mysql.rds.aliyuncs.com","port":3306}},"postion":{"gtid":"","included":false,"journalName":"mysql-bin.003515","position":4}}
```
