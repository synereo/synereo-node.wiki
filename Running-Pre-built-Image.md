Linux users, install docker using `wget -qO- https://get.docker.com/ | sh`. 
Some Linux distributions require server reboot after running the install script.
Windows and Mac user, download Docker installer program from https://www.docker.com/products/docker-toolbox.

If you already have downloaded all docker images then use [running existing images](https://github.com/synereo/dockernode/wiki/Running-existing-images) page.

After successful installation of Docker, run the following commands to download required docker images:
```
docker pull mongo
docker pull livelygig/backend
docker pull livelygig/uis
```
After downloads are complete, create docker containers from each image.

```
MongoDB: 
docker run --name mdb1 -p 27017:27017 -d mongo
```
```
Backendnode (edit MongodDB IP address if needed i.e. running on linux then use 172.17.0.1):
docker run -it --link mdb1:mongo -e MONGODB_HOST=192.168.99.100 -p 8888:9876 --name backendnode -d livelygig/backend /usr/local/splicious/run.sh
```
```
Running new UI (edit backend IP address and API_PORT if needed i.e. running on linux then use 172.17.0.1):
docker run -it -p 80:9000 -e RUN_PORT=9000 -e API_HOST=192.168.99.100 -e API_PORT=8888 --name ui -d livelygig/uis /usr/local/frontui/runsui.sh
```
```
Accessing UI (Edit the IP address if needed i.e. for Linux most likely 172.17.0.1):
Old UI: http://192.168.99.100:8888/agentui/agentui.html?demo=false
New UI: http://192.168.99.100
or 
Old UI: http://172.17.0.1:8888/agentui/agentui.html?demo=false
New UI: http://172.17.0.1

```

The default username is [admin@localhost]<br/>
The default password is [a]
