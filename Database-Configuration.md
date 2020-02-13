All persistent data for the API Portal is stored in an external database. This topic contains information for setting up an external database for your production environment.

API Portal supports MySQL external databases. To use your corporate MySQL 5.5 or MySQL 5.7 database, update the following settings with the appropriate values for your external database.

| Key | Description |
| --- | ----------- |
| `user.setupDemoDatabase` | Deploy a container database without persistence |
| `user.databaseHost` | Database instance hostname or IP address. When using a FQDN, ensure this is resolvable by your DNS server. |
| `user.databasePort` | Database instance port. |
| `user.databaseType` | Database engine type. |
| `user.databaseUsername` | User that the API Portal will use to connect to the database instance. |
| `user.databasePassword` | Password for the user provided in `user.databaseUsername` |

Example configuration:

| Key | Value |
| --- | ----------- |
| `user.setupDemoDatabase` | `false` |
| `user.databaseHost` | `database.mycompany.com` |
| `user.databasePort` | `3306` |
| `user.databaseType` | `mysql` |
| `user.databaseUsername` | `portal` |
| `user.databasePassword` | `password` |

> Note: The demo database part of the portal-helm-charts repository is not volume backed and is best used for quickly testing changes. The "official" MySQL Helm chart provides more configrability and persistence: https://github.com/helm/charts/tree/master/stable/mysql