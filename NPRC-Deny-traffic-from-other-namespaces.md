**DENY all traffic from other namespaces** (LIMIT traffic to the current namespace)

Create a new namespace called `secondary` and start a web service:

```bash
[tan@kmaster ~]$ kubectl create namespace secondary
namespace/secondary created

[tan@kmaster ~]$ kubectl get namespaces
NAME              STATUS   AGE
default           Active   40h
kube-node-lease   Active   40h
kube-public       Active   40h
kube-system       Active   40h
secondary         Active   26s
```

```bash
[tan@kmaster ~]$ kubectl run web --namespace secondary --image=nginx --labels=app=web --expose --port 80
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
service/web created
deployment.apps/web created
[tan@kmaster ~]$ 
[tan@kmaster ~]$ 
[tan@kmaster ~]$ kubectl get all -n secondary
NAME                       READY   STATUS    RESTARTS   AGE
pod/web-7bdd685f58-5xgr4   1/1     Running   0          35s


NAME          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/web   ClusterIP   10.103.12.118   <none>        80/TCP    36s


NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   1/1     1            1           36s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-7bdd685f58   1         1         1       35s

```

```bash
[tan@kmaster ~]$ cat net_policies/deny-from-other-namespaces.yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  namespace: secondary
  name: deny-from-other-namespaces
spec:
  podSelector:
    matchLabels:
  ingress:
  - from:
    - podSelector: {}
``` 

```bash
[tan@kmaster ~]$ kubectl apply -f net_policies/deny-from-other-namespaces.yaml 
networkpolicy.networking.k8s.io/deny-from-other-namespaces created
```
