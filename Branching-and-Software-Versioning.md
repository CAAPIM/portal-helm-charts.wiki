# Branching
Branches will be maintained for currently 

| Branch name | Description |
| --- | --- |
| master | Trunk (latest current release) |
| release-# | Version |


## Releases
Git Releases will be tagged off master after branch `release-#` is merged and tested with `master`.

# Software Versioning
Software release versioning for Portal Helm Charts will follow the Portal Releases.

Subsequent patch releases will be designated by "-r#"

Examples:

| Helm Chart Version | API Portal Version | Description |
| --- | --- | --- |
| 4.4 | 4.4 | Initial release for 4.4 |
| 4.4-r2 | 4.4 | Second release for 4.4 (patch #1) |

