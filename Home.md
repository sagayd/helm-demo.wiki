# Spinnaker Deployment to Kubernetes using Helm Chart
Spinnaker is a multi-cloud and multi-environment Continuous Deployment tool. One of the target environment is Kubernetes(k8s) to deploy micro-services.

Deploying microservices onto K8s driven by creating object-manifest file and applying them by kubectl command. For example, if you need to create a K8s service, you would need to define the service.yaml file with required specification within. Then you would use the kubectl apply command to create the actual service within K8ds infrastructure, like the below
`kubectl apply -f <app>-service.yaml`

So if we have to create inter-connected object for one single application, there will be multiple manifest files like Deployment, Service, ConfigMap, StatefulSet, Namespace, NetworkPolicy, etc. Then, the number of manifest files are multiplied when there are few enviornments like dev, system-test, staging, and production environments.

## Why Helm Chart?
Creating multiple manifest files and applying the configuration to K8s cluster with kubectl apply command for every manifest makes it cumbersome and becomes unmanageable. So a command-line tool like rpm or apt-get which will take care of installing connected objects in K8s is required. Here comes the saviour Helm.

Helm is package-manager for Kubernetes that will bundle the manifests, install and rollback connected release objects together.

Helm charts are simply the manifest files as templates and substitutable values in a values.yaml file. The files are bundled into .tar.gz and used for deployment. The tar.gz is then referred as Helm package.
 
## Helm Deployment to Kubernetes
Helm has two components
- Helm CLI => This is installed on Client Desktops/VMs as native OS package and is used to create Helm chart, and package.
- Tiller => This is Helm Server side component and is installed to K8s as POD. On recieving the helm install command, the tiller translates the templates yaml files into baked manifests files, then installs the application using the manifests.

With `helm install <package>` command, User is able to save number of `kubectl` command typing, and Helm also maintains what releases are installed for future references and rollback requirements.

## Helm Chart in Spinnaker 



