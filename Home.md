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

Once an system is working properly it can be saved, exported, compressed and shipped to somewhere else. There it can be imported again and run AS-IS.
```
docker commit -a "mybusybox" -m "busybox updated" busyboxC  linux/mybusybox
docker images
docker save -o mybusybox.tar linux/mybusybox            # save as a tar-ball
docker save linux/mybusybox | xz >mybusybox.tar.xz      # save and compress
ls -l                                                   # notice the compression of the xz file
docker rmi linux/mybusybox                              # ReMove Image
docker images                                           # the image has been removed
docker load -i mybusybox.tar.xz                         # load .tar.xz back into local image 
docker images                                           # Notice the SAME Image Id as previous 
```
_Optionally_ import `mybusybox.tar.xz` on labvm-2


* 