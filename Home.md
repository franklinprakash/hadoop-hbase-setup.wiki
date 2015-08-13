Welcome to the hadoop-hbase-setup wiki!

Installation and Configuration of Hadoop and HBase in 
Pseudo-Distribution Mode

**Pre-Requisite :** 
Ubuntu 13.10
Oracle Java 7
OpenSSH
Hadoop 1.2.1
HBase 0.94.20

**Oracle Java Installation : **
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer
Java -version

**OpenSSH Installation :** 
sudo apt-get install openssh-server
ssh-keygen -t rsa -P ""
cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys

**Download the Hadoop and HBase packages using wget command: **

Hadoop 1.2.1 – wget https://archive.apache.org/dist/hadoop/core/hadoop-1.2.1/hadoop-1.2.1.tar.gz
HBase 0.94.20 – wget http://archive.apache.org/dist/hbase/hbase-0.94.20/hbase-0.94.20.tar.gz

**Extract the downloaded packages :**
tar xzf hadoop-1.2.1.tar.gz
tar xzf hbase-0.94.20.tar.gz

**Set Environment Variables : **
Configure the following environment variables in both /etc/profile and /etc/bash.bashrc file,

** Java Environment Variable**
export JAVA_HOME=/usr/lib/jvm/java-7-oracle
export PATH=$PATH:$JAVA_HOME/bin

** Hadoop Environment Variable**
export HADOOP_HOME=path-to-your-hadoop-extracted directory
export PATH=$PATH:$HADOOP_HOME/bin
export HADOOP_CONF_DIR=$HADOOP_HOME/conf

**HBASE Environment Variable**
export HBASE_HOME=path-to-your-hbase-extracted directory
export PATH=$PATH:$HBASE_HOME/bin

Note : Use below command to refresh the file 
source /etc/profile
source /etc/bash.bashrc

**Hadoop Installation and Configuration :**

Create a following directories in your home folder,
mkdir  mapreducedata
mkdir  hdfsdata

Navigate to $HADOOP_HOME/conf and open hadoop-env.sh file to add the following,
export JAVA_HOME=/usr/lib/jvm/java-7-oracle/
export HADOOP_HOME_WARN_SUPPRESS="TRUE"

**core-site.xml**
<configuration>
<property>
<name>fs.default.name</name>
<value>hdfs://hostname:9000</value>
</property>
</configuration

**hdfs-site.xml**
<configuration>
<property>
<name>dfs.name.dir</name>
<value>/home/maples/hdfsdata/name</value>
</property>
<property>
<name>dfs.data.dir</name>
<value>/home/maples/hdfsdata/data</value>
</property>
<property>
<name>dfs.replication</name>
<value>1</value>
</property>
</configuration>

**mapred-site.xml**
<configuration>
<property>
<name>mapred.job.tracker</name>
<value>hostname:9001</value>
</property>
<property>
<name>mapred.system.dir</name>
<value>/home/maples/mapreducedata/system</value>
</property>
<property>
<name>mapred.local.dir</name>
<value>/home/maples/mapreducedata/local</value>
</property>
</configuration>
masters
hostname

slaves
hostname

**Formatting the HDFS via the Namenode **

hadoop namenode -format
hadoop dfsadmin -report

**Starting/Stopping your Hadoop**

start-all.sh/stop-all.sh

Command to check the java daemons 
jps

NameNode
SecondaryNameNode
DataNode
JobTracker
TaskTracker

**HBase Installation and Configuration :**

hbase.env.sh
export JAVA_HOME=/usr/lib/jvm/java-7-oracle/
export HBASE_MANAGES_ZK=true

**hbase-site.xml**
<property>
<name>hbase.rootdir</name>
<value>hdfs://hostname:9000/hbase</value>
</property>
<property>
<name>hbase.cluster.distributed</name>
<value>true</value>
</property>
<property>
<name>hbase.zookeeper.quorum</name>
<value>hostname</value>
</property>
<property>
<name>dfs.replication</name>
<value>1</value>
</property>
<property>
<name>hbase.zookeeper.property.clientPort</name>
<value>2181</value>
</property>

**regionserver.xml**
hostname

Starting/Stopping your HBase

start-hbase.sh/stop-hbase .sh

Command to check the java daemons 
jps

NameNode
SecondaryNameNode
DataNode
JobTracker
TaskTracker
HMaster
HRegionServer
HquorumPeer


**Hadoop Web UI :**

Namenode : http://localhost:50070/dfshealth.jsp
Secondary Namenode : http://localhost:50090/status.jsp
Job Tracker : http://localhost:50030/jobtracker.jsp
Task Tracker : http://localhost:50060/tasktracker.jsp

**HBase Web UI :**

Master : http://localhost:60010/master-status
Region Servers : http://localhost:60030/rs-status


Third Party Data Visualization tool for HBase :
h-rider

Reference Link:
http://www.tutorialspoint.com/hbase/

**HBase Data Definition Language (DDL) :**

status
version
table_help
whoami
create "tablename","columnfamily"
list
describe "tablename"
alter
disable "tablename"
is_disable "tablename"
enable "tablename"
is_enable "tablename"
drop "tablename"
dropall "tablename"
grant

**HBase Data Manipulation Language (DML) :**

put "tablename","rowkey","columnfamily:qualifiername","value"
get "tablename","rowkey"
scan "tablename"
delete "tablename","rowkey"
deleteall "tablename","rowkey"
count "tablename"
truncate "tablename"
