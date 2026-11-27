
cat ~/.kube/config

In this video we move ahead with Kubernetes concepts 

kubectl config view  # to check config yaml

## Kubernetes Architecture 
First we will discuss Kubernetes Architecture and try to understand what happens under the hood when you run `kubectl run nginx --image=nginx`

## Create CSR
openssl genrsa -out sidharth.key 2048
openssl req -new -key sidharth.key -out sidharth.csr -subj "/CN=sidharth/O=group1"

## Sign CSE with Kubernetes CA
cat sidharth.csr | base64 | tr -d '\n'

```
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: sidharth
spec:
  request: BASE64_CSR
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
```
kubectl apply -f csr.yaml
kubectl certificate approve sidharth

kubectl get csr sidharth -o jsonpath='{.status.certificate}' | base64 --decode > sidharth.crt

## Role and role binding
```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: sidharth
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
### setup kubeconfig
kubectl config set-credentials sidharth --client-certificate=sidharth.crt --client-key=sidharth.key
kubectl config get-contexts
kubectl config set-context sidharth-context --cluster=kubernetes --namespace=default --user=sidharth
kubectl config get-contexts
kubectl config use-context sidharth-context


### Merging multiple KubeConfig files
export KUBECONFIG=/path/to/first/config:/path/to/second/config:/path/to/third/config

kubectl get nodes --kubeconfig ~/.kube/config

**Step D: sidharth kubeconfig**

kubectl config --kubeconfig=sidharth-kubeconfig \
set-cluster kubernetes \
--server=https://172.30.1.2:6443 \
--certificate-authority=/etc/kubernetes/pki/ca.crt \
--embed-certs=true

kubectl config --kubeconfig=sidharth-kubeconfig \
set-credentials sidharth \
--client-certificate=sidharth.crt \
--client-key=sidharth.key \
--embed-certs=true

kubectl config --kubeconfig=sidharth-kubeconfig \
set-context sidharth-context \
--cluster=kubernetes \
--namespace=default \
--user=sidharth

kubectl config --kubeconfig=sidharth-kubeconfig \
use-context sidharth-context

========================================

Create a file deploy.json
``` 
kubectl create deployment nginx --image=nginx --dry-run=client -o json > deploy.json
kubectl run nginx --image=nginx --dry-run=client -o json

```

SA creation
```
kubectl create serviceaccount sam --namespace default
kubectl create clusterrolebinding sam-clusteradmin-binding --clusterrole=cluster-admin --serviceaccount=default:sam
kubectl create token sam
TOKEN=outputfromabove
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
List deployments
curl -X GET $APISERVER/apis/apps/v1/namespaces/default/deployments -H "Authorization: Bearer $TOKEN" -k
Create Deployment
curl -X POST $APISERVER/apis/apps/v1/namespaces/default/deployments \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d @deploy.json \
  -k

List pods 
curl -X GET $APISERVER/api/v1/namespaces/default/pods \
  -H "Authorization: Bearer $TOKEN" \
  -k  
```
