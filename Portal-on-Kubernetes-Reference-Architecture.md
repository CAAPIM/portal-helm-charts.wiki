## Deployment Topology

![](https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/assets/docops/apiportal/portal-kubernetes-deployment-v5-pb.png)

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