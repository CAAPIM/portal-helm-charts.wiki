This section lists the prerequisites for installing API Portal in an existing Kubernetes cluster using Portal Helm charts.

* [Supported Form Factors](#supported-form-factors)
* [Platform Requirements](#platform-requirements)
* [Client Requirements](#client-requirements)
* [Infrastructure Requirements](#infrastructure-requirements)
* [Migration Requirements](#migration-requirements)

## Supported Form Factors
Installation and deployment of API Portal on Kubernetes are available on these platforms:
* **OpenShift:** Full support for Kubernetes 1.12 and 1.13
* **GKE:** Tested with best effort support
* Other Kubernetes flavors: Theoretically supported, as yet untested

## Platform Requirements
* A Kubernetes platform readily available, with Tiller (2.8.0 or higher) installed.
   > **Note:** Helm client and Tiller versions need to be compatible.
* A Gateway license file.
* An Ingress controller readily available.
   > If you have not set up an Ingress controller, see [Kubernetes Ingress Reference Implementation](https://github.com/CAAPIM/portal-helm-charts/wiki/Kubernetes-Ingress-Reference-Implementation).
* 32GB memory
* Sufficient hard disk size according to your organizational needs - [Hardware Optimizer Documentation](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/monitor/Hardware-Optimizer.html).
* If firewall is enabled, open these ports on the cluster nodes: 8443, 9443.

## Client Requirements
* Clone or fork this repository.
* By default, the repository points to the latest Portal version. If you are installing an earlier version of Portal, download the specific release package from [Releases](https://github.com/CAAPIM/portal-helm-charts/releases).
* Have [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) installed.
* Have [Helm client](https://helm.sh/docs/install/) (2.14 or higher) installed. NOT compatible with helm v3.
* Download the **docker-secret.yaml** file from the [CA API Developer Portal
Solutions & Patches](https://techdocs.broadcom.com/us/product-content/recommended-reading/technical-document-index/ca-api-developer-portal-solutions-and-patches.html) site and place it in the `portal-helm-charts/templates/` directory. This will provide read credentials to apim-portal.packages.ca.com.

## Infrastructure Requirements
* DNS servers set up. See [DNS Configuration](https://github.com/CAAPIM/portal-helm-charts/wiki/DNS-Configuration).
* An external MySQL database. See [Database Configuration](https://github.com/CAAPIM/portal-helm-charts/wiki/Database-Configuration).
* External tenant domain Ingress certificates. See [Create and Sign Certificates for Production](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/create-and-sign-certificates-for-production.html) ![image](https://img.icons8.com/small/1x/external-link.png).
* (Optional for offline installation) A private docker registry, if not pulling image from the default APIM bintray.

## Migration Requirements
If you are upgrading or migrating from an existing Docker Swarm environment, ensure you have migrated:
* Your existing API Portal configurations. See [Swarm to Kubernetes Migration Guide](https://github.com/CAAPIM/portal-helm-charts/wiki/swarm-to-kubernetes-migration-guide).