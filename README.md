Try it yourself!

1. Install [MiniKube](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fmacos%2Farm64%2Fstable%2Fbinary+download)

2. Start minikube `minikube start`

3. Optional: set alias
    - alias k='kubectl' or alias kg='kubectl get' etc.

4. Play around with kubectl with the following commands:
    - Get resources: `kubectl get [resource]`
    - Describe resources: `kubectl describe [resource] [name]`
    - Edit resources: `kubectl edit [resource] [name]`
    - Delete resources: `kubectl delete [resource] [name]`
    - Apply YAML files: `kubectl apply -f [file]`
    - Delete YAML files: `kubectl delete -f [file]`
    - Export YAML: `kubectl get [resource] [name] -o yaml > file.yaml`

5. Create Kubernetes Resources
    - Create namespace `kubectl apply -f namespace.yaml`
    - Create pod `kubectl apply -f pod.yaml`
    - Create service `kubectl apply -f service.yaml`
    - Create deployment `kubectl apply -f deployment.yaml`
    - Create configmap `kubectl apply -f configmap.yaml`
    