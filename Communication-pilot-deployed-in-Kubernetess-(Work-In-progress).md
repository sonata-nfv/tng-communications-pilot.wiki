# Introduction

This page is intended to describe how Quobis is currently deploying the Communication service in Kubernetes in order to analyze the adaptation which are needed in either the SP or the Communication pilot services to replace the VNFs with CNFs. 

The VNF-MS runs two services (the SFU and the Audiomixer) which requires to open a range of UDP ports. Currently is not possible to open a range of ports from a ingress object so we will keep the VNF-MS as a VNF (executing the services within a VM, not a container) while there is not a solid technical approach for this problem. 

# Current approach
## Deployment and services 
Currently Quobis is including a single micro-service (container) per deployment which results in a container per Pod. We did this in order to be able to scale out on a per service basis. 

Below you can find the current Pods we use to deploy the service. Each Pod is running a single service. In this case RabbitMQ and MongoDB are in the Kubernetes cluster, but in Production we use an external cluster for MongoDB.

```
quobis@quobis-UX330UAK:~$ kubectl -n quobis get pods
NAME                                          READY     STATUS    RESTARTS   AGE
dispatcher-7fdc8bddb9-z45tb                   1/1       Running   52         10d
efs-provisioner-5594b4666f-kjxhc              1/1       Running   215        10d
mongodb-577b47db78-f7vhn                      1/1       Running   23         10d
qss-auth-http-54b8b6b7c4-9cfcx                1/1       Running   66         10d
qss-calltransfer-basic-85c9b57dcf-cz6fb       1/1       Running   42         10d
qss-invites-rooms-8645ccdd84-hrlgg            1/1       Running   40         10d
qss-io-websockets-6d85d6649d-ldvmb            1/1       Running   10         2d
qss-log-conference-8dfb7ccf6-rrbwf            1/1       Running   46         10d
qss-meeting-basic-85c9c45fc5-qghc7            1/1       Running   43         10d
qss-peer-jt-7dd4f48bf4-z5clz                  1/1       Running   36         10d
qss-registry-authenticated-7db6ddf58d-rrnwn   1/1       Running   39         10d
qss-resolver-wac-67cc8ffd85-9xkbh             1/1       Running   39         10d
qss-rooms-basic-5f79f59bd5-mf659              1/1       Running   37         10d
qss-trunk-asterisk-85c7b9bd66-5mwgb           1/1       Running   40         10d
qss-watchdog-invites-55d58c555-6825c          1/1       Running   36         10d
qss-watchdog-registry-7fd5786446-q9h8q        1/1       Running   41         10d
rabbitmq-75856fdbd5-9lgdl                     1/1       Running   23         11d
sippo-storage-69f7bd4749-4x2h4                1/1       Running   23         10d
sippo-storage-69f7bd4749-xglxz                1/1       Running   23         10d
wac-596947758b-bgdm8                          1/1       Running   2          2d
webphone-angular-bb8c4f59-ftpxp               1/1       Running   23         11d
xmpp-7d64f79dcd-kdc2j                         1/1       Running   0          1d
```

### How to download the Docker images from registry
Images will be downloaded from Quobis registry, which has created a _**5gtango**_ whose credentials will be available for 5GTango autorized users.
**NOTE:** It is not possible to use the registry from the SP as it is currently not possible to provision user/pass. So an internal registry is going to be used. 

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