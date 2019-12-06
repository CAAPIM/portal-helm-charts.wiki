This section lists the prerequisites for installing API Portal in an existing Kubernetes cluster using the CA-provided Helm chart.

Prior to deploying the Helm chart, ensure you fulfill the following client, platform, production, and migration requirements.

# Client Requirements
* Clone the APIM Portal Helm Charts repository.
* Have [kubectl installed](https://kubernetes.io/docs/tasks/tools/install-kubectl/).
* Have [Helm client installed](https://helm.sh/docs/install/).
* (Optional) Contact Broadcom/CA Support if you do not currently have login credentials to apim-portal.packages.ca.com
* Update ```templates/docker-secret.yaml``` with login credentials to apim-portal.packages.ca.com
    
   Linux/Mac CLI commands from top-level directory of this repository:
       ~~~~
       export AUTH_STRING=$(echo -n "<USERNAME>:<PASSWORD>" | base64)
       export DOCKERCONFIGJSON=$(echo -n "{\"auths\":{\"apim-portal.packages.ca.com\":{\"auth\":\"$AUTH_STRING\"}}}" | base64 -w 0)
       echo "  .dockerconfigjson: $DOCKERCONFIGJSON" >> templates/docker-secret.yaml
       ~~~~
   The docker-secrets.yaml file should look like the following:
       ~~~~
       apiVersion: v1
       kind: Secret
       metadata:
         name: bintray
       type: kubernetes.io/dockerconfigjson
       data:
         .dockerconfigjson: <Long base64 string with credentials>
       ~~~~
# Platform Requirements
* In order to use the Portal Helm chart, you should have a Kubernetes platform readily available, with Helm server (Tiller) 2.8.0 or higher installed.
> For a quick local deployment, try on [Minikube](https://kubernetes.io/docs/setup/learning-environment/minikube/).
* A Gateway license file.
* An Ingress controller readily available.
> Are you on GKE and do not yet have an Ingress controller set up? See [Appendix A: Prepare Ingress on GKE](https://github.com/CAAPIM/portal-helm-charts/wiki/Appendix-A:-GKE-Ingress-Controller).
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

Next step: [Configure License and Certificates](https://github.com/CAAPIM/portal-helm-charts/wiki/Configure-License-and-Certificates)