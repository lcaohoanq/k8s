https://kubernetes.io/docs/concepts/configuration/secret/

Built-in Type                              Usage
Opaque                                     arbitrary user-defined data
kubernetes.io/service-account-token        ServiceAccount token
kubernetes.io/dockercfg                    serialized ~/.dockercfg file
kubernetes.io/dockerconfigjson             serialized ~/.docker/config.json file
kubernetes.io/basic-auth                   credentials for basic authentication
kubernetes.io/ssh-auth                     credentials for SSH authentication
kubernetes.io/tls                          data for a TLS client or server
bootstrap.kubernetes.io/token              bootstrap token data

Opaque
Opaque secrets are the default Kubernetes Secret type. They are used to store arbitrary user-defined data. The data stored in an Opaque secret is **encoded in base64** format.

For example, to create an Opaque secret that contains a username and password, you can use the following command:

```bash
kubectl create secret generic my-secret --from-literal=username=myuser --from-literal=password=mypassword
```

This command creates a secret named `my-secret` with two key-value pairs: `username` and `password`. The values are stored in base64 encoding.

To view the contents of the secret, you can use the following command:

```bash
kubectl get secret my-secret -o yaml
```

This will display the secret in YAML format, showing the base64-encoded values. To decode the values, you can use the following command:

```bash
echo "bXl1c2Vy" | base64 --decode
```
This will output `myuser`, which is the original value of the `username` key. You can do the same for the `password` key to retrieve its original value.

Create opaque secret from stringData

You can create an Opaque secret using the `stringData` field, which allows you to provide unencoded string values. Kubernetes will automatically encode these values in base64 when the secret is created.

For example, you can create a secret using `stringData` with the following YAML manifest:

```yaml
apiVersion: v1
kind: Secret
metadata:
    name: my-secret
type: Opaque
stringData:
    username: myuser
    password: mypassword
```

In this example, the `stringData` field contains the unencoded values for `username` and `password`. When you apply this manifest, Kubernetes will create the secret and automatically encode the values in base64 format. You can then retrieve the secret and decode the values as needed.

After that can combine with ConfigMap to use the secret in a pod with retrive env variable syntax like this:

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: my-pod
spec:
    containers:
    - name: my-container
      image: my-image
      env:
      - name: USERNAME
        valueFrom:
          secretKeyRef:
            name: my-secret
            key: username
      - name: PASSWORD
        valueFrom:
          secretKeyRef:
            name: my-secret
            key: password
```

```yaml
apiVersion: v1
data:
  MARIADB_DB: ZnVsbC1zdGFjay1lY29tbWVyY2U=
  MARIADB_HOST: MTkyLjE2OC4yNy4xNzU=
  MARIADB_PASSWORD: U3Ryb25nUGE1NVdvckQ=
  MARIADB_PORT: MzMwNg==
  MARIADB_USERNAME: ZWNvbW1lcmNlYXBw
kind: Secret
metadata:
  name: ecommerce-backend-database-connection
  namespace: ecommerce
type: Opaque
```