A mail server is required for sending notification emails from API Portal. A mail server is available in the deployment, but you can use an external, corporate mail server.

This section describes how to configure SMTP mail server at Portal level and at tenant level.
* [Configure SMTP at Portal Level](#configure-smtp-at-portal-level)
  * [External SMTP Server](#external-smtp-server)
  * [Internal SMTP Server](#internal-smtp-server)
* [Configure SMTP at Tenant Level](#configure-smtp-at-tenant-level)
  * [SMTP Configuration](#smtp-configuration)
  * [Connection Details](#connection-details)
  * [Email Options](#email-options)

## Configure SMTP at Portal Level

The following keys in **values.yaml** correspond to the mail server settings:
* **user.smtpCert**: Location of certificate (in PEM format) for connecting to SMTP server over SSL.
  * This is generally retrievable using openssl (e.g. `openssl s_client -connect mail.yourmailhost.com:25`)
  * If you are not using SMTP over SSL, set this to `notinstalled`.
* **user.smtpHost**: SMTP hostname or IP address. When using a FQDN, ensure this is resolvable by your DNS server. 
* **user.smtpPort**: SMTP server port. 
* **user.smtpUsername**: User name to connect to SMTP server.
* **user.smtpPassword**: Password to authenticate with SMTP server.
* **user.smtpRequireSSL**: Enforce SSL.

### External SMTP Server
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

### Internal SMTP server
An optional SMTP server can be deployed adjacent to the API Portal.
This is a Postfix email server that requires port 25 to be open. Port 25 is generally closed by public cloud provider such as Google Compute Platform. If you are deployed to the public cloud, we advise you to use your public cloud provider's email service.

Use the **values.yaml** settings below to deploy the internal SMTP server.

| Key | Value |
| --- | ----- |
| `user.setupInternalSMTP` | `true` |
| `user.smtpHost` | `smtp` |
| `user.smtpPassword` | `supersecret` |
| `user.smtpPort` | `25` |
| `user.smtpRequireSSL` | `true` |
| `user.smtpUsername` | `superuser` |

## Configure SMTP at Tenant Level  

**IMPORTANT!** Ensure that the tenant uses only the following SMTP authentication mechanisms, as supported by API Portal:
* PLAIN
* LOGIN
* CRAM-MD5
* DIGEST-MD5

To configure SMTP at the tenant level:
1. Log in as administrator.
2. Select **Settings, Email Settings**.
3. Configure the following options.

### SMTP Configuration
|Option|Action|Notes|
|--|--|--|
|**Custom SMTP Service**|Select **Enabled**.|Disabled option is used for the default mail server that is configured during deployment.|
|**Protocol**|Select from **SMTP**, **SMTPS**, or **SMTP TLS**.||


If SMTPS or SMTP TLS is selected:

|Option|Action|Notes|
|--|--|--|
|**SSL Authentication Type**|Select **Server Authentication** or **Mutual Authentication**. |Select Server Authentication if you want API Portal to send the client a trusted certificate to authenticate itself. Select Mutual Authentication if you want the client and API Portal to mutually authenticate each other using their corresponding trusted certificates.|
|**Server Certificate**|Click **Choose File** and upload a trusted certificate in X.509 format that is required for a secure connection with the SMTP server.||
|(For Mutual Authentication only) **Client Certificate**|Click **Create CSR** and fill in these values, then hit **Create**:||
||**Common Name**|Specifies a distinguished name that is associated with your CSR. Recommendation: The Common Name is typically composed of Host + Domain Name.|
||**Alias Name**|Specifies a common identifier name that is associated with the CSR. Ensure that you add a unique alias name every time you upload a new certificate.|
||**Organization/Department/City/State/Country**|Specifies the details relevant to your organization.|
||**Key Size**|Select the key length (in bits) for the RSA Key pair. The signature algorithm that is used to generate the key pair is SHA256withRSA.|
||Choose an **Alias Name** from the dropdown and upload a trusted certificate.||
---
**NOTES regarding certificates:**
* The maximum file size of the certificate must be 50 KB.
* Ensure that the format of the certificate and file type is valid. If you upload an invalid certificate, selecting **Save** does not save the file. 
* If you have already uploaded a certificate to authenticate your client, then the newly uploaded valid certificate replaces the old one after you select **Save**. This change cannot be reversed.
* Replacing a previously uploaded certificate may disrupt your existing SMTP connection. In such a case, API Portal displays a warning message. Ensure that you check the corresponding CSR, the connection details, and so on, to establish a successful SMTP connection.
* If you have already uploaded a client certificate, you cannot delete it. You need upload a new one.
* Do not upload an expired certificate.
* CSR is not available for download later.
* If you have previously configured a connection, API Portal continues to connect to that connection. 
* If you do not have a previously successful connection, the connection to the SMTP server shows as inactive.
* To delete the saved certificate, select **Clear File**, and then save the changes. This is applicable only for server certificates.
---
   
### Connection Details 

Define the connection details for an SMTP server.

| Options| Description|
|--|--|
|**SMTP Host**| Specifies the Host Name of the SMTP Server.
|**SMTP Port**| Specifies the port of the SMTP server through which the communication happens.
|(Optional) **Username**| Specify the user name if the SMTP server is enabled for authentication. 
|(Optional) **Password**| Specify password that is associated with the user name.

### Email Options

Define the emails options. Note that the domain associated with the Sender's Address and Bounce Email must be a trusted domain on the SMTP host.

|Options| Description|
|--|--|
|(Optional) **Sender's Name**| Specifies the name of the sender.|
|**Sender's Address**| Specifies the from email address.|
|**Verification Email**| Specifies the email to test if the connection is successful.|
|(Optional) **Bounce Email**| Bounced email notifications are sent to the specified email address.|

Select **Save** to save your configurations. 

Verify that configuration is successful, as follows:
* After saving, API Portal tests the connection to the SMTP server. 
* If the connection is successful:
  * A success message stating "Connection is active" is displayed. 
  * A test email is sent to your specified verification email address.
* If the connection is unsuccessful:
  * API Portal allows you to save the configuration but there is no connection to the SMTP server. 
  * A warning message stating "Connection is inactive" is displayed.

**Note:** API Portal's connection to the SMTP server is validated each time an email is sent. If the email is received successfully, it means the connection is successful and accordingly the connection status will display on the Email Settings page. Similarly, even if the connection had been up and running but a delivery error occurred, the connection is now found inactive. This status is updated on the Email Settings page.