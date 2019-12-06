In this section, learn about configuring API Portal's Gateway license and generating self-signed certificates for installation on a Kubernetes cluster.

* [Set Up Portal Gateway License](#set-up-portal-gateway-license)
* [Generate Self-Signed Certificates](#generate-self-signed-certificates)
* [Replacing Certificates](#replacing-certificates)

## Set Up Portal Gateway License
To set up API Portal's Gateway license:
1. Navigate to `/files`.
2. Place your Gateway **license.gz** file in the directory. If you have a **license.xml** file, first extract the file by issuing the following command:
   ~~~~
   gzip < license.xml > License.gz
   ~~~~

## Generate Self-Signed Certificates
Use the **create_self_signed_certs.sh** script located in `/scripts` to generate all non-public facing self-signed certs in a specified location.

> Usage notes:
> The subdomain value provided should be identical to user.domain in the values.yaml file. This generates an SSL wildcard certificate in the form of *.<user.domain> for the Dispatcher container.

> For Mac clients: Ensure that you have the v3_ca extension defined in `/etc/ssl/openssl.cnf` for certificate generation:
   ```
   [ v3_ca ]
   basicConstraints = critical,CA:TRUE
   subjectKeyIdentifier = hash
        authorityKeyIdentifier = keyid:always,issuer:always
   ```

To run the script with parameters, the following options are supported:
* `-l`: Location of the Helm charts files directory
* `-s`: Subdomain of the Portal
* `-p`: Certificate password

The file extensions are as follows:

| File extension | Description |
| --- | --- |
| .crt | PEM-format SSL certificate |
| .key | PEM-format SSL private key |
| .p12 | PKCS12 encrypted certificate and private key bundle |

The following table indicates the file format of the certificates ingested by API Portal containers:

| Filename | Format | Container(s) | Public | Description |
| --- | --- | --- | --- | --- |
| analytics.crt | PEM | analytics-server | | server-side certificate |
| analytics.key | RSA key | analytics-server | | server-side key |
| apim-datalake.p12 | PKCS12 encrypted | apim/ingress, pssg | | for Datalake service |
| apim-dssg.p12 | PKCS12 encrypted | apim/ingress, pssg | | for DSSG service |
| apim-solr.crt | PEM | apim/ingress | |  for SOLR indexing API |
| apim-ssl.p12 | PKCS12 encrypted | apim/ingress | Yes | server-side certificate |
| apim-tps.crt | PEM | apim/ingress | |  for tenant provisioning API |
| dispatcher-ssl.p12 | PKCS12 encrypted | dispatcher | Yes |  API Portal subdomain SSL certificate |
| pssg-ssl.p12 | PKCS12 encrypted | apim/ingress, pssg | Yes |  server-side certificate |
| smtp-internal.crt | PEM | smtp | | server-side certificate |
| smtp-internal.key | PEM | smtp | | server-side key |
| smtp-internal.pem | PEM | smtp | | CA signing certificate |
| tps.crt | PEM | tenant-provisioner | |  server-side certificate |
| tps.key | RSA key | tenant-provisioner | |  server-side key |

Certificates with "-ssl" suffix are public facing and should be CA-signed for production systems.

## Replacing Certificates
To replace self-signed certificates with production certificates:
1. Ensure that you have prepared all the certificates needed for production. See Create and Sign Certificates for Production.
2. Overwrite the default certificate files.
(Optional) If the import password and PEM passphrase has changed, update `values.yaml`.
3. Re-deploy the application.

> **Next step:** [Configure Values File](https://github.com/CAAPIM/portal-helm-charts/wiki/Configure-Values-File)