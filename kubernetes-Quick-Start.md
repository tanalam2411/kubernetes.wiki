**kubernetes Quick Start**

> kubectl get nodes

> kubectl get pods --all-namespaces -o wide

-----------------------------------------------------------------------------
pod-example.yaml
```bash
apiVersion: v1
kind: Pod
metadata:
  name: examplepod
  namespace: pod-example
spec:
  volumes:
  - name: html
    emptyDir: {}
  containers:
  - name: webcontainer
    image: nginx
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  - name: filecontainer
    image: debian
    volumeMounts:
    - name: html
      mountPath: /html
    command: ["/bin/sh", "-c"]
    args:
      - while true; do
         date >> /html/index.html;
         sleep 1;
        done
```

> kubectl create -f pod-example.yaml

- `-n` or `--namespace` for namespace 

> kubectl --namespace=podexample get pods -o wide

> kubectl exec -it --namespace $NS_NAME $POD_NAME /bin/bash

> kubectl describe pod/$POD_NAME -n $NS_NAME



