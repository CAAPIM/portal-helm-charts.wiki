The demo database part of the portal-helm-charts repository is not volume backed and is best used for quickly testing changes. The "official" MySQL Helm chart provides more configurability and persistence: https://github.com/helm/charts/tree/master/stable/mysql

Ensure that the image tag is configured to a 5.7.x variant. The Kubernetes local DNS name and root password can be retrieved from the console output from a successful Helm install. These can be used for the `user.databaseHost`, `user.databaseUsername`, and `user.databasePassword` values for the portal-helm-charts.

Example output:
```
NAME:   jumpy-buffalo                                                                                                                                                                                                                                                          
LAST DEPLOYED: Thu Feb 13 10:19:27 2020                                                                                                                                                                                                                                        
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/ConfigMap
NAME                      DATA  AGE
jumpy-buffalo-mysql-test  1     0s

==> v1/Deployment
NAME                 READY  UP-TO-DATE  AVAILABLE  AGE
jumpy-buffalo-mysql  0/1    1           0          0s

==> v1/PersistentVolumeClaim
NAME                 STATUS   VOLUME    CAPACITY  ACCESS MODES  STORAGECLASS  AGE
jumpy-buffalo-mysql  Pending  standard  0s

==> v1/Pod(related)
NAME                                  READY  STATUS   RESTARTS  AGE
jumpy-buffalo-mysql-6bb6697f46-pxksm  0/1    Pending  0         0s

==> v1/Secret
NAME                 TYPE    DATA  AGE
jumpy-buffalo-mysql  Opaque  2     0s

==> v1/Service
NAME                 TYPE       CLUSTER-IP  EXTERNAL-IP  PORT(S)   AGE
jumpy-buffalo-mysql  ClusterIP  10.0.1.189  <none>       3306/TCP  0s


NOTES:
MySQL can be accessed via port 3306 on the following DNS name from within your cluster:
jumpy-buffalo-mysql.default.svc.cluster.local

To get your root password run:

    MYSQL_ROOT_PASSWORD=$(kubectl get secret --namespace default jumpy-buffalo-mysql -o jsonpath="{.data.mysql-root-password}" | base64 --decode; echo)

To connect to your database:

1. Run an Ubuntu pod that you can use as a client:

    kubectl run -i --tty ubuntu --image=ubuntu:16.04 --restart=Never -- bash -il

2. Install the mysql client:

    $ apt-get update && apt-get install mysql-client -y

3. Connect using the mysql cli, then provide your password:
    $ mysql -h jumpy-buffalo-mysql -p

To connect to your database directly from outside the K8s cluster:
    MYSQL_HOST=127.0.0.1
    MYSQL_PORT=3306

    # Execute the following command to route the connection:
    kubectl port-forward svc/jumpy-buffalo-mysql 3306

    mysql -h ${MYSQL_HOST} -P${MYSQL_PORT} -u root -p${MYSQL_ROOT_PASSWORD}
```

Your corporate Information Security policies may require you to create a non-root user for applications. In that instance, it would be inadvisable to set `user.databaseUsername` to `root`.