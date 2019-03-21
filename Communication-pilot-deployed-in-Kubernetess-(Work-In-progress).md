# Introduction

This page is intended to describe how Quobis is currently deploying the Communication service in Kubernetes in order to analyze the adaptation which are needed in either the SP or the Communication pilot services to replace the VNFs with CNFs. 

The VNF-MS runs two services (the SFU and the Audiomixer) which requires to open a range of UDP ports. Currently is not possible to open a range of ports from a ingress object so we will keep the VNF-MS as a VNF (executing the services within a VM, not a container) while there is not a solid technical approach for this problem. 

# Current approach
## Deployment and services 
Currently Quobis is including a single micro-service (container) per deployment which results in a container per Pod. We did this in order to be able to scale out on a per service basis.  

### Web App service and Ingress Controller (VNF-RP)
This service did not exist in the VNF approach as the web app was served by the VNF-RP. This CNF will execute an NGINX server and will contain the web files (namely HTML, JS and CSS files). The VNF-RP itself does not make sense in Kubernetes since its functionality is covered by the ingress controller. 

The ingress is an object that manages external access to the services running in a Kubernetes cluster, typically HTTP. In order to be able to use the NS it is necessary to configure an ingress object. The ingress controller (the service which implements the ingress functionality) needs to be deployed as a CNF as well, so we needed to add it. 

### Dispatcher service (VNF-DS)
The Dispatcher service corresponds with the already defined VNF-DS. 

### BS (Backend Service) service (VNF-BS)
This service is used in production as the MongoDB is typically deployed outside the cluster. We only adopt this configuration during initial stages when the DB is not ready or for small deployments. Having the MongoDB inside the Kubernetes cluster is very convenient here. The RabbitMQ service is typically deployed inside the cluster. 

### WAC and QSS service (VNF-WAC)
This is the most complex VNF. Actually inside this VNF we have 15 services running. In order to get a single service running per container, we propose to split the VNF-WAC in 2 CNF:
 - CNF-WAC which contains the service running _sippo-server_.
 - CNF-QSS which consists of 14 CDUs executing all the required _qss_ micro-services. In our production service each microservice is deployed in an individual Pod so that we can scale them out on a per service basis. However we consider it would be possible to scale them as a block as well. 

## Use Configmap for configuration
Currently we are using volumes and [ConfigMap](https://kubernetes.io/docs/concepts/storage/volumes/#configmap)  to make the configuration files accessible to the different services. This is different from the approach decided in 5GTANGO based on environment variables. 

For each configuration file a _volumeMounts_ is defined:

```
 volumeMounts:
         - name: wac-config
           mountPath: /wac/config/
         - name: wac-config-cert
           mountPath: /wac/config/cert
```

And then the volumes are defined. 
```
 volumes:
     - name: wac-config
        configMap:
          name: wac-config
             - name: wac-config-cert
        configMap:
          name: wac-config-cert
             - name: wac-config-auth   
```


# Integration with Sonata-NFV SP

The exercise of migrating the existing NS and VNFs to Cloud NS and CNFs has been biased by the Kubernetes deployment Quobis is using in production. That's the reason why we did not do a direct match between VNFs and CNFs. In any case, the proposed approach is more "container friendly" as in some VNFs we had several services running simultaneously. 

## General diagram

![Comm pilot Kubernetes Deployment](https://github.com/sonata-nfv/tng-communications-pilot/blob/master/doc/5GTANGO-WP7-NS-Kubernetes.png)