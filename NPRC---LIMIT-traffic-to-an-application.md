**LIMIT traffic to an application**

Creating a bookstore api server with label `app=bookstore` and allowing only pods having label `app=bookstore` as ingress.

```bash
[tan@kmaster ~]$ kubectl run apiserver --image=nginx --labels app=bookstore,role=api --expose --port 80
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
service/apiserver created
deployment.apps/apiserver created
```

```bash
[tan@kmaster ~]$ kubectl get all -n default -o wide
NAME                             READY   STATUS    RESTARTS   AGE     IP             NODE     NOMINATED NODE   READINESS GATES
pod/apiserver-5cf4bfb8cc-vffz4   1/1     Running   0          4m41s   192.168.1.18   knode1   <none>           <none>


NAME                 TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE     SELECTOR
service/apiserver    ClusterIP   10.99.38.85   <none>        80/TCP    4m41s   app=bookstore,role=api
service/kubernetes   ClusterIP   10.96.0.1     <none>        443/TCP   18h     <none>


NAME                        READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES   SELECTOR
deployment.apps/apiserver   1/1     1            1           4m41s   apiserver    nginx    app=bookstore,role=api

NAME                                   DESIRED   CURRENT   READY   AGE     CONTAINERS   IMAGES   SELECTOR
replicaset.apps/apiserver-5cf4bfb8cc   1         1         1       4m41s   apiserver    nginx    app=bookstore,pod-template-hash=5cf4bfb8cc,role=api
```

Apply Network Policy where only Pods with label `app=bookstore` will have permission for ingress.
```bash
[tan@kmaster ~]$ cat net_policies/api-allow.yaml 
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: api-allow
spec:
  podSelector:
    matchLabels:
      app: bookstore
      role: api
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: bookstore

```

```bash
[tan@kmaster ~]$ kubectl apply -f net_policies/api-allow.yaml 
networkpolicy.networking.k8s.io/api-allow created
```

Try running Pod without `app=bookstore` label.
```bash
[tan@kmaster ~]$ kubectl run test-$RANDOM --rm -it --image=alpine -- sh
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
If you don't see a command prompt, try pressing enter.
/ # wget -qO- --timeout=2 http://apiserver
wget: download timed out
```

Try running Pod with `app=bookstore` label
```bash
[tan@kmaster ~]$ kubectl run test-$RANDOM --rm -it --image=alpine --labels app=bookstore,role=frontend -- sh
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
If you don't see a command prompt, try pressing enter.

/ # wget -qO- --timeout=2 http://apiserver
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

-------------------------------------------------------
Cleanup

```bash
[tan@kmaster ~]$ kubectl delete deployment apiserver
deployment.extensions "apiserver" deleted
[tan@kmaster ~]$ kubectl delete service apiserver
service "apiserver" deleted
```

```bash
[tan@kmaster ~]$ kubectl get netpol -n default
NAME           POD-SELECTOR             AGE
api-allow      app=bookstore,role=api   9m38s

[tan@kmaster ~]$ kubectl delete netpol api-allow
networkpolicy.extensions "api-allow" deleted
```