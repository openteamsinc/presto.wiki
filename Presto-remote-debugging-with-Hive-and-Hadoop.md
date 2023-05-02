
# Hadoop (Pseudo-Distributed mode) setup
## Prerequisites
#### Java 1.8
#### ssh must be installed and sshd must be running
`$ sudo apt-get install ssh`<br/>
`$ sudo apt-get install pdsh`<br/>
`$ sudo echo "ssh" > /etc/pdsh/rcmd_default`

## Download and installation
To get a Hadoop distribution, download a recent [stable release](https://hadoop.apache.org/releases.html) from one of the Apache Download Mirrors.

`$ tar -xvzf hadoop-x.y.z.tar.gz`

## Configuration
#### 1.	Add JAVA_HOME and HADOOP_HOME to file /home/&lt;username&gt;/.bashrc, they should point to your installation root directories.
`export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64`<br/>
`export HADOOP_HOME=/home/<username>/hadoop-x.y.z`<br/>

And run dot command<br/>
`$ . ~/.bashrc`

#### 2.	$HADOOP_HOME}/etc/haddop/core-site.xml, inside &lt;configuration&gt; tag add the following properties. **Make sure to replace “/home/&lt;username&gt;/hadoop-3.3.0” with your own directories**. By default, Hadoop uses /tmp as hadoop.tmp.dir, which is cleaned when Linux is rebooted and causes Hadoop fail to start.

```
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
    <property>
        <name>hadoop.tmp.dir</name>
        <value>/home/<username>/hadoop-3.3.0/tmp/hadoop-${user.name}</value>
        <description>A base for other temporary directories.</description>
    </property>
```

#### 3.	$HADOOP_HOME}/etc/haddop/hdfs-site.xml, inside &lt;configuration&gt; tag, add

```
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
```

#### 4.	$HADOOP_HOME}/etc/haddop/mapred-site.xml, add properties to &lt;configuration&gt;

```
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
    <property>
        <name>mapreduce.application.classpath</name>
        <value>$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/*:$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/lib/*</value>
    </property>
```

#### 5.	$HADOOP_HOME}/etc/haddop/yarn-site.xml

```
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.nodemanager.env-whitelist</name>
        <value>JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME</value>
    </property>
```

#### 6.	Make sure ssh is working

`$ ssh localhost`

If you cannot ssh to localhost without a passphrase, execute the following commands:

`$ ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa`<br/>
`$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`<br/>
`$ chmod 0600 ~/.ssh/authorized_keys`

#### 7.	In the installation root directory, format HDFS:

`$ bin/hdfs namenode -format`

#### 8.	Start NameNode daemon and DataNode daemon:

`$ sbin/start-dfs.sh`

If you see "JAVA_HOME not set" error, set it in etc/hadoop/hadoop-env.sh.

#### 9.	Browse the web interface for the NameNode; by default it is available at:

`http://localhost:9870/`

#### 10.	Make the HDFS directories required to execute MapReduce jobs:

`$ bin/hdfs dfs -mkdir /user`<br/>
`$ bin/hdfs dfs -mkdir /user/<username>`

#### 11.	Copy the input files into the distributed filesystem:

`$ bin/hdfs dfs -mkdir input`<br/>
`$ bin/hdfs dfs -put etc/hadoop/*.xml input`

#### 12.	Run some of the examples provided:

`$ bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-3.2.2.jar grep input output 'dfs[a-z.]+'`

#### 13.	Examine the output files: Copy the output files from the distributed filesystem to the local filesystem and examine them:

`$ bin/hdfs dfs -get output output`<br/>
`$ cat output/*`

#### 14.	When you’re done, stop the daemons with:

`$ sbin/stop-dfs.sh`

#### 15.	Start ResourceManager daemon and NodeManager daemon:

`$ sbin/start-yarn.sh`

#### 16.	Browse the web interface for the ResourceManager; by default it is available at:

`http://localhost:8088/`

#### 17.	When you’re done, stop the daemons with:

`$ sbin/stop-yarn.sh`

## Run and Stop

#### 1.	Start and stop NameNode

`$ sbin/start-dfs.sh`<br/>
`$ sbin/stop-dfs.sh`

#### 2.	Start and stop Yarn

`$ sbin/start-yarn.sh`<br/>
`$ sbin/stop-yarn.sh`

# Hive Setup
## Prerequisites
#### 1.	Java 1.7+
#### 2.	Hadoop 2.0+

## Download and installation
#### Download it from https://hive.apache.org/downloads.html and untar it:

`tar -xzvf hive-x.y.z.tar.gz`

## Configuration
#### 1.	Add environment variables to .bashrc

`export HIVE_HOME=<Hive installation root>`
`export PATH=$HIVE_HOME/bin:$PATH`

Run dot command

`$ . ~/.bashrc`

#### 2.	Make sure Hadoop and Hive use the same version of Guava

`$ rm $HIVE_HOME/lib/guava-19.0.jar`<br/>
`$ cp $HADOOP_HOME/share/hadoop/hdfs/lib/guava-27.0-jre.jar $HIVE_HOME/lib/`

#### 3.	Make sure you won’t get an error like “Relative path in absolute URI”. At the top of conf/hive-site.xml, inside &lt;configuration&gt; tag, add
`$ cp hive-default.xml.template hive-site.xml`<br/>

```
  <property>
    <name>system:java.io.tmpdir</name>
    <value>/tmp/hive/java</value>
  </property>
  <property>
    <name>system:user.name</name>
    <value>${user.name}</value>
  </property>
```

#### 4.	Create Hadoop directories for HIVE

`$ $HADOOP_HOME/bin/hadoop fs -mkdir /tmp`<br/>
`$ $HADOOP_HOME/bin/hadoop fs -mkdir /user/hive`<br/>
`$ $HADOOP_HOME/bin/hadoop fs -mkdir /user/hive/warehouse`<br/>
`$ $HADOOP_HOME/bin/hadoop fs -chmod g+w /tmp`<br/>
`$ $HADOOP_HOME/bin/hadoop fs -chmod g+w /user/hive/warehouse`

#### 5.	Initialization

`$ $HIVE_HOME/bin/schematool -dbType derby -initSchema`

#### 6.	To use the Hive command line interface (CLI) from the shell:

`$ $HIVE_HOME/bin/hive`

If you get an error, remove the directory metastore_db and run initialization from previous step again.

#### 7.	To start Beeline and HiveServer2 in the same process for testing purpose, for a similar user experience to HiveCLI:

`$ $HIVE_HOME/bin/beeline -u jdbc:hive2://`

#### 8.	To run and stop the HCatalog server

`$ $HIVE_HOME/hcatalog/sbin/hcat_server.sh start`<br/>
`$ $HIVE_HOME/hcatalog/sbin/hcat_server.sh stop`

# Presto Setup
## Prerequisites
#### 1.	Java 1.8
#### 2.	Hadoop
#### 3.	Hive

## Installation
Download Presto from https://prestodb.io/download.html **Or for debugging purpose, copy your own build from &lt;Presto source code root&gt;/presto-server/target/presto-server-0.xyz-SNAPSHOT.tar.gz**

`tar -xzvf <Presto .gz file>`

## Configuration
#### 1.	&lt;Presto Installation root&gt;/etc/node.properties, add the following lines. Please make sure the directory /home/&lt;username&gt;/data exists in your system.

```
node.environment=production
node.id=ffffffff-ffff-ffff-ffff-ffffffffffff
node.data-dir=/home/<username>/data
```

#### 2.	&lt;Presto Installation root&gt;/etc/jvm.config

```
-server
-Xmx16G
-XX:+UseG1GC
-XX:G1HeapRegionSize=32M
-XX:+UseGCOverheadLimit
-XX:+ExplicitGCInvokesConcurrent
-XX:+HeapDumpOnOutOfMemoryError
-XX:+ExitOnOutOfMemoryError
```

#### 3.	&lt;Presto Installation root&gt;/etc/config.properties

```
coordinator=true
node-scheduler.include-coordinator=true
http-server.http.port=8080
query.max-memory=5GB
query.max-memory-per-node=1GB
query.max-total-memory-per-node=2GB
discovery-server.enabled=true
discovery.uri=http://localhost:8080
```

#### 4.	&lt;Presto Installation root&gt;/etc/log.properties

`com.facebook.presto=INFO`

#### 5.	&lt;Presto Installation root&gt;/etc/catalog/hive.properties

```
connector.name=hive-hadoop2
hive.metastore.uri=thrift://localhost:9083
```

## Run and Stop
#### 1.	Start Hadoop if haven’t. From &lt;Hadoop installation root&gt;,

`$ sbin/start-dfs.sh`<br/>
`$ sbin/start-yarn.sh`

#### 2.	Start hcatalog on default port 9803, from &lt;Hive installation root&gt;,

`$ hcatalog/sbin/hcat_server.sh start`

#### 3.	Start and stop Presto

`$ bin/launcher start`<br/>
`$ bin/launcher stop`

# Remote Debug Presto
## Build Presto artifacts
#### Follow the instructions at https://github.com/prestodb/presto to build Presto from source code.

## Install your build.
Follow **Presto Setup** section to install your build.

## Config JVM
#### Append the next line to &lt;Presto installation root&gt;/etc/jvm.config:

`agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005`

## Download and install [IntelliJ](https://www.jetbrains.com/idea/)
## Follow [PrestoDB](https://github.com/prestodb/presto) to start IntelliJ
## Config IntelliJ
#### 1.	From main menu, run -> Edit Configurations
#### 2.	In the Run/Debug Configuration dialog, click Icons general add on the toolbar or press Alt+Insert. Select Remote JVM debug from the list.
#### 3.	Config as following
Name: &lt;Name like “`Remote Debug Presto`”&gt;<br/>
Debugger Mode: `Attach to remote JVM`<br/>
Host: `localhost`<br/>
Port: `5005`<br/>
Command line arguments for remote JVM: `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005`<br/>
Use module classpath: `presto-main`

Press `OK `to save your configuration.

## Start Presto
Please see **Presto Setup** section to start Presto. Once started, it will wait for IntelliJ to attach process.

## Attach to Process
#### 1.	Set a break point in PrestoServer.java, method run().
#### 2.	From main menu, run -> Attach to Process
#### 3.	Select the process in the list that has port number 5005.
#### 4.	The execution will hit the break point and you can start debug Presto!
