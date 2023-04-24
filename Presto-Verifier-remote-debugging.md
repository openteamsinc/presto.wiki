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
Following [Verifier doc](https://prestodb.io/docs/current/admin/verifier.html) to create MySql tables