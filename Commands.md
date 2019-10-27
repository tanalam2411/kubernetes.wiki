
> kubectl get all

> kubectl get all -o wide

> kubectl get all --all-namespaces -o wide # --al-namespaces -> -A

> kubectl get nodes

> kubectl get pods

> kubectl cluster-info

> kubectl get events

> kubectl get services

> kubectl create -f input.yaml

> kubectl delete pod $POD_NAME

> kubectl exec -it busybox /bin/sh

> kubectl exec busybox nslookup kubernetes.default

> kubectl describe nodes

> kubeadm reset  <sup># Reverts any changes made by kubeadm init or kubeadm join</sup>

> kubeadm token list <sup># Run this on master node to get token</sup>

> kubeadm join --token $token $master_node_ip:6443 --discovery-token-unsafe-skip-ca-verification <sup># Don't skip verf, its just for local

> kubectl get netpol -n $NAMESPACE <sup># List network polices. (netpol or networkpolicy)</sub>

> kubectl describe netpol $NET_POLICY_NAME -n $NAMESPACE

> kubectl delete netpol $NET_POLICY_NAME -n $NAMESPACE

> kubectl delete -f $NET_POLICY_RESOURCE.yaml -n $NAMESPACE

> kubectl edit netpol $NET_POLICY_NAME

> kubectl edit netpol $NET_POLICY_NAME -n default -o json

> kubectl edit -f $NET_POLICY_RESOURCE.yaml

> KUBE_EDITOR='nano' kubectl edit netpol access-nginx -n default <sub># nano or vim etc</sub>

> kubectl config set-context --current --namespace=$NAMESPACE <sub># set default NAMESPACE</sub>

> kubectl get netpol $NET_POLICY_NAME -n $NAMESPACE -o json

> kubectl config view --minify --output 'jsonpath={..namespace}' <sub># get current namespace</sub>

> kubectl get pods -n $NAMESPACE -w <sub># -w is watch</sub>

> kubectl get serviceaccounts -A -o yaml <sub># list all service accounts</sub>

> kubectl delete pod <pod_name> --grace-period=0 --force -n <namespace> <sub># force delete pod</sub>

> `--dry-run` It just displays the yaml of the manifest but doesn't creates the object.
```bash
$ kubectl create namespace ttt -o yaml --dry-run
apiVersion: v1
kind: Namespace
metadata:
  creationTimestamp: null
  name: ttt
spec: {}
status: {}
```

> **Kind of MAN page of the object** `explain 
```bash
$ kubectl  | grep explain
  explain        Documentation of resources


$ kubectl explain pod
KIND:     Pod
VERSION:  v1

DESCRIPTION:
     Pod is a collection of containers that can run on a host. This resource is
     created by clients and scheduled onto hosts.

FIELDS:
   apiVersion	<string>
     APIVersion defines the versioned schema of this representation of an
     object. Servers should convert recognized schemas to the latest internal
     value, and may reject unrecognized values. More info:
     https://git.k8s.io/community/contributors/devel/api-conventions.md#resources

   kind	<string>
...

$ kubectl explain pod.apiVersion

$ kubectl explain pod.spec
```

> **Show complete schema of the object**
```bash
$ kubectl explain pod --recursive
KIND:     Pod
VERSION:  v1

DESCRIPTION:
     Pod is a collection of containers that can run on a host. This resource is
     created by clients and scheduled onto hosts.

FIELDS:
   apiVersion	<string>
   kind	<string>
   metadata	<Object>
      annotations	<map[string]string>
      clusterName	<string>
      creationTimestamp	<string>
      deletionGracePeriodSeconds	<integer>
      deletionTimestamp	<string>
      finalizers	<[]string>
      generateName	<string>
      generation	<integer>
      initializers	<Object>
         pending	<[]Object>
            name	<string>
         result	<Object>
            apiVersion	<string>
            code	<integer>
            details	<Object>
               causes	<[]Object>
                  field	<string>
                  message	<string>
                  reason	<string>
...


$ kubectl explain pod.metadata --recursive
KIND:     Pod
VERSION:  v1

RESOURCE: metadata <Object>

DESCRIPTION:
     Standard object's metadata. More info:
     https://git.k8s.io/community/contributors/devel/api-conventions.md#metadata

     ObjectMeta is metadata that all persisted resources must have, which
     includes all objects users must create.

FIELDS:
   annotations	<map[string]string>
   clusterName	<string>
   creationTimestamp	<string>
   deletionGracePeriodSeconds	<integer>
   deletionTimestamp	<string>
   finalizers	<[]string>
   generateName	<string>
   generation	<integer>
```

> Supported API resources on the server
```bash
$ kubectl api-resources
NAME                              SHORTNAMES   APIGROUP                       NAMESPACED   KIND
bindings                                                                      true         Binding
componentstatuses                 cs                                          false        ComponentStatus
configmaps                        cm                                          true         ConfigMap
...
```

> Supported API versions on the server, in the form of "group/version"
```bash
$ kubectl api-versions
admissionregistration.k8s.io/v1beta1
apiextensions.k8s.io/v1beta1
apiregistration.k8s.io/v1
apiregistration.k8s.io/v1beta1
apps/v1
...
v1
```
