This section lists the prerequisites for installing API Portal in an existing Kubernetes cluster using Portal Helm charts.

## Platform Requirements
* A Kubernetes platform readily available, with Tiller (2.8.0 or higher) installed.
   > **Note:** Helm client and Tiller versions need to be compatible.
* A Gateway license file.
* An Ingress controller readily available.
   > If you have not set up an Ingress controller, see [Kubernetes Ingress Reference Implementation](https://github.com/CAAPIM/portal-helm-charts/wiki/Kubernetes-Ingress-Reference-Implementation).
* 32GB memory
* (Optional) Sufficient hard disk size according to your organizational needs - contact CA/Broadcom support for calculator.
* If firewall is enabled, open these ports on the cluster nodes: 8443, 9443.

## Client Requirements
* Clone or fork this repository.
* Have [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) installed.
* Have [Helm client](https://helm.sh/docs/install/) (2.14 or higher) installed.
* Download the **docker-secret.yaml** file from the CA Support Download site and place it in the `portal-helm-charts/templates/` directory. This will provide read credentials to apim-portal.packages.ca.com.

## Infrastructure Requirements
* External tenant domain Ingress certificates. See [Create and Sign Certificates for Production](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/create-and-sign-certificates-for-production.html) ![image](https://img.icons8.com/small/1x/external-link.png).
* DNS servers set up. See [DNS Configuration](https://github.com/CAAPIM/portal-helm-charts/wiki/DNS-Configuration).
* An external MySQL database. See [Database Configuration](https://github.com/CAAPIM/portal-helm-charts/wiki/Database-Configuration).
* (Optional for offline installation) A private docker registry, if not pulling image from the default APIM bintray.

## Migration Requirements
If you are upgrading or migrating from an existing Docker Swarm environment, ensure you have migrated:
* Your existing API Portal configurations. See [Swarm to Kubernetes Migration Guide](https://github.com/CAAPIM/portal-helm-charts/wiki/swarm-to-kubernetes-migration-guide).
* Your internal or external Jarvis data. See [Migrate Jarvis Data](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/migrate-jarvis-data.html) ![image](https://img.icons8.com/small/1x/external-link.png).