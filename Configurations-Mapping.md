Follow this mapping to translate your Docker Swarm parameters into values.yaml.

| Docker Swarm Value | Helm Chart Value | Configurable? | Notes |
| --- | ------- | ---- | ---------- |
**LICENSE/DOMAIN/TENANT** |
| SSG_LICENSE | N/A | YES | The SSG_LICENSE should be provided in /files directory as License.gz. If you have a LICENSE.xml file, gzip the file: gzip <path to LICENSE.xml> > <path>/files/License.gz
TENANT_ID TSSG_TENANT_ID APIM_GATEWAY_TENANTID PAPI_INGRESS_TENANT | user.defaultTenantId | YES | |
PORTAL_SUBDOMAIN APIM_PORTAL_SUBDOMAIN POSTFIX_CONFIG_DOMAIN | user.domain | YES |
PORTAL_VERSION | N/A | NO | The PORTAL_VERSION is automatically set to the Helm chart app version. |

| Docker Swarm Value | Helm Chart Value | Configurable? | Notes |
| --- | ------- | ---- | ---------- |
**IMAGES / TAGS** |
| DOCKER_REGISTRY | N/A | NO |
| DOCKER_USERNAME | N/A | NO |
| DOCKER_PASSWORD | N/A | NO |
| bintray_DOCKER_REGISTRY | image.portalRepository | YES | 
| bintray_DOCKER_USERNAME bintray_DOCKER_PASSWORD | image.pullSecrets | YES | In Kubernetes, pull secrets are used for credentials to pull from repositories. |
|