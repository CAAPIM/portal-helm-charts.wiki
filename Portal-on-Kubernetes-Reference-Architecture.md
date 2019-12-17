## Deployment Topology

![](https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/dita/ca-enterprise-software/layer7-api-management/api-developer-portal/apip44/topics/deployment-topology-3.png)

The following components are involved in the deployment:
* Portal Helm chart templates, which gather the latest Portal image and services.
* The **values.yaml** configuration file, which allows configuration of host names and other parameters. This file is comparable to **portal.conf** in a Docker Swarm deployment.
* Helm client and helm server (tiller), which deploys the chart onto a Kubernetes cluster.
* External supporting services such as external database and mail server.