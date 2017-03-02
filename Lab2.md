# Kubernetes setup with Minikube and xhyve

In this lab we are going to set up a small Kubernetes cluster on your MacOS Laptop with [Minikube](https://github.com/kubernetes/minikube) and [xhyve](https://github.com/mist64/xhyve).

## Install Minikube

```hcl
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
chmod +x minikube
sudo mv minikube /usr/local/bin/
```
## Get Kubernetes Versions you can install with Minikube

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
```

This will create a xhyve VM and configure a single-node Kubernetes cluster inside it. 

