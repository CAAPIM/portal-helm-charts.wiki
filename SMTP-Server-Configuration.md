# External SMTP server

# Internal SMTP server
An optional SMTP server can be deployed adjacent to the API Portal.
This is a Postfix email server that requires port 25 to be open. This is generally closed by public cloud provider such as Google Compute Platform. If you are deployed to the public cloud, we advise you to use your public cloud provider's email service.
To deploy the internal SMTP server, set the values.yaml:

| Key | Description | Default |
| --- | ----------- | ------- |
| `user.setupInternalSMTP` | True to use provided SMTP container, false to use external SMTP (requires subsequent SMTP credentials (smtpHost & smtpPassword) to external smtp | `true` |
| `user.smtpHost` | SMTP host | `smtp` |
| `user.smtpPassword` | SMTP password | `supersecret` |
| `user.smtpPort` | SMTP port | `25` |
| `user.smtpRequireSSL` | True if SMTP require SSL, otherwise false | `true` |
| `user.smtpUsername` | SMTP user | `superuser` |