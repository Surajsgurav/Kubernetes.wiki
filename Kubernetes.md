#### Kubernetes
![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/39/Kubernetes_logo_without_workmark.svg/220px-Kubernetes_logo_without_workmark.svg.png)


## What is Kubernetes/K8S ?
* Kubernetes is an open-source container-orchestration system for automating application deployment, scaling, and management.
* It was originally designed by Google, and is now maintained by the Cloud Native Computing Foundation. It aims to provide a "platform for automating deployment, scaling, and operations of application containers across clusters of hosts"

## What are containers?
* A container consists of everything an application needs to run. The application itself and its dependencies (Example: libraries, utilities, configuration files), all bundled into one package.
* Containers encapsulate only the minimal resources that an application requires to run and function as intended, enabling you to reliably run software when moved from one computing environment to another, which is the main idea behind the use of containers.

![Kubernetes](https://d33wubrfki0l68.cloudfront.net/26a177ede4d7b032362289c6fccd448fc4a91174/eb693/images/docs/container_evolution.svg)

* Container technology caught the public’s attention with the introduction of Docker in 2013. 
* The efficiency and cost benefits containerisation can offer quickly made it one of the hottest topics in cloud computing. 
* Shortly after Dockers’ release, there has been a flood of new container management platforms, aiming to reduce the complexity of managing containerised applications. 
* One of these platforms, the open source project Kubernetes, is by now the "**de facto**" standard for container management.

## Why you should use Kubernetes?
* Kubernetes allows you to deploy cloud-native applications anywhere and manage them exactly as you like everywhere.
   * Better management through modularity.
       * Containers allow applications to be decomposed into smaller parts with clear separation of concerns.

   * Deploying and updating software at scale.
      * DevOps emerged as a method to speed the process of building, testing, and releasing software. Its emphasis from managing infrastructure to managing how software is deployed and updated at scale. Most infrastructure frameworks don’t support this model, but Kubernetes does, in part through Kubernetes Controllers.

* Scalability: Software can be deployed for the first time in a scale-out manner across Pods, and deployments can be scaled in or out at any time.
* Visibility: Identify completed, in-process, and failing deployments with status querying capabilities.
* Time savings: Pause a deployment at any time and resume it later.
* Version control: Update deployed Pods using newer versions of application images and roll back to an earlier deployment if the current version is not stable.
Among other possibilities, Kubernetes simplifies a few specific deployment operations that are especially valuable to developers of modern applications. These include the following:

* Horizontal autoscaling : Kubernetes autoscalers automatically size a deployment’s number of Pods based on the usage of specified resources (within defined limits).
* Rolling updates : Updates to a Kubernetes deployment are orchestrated in “rolling fashion,” across the deployment’s Pods. These rolling updates are orchestrated while working with optional predefined limits on the number of Pods that can be unavailable and the number of spare Pods that may exist temporarily.
* Canary deployments : A useful pattern when deploying a new version of a deployment is to first test the new deployment in production, in parallel with the previous version, and scale up the new deployment while simultaneously scaling down the previous deployment.

     * Laying the foundation for cloud-native apps
## Benefits and business value of Kubernetes ?

* Outstanding community and industry support
* Rich feature set and application support
* Ongoing development

@ Why K8S ? 
@ Benfits of K8S to Customer ?
@ Resources
@ Manpower
@ Robust
@ High Avalibality 
@ Security 

# Part 2

* K8S installation
* Cluster creation
* Manage Cluster
* Grafana
* Auto Rollback
* Auto Healing
* Kube director

