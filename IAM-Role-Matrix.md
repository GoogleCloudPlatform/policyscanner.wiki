In order to run the Policy Scanner, these roles must granted:

| Function | Role Name | Level | Member Type | Required | Local/Cloud |
|----------|-----------|-------|-------------|----------|-------------|
| Write output | Storage Object Creator | Project | User OR Group | Y | Local |
| Write output | Storage Object Creator (default: Editor) | Project | Service Account | Y | Cloud |
| Read projects/IAM | Browser | Org | Service Account | Y | Both |
| Write IAM | Owner | Org | Service Account | Y | Both |