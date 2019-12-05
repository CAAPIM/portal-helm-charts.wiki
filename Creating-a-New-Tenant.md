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