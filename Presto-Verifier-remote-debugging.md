## Config two presto servers, one for Control and one for Test
Follow [Deploying Presto](https://prestodb.io/docs/current/installation/deployment.html#:~:text=Deploying%20Presto%201%20Installing%20Presto%20Download%20the%20Presto,...%205%20An%20Example%20Deployment%20with%20Docker%20) to set up 2 Presto servers. If you want to run Prestos on Hive catalog, please see [Presto remote debugging with Hive and Hadoop](https://github.com/openteamsinc/presto/wiki/Presto-remote-debugging-with-Hive-and-Hadoop).
Before starting the servers, make sure
* The two servers have different port numbers in ```etc/config.propedrties```
> For example, for Control server set 
```
http-server.http.port=8080
discovery.uri=http://localhost:8080
```
> and for Test Server, set
```
http-server.http.port=8081
discovery.uri=http://localhost:8081
```
* They have different data directories setup in ```etc/node.properties```
```
  node.data-dir=<point to Presto server's own data folder>
```

## Config Verifier
* Follow [Verifier doc](https://prestodb.io/docs/current/admin/verifier.html) to set up Verifier.
* Compile presto source code and copy the verifier jar file
```
  cp <path to Presto root directory>/presto-verifier/target/presto-verifier-0.281-SNAPSHOT-executable.jar verifier.jar
```
* To save snapshots, add to config.properties
```
running-mode=query-bank
save-snapshot=true
```
Comment out ```#save-snapshot=true``` to run Verifier in ```query-bank``` mode.
* Insert queries into verifier_queries
For example,
```
INSERT INTO verifier_queries(suite, name, control_catalog, control_schema, control_query, control_username,
    test_catalog, test_schema, test_query, test_username)
VALUES('suite', 'test1', 'hive', 'verifier_database', 'select * from control_table', 'APP',
    'hive', 'verifier_database', 'select * from test_table', 'APP');
```

## Run Verifier
* Run Verifier without debugging
```
java -Xmx2G -jar verifier.jar verify config.properties
```
* Run Verifier with debugging
```
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005 -Xmx1G -jar verifier.jar verify config.properties
```
And attach to IntelliJ by, Run->Attach Process