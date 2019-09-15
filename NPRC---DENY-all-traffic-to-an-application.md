**DENY all traffic to an application**

1) Running a nginx Pod with label `app=web` and expose it at port 80:

```bash
[tan@kmaster ~]$ kubectl run web --image=nginx --labels app=web --expose --port 80
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
service/web created
deployment.apps/web created
```

```bash
[tan@kmaster ~]$ kubectl get pods -n default
NAME                   READY   STATUS    RESTARTS   AGE
web-7bdd685f58-t9pwp   1/1     Running   0          3m25s
```

2) Run a temporary Pod and make a request to `web` Service:
```bash
[tan@kmaster ~]$ kubectl run --rm -it --image=alpine test-$RANDOM -- sh

kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
If you don't see a command prompt, try pressing enter.
/ # 
/ # wget -qO- http://web
<!DOCTYPE html>
<html>
...
/ # 

```

3) Create network policy and apply to the cluster
```bash
[tan@kmaster ~]$ cat net_policies/web-deny-all.yaml 
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: web-deny-all
spec:
  podSelector:
    matchLabels:
      app: web
  ingress: []
```

```bash
[tan@kmaster ~]$ kubectl apply -f net_policies/web-deny-all.yaml 
networkpolicy.networking.k8s.io/web-deny-all created
```

4) Test applied ingress rule:
```bash
[tan@kmaster ~]$ kubectl run --rm -it --image=alpine test-$RANDOM -- sh
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
If you don't see a command prompt, try pressing enter.
/ # 
/ # 
/ # wget -qO- --timeout=5 http://web
wget: download timed out
```

5) Show all network policies 
```bash
[tan@kmaster ~]$ kubectl get -A netpol -o wide
NAMESPACE   NAME           POD-SELECTOR   AGE
default     web-deny-all   app=web        159m
```

6) Edit network policy
```bash
[tan@kmaster ~]$ kubectl edit netpol web-deny-all -n default
```


7) Delete network policy
```bash
[tan@kmaster ~]$ kubectl delete netpol web-deny-all -n default
```

-------------------------------------------------------------------------
Cleanup

```bash
[tan@kmaster ~]$ kubectl get deploy -n default
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    1/1     1            1           6h42m

[tan@kmaster ~]$ kubectl delete deploy web -n default
deployment.extensions "web" deleted
```

```bash
[tan@kmaster ~]$ kubectl get service -n default
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP   15h
web          ClusterIP   10.108.101.217   <none>        80/TCP    6h43m

[tan@kmaster ~]$ kubectl delete service web -n default
service "web" deleted
```

```bash
[tan@kmaster ~]$ kubectl get netpol -n default
NAME           POD-SELECTOR             AGE
web-deny-all   app=web                  7h27m

[tan@kmaster ~]$ kubectl delete netpol web-deny-all
networkpolicy.extensions "web-deny-all" deleted
```


