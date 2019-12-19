To access the API Portal, configure the hostname resolution on your corporate DNS server.
The hostnames must match the values you enter in **values.yaml**. 

> **IMPORTANT!** If you are migrating from a Docker Swarm deployment, utilize legacy hostnames to ensure continuity of business. For details, see [Swarm to Kubernetes Migration Guide](https://github.com/CAAPIM/portal-helm-charts/wiki/Swarm-to-Kubernetes-Migration-Guide).

## Resolvable Hostnames

API Portal requires the following hostnames to be resolvable:

| Endpoint | Hostname | Legacy Hostname |
| -------- | -------- | --------------- |
| Default tenant homepage | `apim-<kubeNamespace>.<domain>` | `apim.<domain>` | 
| Ingress SSG | `<kubeNamespace>-ssg.<domain>` | `ssg.<domain>` | 
| Message broker | `<kubeNamespace>-broker.<domain>` | `broker.<domain>` | 
| TSSG enrollment | `<kubeNamespace>-enroll.<domain>` | `enroll.<domain>` | 
| TSSG sync | `<kubeNamespace>-sync.<domain>` | `sync.<domain>` | 
| API analytics | `<kubeNamespace>-analytics.<domain>` | `analytics.<domain>` |

## Hostname Restrictions
The `kubeNamespace` value observes the following restrictions:
* Lowercase characters and numbers supported
* Hyphens allowed
* No other special characters

## Example
Based on the following default values:
```
kubeNamespace: dev-portal
domain: example.com
```

Resulting hostnames:

| Endpoint | Hostname | Legacy Hostname |
| -------- | -------- | --------------- |
| Default tenant homepage | `apim-dev-portal.example.com` | `apim.example.com` | 
| Ingress SSG | `dev-portal-ssg.example.com` | `ssg.example.com` | 
| Message broker | `dev-portal-broker.example.com` | `broker.example.com` | 
| TSSG enrollment | `dev-portal-enroll.example.com` | `enroll.example.com` | 
| TSSG sync | `dev-portal-sync.example.com` | `sync.example.com` | 
| API analytics | `dev-portal-analytics.example.com` | `analytics.example.com` |