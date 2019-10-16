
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