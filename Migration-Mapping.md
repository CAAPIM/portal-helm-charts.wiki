Follow this mapping to translate your Docker Swarm parameters into **values.yaml**.

Complete migration instructions are available [here](https://github.com/CAAPIM/portal-helm-charts/wiki/Swarm-to-Kubernetes-Migration-Guide).

## License / Domain / Tenant
| Docker Swarm Value | Helm Chart Value | Configurable? | Notes |
| --- | ------- | ---- | ---------- |
| SSG_LICENSE | N/A | YES | The SSG_LICENSE should be provided in /files directory as License.gz. If you have a LICENSE.xml file, gzip the file: gzip <path to LICENSE.xml> > <path>/files/License.gz
TENANT_ID TSSG_TENANT_ID APIM_GATEWAY_TENANTID PAPI_INGRESS_TENANT | user.defaultTenantId | YES | |
PORTAL_SUBDOMAIN APIM_PORTAL_SUBDOMAIN POSTFIX_CONFIG_DOMAIN | user.domain | YES |
PORTAL_VERSION | N/A | NO | The PORTAL_VERSION is automatically set to the Helm chart app version. |

## Images / Tags
| Docker Swarm Value | Helm Chart Value | Configurable? | Notes |
| --- | ------- | ---- | ---------- |
| DOCKER_REGISTRY | N/A | NO |
| DOCKER_USERNAME | N/A | NO |
| DOCKER_PASSWORD | N/A | NO |
| bintray_DOCKER_REGISTRY | image.portalRepository | YES | 
| bintray_DOCKER_USERNAME bintray_DOCKER_PASSWORD | image.pullSecrets | YES | In Kubernetes, pull secrets are used for credentials to pull from repositories. |
| TAG_DISPATCHER | image.dispatcher | YES | The values inside the Portal Helm chart are for images, not only tags (ex. dispatcher:latest) |
| TAG_PORTAL_ENTERPRISE | image.enterprise | YES | The values inside the Portal Helm chart are for images, not only tags (ex. enterprise:latest) |
| TAG_PSSG | image.pssg	| YES | The values inside the Portal Helm chart are for images, not only tags (ex. pssg:latest)|
| TAG_INGRESS | image.apim | YES | The values inside the Portal Helm chart are for images, not only tags (ex. apim:latest)|
| TAG_TENANT_PROVISIONER | image.tps | YES | The values inside the Portal Helm chart are for images, not only tags (ex. tps:latest)|
| TAG_SOLR | image.solr	| YES | The values inside the Portal Helm chart are for images, not only tags (ex. solr:latest) |
| TAG_ANALYTICS_SERVER	| image.analytics | YES | The values inside the Portal Helm chart are for images, not only tags (ex. analytics:latest)|
| TAG_PORTAL_DATA | image.data | YES | The values inside the Portal Helm chart are for images, not only tags (ex. data:latest) |
| TAG_SMTP | image.smtp | YES | The values inside the Portal Helm chart are for images, not only tags (ex. smtp:latest)|
| TAG_MESSAGE_BROKER | image.rabbitmq | YES | The values inside the Portal Helm chart are for images, not only tags (ex. rabbitmq:latest)|
| TAG_AUTHENTICATOR | image.authenticator | YES | The values inside the Portal Helm chart are for images, not only tags (ex. authenticator:latest) |
| TAG_POSTGRES | image.postgres | YES | The values inside the Portal Helm chart are for images, not only tags (ex. postgres:latest)|
| TAG_DB_UPGRADE | image.dbUpgrade | YES | The values inside the Portal Helm chart are for images, not only tags (ex. dbupgrade:latest)|
TAG_DB_UPGRADE_RBAC | image.rbacUpgrade | YES | The values inside the Portal Helm chart are for images, not only tags (ex. rbacupgrade:latest)|
| TAG_ZOOKEEPER	| image.zookeeper | YES | The values inside the Portal Helm chart are for images, not only tags (ex. zookeeper:latest)|
| TAG_MIDDLEMANAGER | image.middlemanager | YES | The values inside the Portal Helm chart are for images, not only tags (ex. middlemanager:latest)| 
| TAG_BROKER | image.broker | YES | The values inside the Portal Helm chart are for images, not only tags (ex. broker:latest)|
| TAG_COORDINATOR | image.coordinator | YES | The values inside the Portal Helm chart are for images, not only tags (ex. coordinator:latest)|
| TAG_HISTORICAL | image.historical | YES | The values inside the Portal Helm chart are for images, not only tags (ex. historical:latest)|
| TAG_KAFKA | image.kafka | YES | The values inside the Portal Helm chart are for images, not only tags (ex. kafka:latest)|
| TAG_MINIO | image.minio | YES | The values inside the Portal Helm chart are for images, not only tags (ex. minio:latest)|
| TAG_INGESTION_SERVER | image.ingestion | YES | The values inside the Portal Helm chart are for images, not only tags (ex. ingestion:latest)|
| TAG_DATA_MANAGER | | YES | |

## Hosts / Routes
| Docker Swarm Value | Helm Chart Value | Configurable? | Notes |
| --- | ------- | ---- | ---------- |
| CONFIG_DSSG_DATALAKE_HOST | {{ user.kubeNamespace }}-analytics.{{ user.domain }} | YES | The parameters entered for user.kubeNamespace and user.domain will be appended with -analytics|
| CONFIG_PSSG_ENROLL_HOST| {{ user.kubeNamespace }}-enroll.{{ user.domain }} | YES | The parameters entered for user.kubeNamespace and user.domain will be appended with -enroll|
| CONFIG_PSSG_SSO_HOST | {{ user.kubeNamespace }}-sso.{{ user.domain }}	| YES | The parameters entered for user.kubeNamespace and user.domain will be appended with -sso|
| CONFIG_PSSG_SYNC_HOST | {{ user.kubeNamespace }}-sync.{{ user.domain }} | YES | The parameters entered for user.kubeNamespace and user.domain will be appended with -sync|
| CONFIG_APIM_HOST APIM_GATEWAY_HOSTNAME SSG_CLUSTER_HOST TSSG_PUBLIC_HOST | {{ user.kubeNamespace }}-ssg.{{ user.domain }} | YES | The parameters entered for user.kubeNamespace and user.domain will be appended with -ssg|
| CONFIG_BROKER_HOST | {{ user.kubeNamespace }}-broker.{{ user.domain }} | YES | The parameters entered for user.kubeNamespace and user.domain will be appended with -broker|

## Certs / Pass / Keys / p12
| Docker Swarm Value | Helm Chart Value | Configurable? | Notes |
| --- | ------- | ---- | ---------- |
| APIM_SOLR_SSL_CERT | N/A | YES | The APIM_SOLR_SSL_CERT should be provided in /files directory as apim-solr.crt|
| APIM_TPS_SSL_CERT | N/A | YES | The APIM_TPS_SSL_CERT should be provided in /files directory as apim-solr.crt|
| DATALAKE_SSL_KEY | N/A | YES | The DATALAKE_SSL_KEY should be provided in /files directory as apim-datalake.p12|
| DATALAKE_SSL_KEY_PASS | secrets.datalakeKeyPass | YES | |
| DSSG_SSL_KEY | N/A | YES | The DSSG_SSL_KEY should be provided in /files directory as apim-dssg.p12|
| DSSG_SSL_KEY_PASS | secrets.dssgKeyPass | YES | |
| PSSG_SSL_KEY GATEWAY_PK | N/A | YES | The PSSG_SSL_KEY should be provided in /files directory as pssg-ssl.p12|
| PSSG_SSL_KEY_PASS GATEWAY_PK_PASS | secrets.pssgSslKeyPass | YES | | 
| APIM_SSL_KEY SSG_SSL_KEY | N/A | YES | The APIM_SSL_KEY/SSG_SSL_KEY should be provided in /files directory as apim-ssl.p12|
| SSG_SSL_KEY_PASS | secrets.apimSslKeyPass | YES | |
| AS_SSL_CERT | N/A | YES | The AS_SSL_CERT should be provided in /files directory as analytics.crt|
| AS_SSL_KEY | N/A | YES | The AS_SSL_KEY should be provided in /files directory as analytics.key|
| AS_SSL_KEY_PASS | secrets.analyticsKeyPass | YES | | 
| HTTPD_SSL_KEY | N/A | YES | The HTTPD_SSL_KEY should be provided in /files directory as dispatcher-ssl.p12|
| HTTPD_SSL_KEY_PASS | secrets.dispatcherSslKeyPass | YES | | 
| TPS_SSL_CERT | N/A | YES | The TPS_SSL_CERT should be provided in /files directory as tps.crt|
| TPS_SSL_KEY | N/A | YES | The TPS_SSL_KEY should be provided in /files directory as tps.key|
| TPS_SSL_KEY_PASS | secrets.tpsKeyPass	| YES | |
| POSTFIX_CERT CONFIG_MAIL_SMTP_CERT | N/A | YES | The POSTFIX_CERT/CONFIG_MAIL_SMTP_CERT should be provided in /files directory as smtp-internal.crt|
| POSTFIX_KEY | N/A | YES | The POSTFIX_KEY should be provided in /files directory as smtp-internal.key|
| POSTFIX_PEM | N/A | YES | The POSTFIX_PEM should be provided in /files directory as smtp-internal.pem|

## Database / OTK
| Docker Swarm Value | Helm Chart Value | Configurable? | Notes |
| --- | ------- | ---- | ---------- |
| DATABASE_TYPE | user.databaseType | YES |
| DATABASE_HOST RBAC_DATABASE_HOST SEARCH_DATABASE_HOST ENTERPRISE_DATABASE_HOST | user.databaseHost | YES|
| DATABASE_NAME SEARCH_DATABASE_NAME ENTERPRISE_DATABASE_NAME | {{ user.kubeNamespace }}_portal | YES | The parameter entered for user.kubeNamespace will be appended with _portal|
| DATABASE_USERNAME RBAC_DATABASE_USERNAME SEARCH_DATABASE_USERNAME ENTERPRISE_DATABASE_USERNAME POSTGRES_USER | user.databaseUsername | YES |
| DATABASE_PASSWORD RBAC_DATABASE_PASSWORD SEARCH_DATABASE_PASSWORD ENTERPRISE_DATABASE_PASSWORD POSTGRES_PASSWORD POSTGRES_REPLICATION_PASSWORD | user.databasePassword | YES |
| DATABASE_PORT RBAC_DATABASE_PORT SEARCH_DATABASE_PORT ENTERPRISE_DATABASE_PORT | N/A | NO | Database Port will be automatically set based on the database used (mysql or postgresql)|
| OTK_DATABASE_NAME | {{ user.kubeNamespace }}_otk_db | YES | The parameter entered for user.kubeNamespace will be appended with _otk_db|
| RBAC_DATABASE_NAME | {{ user.kubeNamespace }}_rbac | YES | The parameter entered for user.kubeNamespace will be appended with _rbac|
| DATABASE_NAME (for tenant provisioning) | {{ user.kubeNamespace }}_tenant_provisioning | YES | The parameter entered for user.kubeNamespace will be appended with _tenant_provisioning|

## Analytics / SSO
| Docker Swarm Value | Helm Chart Value | Configurable? |
| --- | ------- | ---- | 	
| ANALYTICS_ENABLED | user.analyticsEnabled | YES |
| CASSO_DEBUG_ENABLED | user.ssoDebug | YES |

## Minio  	
| Docker Swarm Value | Helm Chart Value | Configurable? | 
| --- | ------- | ---- | 	
| MINIO_URL | minio.config.minioUrl | YES | 
| MINIO_ACCESS_KEY | minio.config.minioAccessKey | YES |
| MINIO_SECRET_KEY | minio.config.minioSecretKey | YES |

## RabbitMQ
| Docker Swarm Value | Helm Chart Value | Configurable? | 
| --- | ------- | ---- |
| RABBITMQ_USER | rabbitmq.config.username | YES |
| RABBITMQ_PASSWORD | rabbitmq.config.password | YES |
| RABBITMQ_PORT | rabbitmq.config.port | YES |
| RABBITMQ_HOST | rabbitmq.config.host | YES |
| RABBITMQ_DEFAULT_USER | rabbitmq.config.rmq_default_user | YES | 
| RABBITMQ_DEFAULT_PASS | rabbitmq.config.rmq_default_password | YES |
| COOKIE | rabbitmq.config.cookie | YES |
| RABBITMQ_ERLANG_COOKIE | rabbitmq.config.rmq_erlang_cookie | YES |
  	 
## Mail Config / SMTP / Postfix 	  	  	  	
| Docker Swarm Value | Helm Chart Value | Configurable? | 
| --- | ------- | ---- | 
| CONFIG_MAIL_SMTP_HOST POSTFIX_CONFIG_HOSTNAME | user.smtpHost | YES |
| CONFIG_MAIL_SMTP_PORT | user.smtpPort | YES |
| CONFIG_MAIL_SMTP_PASSWORD POSTFIX_USER_PASSWORD | user.smtpPassword | YES |
| CONFIG_MAIL_SMTP_USERNAME POSTFIX_USER | user.smtpUsername | YES |
| CONFIG_MAIL_SMTP_REQUIRE_SSL | user.smtpRequireSSL | YES |
| CONFIG_ENROLL_NOTIFICATION_EMAIL | user.enrollNotificationEmail | YES |
| HOSTNAME_WHITELIST | user.hostnameWhitelist | YES |   	  	  	  	
  	  	  		
  	
	
		
  	  	
  	
  	  	


 	
		
	


	
	

		
	

	
	
	

  	
	
		  	
 	  	
   	
  	 	
  	
	

  	
  	  		
  		
  		
  	  	   	
  		
  		
  	