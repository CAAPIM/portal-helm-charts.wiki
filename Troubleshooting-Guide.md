This section lists issues encountered during installation and deployment.

# Application Problems

These are observable problems that may result **specifically from deployment configurations or infrastructure availability**. Feature guides and application workflows can be found at [Broadcom TechDocs](https://techdocs.broadcom.com).
 
## Portal home page does not load
**Symptoms:**
Portal home page does not load after installation.

**Solution:**
* Verify that all containers are healthy:
  * This can generally be done through the Kubernetes/OpenShift console or via command-line`kubectl/oc get pods`.
* If the browser throws a hostname resolution error, then check [DNS or hosts file configurations](https://github.com/CAAPIM/portal-helm-charts/wiki/DNS-Configuration).

## Emails are not received
**Symptoms:**
Notification emails are not sent.

**Solution:**
* If you are attempting to connect via port 25, contact your IT department or cloud vendor support to verify that port 25 is open.
* Verify connection:
  * Ensure that the SMTP server is resolvable from your Kubernetes/OpenShift cluster.
  * Verify credentials with your SMTP server administrator.
* If you are using SSL, verify your `files/smtp-external.crt` is in [PEM format](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail).
* Email settings can also be reconfigured post-deployment from the Portal UI.