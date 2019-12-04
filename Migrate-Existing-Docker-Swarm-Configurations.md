Follow these steps to migrate your existing Docker Swarm configurations into values.yaml. If you do not have existing Docker Swarm configurations, go back to [Configure Values File](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/configure-values-file.html).

**Note:** Disclaimer: This procedure was tested to migrate configurations from a Portal 4.3.2 Docker Swarm environment to a Portal 4.4 Kubernetes environment.

## Configuration Migration Prerequisites
In order to perform the migration, you'll need to fulfill all [Helm Chart Deployment Prerequisites](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/helm-chart-deployment-prerequisites.html) as well as have an existing Docker Swarm environment with:
* An existing external database
* An existing 4.3.2 Portal stack running on Docker Swarm
* An existing external Jarvis analytics server
* An existing Gateway License

## Configuration Migration Mapping
Follow [this mapping](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/install-portal-on-kubernetes/configure-values-file/configurations-mapping.html) to translate your Docker Swarm parameters into values.yaml.

## Configuration Migration Instructions
These instructions require you to configure values.yaml, add files to /files, and migrate your Jarvis analytics data to Druid.
1. In values.yaml, enable the existing legacy host names and legacy database names that you have been using in Docker Swarm:
`legacyHostnames: true
legacyDatabaseNames: true`
2. Change the domain from the default example.com to your domain:
`user.Domain: <insert domain>`
3. Set demo database to false and modify the database values based on your previous Docker Swarm database:
`setupDemoDatabase: false
databaseType: <Docker Swarm db type>
databaseHost: <Docker Swarm db host>
databaseUsername: <Docker Swarm db username>
databasePassword: <Docker Swarm db password>`
4. Import the certificates from your Docker Swarm environment to /files.
5. In values.yaml, configure the certificate passwords under secrets:
        `secrets:  
            apimSslKeyPass: <password for apim-ssl.p12>  
            datalakeKeyPass: <password for apim-datalake.p12>  
            dispatcherSslKeyPass: <password for dispatcher-ssl.p12>  
            dssgKeyPass: <password for apim-dssg.p12>  
            pssgSslKeyPass: <password for pssg-ssl.p12>  
            tpsKeyPass: <password for tps.key>`
6. Migrate data from your existing internal or external Jarvis configurations to Druid datastore to use the new Analytics functionality. See Migrate Jarvis Data[Migrate Jarvis Data](http://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/migrate-jarvis-data.html) for more information.