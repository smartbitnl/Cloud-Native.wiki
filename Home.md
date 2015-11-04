## Cloud Native course
###proposed major changes
* Upgrade to <a href="https://getfedora.org/en/cloud/download/docker.html" target="_blank">Fedora 23</a>
```
curl -L https://download.fedoraproject.org/pub/fedora/linux/releases/23/Docker/x86_64/Fedora-Docker-Base-23-20151030.x86_64.tar.xz > Fedora-Docker-Base-23-20151030.x86_64.tar.xz
docker load -i Fedora-Docker-Base-23-20151030.x86_64.tar.xz
docker run -it --rm Fedora-Docker-Base-23-20151030.x86_64.tar.xz bash -c "uname -r"
$ 4.0.4-301.fc22.x86_64 # Fedora 22??
```
* Upgrade to <a href="https://blog.docker.com/2015/11/docker-1-9-production-ready-swarm-multi-host-networking/" target="_blank">Docker 1.9</a>  

### Proposed minor changes
* in [Docker Introduction](http://nkhare.github.io/data_and_network_containers/Docker_Introduction/) update 
```
docker commit -a "mybusybox" -m "busybox updated" busyboxC  linux/mybusybox
docker images
docker save -o mybusybox.tar linux/mybusybox
docker save linux/mybusybox | xz >mybusybox.tar.xz
ls -l
docker rmi linux/mybusybox
docker images
docker load -i mybusybox.tar.xz
docker images  # Notice the same IMAGE ID after re-loading from the .tar.xz file
```


* 