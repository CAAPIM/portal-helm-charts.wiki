## Supported Form Factors
Installation and deployment of API Portal on Kubernetes are available on these platforms:
* **OpenShift:** Full support for Kubernetes 1.12 and 1.13
* **GKE:** Tested with best effort support
* Other Kubernetes flavors: Theoretically supported, as yet untested

## Deployment Topology

![](https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/dita/ca-enterprise-software/layer7-api-management/api-developer-portal/apip44/topics/deployment-topology-3.png)

The following components are involved in the deployment:
* Portal Helm chart templates, which gather the latest Portal image and services.
* The **values.yaml** configuration file, which allows configuration of host names and other parameters. This file is comparable to **portal.conf** in a Docker Swarm deployment.
* Helm client and helm server (Tiller), which deploys the chart onto a Kubernetes cluster.
* External supporting services such as external database and mail server.

## Services Exposed

API Portal services exposed during installation and deployment:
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