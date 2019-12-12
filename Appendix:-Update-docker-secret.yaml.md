As part of the prerequisites, update **templates/docker-secret.yaml** with login credentials to apim-portal.packages.ca.com.

Run these commands from the top-level directory of this repository.

Linux:
```
export AUTH_STRING=$(echo -n "<USERNAME>:<PASSWORD>" | base64)
export DOCKERCONFIGJSON=$(echo -n "{\"auths\":{\"apim-portal.packages.ca.com\":{\"auth\":\"$AUTH_STRING\"}}}" | base64 -w 0)
echo "  .dockerconfigjson: $DOCKERCONFIGJSON" >> templates/docker-secret.yaml
```

Mac:
```
export AUTH_STRING=$(echo -n "<USERNAME>:<PASSWORD>" | base64)
export DOCKERCONFIGJSON=$(echo -n "{\"auths\":{\"apim-portal.packages.ca.com\":{\"auth\":\"$AUTH_STRING\"}}}" | base64)
echo "  .dockerconfigjson: $DOCKERCONFIGJSON" >> templates/docker-secret.yaml
```

After update, the **docker-secret.yaml** file should look like the following:
~~~~
apiVersion: v1
kind: Secret
metadata:
  name: bintray
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <Long base64 string with credentials>
~~~~