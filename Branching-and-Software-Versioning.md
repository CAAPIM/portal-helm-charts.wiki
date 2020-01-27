# Branching
Broadcom API Management will commit to maintaining branches for the latest release. Previous release versions may remain in existence but they will only serve as references.

Branch naming guide:

| Branch name | Description |
| --- | --- |
| `master` | Equivalent to latest official release |
| `release-a.b` | Helm Charts corresponding to API Portal version `a.b` |

## Releases
Git Releases will be tagged off master after branch `release-#` is merged and tested with `master`.

# Software Versioning
Software release versioning for Portal Helm Charts will follow the Portal Releases.

Subsequent patch releases will be designated by `-r#`

Examples:

| Helm Chart Version | API Portal Version | Description |
| --- | --- | --- |
| `4.4` | `4.4` | Initial release for 4.4 |
| `4.4-r2` | `4.4` | Second release for 4.4 (patch #1) |
