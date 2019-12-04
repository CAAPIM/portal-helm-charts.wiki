This section lists the prerequisites for installing API Portal in an existing Kubernetes cluster using the CA-provided Helm chart.

Prior to deploying the Helm chart, ensure you fulfill the following client, platform, production, and migration requirements.

# Client Requirements
* Clone the APIM Portal Helm Charts repository.
* Have kubectl installed. See https://kubernetes.io/docs/tasks/tools/install-kubectl/
* Have the Helm client (Helm) installed. See https://helm.sh/docs/install/

# Platform Requirements
* In order to use the Portal Helm chart, you should have a Kubernetes platform readily available, with Helm server (Tiller) 2.8.0 or higher installed.
For a quick local deployment, try on Minikube.
* A Gateway license file.
* An Ingress controller readily available.
Are you on GKE and do not yet have an Ingress controller set up? See Prepare Ingress on GKE.
* 32GB memory
* If firewall is enabled, open these ports on the cluster nodes: 8443, 9443.

# Network Requirements
For production environment, you will also need:
* External tenant domain Ingress certificates. See Create and Sign Certificates for Production.
* DNS servers set up. See the resolvable hostnames listed in Configure Your DNS Server.
* An external MySQL database. See Configure an External Database.
* (Optional for offline installation) A private docker registry, if not pulling image from the default APIM bintray.

# Migration Requirements
If you are upgrading or migrating from an existing Docker Swarm environment, ensure you have migrated:
* Your existing API Portal configurations
* Your internal or external Jarvis data