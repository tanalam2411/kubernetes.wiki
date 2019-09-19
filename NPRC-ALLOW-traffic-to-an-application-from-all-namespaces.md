**ALLOW traffic to an application from all namespaces**

This NetworkPolicy will allow traffic from all pods in all namespaces to a particular application.

```bash
[tan@kmaster ~]$ kubectl create namespace secondary
namespace/secondary created
```

```bash
[tan@kmaster ~]$ kubectl run web --image=nginx \
> --namespace secondary \
> --labels=app=web --expose --port 80
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
service/web created
deployment.apps/web created
```

```bash
[tan@kmaster ~]$ cat net_policies/web-allow-all-namespaces.yaml 
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  namespace: secondary
  name: web-allow-all-namespaces
spec:
  podSelector:
    matchLabel:
      app: web
  ingress:
    - from:
      - namespaceSelector: {}
```

```bash
[tan@kmaster ~]$ kubectl apply -f net_policies/web-allow-all-namespaces.yaml 
networkpolicy.networking.k8s.io/web-allow-all-namespaces created
```




