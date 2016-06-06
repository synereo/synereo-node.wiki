If docker images are already created using [prebuilt](https://github.com/synereo/dockernode/wiki/Running-Pre-built-Image) then use the following command to run them
```
docker start mdb1
docker start backendnode
```
If need to connect to docker OS then use the following command
```
docker exec -it backendnode /bin/bash
```
And continue to access
```
Accessing UI (Edit the IP address if needed i.e. in Ubuntu the IP address 172.17.0.1):
Old UI: http://192.168.99.100:8888/agentui/agentui.html?demo=false
New UI: http://192.168.99.100
```