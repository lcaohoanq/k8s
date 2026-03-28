https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/

StatefulSets là một loại tài nguyên trong Kubernetes được sử dụng để quản lý các ứng dụng có trạng thái (stateful applications). StatefulSets cung cấp một cách để triển khai và quản lý các ứng dụng có yêu cầu về lưu trữ dữ liệu, như cơ sở dữ liệu, hệ thống lưu trữ phân tán, hoặc các ứng dụng cần duy trì trạng thái qua các lần khởi động lại.

# Setup

Chỉnh sửa cấu hình NFS server (Thực hiện trên database-server)
```bash
# sudo vi /etc/exports
/data *(rw,sync,no_subtree_check,no_root_squash)
# sudo exportfs -rav
# sudo systemctl restart nfs-server
 ```

Cấu hình StatefulSet MariaDB
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mariadb
  namespace: ecommerce
spec:
  serviceName: mariadb-service
  replicas: 1
  selector:
    matchLabels:
      app: mariadb
  template:
    metadata:
      labels:
        app: mariadb
    spec:
      securityContext:
        fsGroup: 65534
      containers:
      - name: mariadb
        image: mariadb:latest
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "devopseduvn"
        ports:
        - containerPort: 3306
          name: mysql
        volumeMounts:
        - name: mariadb-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mariadb-storage
        persistentVolumeClaim:
          claimName: nfs-pvc
```

Cấu hình Service NodePort MariaDB
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mariadb-service
  namespace: ecommerce
spec:
  selector:
    app: mariadb
  type: NodePort
  ports:
    - port: 3306
      targetPort: 3306
      nodePort: 31306
```

![](./screenshot-2026-03-28_08-59-09.png)