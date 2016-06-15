If docker images are already created using [prebuilt](https://github.com/synereo/dockernode/wiki/Running-Pre-built-Image) then use the following command to run them
```
docker start mdb1
docker start backendnode
docker start ui
```
If need to connect to docker OS container then use the following command 
```
docker exec -it backendnode /bin/bash
or 
docker exec -it ui /bin/bash
```
AT # prompt you run various command.

And continue to access using UI
```
Accessing UI (Edit the IP address if needed i.e. in Ubuntu the IP address 172.17.0.1):
Old UI: http://192.168.99.100:8888/agentui/agentui.html?demo=false
New UI: http://192.168.99.100
or
Old UI: http://172.17.0.1:8888/agentui/agentui.html?demo=false
New UI: http://172.17.0.1

```