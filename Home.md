

##   PiFlow是一个简单易用，功能强大的大数据流水线系统


###  目录
* #### 特性
* ####  架构
* ####  要求
* ####  开始
### 特性

* ####  简单易用
  1.  #####   可视化配置流水线
  1.  #####   监控流水线
  1.  #####  查看流水线日志
  1.  #####   检查点功能

* #### 扩展性强:

  1.  ##### 支持自定义开发数据处理组件

* #### 性能优越：

  1.  ##### 基于分布式计算引擎Spark开发

* #### 功能强大：

  1.  ##### 提供100+的数据处理组件
  1.  ##### 包括Hadoop 、Spark、MLlib、Hive、Solr、Redis、MemCache、ElasticSearch、JDBC、MongoDB、HTTP、FTP、XML、CSV、JSON等
  1.  ##### 集成了微生物领域的相关算法
###  架构
![](https://github.com/cas-bigdatalab/piflow/blob/master/doc/architecture.png) 

###  要求
* ####  JDK 1.8 及以上版本
* ####  Apache Maven 3.1.0 及以上版本
* ####  Git Client
* ####  Spark-2.1.0 及以上版本
* ####  Hadoop-2.6.0 及以上版本
###  开始
如何Build: mvn clean package -Dmaven.test.skip=true

      [INFO] Replacing original artifact with shaded artifact.
      [INFO] Replacing /opt/project/piflow/piflow-server/target/piflow-server-0.9.jar with /opt/project/piflow/piflow-server/target/piflow-server-0.9-shaded.jar
      [INFO] ------------------------------------------------------------------------
      [INFO] Reactor Summary:
      [INFO] 
      [INFO] piflow-project ..................................... SUCCESS [  4.602 s]
      [INFO] piflow-core ........................................ SUCCESS [ 56.533 s]
      [INFO] piflow-bundle ...................................... SUCCESS [02:15 min]
      [INFO] piflow-server ...................................... SUCCESS [03:01 min]
      [INFO] ------------------------------------------------------------------------
      [INFO] BUILD SUCCESS
      [INFO] ------------------------------------------------------------------------
      [INFO] Total time: 06:18 min
      [INFO] Finished at: 2018-12-24T16:54:16+08:00
      [INFO] Final Memory: 41M/812M
      [INFO] ------------------------------------------------------------------------
如何运行Piflow Server：

* 使用Intellij Idea:

  1.  编辑config.properties文件
  1.  build piflow工程，生成piflow-server.jar
  1.  运行cn.piflow.api.Main
  1.  切记设置SPARK_HOME
* 直接运行release版本:

  1. 下载release版本，地址：https://github.com/cas-bigdatalab/piflow_release
  1. 将build好的piflow-server.jar拷贝到piflow_release文件夹（由于git不能上传超过1G大文件，故需自行build piflow-server.jar）
  1. 编辑config.properties文件
  1. 运行start.sh 或者后台运行 nohup ./start.sh > piflow.log 2>&1 &

* 如何配置config.properties

      #server ip and port
      #server ip and port
      server.ip=10.0.86.191
      server.port=8002
      h2.port=50002

      #spark and yarn config
      spark.master=yarn
      spark.deploy.mode=cluster
      yarn.resourcemanager.hostname=10.0.86.191
      yarn.resourcemanager.address=10.0.86.191:8032
      yarn.access.namenode=hdfs://10.0.86.191:9000
      yarn.stagingDir=hdfs://10.0.86.191:9000/tmp/
      yarn.jars=hdfs://10.0.86.191:9000/user/spark/share/lib/*.jar
      yarn.url=http://10.0.86.191:8088/ws/v1/cluster/apps/

      #hive config
      hive.metastore.uris=thrift://10.0.86.191:9083

      #piflow-server.jar path
      piflow.bundle=/opt/piflowServer/piflow-server-0.9.jar

      #checkpoint hdfs path
      checkpoint.path=hdfs://10.0.86.89:9000/piflow/checkpoints/

      #debug path
      debug.path=hdfs://10.0.88.191:9000/piflow/debug/

      #yarn url
      yarn.url=http://10.0.86.191:8088/ws/v1/cluster/apps/

      #the count of data shown in log
      data.show=10

      #h2 db port
      h2.port=50002

如何运行Piflow Web：

* https://github.com/cas-bigdatalab/piflow-web
如何使用：

* 命令行方式
   1. 流水线样例配置

         他```
fgbds
          gj,
          ```
          `print "hello world"`