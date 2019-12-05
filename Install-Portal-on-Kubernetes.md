API Portal supports a Bring Your Own Kubernetes (BYOK) deployment with a preconfigured Portal Helm chart.

# Deployment Topology

![](https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/dita/ca-enterprise-software/layer7-api-management/api-developer-portal/apip44/topics/kube.png)

The following are components involved in the deployment:
* Portal Helm chart templates, which gather the latest Portal image and services.
* The `values.yaml` configuration file, which allows configuration of host names and other parameters. This file is comparable to `portal.conf` in a Docker Swarm deployment.
* Helm client and helm server (tiller), which deploys the chart onto a Kubernetes cluster.
* External supporting services such as external database and mail server.

# Supported Form Factors
These Kubernetes form factors have been tested and are officially supported:
* Google Kubernetes Engine (GKE)
* OpenShift Enterprise/OpenShift Container Platform 3.11 or higher

# Installation Workflow
The following is a recommended workflow for installing API Portal in a Kubernetes cluster:

![](https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/dita/ca-enterprise-software/layer7-api-management/api-developer-portal/apip44/topics/helmworkflow.png)

# Deployment
## Step by Step Deployment process
1. Use one of the following kubernetes platform
 
       - OKD (Openshift) 
       - GKE (Google Kubernetes Engine)
2. In case of GKE platform - use existing Ingress controller if there is one already installed on your GKE platform or follow "Appendix A - Ingress Controller" section to install Ingress controller on GKE platform             
3. Place gateway License.gz file in `files` directory. If you have a license.xml, `gzip < license.xml > License.gz`
4. To generate self-signed certificates go to k8s-helm-portal/scripts folder and use [create_self_signed_certs.sh](scripts) using following command - `./create_self_signed_certs.sh`
5. (For production) Replace publicly facing certificates with CA-signed certificates
6. Edit values.yaml for user inputs (Refer Appendix B. Parameters table )
7. kubeNamespace inside values.yaml should be unique to your project.
8. From terminal go to k8s-helm-portal and Run following command to deploy helm charts - 

        helm install . 
9. Wait for all pods to come up. 
   Kubernetes users can check deployment status using following command:  
    
        kubectl get pods 
    
   While OpenShift users can use the oc binary equivalent:
    
        oc get pods
                
10. Add all API Portal routes to your DNS service. If the domain is not public, you will need to add all routes in the /etc/hosts file of any systems that need to talk to the API Portal
11. Verify that the API Portal can be accessed via ```https://<DEFAULT_TENANT_ID>-<NAMESPACE>.<PORTAL_DOMAIN>``` (i.e. https://apim-portal.example.com)