## Platform Requirements
* In order to use the Portal Helm chart, you should have a Kubernetes platform readily available, with Tiller (>= 2.8.0) installed.

   > Note: Helm client and Tiller versions need to be compatible
* A Gateway license file.
* An Ingress controller readily available.

   > Are you on GKE and do not yet have an Ingress controller set up? See [Appendix: Kubernetes Ingress Reference Implementation](https://github.com/CAAPIM/portal-helm-charts/wiki/Appendix:-Kubernetes-Ingress-Reference-Implementation).
* 32GB memory
* (Optional) Adjust hard disk size to organizational needs - contact support for calculator
* If firewall is enabled, open these ports on the cluster nodes: 8443, 9443.

## Infrastructure Requirements
For production environment, you will also need:
* External tenant domain Ingress certificates. See [Create and Sign Certificates for Production](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/create-and-sign-certificates-for-production.html).
* DNS servers set up. See the resolvable hostnames listed in [Configure Your DNS Server](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-docker-swarm/configure-your-dns-server.html).
* An external MySQL database. See [Configure an External Database](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-docker-swarm/configure-an-external-database.html).
* (Optional for offline installation) A private docker registry, if not pulling image from the default APIM bintray.

> **Next step:** [Client Setup](https://github.com/CAAPIM/portal-helm-charts/wiki/Client-Setup)