#### Prerequisite:
1. CPU(s): 2
2. Docker installed
3. Virtualization on
![minikube ubuntu](https://github.com/tanalam2411/kubernetes/blob/master/wiki/minikube/minikube_ubuntu.png)

```sh
tan@master-node:~$ cat /etc/issue
Ubuntu 16.04.5 LTS 
```

```sh
tan@master-node:~$ lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                2
On-line CPU(s) list:   0,1
Thread(s) per core:    1
Core(s) per socket:    1
Socket(s):             2
NUMA node(s):          1

```


```sh
tan@ubuntu:~$ curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64   && sudo install minikube-linux-amd64 /usr/local/bin/minikube
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 37.3M  100 37.3M    0     0  3237k      0  0:00:11  0:00:11 --:--:-- 3516k
```

```sh
tan@ubuntu:~$ sudo minikube start
========================================
kubectl could not be found on your path. kubectl is a requirement for using minikube
To install kubectl, please run the following:

curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/v1.13.2/bin/linux/amd64/kubectl && chmod +x kubectl && sudo cp kubectl /usr/local/bin/ && rm kubectl

To disable this message, run the following:

minikube config set WantKubectlDownloadMsg false
========================================
Starting local Kubernetes v1.13.2 cluster...
Starting VM...
Downloading Minikube ISO
 181.48 MB / 181.48 MB [============================================] 100.00% 0s
E0123 03:14:15.272663    3725 start.go:205] Error starting host: Error creating host: Error executing step: Running precreate checks.
: VBoxManage not found. Make sure VirtualBox is installed and VBoxManage is in the path.

 Retrying.
E0123 03:14:15.282372    3725 start.go:211] Error starting host:  Error creating host: Error executing step: Running precreate checks.
: VBoxManage not found. Make sure VirtualBox is installed and VBoxManage is in the path
================================================================================
An error has occurred. Would you like to opt in to sending anonymized crash
information to minikube to help prevent future errors?

To disable this prompt, run: 'minikube config set WantReportErrorPrompt false'
================================================================================
Please enter your response [Y/n]: y


minikube failed :( exiting with error code 1
```
```sh
tan@ubuntu:~$ sudo minikube config set vm-driver none
========================================
kubectl could not be found on your path. kubectl is a requirement for using minikube
To install kubectl, please run the following:

curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/v1.13.2/bin/linux/amd64/kubectl && chmod +x kubectl && sudo cp kubectl /usr/local/bin/ && rm kubectl

To disable this message, run the following:

minikube config set WantKubectlDownloadMsg false
========================================
These changes will take effect upon a minikube delete and then a minikube start

```

```sh
tan@ubuntu:~$ sudo minikube start
========================================
kubectl could not be found on your path. kubectl is a requirement for using minikube
To install kubectl, please run the following:

curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/v1.13.2/bin/linux/amd64/kubectl && chmod +x kubectl && sudo cp kubectl /usr/local/bin/ && rm kubectl

To disable this message, run the following:

minikube config set WantKubectlDownloadMsg false
========================================
Starting local Kubernetes v1.13.2 cluster...
Starting VM...
E0123 03:15:07.210621    3760 start.go:205] Error starting host: Error creating host: Error executing step: Running precreate checks.
: docker cannot be found on the path for this machine. A docker installation is a requirement for using the none driver: exec: "docker": executable file not found in $PATH.

 Retrying.
E0123 03:15:07.211856    3760 start.go:211] Error starting host:  Error creating host: Error executing step: Running precreate checks.
: docker cannot be found on the path for this machine. A docker installation is a requirement for using the none driver: exec: "docker": executable file not found in $PATH


minikube failed :( exiting with error code 1
```

Install Docker then try again

```sh
tan@ubuntu:~$ sudo minikube start
Starting local Kubernetes v1.13.2 cluster...
Starting VM...
Getting VM IP address...
E0123 03:21:53.878712    8416 start.go:243] Error parsing version semver:  Version string empty
Moving files into cluster...
Downloading kubeadm v1.13.2
Downloading kubelet v1.13.2
Finished Downloading kubeadm v1.13.2
Finished Downloading kubelet v1.13.2
Setting up certs...
Connecting to cluster...
Setting up kubeconfig...
Stopping extra container runtimes...
Starting cluster components...

Verifying kubelet health ...
Verifying apiserver health ...
Kubectl is now configured to use the cluster.
===================
WARNING: IT IS RECOMMENDED NOT TO RUN THE NONE DRIVER ON PERSONAL WORKSTATIONS
	The 'none' driver will run an insecure kubernetes apiserver as root that may leave the host vulnerable to CSRF attacks

When using the none driver, the kubectl config and credentials generated will be root owned and will appear in the root home directory.
You will need to move the files to the appropriate location and then set the correct permissions.  An example of this is below:

	sudo mv /root/.kube $HOME/.kube # this will write over any previous configuration
	sudo chown -R $USER $HOME/.kube
	sudo chgrp -R $USER $HOME/.kube

	sudo mv /root/.minikube $HOME/.minikube # this will write over any previous configuration
	sudo chown -R $USER $HOME/.minikube
	sudo chgrp -R $USER $HOME/.minikube

This can also be done automatically by setting the env var CHANGE_MINIKUBE_NONE_USER=true
Loading cached images from config file.


Everything looks great. Please enjoy minikube!
```

```sh
tan@ubuntu:~$ sudo minikube dashboard
Enabling dashboard ...
Verifying dashboard health ...
Launching proxy ...
Verifying proxy health ...
Opening http://127.0.0.1:37885/api/v1/namespaces/kube-system/services/http:kubernetes-dashboard:/proxy/ in your default browser...
/usr/bin/xdg-open: 778: /usr/bin/xdg-open: www-browser: not found
/usr/bin/xdg-open: 778: /usr/bin/xdg-open: links2: not found
/usr/bin/xdg-open: 778: /usr/bin/xdg-open: elinks: not found
/usr/bin/xdg-open: 778: /usr/bin/xdg-open: links: not found
/usr/bin/xdg-open: 778: /usr/bin/xdg-open: lynx: not found
/usr/bin/xdg-open: 778: /usr/bin/xdg-open: w3m: not found
xdg-open: no method available for opening 'http://127.0.0.1:37885/api/v1/namespaces/kube-system/services/http:kubernetes-dashboard:/proxy/'
failed to open browser: exit status 3


^C
```

```sh
tan@ubuntu:~$ sudo kubectl proxy --address='0.0.0.0' --disable-filter=true
W0123 03:38:06.619382   20029 proxy.go:140] Request filter disabled, your proxy is vulnerable to XSRF attacks, please be cautious
Starting to serve on [::]:8001
```

**Visit url** - [http://$vm_ip:8001/api/v1/namespaces/kube-system/services/http:kubernetes-dashboard:/proxy/#!/overview?namespace=default](http://$vm_ip:8001/api/v1/namespaces/kube-system/services/http:kubernetes-dashboard:/proxy/#!/overview?namespace=default)

___________________________________________________
![minikube kubernetes dashboard](https://github.com/tanalam2411/kubernetes/blob/master/wiki/minikube/minikube_dashboard.png)


```sh
tan@ubuntu:~$ sudo docker images
REPOSITORY                                TAG                 IMAGE ID            CREATED             SIZE
k8s.gcr.io/kube-apiserver                 v1.13.2             177db4b8e93a        12 days ago         181MB
k8s.gcr.io/kube-proxy                     v1.13.2             01cfa56edcfc        12 days ago         80.3MB
k8s.gcr.io/kube-controller-manager        v1.13.2             b9027a78d94c        12 days ago         146MB
k8s.gcr.io/kube-scheduler                 v1.13.2             3193be46e0b3        12 days ago         79.6MB
k8s.gcr.io/kubernetes-dashboard-amd64     v1.10.1             f9aed6605b81        5 weeks ago         122MB
k8s.gcr.io/coredns                        1.2.6               f59dcacceff4        2 months ago        40MB
k8s.gcr.io/etcd                           3.2.24              3cab8e1b9802        4 months ago        220MB
k8s.gcr.io/kube-addon-manager             v8.6                9c16409588eb        11 months ago       78.4MB
k8s.gcr.io/pause                          3.1                 da86e6ba6ca1        13 months ago       742kB
gcr.io/k8s-minikube/storage-provisioner   v1.8.1              4689081edb10        14 months ago       80.8MB
```

```sh
tan@ubuntu:~$ docker ps -a --format "table {{.Image}}\t{{.Command}}\t{{.Names}}"
IMAGE                                     COMMAND                  NAMES
f59dcacceff4                              "/coredns -conf /etc…"   k8s_coredns_coredns-86c58d9df4-sh4t9_kube-system_8d40415c-1f01-11e9-870d-000c290aab3c_31
f59dcacceff4                              "/coredns -conf /etc…"   k8s_coredns_coredns-86c58d9df4-tm4xs_kube-system_8d3baad2-1f01-11e9-870d-000c290aab3c_31
k8s.gcr.io/kubernetes-dashboard-amd64     "/dashboard --insecu…"   k8s_kubernetes-dashboard_kubernetes-dashboard-ccc79bfc9-mcp6r_kube-system_19629842-1f03-11e9-9d05-000c290aab3c_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_kubernetes-dashboard-ccc79bfc9-mcp6r_kube-system_19629842-1f03-11e9-9d05-000c290aab3c_0
9c16409588eb                              "/opt/kube-addons.sh"    k8s_kube-addon-manager_kube-addon-manager-minikube_kube-system_5c72fb06dcdda608211b70d63c0ca488_2
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_kube-addon-manager-minikube_kube-system_5c72fb06dcdda608211b70d63c0ca488_2
177db4b8e93a                              "kube-apiserver --au…"   k8s_kube-apiserver_kube-apiserver-minikube_kube-system_17fda278c4c6bf0960a7617fc361b9e1_1
9c16409588eb                              "/opt/kube-addons.sh"    k8s_kube-addon-manager_kube-addon-manager-minikube_kube-system_5c72fb06dcdda608211b70d63c0ca488_1
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_kube-addon-manager-minikube_kube-system_5c72fb06dcdda608211b70d63c0ca488_1
gcr.io/k8s-minikube/storage-provisioner   "/storage-provisioner"   k8s_storage-provisioner_storage-provisioner_kube-system_8f7b9da2-1f01-11e9-870d-000c290aab3c_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_storage-provisioner_kube-system_8f7b9da2-1f01-11e9-870d-000c290aab3c_0
01cfa56edcfc                              "/usr/local/bin/kube…"   k8s_kube-proxy_kube-proxy-jrsxg_kube-system_8d3c9a65-1f01-11e9-870d-000c290aab3c_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_coredns-86c58d9df4-sh4t9_kube-system_8d40415c-1f01-11e9-870d-000c290aab3c_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_coredns-86c58d9df4-tm4xs_kube-system_8d3baad2-1f01-11e9-870d-000c290aab3c_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_kube-proxy-jrsxg_kube-system_8d3c9a65-1f01-11e9-870d-000c290aab3c_0
3193be46e0b3                              "kube-scheduler --ad…"   k8s_kube-scheduler_kube-scheduler-minikube_kube-system_9729a196c4723b60ab401eaff722982d_0
3cab8e1b9802                              "etcd --advertise-cl…"   k8s_etcd_etcd-minikube_kube-system_921e1872a06526326df49bbd64ae6199_0
b9027a78d94c                              "kube-controller-man…"   k8s_kube-controller-manager_kube-controller-manager-minikube_kube-system_b4bf37e5ec9f3db717a379275c31fb5f_0
177db4b8e93a                              "kube-apiserver --au…"   k8s_kube-apiserver_kube-apiserver-minikube_kube-system_17fda278c4c6bf0960a7617fc361b9e1_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_kube-scheduler-minikube_kube-system_9729a196c4723b60ab401eaff722982d_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_kube-controller-manager-minikube_kube-system_b4bf37e5ec9f3db717a379275c31fb5f_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_kube-apiserver-minikube_kube-system_17fda278c4c6bf0960a7617fc361b9e1_0
k8s.gcr.io/pause:3.1                      "/pause"                 k8s_POD_etcd-minikube_kube-system_921e1872a06526326df49bbd64ae6199_0
```
___________________________________________________
Refs:
1) [https://stackoverflow.com/questions/42294304/minikube-install-in-ubuntu-vm-vt-x-amd-v-enabling-to-vm-inside-another-vm](https://stackoverflow.com/questions/42294304/minikube-install-in-ubuntu-vm-vt-x-amd-v-enabling-to-vm-inside-another-vm)
2) [https://stackoverflow.com/questions/47173463/how-to-access-local-kubernetes-minikube-dashboard-remotely](https://stackoverflow.com/questions/47173463/how-to-access-local-kubernetes-minikube-dashboard-remotely)

