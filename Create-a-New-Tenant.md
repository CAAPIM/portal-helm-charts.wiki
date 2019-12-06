This section describes how to create a API Portal tenant in a Kubernetes cluster through Google Kubernetes Engine (GKE) or OpenShift Enterprise/OpenShift Container Platform (OCP).

To create a tenant record:
* Create and Generate JSON Payload
* Post Payload to Tenant Creation API
* Route New Hostname
* Log In to New Tenant

## Create and Generate JSON Payload
Create and generate JSON payload for the Tenant Creation API call using the tenant parameters defined next. 

|Tenant Parameters|Standard|Notes|
|---|---|---|		
|adminEmail|*|The Admin email of the tenant|
|noReplyEmail|*|The tenant no-reply-email|
|portalName|*|Name of the portal. Lowercase letters (a-z) and numbers (0-9) only. 255 characters maximum.|
|subdomain| |The portal subdomain|
|tenantId|*|The Tenant ID you create. Lowercase letters (a-z) and numbers (0-9) only. 255 characters maximum.|
|auditLogLevel||One of the following values: TRACE, DEBUG, INFO, WARN, ERROR|
|multiclusterEnabled||Either true or false. Set to true for a tenant with an API Portal integrated with on-premise API proxy clusters. Set to false for a SaaS Portal.|
|performanceLogLevel||One of the following values: TRACE, DEBUG, INFO, WARN, ERROR|
|portalLogLevel||One of the following values: TRACE, DEBUG, INFO, WARN, ERROR|
|tenantType||One of the following values: SAAS, ON-PREM|
|termOfUse|*|Your tenant term of use. One of the following values: a string such as "EULA", or "null"| 

Save the file as **payload.json**. A sample payload is shown next:
```
{
   "adminEmail": "YOUR-ADMIN-EMAIL",
   "auditLogLevel": "TRACE",
   "multiclusterEnabled": true,
   "noReplyEmail":"noreply@YOUR-MAIL_DOMAIN",
   "performanceLogLevel": "ERROR",
   "portalLogLevel": "ERROR",
   "portalName": "YOUR-PORTAL-NAME",
   "subdomain": "YOUR-DOMAIN",
   "tenantId": "YOUR-TENANT-NAME",
   "tenantType": "ON-PREM",
   "termOfUse": "eula"
     }
```
## Post Payload to Tenant Creation API

To request tenant creation, run the following POST request using the API https://\<portal-ssg host\>:\<portal-ssg port\>/provision/tenants:
```
curl -X POST -k https://<portal-ssg host>:<portal-ssg port>/provision/tenants --cert apim-tps.crt --key apim-tps.key -H "Accept: application/json" -H "Content-Type: application/json" -d "@./payload.json"
```

> **Note For GKE:** Assuming that Portal has been deployed on GKE after generating certificates and for tenant creation, the default apim-tps.cert and apim-tps.key are used. These should be available in your `/files` directory.

> **Note For OCP:** Assuming that Portal has been deployed on OpenShift after generating certificates which was packaged to the preferred Artifactory and for tenant creation, the default **apim-tps.cert** and **apim-tps.key** are used. These should be available in your `/files` directory.

Sample output:

 {"uuid":"5f2b152e-4272-41d1-a6b3-cc07ce6eb8ce","tenantId":"tenant2","portalName":"myportal","auditLogLevel":"TRACE",
 "performanceLogLevel":"ERROR","portalLogLevel":"ERROR","adminEmail":"email@ca.ca","noReplyEmail":"email@ca.ca",
 "tenantType":"ON-PREM","termOfUse":"EUlA","subdomain":"example.com","cqAuthorHost":null,"portalAppTenantI18NUri":"/admin/dict.json",
 "portalAppLoginUri":"/admin/login","portalAppHomeUri":"/admin/app/home","portalAppNavigationPrimaryUri":"/admin/navigation",
 "portalAppExtUserDashboardUri":"/admin/app/dashboard","portalAppLogoutDefaultTargetUri":"/homeRedirect",
 "portalAppMobileCSSUri":"","portalAppDesktopCSSUri":"","cqAuthorAuthUri":null,"status":"ACTIVE","hybridState":1,
 "portalHost":"tenantdemo.example.com"}

## Route New Hostname
Route the new API Portal homepage hostname through ingress-controller and portal-ingress.

To route new hostname in GKE:
1. Expose the newly created tenant in ingress controller as follows:
   ```
    - host: tenant1.example.com
      http:
        paths:
        - backend:
            serviceName: dispatcher
            servicePort: portal-https
   ```  
2. Add the route to the new tenant in your /etc/hosts:
        
   ``` 
     portalIP tenant1.example.com
   ```

To route new hostname in OCP:

Create an OpenShift route to expose the newly created tenant to Dispatcher port 8443.
 
## Log In to New Tenant
Log in to Portal using the newly created tenant. Default username is **admin** and password is **7layer**.


# Step 1: Create a new tenant record

Pre-configure the tenant by constructing a JSON payload for the tenant creation API call. 
Tenant parameter definitions can be found at [Create the API Portal Tenant](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/create-the-api-portal-tenant.html) in Broadcom TechDocs.
    
   Tenant creation payload: 
   ```
        {
                        "adminEmail": "YOUR-ADMIN-EMAIL",
                        "auditLogLevel": "TRACE",
                        "multiclusterEnabled": true,
                        "noReplyEmail":"noreply@YOUR-MAIL_DOMAIN",
                        "performanceLogLevel": "ERROR",
                        "portalLogLevel": "ERROR",
                        "portalName": "YOUR-PORTAL-NAME",
                        "subdomain": "YOUR-DOMAIN",
                        "tenantId": "YOUR-TENANT-NAME",
                        "tenantType": "ON-PREM",
                        "termOfUse": "eula"
        }
   ```
   Save the file as "payload.json".

**Post the JSON payload to the tenant creation API**
 
  The portal should be deployed using ```apim-tps.cert``` and ```apim-tps.key``` in the ```files``` directory.
  These files can be generated using the ```create_self_signed_certs.sh```

   POST request to create tenant using API ```https://<ingress SSG host>:<ingress SSG port>/provision/tenants```
   
   Example:
   ```
    curl -X POST -k https://ca-apim-ssg.example.com:443/provision/tenants --cert apim-tps.crt --key apim-tps.key -H "Accept: application/json" -H "Content-Type: application/json" -d "@./payload.json"
   ```
   A successful tenant creation will produce a response similar to the following:
   ```
    {"uuid":"5f2b152e-4272-41d1-a6b3-cc07ce6eb8ce","tenantId":"tenant1","portalName":"myportal","auditLogLevel":"TRACE",
    "performanceLogLevel":"ERROR","portalLogLevel":"ERROR","adminEmail":"email@ca.ca","noReplyEmail":"email@ca.ca",
    "tenantType":"ON-PREM","termOfUse":"EUlA","subdomain":"example.com","cqAuthorHost":null,"portalAppTenantI18NUri":"/admin/dict.json",
    "portalAppLoginUri":"/admin/login","portalAppHomeUri":"/admin/app/home","portalAppNavigationPrimaryUri":"/admin/navigation",
    "portalAppExtUserDashboardUri":"/admin/app/dashboard","portalAppLogoutDefaultTargetUri":"/homeRedirect",
    "portalAppMobileCSSUri":"","portalAppDesktopCSSUri":"","cqAuthorAuthUri":null,"status":"ACTIVE","hybridState":1,
    "portalHost":"tenant1.example.com"}
   ```

# Step 2: Expose tenant hostname

## GKE
Route new API Portal homepage hostname through ingress-controller and portal-ingress in Kubernetes (example: tenant1.example.com)

Expose new created tenant in ingress controller
   ```
    - host: tenant1.example.com
      http:
        paths:
        - backend:
            serviceName: dispatcher
            servicePort: portal-https
   ```  
Add the route to tenant in your /etc/hosts
     
   ``` 
     portalIP tenant1.example.com
   ```

## OKD
Create an [OpenShift route object](https://docs.openshift.com/enterprise/3.0/architecture/core_concepts/routes.html) to the *dispatcher* service for the new tenant hostname ```https://<TENANT_ID>.<PORTAL_DOMAIN>```

# Step 3: Verify creation of new tenant

Log in to Portal using the newly created tenant. Default username is **admin** and password is **7layer**.
   
# Step 4: Enroll an API Gateway

Instructions can be found at [Enroll a CA API Gateway](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/enroll-a-ca-api-gateway.html) in Broadcom TechDocs