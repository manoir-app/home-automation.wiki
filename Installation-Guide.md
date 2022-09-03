# Installation guide

Based on a Ubuntu Server "minimized" version 22.04.

## MicroK8S

During installation or just after, you should deploy MicroK8S and and those services :

- dashboard
- dns
- Ingress
- host-storage

## Create a local server path for hosting all the files

```
sudo mkdir /home-automation/docker
```


## A docker registry

If you plan to develop your own extensions, you'll need a registry. We tried to use MicroK8S internal registry, but it's a bit cumbersome to get all the ingress to work, so we suggest you install Docker's Registry.

1. Create a subdirectory in home-automation to keep files

```
sudo mkdir /home-automation/docker
sudo mkdir /home-automation/docker/registry
```

2. install Registry:2
```
sudo docker run -d -p 5000:5000 --restart=always --name registry  -v /mnt/registry:/home-automation/docker/registry  registry:2
```

3. add the registry to MicroK8S list of "usable" registries. 

```
sudo vim /var/snap/microk8s/current/args/containerd-template.toml
```

Go to the en of file and add a bloc with

```
[plugins."io.containerd.grpc.v1.cri".registry.mirrors."{your IP}:5000"]
          endpoint = ["http://{your IP}:5000"]
```

4. Stop and restart MicroK8S

```
microk8s stop
microk8s start
```
