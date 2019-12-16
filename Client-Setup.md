This section lists the prerequisites for installing API Portal in an existing Kubernetes cluster using the CA-provided Helm chart.

Prior to deploying the Helm chart, ensure you fulfill the following [client](#client-requirements), [platform](#platform-requirements), [infrastructure](#infrastructure-requirements), and [migration requirements](#migration-requirements).

## Client Requirements
* Clone or fork this repository.
* Have [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) installed.
* Have [Helm client](https://helm.sh/docs/install/) (2.14) installed.
* Download the **docker-secret.yaml** file from the CA Support Download site and place it in the `portal-helm-charts/templates/` directory. This will provide read credentials to apim-portal.packages.ca.com

## Migration Requirements
If you are upgrading or migrating from an existing Docker Swarm environment, ensure you have migrated:
* Your existing API Portal configurations. See [Migrate from Docker Swarm](https://github.com/CAAPIM/portal-helm-charts/wiki/Appendix:-Migrate-Configurations-from-Docker-Swarm).
* Your internal or external Jarvis data. See [Migrate Jarvis Data](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/migrate-jarvis-data.html).

> **Next step:** [Configure License and Certificates](https://github.com/CAAPIM/portal-helm-charts/wiki/Configure-License-and-Certificates)