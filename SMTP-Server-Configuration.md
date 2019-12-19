A mail server is required for sending notification emails from API Portal. A mail server is available in the deployment, but you can use an external, corporate mail server.

This section describes how to configure SMTP mail server at portal level and at tenant level.

# Configure SMTP at Portal Level

The following keys in `values.yaml` correspond to the mail server settings:
* **user.smtpCert**: Location of certificate for connecting to SMTP server over SSL.
  * If you are not using SMTP over SSL, set this to `notinstalled`
* **user.smtpHost**: SMTP hostname or IP address. When using a FQDN, ensure this is resolvable by your DNS server. 
* **user.smtpPort**: SMTP server port. 
* **user.smtpUsername**: User name to connect to SMTP server.
* **user.smtpPassword**: Password to authenticate with SMTP server.
* **user.smtpRequireSSL**: Enforce SSL

## External SMTP server
The following examples show how to configure the API Portal to use an external mail server.

Example with SSL disabled:

| Key | Value |
| --- | ----- |
| `user.smtpCert` | `notinstalled` |
| `user.smtpHost` | `mail.yourmailhost.com` |
| `user.smtpPassword` | `mailpassword` |
| `user.smtpPort` | `25` |
| `user.smtpRequireSSL` | `false` |
| `user.smtpUsername` | `qa_mail` |

Example with SSL enabled:

| Key | Value |
| --- | ----- |
| `user.smtpCert` | `files/smtp-external.crt` |
| `user.smtpHost` | `mail.yourmailhost.com` |
| `user.smtpPassword` | `mailpassword` |
| `user.smtpPort` | `587` |
| `user.smtpRequireSSL` | `true` |
| `user.smtpUsername` | `qa_mail` |

## Internal SMTP server
An optional SMTP server can be deployed adjacent to the API Portal.
This is a Postfix email server that requires port 25 to be open. Port 25 is generally closed by public cloud provider such as Google Compute Platform. If you are deployed to the public cloud, we advise you to use your public cloud provider's email service.

Use the values.yaml settings below to deploy the internal SMTP server.

| Key | Value |
| --- | ----- |
| `user.setupInternalSMTP` | `true` |
| `user.smtpHost` | `smtp` |
| `user.smtpPassword` | `supersecret` |
| `user.smtpPort` | `25` |
| `user.smtpRequireSSL` | `true` |
| `user.smtpUsername` | `superuser` |

# Configure SMTP at Tenant Level  

https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/configure-and-use-external-mail-server.html (section - Configure SMTP at Tenant Level)