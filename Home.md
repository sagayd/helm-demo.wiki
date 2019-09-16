# Spinnaker Deployment to Kubernetes using Helm Chart
Spinnaker is a multi-cloud and multi-environment Continuous Deployment tool. One of the target environment is Kubernetes(k8s) to deploy micro-services.

Deploying microservices onto K8s driven by creating object-manifest file and applying them by kubectl command. For example, if you need to create a K8s service, you would need to define the service.yaml file with required specification within. Then you would use the kubectl apply command to create the actual service within K8ds infrastructure, like the below
`kubectl apply -f <app>-service.yaml`

So if we have to create interconnected object for one single application, there will be multiple manifest files like Deployment, Service, ConfigMap, StatefulSet, Namespace, NetworkPolicy, etc.

## Why Helm Chart?

## Helm Deployment to Kubernetes

## Helm Chart in Spinnaker



