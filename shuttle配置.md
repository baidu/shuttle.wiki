shuttle配置
====
shuttle客户端使用shuttle.conf作为配置文件。

## HDFS配置
任务的输入和输出存储在HDFS上，并可能属于不同的HDFS集群。因此我们不使用Hadoop提供的XML进行配置，而需要在配置文件中提供HDFS的相关配置。我们关心的配置有：  
1. 主机名/IP (`input_host`/`output_host`)  
2. 端口号 (`input_port`/`output_port`)  
3. 用户名 (`input_user`/`output_user`)  
4. 密码 (`input_password`/`output_password`)  
特别地，如果用户在提交任务时提供的地址是HDFS格式的地址而非简单路径，形如：  
`hdfs://<hostname>:<port>/<path>`  
则任务优先使用该地址中包含的主机名及端口号，配置文件中的信息将被忽略。
## iNexus配置
由于shuttle需要通过iNexus获取Master的地址，因此需要配置iNexus的集群信息。同时为了支持同一iNexus集群管理多个shuttle Master，因此使用Nexus Root来区分不同的Master地址。因此我们关心的配置有：  
1. iNexus集群信息 (`nexus_cluster`)  
2. Nexus Root地址 (`nexus_root`)  
