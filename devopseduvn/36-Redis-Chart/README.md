Tạo thêm Redis bằng Helm, hiện tại theo vid bài giảng sẽ xóa sạch hết các resource đã tạo ở bài trước, tuy nhiên mình sẽ giữ lại PV và PVC để sử dụng cho Redis luôn. Mình vẫn để đó và tạo lại từ đầu



![](./nfs_data_redis.png)

Từ local tạo /data_redis để mount vào NFS Server, cấp quyền nobody

```bash

mkdir /data_redis
# sudo chown nobody:nogroup /data_redis
sudo chown 65534:65534 /data_redis 
chmod -R 777 /data_redis
vi /etc/exports
/data_redis *(rw,sync,no_subtree_check,no_root_squash)
sudo exportfs -rav
sudo systemctl restart nfs-kernel-server
```

Cấu hình PV `nfs-pv-2`
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv-2
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteMany
  nfs:
    path: /data
    server: 192.168.127.175 #chú ý thay đổi địa chỉ IP tương ứng của bạn
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs-storage
```

![](./nfs_pv_2.png)

Cấu hình PVC `nfs-pvc-2`
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-pvc-2
  namespace: ecommerce
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 3Gi
  storageClassName: nfs-storage
```

![](./nfs_pvc_2.png)

Tạo đến PVC rồi thì sẽ bị pending cho tới khi có Pod nginx mount dữ liệu từ Pod vào thư mục /data của NFS server
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-nginx-2
  namespace: ecommerce
spec:
  containers:
    - image: nginx
      name: nginx
      volumeMounts:
        - mountPath: /usr/share/nginx/html
          name: nfs-storage
  volumes:
    - name: nfs-storage
      persistentVolumeClaim:
        claimName: nfs-pvc-2
```

Xong rồi có thể xóa pod nginx đi, PVC sẽ được bind với PV `nfs-pv-2` và sẵn sàng để sử dụng cho Redis.

# Setup (theo bai giang)

Cấu hình PV và PVC cho Redis
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: redis-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteMany
  nfs:
    path: /data/redis/
    server: 192.168.1.115 #Chú ý thay địa chỉ IP tương ứng của bạn
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs-storage
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-pvc
  namespace: architecture
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: nfs-storage
```

Tạo thư mục chứa dữ liệu trên NFS server (Thực hiện trên database-server)
```bash
# sudo mkdir /data/redis
# sudo chown -R nobody:nogroup /data/
# sudo chmod -R 777 /data
```

Cấu hình file values.yaml của Redis chart (thực hiện trên server k8s-master-1 hoặc kubectl shell Rancher)
```yaml
architecture: replication

auth:
  enabled: true
  password: "devopseduvn"

master:
  persistence:
    enabled: true
    existingClaim: redis-pvc
    size: 3Gi

replica:
  replicaCount: 3
  persistence:
    enabled: true
    existingClaim: redis-pvc
    size: 3Gi

sentinel:
  enabled: true
  replicas: 3
```

Khởi tạo Redis Chart (thực hiện trên server k8s-master-1 hoặc kubectl shell Rancher)

```bash
# kubectl create ns architecture
# helm repo add bitnami https://charts.bitnami.com/bitnami
# helm repo update
# helm install redis-sentinel bitnami/redis --values values.yaml --namespace architecture
```

Kết nối thử dự án ecommerce backend vào trong Redis và kiểm tra hoạt động (thực hiện trong Pod ecommerce backend)

```bash
# apk update
# apk add redis
# redis-cli -h redis-sentinel.architecture.svc.cluster.local -p 26379 -a devopseduvn
>> SENTINEL get-master-addr-by-name mymaster
>> exit
# redis-cli -h redis-sentinel-node-0.redis-sentinel-headless.architecture.svc.cluster.local -p 6379 -a devopseduvn
>> SET k8s_course "K8s series by devopseduvn"
>> GET k8s_course
```

![](./final.png)

Check lại NFS server

![](./recheck_local.png)

- appendonly.aof.3.base.rdb: Snapshot dữ liệu Redis
- appendonly.aof.3.incr.aof: File ghi lại các lệnh đã thực hiện trên Redis, giúp phục hồi dữ liệu khi có sự cố xảy ra.
- appendonly.aof.manifest: File manifest chứa thông tin về các file AOF và RDB, giúp quản lý và phục hồi dữ liệu một cách hiệu quả.