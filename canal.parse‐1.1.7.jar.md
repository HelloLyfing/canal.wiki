使用说明

1、canal.parse-1.1.7.jar下载: https://github.com/user-attachments/files/17472031/canal.parse-1.1.7.jar.zip , 本jar的build环境为: Java-1.8.0_221；如有需要，请使用本项目下的分支 feature/canal-1.1.7-hotfix-lyfing2410 build `parse` 模块即可，会得到jar包: canal.parse-1.1.7.jar


2、消费位点，仅需要设置journalName + position即可，以下为ZK中的设置示例
```
get /otter/canal/destinations/template_dest/1001/cursor

# set上述key的value示例，仅需设置journalName + position即可，但要保证journalName文件在OSS上存在，OSS列表请前往阿里云RDS实例详情页 > 备份恢复 > 基础备份列表 > 日志备份 中查看

{"@type":"com.alibaba.otter.canal.protocol.position.LogPosition","identity":{"slaveId":-1,"sourceAddress":{"address":"rm-bp1v****ab60.mysql.rds.aliyuncs.com","port":3306}},"postion":{"gtid":"","included":false,"journalName":"mysql-bin.003515","position":4}}
```

3、需要暂时关闭tableMetaTSDB功能
```
canal.instance.tsdb.enable=false
```