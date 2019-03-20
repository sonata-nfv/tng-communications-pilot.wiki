# Introduction

This page is intended to describe how Quobis is currently deploying the Communication service in Kubernetes in order to analyze the adaptation which are needed in either the SP or the Communication pilot services to replace the VNFs with CNFs. 

The VNF-MS runs two services (the SFU and the Audiomixer) which requires to open a range of UDP ports. Currently is not possible to open a range of ports from a ingress object so we will keep the VNF-MS as a VNF (executing the services within a VM, not a container) while there is not a solid technical approach for this problem. 

# Current approach
## Deployment and services 
Currently Quobis is including a single micro-service (container) per deployment which results in a container per Pod. We did this in order to be able to scale out on a per service basis.  




## Use Configmap for configuration 

# Integration with Sonata-NFV SP