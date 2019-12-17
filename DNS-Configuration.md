# Hostnames
Different sets of hostnames will need to be registered to a DNS service, pointing to the OpenShift/Kubernetes ingress IP, depending on whether  `user.LegacyHostnames` set to `true` in `values.yaml`. Organizations that have migrated their API Portal from a Docker Swarm based deployment will need to utilize legacy hostnames to ensure continuity of business.

| Endpoint | Hostname | Legacy Hostname |
| -------- | -------- | --------------- |
| Default tenant homepage | `apim-<kubeNamespace>.<domain>` | `apim.<domain>` | 
| Ingress SSG | `<kubeNamespace>-ssg.<domain>` | `ssg.<domain>` | 
| Message broker | `<kubeNamespace>-broker.<domain>` | `broker.<domain>` | 
| TSSG enrollment | `<kubeNamespace>-enroll.<domain>` | `enroll.<domain>` | 
| TSSG sync | `<kubeNamespace>-sync.<domain>` | `sync.<domain>` | 
| API analytics | `<kubeNamespace>-analytics.<domain>` | `analytics.<domain>` |

## Example
Based on default values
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