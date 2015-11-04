# Cloud Native course
##proposed major changes
* Upgrade to <a href="https://getfedora.org/en/cloud/download/docker.html" target="_blank">Fedora 23</a>
```
curl -L https://download.fedoraproject.org/pub/fedora/linux/releases/23/Docker/x86_64/Fedora-Docker-Base-23-20151030.x86_64.tar.xz > Fedora-Docker-Base-23-20151030.x86_64.tar.xz
docker load -i Fedora-Docker-Base-23-20151030.x86_64.tar.xz
docker run -it --rm Fedora-Docker-Base-23-20151030.x86_64.tar.xz bash -c "uname -r"
$ 4.0.4-301.fc22.x86_64 # Fedora 22??
```
* Upgrade to <a href="https://blog.docker.com/2015/11/docker-1-9-production-ready-swarm-multi-host-networking/" target="_blank">Docker 1.9</a>  

## Proposed minor changes
### proposed updates in [Docker Introduction](http://nkhare.github.io/data_and_network_containers/Docker_Introduction/) 

Once an system is working properly it can be saved, exported, compressed and shipped to somewhere else. There it can be imported and run.
* Creating an image from container
```
docker run -idt  --name busyboxC busybox /bin/sh
docker commit -a "mybusybox" -m "busybox updated" busyboxC  linux/mybusybox
docker images
```
* Save an image to file
```
docker save -o mybusybox.tar linux/mybusybox            # save as a tar-ball
docker save linux/mybusybox | xz >mybusybox.tar.xz      # save and compress
ls -l mybusybox*                                        # notice the compression of the xz file
```
* Removing an image
```
docker rmi linux/mybusybox                              # ReMove Image
docker images                                           # the image has been removed
```
* load a file image
```
docker load -i mybusybox.tar.xz                         # automatically decompresses 
docker images                                           # Notice the SAME Image Id as previous 
```

* Building image from Dockerfile
```
echo "FROM docker.io/centos" > Dockerfile
echo "RUN date > ~/date" >> Dockerfile
cat Dockerfile
docker build -t centoswithdate .                         # last parameter '.' is (required) path to Dockerfile
docker run -it --rm centoswithdate bash -c "cat ~/date"  # notice time of build 
docker build -t centoswithdate .                         # same image ID 
docker run -it --rm centoswithdate bash -c "cat ~/date"  # therefore date/time NOT updated
docker rmi centoswithdate
docker build -t centoswithdate .                         # new image ID
docker run -it --rm centoswithdate bash -c "cat ~/date"  # new date/time
docker rmi centoswithdate
```
_Optionally_ on labvm-2 use `mybusybox.tar.xz` and `Dockerfile` to create running docker containers

### proposed updates in [Docker Networking](http://nkhare.github.io/data_and_network_containers/networking/) 
In Docker 1.9 <a href="http://docs.docker.com/engine/userguide/networking/dockernetworks/" target="_blank">new commands</a> like `docker network ls`