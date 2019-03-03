1. Starting minikube:  
```
minikube start
```

2. Work with minikube's internal docker - useful for development so you don't need to constantly push\pull images
```
eval $(minikube docker-env)
# test by listing images - you'll see al kind of k8s images
docker images
```

3. build noobaa server image - first download rpm from jenkins and copy to `noobaa.rpm` under `noobaa-core`


