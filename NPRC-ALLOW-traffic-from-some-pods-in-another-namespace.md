**ALLOW traffic from some pods in another namespace**

It is possible to combine `podSelector` and `namespaceSelector` with an `AND` (intersection) operation. (k8 v1.11 +)

```bash
[tan@kmaster ~]$ kubectl run web --image=nginx --labels=app=web --expose --port 80
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
service/web created
deployment.apps/web created
```

```bash
[tan@kmaster ~]$ cat net_policies/web-allow-all-ns-monitoring.yaml 
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: web-allow-all-ns-monitoring
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: web
  ingress:
    - from:
      - namespaceSelector:
          matchLabels:
            team: operations
        podSelector:
          matchLabels:
            type: monitoring
```

```bash
[tan@kmaster ~]$ kubectl apply -f  net_policies/web-allow-all-ns-monitoring.yaml
networkpolicy.networking.k8s.io/web-allow-all-ns-monitoring created
```

__________________________________________________________________________________________
`namespace: default` but no label `type: monitoring`

Blocked:
```bash
[tan@kmaster ~]$ kubectl run test-$RANDOM --rm -it --image=alpine -- sh 
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
If you don't see a command prompt, try pressing enter.
/ # wget -qO- --timeout=2 http://web.default
wget: download timed out
/ # exit
Session ended, resume using 'kubectl attach test-6197-597f56897d-px4v2 -c test-6197 -i -t' command when the pod is running
deployment.apps "test-6197" deleted
```

`namespace: default` label `type: monitoring`
Blocked:
```bash
[tan@kmaster ~(⎈ |kubernetes-admin@kubernetes:default)]$ kubectl run test-$RANDOM --rm -it --labels type=monitoring --image=alpine -- sh
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
If you don't see a command prompt, try pressing enter.
/ # wget -qO- --timeout=2 http://web
wget: download timed out
/ # wget -qO- --timeout=2 http://web.default
wget: download timed out
/ #
```

Creating namespace by name `other`:
```bash
[tan@kmaster ~(⎈ |kubernetes-admin@kubernetes:default)]$ kubectl create namespace other
namespace/other created
[tan@kmaster ~(⎈ |kubernetes-admin@kubernetes:default)]$ kubectl label namespace other team=monitoring
namespace/other labeled
```

```bash
[tan@kmaster ~(⎈ |kubernetes-admin@kubernetes:default)]$ kubectl describe namespace other
Name:         other
Labels:       team=monitoring
Annotations:  <none>
Status:       Active

No resource quota.

No resource limits.
```

`namespace: other`
Blocked:
```bash
[tan@kmaster ~(⎈ |kubernetes-admin@kubernetes:default)]$ kubectl run test-$RANDOM --rm -it --namespace=other --image=alpine -- sh
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
If you don't see a command prompt, try pressing enter.
/ # 
/ # wget -qO- --timeout=2 http://web
wget: bad address 'web'
/ # wget -qO- --timeout=2 http://web.default
wget: download timed out
/ # 
```

`namespace: other` label `type: monitoring`
Allowed:
```bash

