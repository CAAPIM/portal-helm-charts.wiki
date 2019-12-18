## Objectives 
Follow these steps to migrate your existing Docker Swarm configurations to Kubernetes.

> **Disclaimer:** This procedure was tested to migrate configurations from a Portal 4.3.2 Docker Swarm environment to a Portal 4.4 Kubernetes environment.

## Prerequisites
In addition to fulfilling all [Portal on Kubernetes Prerequisites](https://github.com/CAAPIM/portal-helm-charts/wiki/Prerequisites), you also need to have an existing Docker Swarm environment with:
* An existing external database
* An existing 4.3.2 Portal stack running on Docker Swarm
* An existing external Jarvis analytics server
* An existing Gateway license

## Translate portal.conf to values.yaml
Portal Helm charts use **values.yaml**, which is comparable to **portal.conf** in Docker Swarm. Follow [this mapping](https://github.com/CAAPIM/portal-helm-charts/wiki/migration-mapping) to translate your Docker Swarm parameters into values.yaml.

## Migrate
These instructions require you to configure **values.yaml** and add files to `/files`.
1. Portal Helm charts use **values.yaml**, which is comparable to **portal.conf** in Docker Swarm. Follow [this mapping](https://github.com/CAAPIM/portal-helm-charts/wiki/migration-mapping) to translate your Docker Swarm parameters into values.yaml.
2. In addition, in **values.yaml**, enable the existing legacy host names and legacy database names that you have been using in Docker Swarm:

   ```
   legacyHostnames: true
   legacyDatabaseNames: true
   ```

3. Change the domain from the default _example.com_ to your domain:
   ```
   user.Domain: <insert domain>
   ```
4. Set demo database to **false** and modify the database values based on your previous Docker Swarm database:
   ```
   setupDemoDatabase: false
   databaseType: <Docker Swarm db type>
   databaseHost: <Docker Swarm db host>
   databaseUsername: <Docker Swarm db username>
   databasePassword: <Docker Swarm db password>`
   ```
5. Import the certificates from your Docker Swarm environment to `/files`.
6. In **values.yaml**, configure the certificate passwords under secrets:
   ```
   secrets:  
      apimSslKeyPass: <password for apim-ssl.p12>  
      datalakeKeyPass: <password for apim-datalake.p12>  
      dispatcherSslKeyPass: <password for dispatcher-ssl.p12>  
      dssgKeyPass: <password for apim-dssg.p12>  
      pssgSslKeyPass: <password for pssg-ssl.p12>  
      tpsKeyPass: <password for tps.key>
   ```