This section lists the prerequisites for installing API Portal in an existing Kubernetes cluster using the CA-provided Helm chart.

Prior to deploying the Helm chart, ensure you fulfill the following [client](#client-requirements), [platform](#platform-requirements), [infrastructure](#infrastructure-requirements), and [migration requirements](#migration-requirements).

## Client Requirements
* Clone or fork this repository.
* Have [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) installed.
* Have [Helm client](https://helm.sh/docs/install/) (2.14) installed.
* Update `templates/docker-secret.yaml` with login credentials to apim-portal.packages.ca.com. See [Update docker-secrets.yaml](https://github.com/CAAPIM/portal-helm-charts/wiki/Appendix:-Update-docker-secret.yaml).

   > Contact Broadcom/CA Support if you do not currently have login credentials to apim-portal.packages.ca.com.

## Platform Requirements
* In order to use the Portal Helm chart, you should have a Kubernetes platform readily available, with Tiller (>= 2.8.0) installed.

   > Note: Helm client and Tiller versions need to be compatible
* A Gateway license file.
* An Ingress controller readily available.

   > Are you on GKE and do not yet have an Ingress controller set up? See [Appendix A: Prepare Ingress on GKE](https://github.com/CAAPIM/portal-helm-charts/wiki/Appendix:-Prepare-Ingress-on-GKE).
* 32GB memory
* (Optional) Adjust hard disk size to organizational needs - contact support for calculator
* If firewall is enabled, open these ports on the cluster nodes: 8443, 9443.

## Infrastructure Requirements
For production environment, you will also need:
* External tenant domain Ingress certificates. See [Create and Sign Certificates for Production](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/create-and-sign-certificates-for-production.html).
* DNS servers set up. See the resolvable hostnames listed in [Configure Your DNS Server](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-docker-swarm/configure-your-dns-server.html).
* An external MySQL database. See [Configure an External Database](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-docker-swarm/configure-an-external-database.html).
* (Optional for offline installation) A private docker registry, if not pulling image from the default APIM bintray.

## Migration Requirements
If you are upgrading or migrating from an existing Docker Swarm environment, ensure you have migrated:
* Your existing API Portal configurations. See [Migrate from Docker Swarm](https://github.com/CAAPIM/portal-helm-charts/wiki/Appendix:-Migrate-Configurations-from-Docker-Swarm).
* Your internal or external Jarvis data. See [Migrate Jarvis Data](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/migrate-jarvis-data.html).

> **Next step:** [Configure License and Certificates](https://github.com/CAAPIM/portal-helm-charts/wiki/Configure-License-and-Certificates)