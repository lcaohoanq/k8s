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