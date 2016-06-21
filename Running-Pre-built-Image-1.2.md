These instruction are valid for 1.2 version of backend node (Changes: smaller size, combined binaries). 

Linux users, install docker using `wget -qO- https://get.docker.com/ | sh`. Windows and Mac user, download Docker installer program from https://www.docker.com/products/docker-toolbox.

After successful installation of Docker, run the following commands to download required docker images (livelygig/backend contains both backend and UI in same docker hub image):
```
docker pull mongo
docker pull livelygig/backend:1.2
```
After downloads are complete, create docker containers from each image.

```
MongoDB container: 
docker run --name mdb1 -p 27017:27017 -d mongo
```
```
Backendnode (edit MongodDB IP address if need) container:
docker run -it --link mdb1:mongo -e DB_HOST=192.168.99.100 \
             -p 8888:9876 -p 80:9000 --name backendnode \
             -d livelygig/backend:1.2 /usr/local/splicious/splicious.sh
```
```
Running new UI:
docker exec -it backendnode /bin/bash
```
At the # prompt run the following commands
```
cd /usr/local/frontui/
./frontui.sh start
```
```
Accessing UI (Edit the IP address if needed):
Old UI: http://192.168.99.100:8888/agentui/agentui.html?demo=false
New UI: http://192.168.99.100
```
The default username is admin@localhost and password for it is "a" without the quote.