**kubernetes Quick Start**

> kubectl get namespaces

> kubectl get nodes

> kubectl get pods --all-namespaces -o wide

______________________________________________________________________________________________________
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

____________________________________________________________________________________________
- Replicaset

```bash
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: nginx
    tier: frontend
spec:
  replicas: 2
  selector:
    matchLabels: 
      tier: frontend
    matchExpressions:
      - {key: tier, operator: In, values: [frontend]}
  template:
    metadata:
      labels:
        app: nginx
        tier: frontend
    spec:
      containers:
      - name: nginx
        image: darealmc/nginx-k8s:v1
        ports:
        - containerPort: 80
```

> kubectl create -f ./replicas-example.yaml

> kubectl get rs

> kubectl describe rs/$REPLICASET_NAME  // kubectl describe rs/frontend

> kubectl scale rs/$RELICASET_NAME --replicas=$REPLICA_COUNT // kubectl scale rs/frontend --replicas=2

> kubectl delete rs/$RELICASET_NAME

> kubectl delete pod $POD_NAME -n $NS_NAME

________________________________________________________________________________________
service-example.yaml:
```bash
kind: Service
apiVersion: v1
metadata:
  name: my-awesome-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 32768
    targetPort: 80
```

> kubectl create -f ./service-example.yaml

> kubectl get services

> kubectl describe serivce my-awesome-service  

________________________________________________________________________________________________________________
deployexample.yaml

```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: example-deployment 
  labels: 
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx 
    spec: 
      containers:
      - name: nginx
        image: darealmc/nginx-k8s:v1
        ports:
        - containerPort: 80
```

> kubectl get deployment

> kubectl create -f ./service-example.yaml

> kubectl set image deployment.v1.apps/example-deployment nginx=darealmc/nginx-k8s:v2

> kubectl describe deployment $DEPLOYMENT_NAME


