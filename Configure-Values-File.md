This section describes configurable parameters in the **values.yaml** file and contains instructions on pulling the latest Portal images.

* [Values File Parameters](#values-file-parameters)
* [Pulling the Latest Portal Images](#pulling-the-latest-portal-images)

> **Important!** Are you migrating from a Docker Swarm environment?
You can migrate your existing Docker Swarm configurations by following the [Swarm to Kubernetes Migration Guide](https://github.com/CAAPIM/portal-helm-charts/wiki/swarm-to-kubernetes-migration-guide).

## Values File Parameters
The **values.yaml** file contains the default values for the Portal Helm chart. These values may be overridden by users during Helm install or upgrade. They fall into several categories:

* [Platform Selectors](#platform-selectors)
* [Container Deployment Configurations](#container-deployment-configurations) 
* [Application Configurations](#application-configurations)
* [Database Parameters](#database-parameters)
* [SMTP Parameters](#smtp-parameters)
* [Telemetry](#telemetry)
* [Certificates](#certificates)
* [Hard Disk Size](#hard-disk-size)

### Platform Delectors
> **Note:** Default configuration is set to deploy to OpenShift.

| Key | Description | Default |
| --- | ----------- | ------- |
| `ingress.enabled` | Enable usage of Ingress on GKE. | `false` |
| `route.enabled` | Enable deployment of OpenShift routes | `true` |

### Container Deployment Configurations
| Key | Description | Default |
| --- | ----------- | ------- |
| `analytics.replicaCount` | Number of analytics deployment | `1` |
| `analytics.dnsPolicy` | Analytics pod's DNS policy | `ClusterFirst` |
| `analytics.image.pullPolicy` | Analytics image pull policy | `Always` |
| `apim.replicaCount` | Number of APIM ingress deployment | `1` |
| `apim.dnsPolicy` | APIM ingress pod's DNS policy | `ClusterFirst` |
| `apim.image.pullPolicy` | APIM ingress image pull policy | `Always` |
| `asyncServer.replicaCount` | Number of async server deployment | `1` |
| `asyncServer.dnsPolicy` | Async server pod's DNS policy | `ClusterFirst` |
| `asyncServer.image.pullPolicy` | Async server image pull policy | `Always` |
| `authenticator.replicaCount` | Number of authenticator deployment | `1` |
| `authenticator.dnsPolicy` | Authenticator pod's DNS policy | `ClusterFirst` |
| `authenticator.image.pullPolicy` | authenticator image pull policy | `Always` |
| `dispatcher.replicaCount` | Number of dispatcher deployment | `1` |
| `dispatcher.dnsPolicy` | Dispatcher pod's DNS policy | `ClusterFirst` |
| `dispatcher.image.pullPolicy` | Dispatcher image pull policy | `Always` |
| `portalData.replicaCount` | Number of portal data deployment | `1` |
| `portalData.dnsPolicy` | Portal-data pod's DNS policy | `ClusterFirst` |
| `portalData.image.pullPolicy` | Portal-data image pull policy | `Always` |
| `portalEnterprise.replicaCount` | Number of portal-enterprise deployment | `1` |
| `portalEnterprise.dnsPolicy` | Portal-enterprise pod's DNS policy | `ClusterFirst` |
| `portalEnterprise.image.pullPolicy` | Portal-enterprise image pull policy | `Always` |
| `portaldb.replicaCount` | Number of portal-database deployment | `1` |
| `portaldb.dnsPolicy` | Portal-database pod's DNS policy | `ClusterFirst` |
| `portaldb.image.pullPolicy` | Portal-database image pull policy | `Always` |
| `pssg.replicaCount` | Number of PSSG deployment | `1` |
| `pssg.dnsPolicy` | PSSG pod's DNS policy | `ClusterFirst` |
| `pssg.image.pullPolicy` | PSSG image pull policy | `Always` |
| `rabbitmq.replicaCount` | Number of rabbitMQ deployment | `1` |
| `rabbitmq.dnsPolicy` | RabbitMQ pod's DNS policy | `ClusterFirst` |
| `rabbitmq.config.username` | RabbitMQ user | `user` |
| `rabbitmq.config.password` | RabbitMQ password | `7layereyal7` |
| `rabbitmq.config.host` | RabbitMQ host | `rabbitmq` |
| `rabbitmq.config.cookie` | RabbitMQ cookie | `L7Secure` |
| `rabbitmq.config.port` | RabbitMQ port | `5672` |
| `rabbitmq.config.rmq_default_user` | RabbitMQ default user | `user` |
| `rabbitmq.config.rmq_default_password` | RabbitMQ default password | `7layereyal7` |
| `rabbitmq.config.rmq_erlang_cookie` | RabbitMQ erlang cookie | `L7Secure` |
| `rabbitmq.image.pullPolicy` | RabbitMQ image pull policy | `Always` |
| `smtp.replicaCount` | Number of SMTP deployment | `1` |
| `smtp.dnsPolicy` | SMTP pod's DNS policy | `ClusterFirst` |
| `smtp.image.pullPolicy` | SMTP image pull policy | `Always` |
| `solr.replicaCount` | Number of Solr deployment | `1` |
| `solr.dnsPolicy` | Solr pod's DNS policy | `ClusterFirst` |
| `solr.image.pullPolicy` | Solr image pull policy | `Always` |
| `tenantProvisioner.replicaCount` | Number of tenant provisioner deployment | `1` |
| `tenantProvisioner.dnsPolicy` | Tenant provisioner pod's DNS policy | `ClusterFirst` |
| `tenantProvisioner.image.pullPolicy` | Tenant provisioner image pull policy | `Always` |
| `minio.replicaCount` | Number of Minio deployment | `1` |
| `minio.dnsPolicy` | Minio pod's DNS policy | `ClusterFirst` |
| `minio.image.pullPolicy` | Minio image pull policy | `Always` |
| `minio.config.minioUrl` | Minio URL | `http://minio:9000` |
| `minio.config.minioAccessKey` | Minio Access Key | `minio` |
| `minio.config.minioSecretKey` | Minio Secret Key | `minio123` |
| `kafka.replicaCount` | Number of Kafka deployment | `1` |
| `kafka.dnsPolicy` | Kafka pod's DNS policy | `ClusterFirst` |
| `kafka.image.pullPolicy` | Kafka image pull policy | `Always` |
| `zookeeper.replicaCount` | Number of Zookeeper deployment | `1` |
| `zookeeper.dnsPolicy` | Zookeeper pod's DNS policy | `ClusterFirst` |
| `zookeeper.image.pullPolicy` | Zookeeper image pull policy | `Always` |
| `middlemanager.replicaCount` | Number of MiddleManager deployment | `1` |
| `middlemanager.dnsPolicy` | MiddleManager pod's DNS policy | `ClusterFirst` |
| `middlemanager.image.pullPolicy` | MiddleManager image pull policy | `Always` |
| `ingestion.replicaCount` | Number of Ingestion deployment | `1` |
| `ingestion.dnsPolicy` | Ingestion pod's DNS policy | `ClusterFirst` |
| `ingestion.image.pullPolicy` | Ingestion image pull policy | `Always` |
| `broker.replicaCount` | Number of Broker deployment | `1` |
| `broker.dnsPolicy` | Broker pod's DNS policy | `ClusterFirst` |
| `broker.image.pullPolicy` | Broker image pull policy | `Always` |
| `coordinator.replicaCount` | Number of Coordinator deployment | `1` |
| `coordinator.dnsPolicy` | Coordinator pod's DNS policy | `ClusterFirst` |
| `coordinator.image.pullPolicy` | Coordinator image pull policy | `Always` |
| `historical.replicaCount` | Number of Historical deployment | `1` |
| `historical.dnsPolicy` | Historical pod's DNS policy | `ClusterFirst` |
| `historical.image.pullPolicy` | Historical image pull policy | `Always` |
| `image.portalRepository` | Docker registry to pull image from | `apim-portal.packages.ca.com/apim-portal/` |
| `image.pullSecrets` | Secret used to pull from docker registry. Leave empty to use default in service account. | `bintray` |
| `image.postgres` | PostgreSQL image | `postgres:latest` |
| `image.mysql` | MySQL image | `mysqldb:latest` |
| `image.smtp` | SMTP image | `smtp:<latest>` |
| `image.rabbitmq` | rabbitmq image | `message-broker:<latest>` |
| `image.dispatcher` | dispatcher image | `dispatcher:<latest>` |
| `image.pssg` | PSSG image | `pssg:<latest>` |
| `image.apim` | APIM ingress image | `ingress:<latest>` |
| `image.enterprise` | portal-enterprise image | `portal-enterprise:<latest>` |
| `image.data` | portal-data image | `portal-data:<latest>` |
| `image.tps` | tenant provisioner image | `tenant-provisioning-service:<latest>` |
| `image.solr` | Solr image | `solr:<latest>` |
| `image.analytics` | Analytics image | `analytics-server:<latest>` |
| `image.authenticator` | Authenticator image | `authenticator:<latest>` |
| `image.asyncServer` | Async server image | `async-server:<latest>` |
| `image.dbUpgrade` | db upgrade image | `db-upgrade-portal:<latest>` |
| `image.rbacUpgrade` | Analytics image, per Portal version | `db-upgrade-rbac:<latest>` |
| `image.upgradeVerify` | Upgrade verification image | `broadcomapim/upgrade-verify:<latest>` |

### Application Configuration
| Key | Description | Default |
| --- | ----------- | ------- |
| `user.kubeNamespace` | Kubernetes namespace | `dev-portal` |
| `user.legacyHostnames` | Your existing Docker Swarm host name (if applicable) | `false` |
| `user.legacyDatabaseNames` | Your existing Docker Swarm database name (if applicable) | `false` |
| `user.Domain` | The URL domain | `example.com` |
| `user.externalTenant` | The external tenant ID (this creates an ingress rule) |  |
| `user.analyticsEnabled` | Set to true for enabling analytics | `true` |
| `user.ssoDebug` |  | `false` |
| `user.enrollNotificationEmail` | Email to send for enrolment | `noreply@mail.example.com` |
| `user.hostnameWhitelist` |  |  |
| `user.defaultTenantId` | **Important!** Do not change the default tenant ID unless you have been using a different tenant ID in your previous install/deployment. See [DNS Configuration](https://github.com/CAAPIM/portal-helm-charts/wiki/DNS-Configuration) for tenant ID character limitations. | `apim` |

### Database Parameters
| Key | Description | Default |
| --- | ----------- | ------- |
| `user.setupDemoDatabase` | True to use provided MySQL container database, false to edit subsequent database values to external database | `true` |
| `user.databaseHost` | Database instance hostname | `portaldb` |
| `user.databasePort` | Database instance connection port | |
| `user.databaseType` | Database instance engine type | `mysql` |
| `user.databaseUsername` | Database user | `admin` |
| `user.databasePassword` | Database password | `7layer` |

### SMTP Parameters
| Key | Description | Default |
| --- | ----------- | ------- |
| `user.setupInternalSMTP` | Input `true` to use provided SMTP container, `false` to use external SMTP (requires subsequent SMTP credentials (smtpHost & smtpPassword) to external SMTP. | `false` |
| `user.smtpHost` | SMTP host | `notinstalled` |
| `user.smtpPassword` | SMTP password | `notinstalled` |
| `user.smtpPort` | SMTP port | `notinstalled` |
| `user.smtpRequireSSL` | True if SMTP require SSL, otherwise false | `false` |
| `user.smtpUsername` | SMTP user | `notinstalled` |
| `user.smtpCert` | Location of certificate (in PEM format) for connecting to external SMTP server over SSL. Set to `notinstalled` if using internal SMTP server. | `notinstalled` |
### Telemetry
| Key | Description | Default |
| --- | ----------- | ------- |
| `telemetry.telemetry_pla_enabled` | For PLA customers: Set to true to turn on telemetry service as per your agreement, otherwise false. **Tip:** For more information on telemetry, see [Licensing and Telemetry](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/introduction-ca-api-developer-portal/licensing-and-telemetry.html) ![image](https://img.icons8.com/small/1x/external-link.png) and [Configure Telemetry](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-docker-swarm/install-and-configure-api-portal/configure-telemetry.html) ![image](https://img.icons8.com/small/1x/external-link.png). | `false` |
| `telemetry.telemetry_usage_type` | The telemetry service behaviour. If left empty, it will be set to "PRODUCTION" by default. | `PRODUCTION` |
| `telemetry.telemetry_domain_name` | Domain name of telemetry service. If left empty, it will be set to "unspecified" by default. |  |
| `telemetry.telemetry_site_id` | Site ID of telemetry service. If left empty, it will be set to "unspecified" by default. |  |
| `telemetry.telemetry_chargeback_id` | Chargeback ID of telemetry service. If left empty, it will be set to "unspecified" by default. |  |
| `telemetry.telemetry_proxy_url` | Required if customer is using a proxy to channel communications from installation to segment. |  |
| `telemetry.telemetry_proxy_username` | The proxy username. Required if the customer is using a secured proxy. |  |
| `telemetry.telemetry_proxy_password` | The proxy password. Required if the customer is using a secured proxy. |  |

### Certificates
| Key | Description | Default |
| --- | ----------- | ------- |
| `secrets.apimSslKeyPass` | APIM SSL key password. This should be changed if you are using your own key. | `certpass` |
| `secrets.datalakeKeyPass` | Datalake key password. This should be changed if you are using your own key. | `certpass` |
| `secrets.dispatcherSslKeyPass` | Dispatcher SSL key password. This should be changed if you are using your own key. | `certpass` |
| `secrets.dssgKeyPass` | DSSG key password. This should be changed if you are using your own key. | `certpass` |
| `secrets.pssgSslKeyPass` | PSSG SSL key password. This should be changed if you are using your own key. | `certpass` |
| `secrets.tpsKeyPass` | TPS key password. This should be changed if you are using your own key. | `certpass` |

### Hard Disk Size
| Key | Description | Default |
| --- | ----------- | ------- |
| `persistence.storage.name` | Persistence storage name | `standard` |
| `persistence.storage.historical` | Persistence storage volume for Historical | `100Gi` |
| `persistence.storage.minio` | Persistence storage volume for Minio | `200Gi` |
| `persistence.storage.kafka` | Persistence storage volume for Kafka | `50Gi` |
| `persistence.storage.zookeeper` | Persistence storage volume for Zookeeper | `2Gi` |

## Pulling the Latest Portal Images
By default, **values.yaml** is configured to pull the latest Portal images. Should you like to perform manual pull, use an **override.yaml** file.
To pull images from the latest release versions:
1. Create a **override.yaml** file with release tags, portal image repository, and pull secret. The value set in **override.yaml** would take precedence over **values.yaml**. 
  
   Example of **override.yaml** content:
   ```
   image:
     portalRepository: apim-portal.packages.ca.com/apim-portal/
     pullSecrets: bintray
     smtp: smtp:4.4
     rabbitmq: message-broker:4.4
     dispatcher: dispatcher:4.4
     pssg: pssg:4.4
     apim: ingress:4.4
     enterprise: portal-enterprise:4.4
   ```
2. Run Helm override:
   ```
   helm install -f override.yaml .
   ```