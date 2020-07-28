## Objectives 
Follow these steps to migrate your existing Docker Swarm configurations to Kubernetes.

> **Disclaimer:** This procedure was tested to migrate configurations from a Portal 4.3.2 Docker Swarm environment to a Portal 4.4 Kubernetes environment.

## Prerequisites
In addition to fulfilling all [Portal on Kubernetes Prerequisites](https://github.com/CAAPIM/portal-helm-charts/wiki/Prerequisites), you also need to have an existing Docker Swarm environment with:
* An existing external database
* An existing 4.3.2 Portal stack running on Docker Swarm
* An existing external Jarvis analytics server
* An existing Gateway license
* This migration assumes you're keeping the original domain from your Docker Swarm deployment (your Kubernetes environment can honor the same hostnames in routes/DNS)

## Migrate Instructions
These instructions require you to configure **values.yaml** and add files to `/files`.
1. In **values.yaml**, enable the existing legacy host names and legacy database names that you have been using in Docker Swarm:

   ```
   legacyHostnames: true
   legacyDatabaseNames: true
   ```

2. Change the domain from the default _example.com_ to your domain:
   ```
   user.Domain: <insert domain>
   ```
3. Set demo database to **false** and modify the database values based on your previous Docker Swarm database:
   ```
   setupDemoDatabase: false
   databaseType: <Docker Swarm db type>
   databaseHost: <Docker Swarm db host>
   databaseUsername: <Docker Swarm db username>
   databasePassword: <Docker Swarm db password>`
   ```
4. Import the certificates from your Docker Swarm environment to `/files`.
5. In **values.yaml**, configure the certificate passwords under secrets:
   ```
   secrets:  
      apimSslKeyPass: <password for apim-ssl.p12>  
      datalakeKeyPass: <password for apim-datalake.p12>  
      dispatcherSslKeyPass: <password for dispatcher-ssl.p12>  
      dssgKeyPass: <password for apim-dssg.p12>  
      pssgSslKeyPass: <password for pssg-ssl.p12>  
      tpsKeyPass: <password for tps.key>
   ```
6. Convert the rest of your Docker Swarm parameters into **values.yaml** using [this mapping](https://github.com/CAAPIM/portal-helm-charts/wiki/migration-mapping) as reference.

7. Since 4.5, the PAPI URL's port has changed from 9443 to 443. If upgrading from 4.4 or earlier to 4.5+, this will be a breaking change to all PAPI endpoints. Also these PAPI URL values in the database need to be manually updated accordingly.
DATABASE: portal, TABLE / COLUMN:
* API / AUTHENTICATION_PARAMETERS
  * Update "TokenEndpoint":"https://<papi_domain>:9443/auth/oauth/v2/token" to "TokenEndpoint":"https://<papi_domain>:443/auth/oauth/v2/token" for **every TENANT_ID**
* TENANT_INFO / API_EXPLORER_WHITELIST_ALLOWED_HOST
  * Update "https://<papi_domain>:9443" to "https://<papi_domain>:443" for **every TENANT_ID**