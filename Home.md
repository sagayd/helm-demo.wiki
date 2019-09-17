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

With `helm install <package>` command, User is able to save typing number of `kubectl` commands, and Helm also maintains what releases are installed for future references and rollback requirements.

## Helm Chart in Spinnaker 

When it comes to using Helm charts in Spinnaker, we will use helmil CLI for crating package, Spinnaker will use the `helm template` command internally to convert the  package into baked manifest files before deploying. Spinnaker uses kubectl interface to connect with K8s, instead of Tiller service. Technically `helm list` command will not show anything installed by Spinnaker, because this command populates the releases installed by Tiller.

## Why Helm with Spinnaker, not with Tiller
- Helm does plain vanila deployment, and rollback to previous versions. It does not provide any advanced deployments like Canary, Blue-Green deployments. On the other hand, Spinnaker is a purpose built tool for Deployment, encompassing the advanced features of deployments like Blue-Green, Rolling update, and Canary deployment.
- Helm install command plainly instructs the Tiller deploy package. It does not report back if the deployment failed or succeeded. However, Spinnaker has the ability to continuously track the status of Deployment and report back the success/failure result. It also gives UI information about the deployment like replicas, service and infrastructure information.

## Deploying Helm Package with Spinnaker
The procedure is,
   - Create Helm chart (`helm create <chart-name>`)
   - Package Helm chart (`helm package <chart-name>`)
   - Publish the chart to Binary repository (AWS S3, GCP Bucket, Jfrog Artifactory, GitHub, etc)
   - Spinnaker Pipeline
     -- Create Pipeline (PL) 
     -- Create PL step: Configure (GitHub Artifact - tar.gz)
     -- Create PL step: Bake the Helm chart (from artifact - tar.gz), with optional override values file
     -- Create PL step: Deploy the baked manifests into K8s
![PL_Config](/home/saga/Pictures/Selection_002.png)
