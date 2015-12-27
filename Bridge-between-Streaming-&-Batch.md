I'm seeking the means to move data between Streaming data (e.g. Kafka) and Batch data (HDFS, HBase).  
Some known opensource solutions here:  

* Sqoop  
http://stackoverflow.com/questions/27162380/can-apache-sqoop-and-flume-be-used-interchangeably/27162647#27162647
* LinkedIn Goblin  
https://github.com/linkedin/gobblin/wiki/Getting%20Started
* Flume/Flaska  
http://blog.cloudera.com/blog/2014/11/flafka-apache-flume-meets-apache-kafka-for-event-processing/  
    Flume could be used to ingest high throughput data from sources like below and insert into destinations (sinks) below.  
    Commonly used flume sources:  
    ** Spooling directory - directory in which lot of files are being created, used mostly for collecting and aggregating log data
    ** JMS - collect metrics from JMS based systems
    ** And lots more

    Commonly used flume sinks:  
    ** HDFS
    ** HBase
    ** Solr
    ** ElasticSearch
    ** And lots more

* Kafka Eco System  
https://cwiki.apache.org/confluence/display/KAFKA/Ecosystem