This topic describes the deployment of the Portal Helm chart and the services exposed.

* [Deployment](#Deployment)
* [Services Exposed](#Services-Exposed)

## Deployment
> **Note:**
Reminder: Before deploying the chart, ensure you have:
[fulfilled the prerequisites](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/helm-chart-deployment-prerequisites.html),
[set up your licenses and certificates](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/configure-license-and-certificates.html); and
[configured your values file](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/deploy-helm-chart.html).

To deploy Portal Helm chart:
1. From the top level of this repository, run: 

        helm install . 
2. Wait for all pods to come up. 
   If you are using GKE, check deployment status using the following command:  
    
        kubectl get pods 
    
   If you are using OpenShift, check deployment status using the oc binary equivalent:
    
        oc get pods
                
3. Add all API Portal routes to your DNS service. If the domain is not public, you will need to add all routes in the `/etc/hosts` file of any systems that need to talk to the API Portal.
4. Verify that the API Portal can be accessed via `https://<DEFAULT_TENANT_ID>-<NAMESPACE>.<PORTAL_DOMAIN>` (for example, https://apim-portal.example.com).

## Services Exposed
This chart exposes the following services: 
* PSSG
* APIM Ingress 
* portal-data
* portal-enterprise
* Tenant Provisioning Service
* Dispatcher
* Authenticator
* RBAC
* Solr
* RabbitMQ 
* Druid Broker
* Druid Coordinator
* Druid Historical
* Druid Middle Manager
* Zookeeper
* Kafka
* Minio
* Ingestion Server
* Analytics Server

> **Next Step:** [Create a New Tenant](https://github.com/CAAPIM/portal-helm-charts/wiki/Create-a-New-Tenant)