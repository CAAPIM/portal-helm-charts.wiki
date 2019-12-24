This section contains information on how to prepare an Ingress controller for the purpose of deploying API Portal on Kubernetes. Skip this step if you already have your Ingress controller set up from an existing or previous deployment.

Choose from the following options:
* Use Nginx controller
* Use default GCE controller

## Use Nginx Controller
To prepare Portal Ingress using Nginx controller: 

1. Deploy an Nginx controller with SSL passthrough enabled:
   ```
   helm install --name nginx-ingress stable/nginx-ingress --set rbac.create=true --set controller.publishService.enabled=true --set controller.extraArgs.enable-ssl-passthrough=true --set tcp.9443="default/dispatcher:9443"
   ```
2. In **portal-helm-charts.yaml**, enable GKE Ingress and turn off OpenShift routes:
   ```
   # GKE Ingress
   ingress:
      enabled: true

   # Default for OpenShift. If deploying on GKE. Set route to false and ingress to true
   # Openshift Route
   route:
      enabled: false
   ```

3. Configure Helm Chart to use Nginx controller:
   * Go to **templates/ingress.yml**.
   * Add the following under annotations:
      ```
      annotations:
         kubernetes.io/ingress.class: nginx
      ```
4. (Optional) if the domain is not public, you will need to add route in `/etc/hosts` file.

## Use GCE Controller
To prepare Ingress using default GCE controller:
1. Enable GKE Ingress and turn off OS3 routes in `portal-helm-charts/values.yaml`:
   ```
   # GKE Ingress
   ingress: 
      enabled: true

   # Default for OpenShift. If deploying on GKE. Set route to false and ingress to true
   # Openshift Route
   route:  
      enabled: false
   ```
2. Add an additional annotation in the `portal-helm-charts/templates/dispatcher-service.yml`.
   ```
   annotations:
	service.alpha.kubernetes.io/app-protocols: '{"portal-https":"HTTPS"}'
   ```

3. Configure the **templates/dispatcher-deployment.yml** by changing readiness and liveness probe from executing a healthcheck inside the container:
   ```
   readinessProbe:
      httpGet:
         path: /nginx_status
	 port: 8443
	 scheme: HTTPS
      initialDelaySeconds: 60
      timeoutSeconds: 5
      periodSeconds: 15
      successThreshold: 1
   livenessProbe:
      httpGet:
         path: /nginx_status
         port: 8443
         scheme: HTTPS
      initialDelaySeconds: 300
      timeoutSeconds: 5
      periodSeconds: 15
      successThreshold: 1
   ports:
      - name: dispatcher
      containerPort: 8443
   ```
4. (Optional) if the domain is not public, you will need to add route in `/etc/hosts` file.


			