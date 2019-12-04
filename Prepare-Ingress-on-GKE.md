This section contains information on how to prepare an Ingress controller for the purpose of deploying API Portal on Google Kubernetes Engine (GKE). Skip this step if you already have your Ingress constroller set up from an existing or previous deployment.

Choose from the following options:
* Use Nginx controller
* Use default GCE controller

# Use Nginx Controller
To prepare Portal Ingress using Nginx controller: 
1 Deploy an Nginx controller with SSL passthrough enabled:
~~~~
helm install --name nginx-ingress stable/nginx-ingress --set rbac.create=true --set controller.publishService.enabled=true --set controller.extraArgs.enable-ssl-passthrough=true --set tcp.9443="default/dispatcher:9443"
~~~~
2 In `k8s-helm-portal/values.yaml`, enable GKE Ingress and turn off OpenShift routes:
~~~~
# GKE Ingress
ingress:
  enabled: true

# Default for OpenShift. If deploying on GKE. Set route to false and ingress to true
# Openshift Route
route:
  enabled: false
~~~~

3 Configure Helm Chart to use Nginx controller:
** Go to `k8s-helm-portal/templates/ingress.yaml`
** Add the following under annotations:
~~~~
annotations:
    kubernetes.io/ingress.class: nginx
~~~~
4. (Optional) if the domain is not public, you will need to add route in `/etc/hosts` file.
# Use GCE Controller
To prepare Ingress using default GCE controller:
1. Enable GKE Ingress and turn off OS3 routes in `k8s-helm-portal/values.yml`:
~~~~# GKE Ingress
ingress:  enabled: true

# Default for OpenShift. If deploying on GKE. Set route to false and ingress to true
# Openshift Route
route:  enabled: false
~~~~
2. Add an additional annotation in the `k8s-helm-portal/templates/dispatcher-service.yml`.
~~~~
annotations:    service.alpha.kubernetes.io/app-protocols: '{"{{ .Values.dispatcher.service.portName }}":"HTTPS"}'
Configure the k8s-helm-portal/templates/dispatcher-deployment.yml change the readiness & liveliness probe from executing a healthcheck inside the container to an httpGet & expose container port
readinessProbe:  httpGet:    path: /nginx_status    port: 8443    scheme: HTTPS  initialDelaySeconds: 60  timeoutSeconds: 5  periodSeconds: 15  successThreshold: 1livenessProbe:  httpGet:    path: /nginx_status    port: 8443    scheme: HTTPS  initialDelaySeconds: 300  timeoutSeconds: 5  periodSeconds: 15  successThreshold: 1ports:  - name: dispatcher    containerPort: 8443
~~~~
3. (Optional) if the domain is not public, you will need to add route in `/etc/hosts` file.

1. Nginx controller
	1. Deploy an Nginx controller with ssl passthrough enabled:
		```
		helm install --name nginx-ingress stable/nginx-ingress --set rbac.create=true --set controller.publishService.enabled=true --set controller.extraArgs.enable-ssl-passthrough=true --set tcp.9443="default/dispatcher:9443"
		```
	2. Enable GKE Ingress and turn off/disable openshift routes in k8s-helm-portal/values.yml
		```
		# GKE Ingress
		ingress:
			enabled: true

		route:
		  enabled: false
		```
	3. Configure Helm Charts to use Nginx ingress controller
		1. Go to k8s-helm-portal/templates/ingress.yaml 
		2. add the following under annotations:
			```
			annotations:
				kubernetes.io/ingress.class: nginx
			```
	

### 2. Default GCE controller
	1. Enable GKE Ingress and turn off openshift routes in k8s-helm-portal/values.yml
		```
		# GKE Ingress
		ingress:
		  enabled: true

		# Default for OpenShift. If deploying on GKE. Set route to false and ingress to true
		# Openshift Route
		route:
		  enabled: false
		```
	2. Configure the k8s-helm-portal/templates/dispatcher-service.yml
		1. add an additional annotation
			```
			annotations:
			    service.alpha.kubernetes.io/app-protocols: '{"{{ .Values.dispatcher.service.portName }}":"HTTPS"}'
			```
	3. Configure the k8s-helm-portal/templates/dispatcher-deployment.yml

		1. change the readiness & liveliness probe from executing a healthcheck inside the container to an httpGet & expose container port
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