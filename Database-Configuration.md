# External Database
All persistent data for the API Portal is stored in a database. This topic contains information for setting up an external database for your production environment.

API Portal supports MySQL external databases. To use your corporate MySQL 5.5 or MySQL 5.7 database, update the following `values.yaml` settings with the appropriate values for your external database.

| Key | Description |
| --- | ----------- |
| `user.databaseHost` | Database instance hostname or IP address. When using a FQDN, ensure this is resolvable by your DNS server. |
| `user.databasePort` | Database instance port. |
| `user.databaseType` | Database engine type. |
| `user.databaseUsername` | User that the API Portal will use to connect to the database instance. |
| `user.databasePassword` | Password for the user provided in `user.databaseUsername` |

Example configuration:

| Key | Value |
| --- | ----------- |
| `user.databaseHost` | `database.mycompany.com` |
| `user.databasePort` | `3306` |
| `user.databaseType` | | `mysql` |
| `user.databaseUsername` | `portal` |
| `user.databasePassword` | `password` |
