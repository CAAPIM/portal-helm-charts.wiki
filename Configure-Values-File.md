This section describes configurable parameters in the values.yaml file and contains instructions on pulling the latest Portal images.

**Note:**
Important! Are you migrating from a Docker Swarm environment?
You can migrate your existing Docker Swarm configurations by following [these instructions](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/configure-values-file/migrate-existing-docker-swarm-configurations.html).

## Values File Parameters
The values.yaml file contains the default values for the Portal Helm chart. These values may be overridden by users during Helm install or upgrade.

	| Syntax | Description |
| ----------- | ----------- |
| Key | Description | Default
| kubeNamespace | Unique value for your own cluster |
| ingress | 	Enable usage of Ingress on GKE
See Deployment on GKE. | false