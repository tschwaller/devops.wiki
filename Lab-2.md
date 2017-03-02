# Set up Kubernetes with Minikube and xhyve

In this lab we are going to set up a small Kubernetes cluster on your MacOS Laptop with [Minikube](https://github.com/kubernetes/minikube) and [xhyve](https://github.com/mist64/xhyve).

## Install Minikube

```hcl
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
chmod +x minikube
sudo mv minikube /usr/local/bin/
```
## Get available Kubernetes Versions

```hcl
minikube get-k8s-versions

The following Kubernetes versions are available:
	- v1.6.0-alpha.0
	- v1.5.2
	- v1.5.1
	- v1.4.5
	- v1.4.3
	- v1.4.2
	- v1.4.1
	- v1.4.0
	- v1.3.7
	- v1.3.6
	- v1.3.5
	- v1.3.4
	- v1.3.3
	- v1.3.0
```
## Start single-node Kubernetes Cluster with Minikube

Start with a stable release first, but in the command below an Alpha version is used

```hcl
minikube start --vm-driver xhyve --kubernetes-version v1.6.0-alpha.0 --insecure-registry localhost:5000

Starting local Kubernetes cluster...
Downloading Minikube ISO
 84.07 MB / 84.07 MB [==============================================] 100.00% 0s
Downloading localkube binary
 95.86 MB / 95.86 MB [==============================================] 100.00% 0s
Kubectl is now configured to use the cluster.
```

This will create a xhyve VM and configure a single-node Kubernetes cluster inside it. In `~/.kube/config` you should see the Minikube context we are going to use next.

## Start single-node Kubernetes Cluster with Minikube

```hcl
kubectl config use-context minikube

Switched to context "minikube".

kubectl cluster-info

Kubernetes master is running at https://192.168.64.21:8443
KubeDNS is running at https://192.168.64.21:8443/api/v1/proxy/namespaces/kube-system/services/kube-dns
kubernetes-dashboard is running at https://192.168.64.21:8443/api/v1/proxy/namespaces/kube-system/services/kubernetes-dashboard

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

## Start simple nginx server

Let's start a simple nginx server and expose its port.

```hcl
kubectl run nginx --image=nginx --port=80
kubectl expose deployment nginx --target-port=80 --type=NodePort
```
With the following commands we can get the IP address and port to open the welcome page of the nginx server:

```hcl
kubectl get svc nginx

NAME      CLUSTER-IP   EXTERNAL-IP   PORT(S)        AGE
nginx     10.0.0.121   <nodes>       80:31104/TCP   8m

minikube ip
192.168.64.21

open http://192.168.64.21:31104
```
