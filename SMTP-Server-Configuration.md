# External SMTP server

# Internal SMTP server
An optional SMTP server can be deployed adjacent to the API Portal.
This is a Postfix email server that requires port 25 to be open. This is generally closed by public cloud provider such as Google Compute Platform. If you are deployed to the public cloud, we advise you to use your public cloud provider's email service.

Use the values.yaml settings below to deploy the internal SMTP server.

| Key | Value |
| --- | ------- |
| `user.setupInternalSMTP` | `true` |
| `user.smtpHost` | `smtp` |
| `user.smtpPassword` | `supersecret` |
| `user.smtpPort` | `25` |
| `user.smtpRequireSSL` | `true` |
| `user.smtpUsername` | `superuser` |