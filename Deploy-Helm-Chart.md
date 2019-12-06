This topic describes the deployment of the Portal Helm chart, services exposed, and high availability best practices.

## Deployment
**Note:**
Reminder: Before deploying the chart, ensure you have:
[fulfilled the prerequisites](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/helm-chart-deployment-prerequisites.html),
[set up your licenses and certificates](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/configure-license-and-certificates.html); and
[configured your values file](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/deploy-helm-chart.html).

To deploy Portal Helm chart, run the following command:
``` helm install . ```

## Services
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