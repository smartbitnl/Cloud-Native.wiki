# Cloud Native course

### proposed updates in [Setup](http://nkhare.github.io/data_and_network_containers/Setup/)
* Get the Vagrant file for building <a href="https://getfedora.org/en/cloud/download/docker.html" target="_blank">Fedora 23</a> with <a href="https://blog.docker.com/2015/11/docker-1-9-production-ready-swarm-multi-host-networking/" target="_blank">Docker 1.9</a>
```bash
vagrant plugin install vagrant-vbguest # automatically install/update VirtualBox Guest Additions
mkdir course ; cd $_                   # create a course directory and go into it
wget -q --backups=10 https://raw.githubusercontent.com/smartbitnl/Cloud-Native/master/Vagrantfile
```

### proposed updates in [Docker Introduction](http://nkhare.github.io/data_and_network_containers/Docker_Introduction/)

Once an system is working properly it can be saved, exported, compressed and shipped to somewhere else. There it can be imported and run.
* Creating an image from container
```bash
docker run -idt  --name busyboxC busybox /bin/sh
docker commit -a "mybusybox" -m "busybox updated" busyboxC  linux/mybusybox
docker images
```
* Save an image to file
```bash
docker save -o mybusybox.tar linux/mybusybox       # save as a tar-ball
docker save linux/mybusybox | xz >mybusybox.tar.xz # save and compress
ls -l mybusybox*                      # notice the compression of the xz file
```
* Removing an image
```bash
docker rmi linux/mybusybox            # ReMove Image
docker images                         # the image has been removed
```
* load a file image
```bash
docker load -i mybusybox.tar.xz       # automatically decompresses
docker images                         # Notice the SAME Image Id as previous
```

* Building image from Dockerfile
```bash
mkdir centos
echo "FROM docker.io/centos" > centos/Dockerfile
echo "RUN date > ~/date" >> centos/Dockerfile
cat centos/Dockerfile
docker build -t centoswithdate centos/       # last parameter 'centos' is path to Dockerfile
docker run -it --rm centoswithdate bash -c "cat ~/date"  # notice time of build
docker build -t centoswithdate centos/       # build but nothing has changed
docker run -it --rm centoswithdate bash -c "cat ~/date"  # date/time NOT updated
docker rmi centoswithdate
docker build -t centoswithdate centos/       # new image ID
docker run -it --rm centoswithdate bash -c "cat ~/date"  # new date/time
```

* we update our image by adding a new layer, eg add some code or a new library
```bash
docker images -a centoswithdate         # tag :latest and BUILD ID
echo "RUN date > ~/date2" >> centos/Dockerfile
docker build -t centoswithdate centos/
docker run -it --rm centoswithdate bash -c "cat ~/date && cat ~/date2"
docker images -a centoswithdate         # second layer with tag :latest
```

* where are images stored by default? **move this storage chapter?**
```bash
sudo cat /var/lib/docker/repositories-devicemapper | python -mjson.tool
```

* cleanup
```bash
docker rm -f `docker ps -a -q`    # remove all running machines
docker rmi centoswithdate
```


Pro tip :+1: <a href="https://medium.com/@mccode/the-misunderstood-docker-tag-latest-af3babfd6375" target="_blank">The misunderstood Docker tag: latest</a> and why you should have the discipline of versioning your tags.

_Optionally_ on labvm-2 use `mybusybox.tar.xz` and `Dockerfile` to create running docker containers

**TO DO** add build from github, optionally in a new chapter on Continuous Integration / Continuous Integration CI/CD.
### proposed updates in [Docker networking](http://nkhare.github.io/data_and_network_containers/networking/)

```bash
docker run -it centos ip route ls
docker run -it --rm --net=host centos bash -c "ip route ls ;ip a | grep -A 2 'state UP'"
docker run -it --rm centos bash -c "ip route ls ;ip a | grep -A 2 'state UP'"
```

### proposed updates in [Docker Libnetwork](http://nkhare.github.io/data_and_network_containers/libnetwork/)
In Docker 1.9 <a href="http://docs.docker.com/engine/userguide/networking/dockernetworks/" target="_blank">new commands</a> like `docker network ls`

### Calico as a libnetwork plugin
The new network driver is used by Project Calico, that uses BGP

Calico can provide networking for containers in a Docker environment. Each container gets its
own IP and fine grain security policy. In addition, Calico can be deployed
**without** _encapsulation or overlays_ to provide high performance at massive
scales. For more information on Project Calico see
http://www.projectcalico.org/learn/.

Steps

1. [Project Calico Environment setup](https://github.com/projectcalico/calico-docker/blob/v0.10.0/docs/getting-started/libnetwork/EnvironmentSetup.md)
1. [demonstration of Calico libnetwork plugin](https://github.com/projectcalico/calico-docker/blob/v0.10.0/docs/getting-started/libnetwork/Demonstration.md)

<a href="https://github.com/projectcalico/calico-docker/blob/master/docs/getting-started/VagrantCoreOS.md" target="_blank">Calico & CoreOS</a>

* show _bridge_ networks on docker host
```bash
docker network ls
docker network inspect `docker network ls -q`
sudo iptables --list
```

## proposed new chapter **CI/CD**
### using github on OS X
1. create an account at [github](github.com). Use your Password Vault to generate a password, eg 1Password
1. have git installed, either way. [Troubleshooting git versions](http://michaelcrump.net/step-by-step-how-to-update-git/)
  * [Xcode](https://developer.apple.com/downloads/index.action). `git --version` will show `git version x.y.z (Apple Git-xx)`
  * [GitHub site](http://git-scm.com/download/mac). `git --version` will show `git version x.y.z`

There are <a href="https://help.github.com/articles/which-remote-url-should-i-use/" target="_blank">two ways to clone GitHub</a>. Each has it own way to authenticate:
  1. _native_ https using GitHub username. The GitHub password can be stored in OSX keyvault
  1. SSH with a private-public keypair. The password to the private key can be store in the OSX keyvault   

### OSX option 1: GitHub native over https
   see https://help.github.com/articles/caching-your-github-password-in-git/

### OSX option 2: SSH with private-public keypair
Assuming that `ssh-add -l` shows `The agent has no identities.`

* TIP: use your Password Vault to generate a passphrase for the Private key.  
* create an private-public keypair for your github account:
```bash
ssh-keygen -t ed25519 -b 4096 -f ~/.ssh/github_ed25519 -C "your_email@youremail.com" # CREATE KEY PAIR in file ~/.ssh/github_ed25519
```

  output:
  ```bash
  Enter passphrase for /Users/<yourname>/.ssh/github_rsa:
  Identity added: /Users/<yourname>/.ssh/github_rsa (/Users/<yourname>/.ssh/github_rsa)
  ```
* some housekeeping so that
```bash
ssh-add ~/.ssh/github_rsa
cat >~/.ssh/config <<-EOF
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_rsa
EOF
ssh -G github.com | grep git                # verify ~/.ssh/config
git config --global push.default simple     # default, get rid of message
pbcopy <~/.ssh/github_rsa.pub               # copy public key in clipboard
```
* attach (or paste) the private-key file in the Password Vault
* Add the private key to your <a href="GitHub account" target="_blank">https://github.com/login</a> as described in <a href="https://help.github.com/articles/generating-ssh-keys/#step-4-add-your-ssh-key-to-your-account" target="_blank">Step 4</a>.
* verify access with `ssh -T git@github.com` output `Hi <your_github_name>! You ve successfully authenticated, but GitHub does not provide shell access.`
* pull code with `git pull git@github.com:<repository>/project/etc`
* push code should work normal `git commit -am 'comment'; git push origin master`
