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