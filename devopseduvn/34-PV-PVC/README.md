https://kubernetes.io/docs/concepts/storage/persistent-volumes/

- PV: Có 10GB trong Cluster và sẵn sàng để sử dụng
- PVC: Yêu cầu 5GB để sử dụng để tôi có thể sử dụng PV đó
- PV sẽ được gán cho PVC nếu PV có đủ dung lượng và đáp ứng các yêu cầu của PVC
- Nếu PV đã được gán cho một PVC khác, nó sẽ không thể được gán cho PVC mới cho đến khi PV đó được giải phóng hoặc xóa

- **hostPath**: Sử dụng một thư mục trên node để lưu trữ dữ liệu. Không được khuyến khích sử dụng trong môi trường production vì nó không cung cấp tính năng như sao lưu, phục hồi, hoặc di chuyển dữ liệu giữa các node.
- **nfs**: Sử dụng một máy chủ NFS để lưu trữ dữ liệu. Cung cấp khả năng chia sẻ dữ liệu giữa các node và hỗ trợ tính năng như sao lưu và phục hồi.

# Access Modes

- **ReadWriteOnce (RWO)**: Chỉ cho phép một node đọc và ghi dữ liệu tại một thời điểm. Đây là chế độ truy cập phổ biến nhất và được sử dụng rộng rãi trong các ứng dụng đơn lẻ.
- **ReadOnlyMany (ROX)**: Cho phép nhiều node đọc dữ liệu cùng một lúc, nhưng chỉ một node có thể ghi dữ liệu. Thích hợp cho các ứng dụng cần chia sẻ dữ liệu nhưng không cần ghi đồng thời.
- **ReadWriteMany (RWX)**: Cho phép nhiều node đọc và ghi dữ liệu cùng một lúc. Đây là chế độ truy cập mạnh mẽ nhất và thường được sử dụng trong các ứng dụng cần chia sẻ dữ liệu đồng thời giữa nhiều node, như các ứng dụng web hoặc hệ thống quản lý nội dung.
- **ReadWriteOncePod (RWOP)**: Chỉ cho phép một pod đọc và ghi dữ liệu tại một thời điểm. Đây là chế độ truy cập mới được giới thiệu trong Kubernetes 1.22 và cung cấp khả năng kiểm soát truy cập tốt hơn cho các ứng dụng chạy trong các pod.

# Reclaim Policy

- **Retain**: Khi một PVC bị xóa, PV sẽ không bị xóa và dữ liệu vẫn được giữ nguyên. PV sẽ được đánh dấu là "Released" và có thể được gán lại cho một PVC khác nếu cần thiết.
- **Delete**: Khi một PVC bị xóa, PV sẽ bị xóa cùng với dữ liệu. Đây là chế độ mặc định và thường được sử dụng khi bạn muốn tự động dọn dẹp tài nguyên khi không còn cần thiết.
- **Recycle**: Khi một PVC bị xóa, PV sẽ được làm sạch và có thể được gán lại cho một PVC khác. Tuy nhiên, chế độ này đã bị loại bỏ trong Kubernetes 1.16 và không còn được hỗ trợ nữa.

# Phases

- **Available**: PV đã sẵn sàng để được gán cho một PVC.
- **Bound**: PV đã được gán cho một PVC và đang được sử dụng.
- **Released**: PV đã được gán cho một PVC nhưng PVC đó đã bị xóa. PV vẫn giữ nguyên dữ liệu và có thể được gán lại cho một PVC khác nếu cần thiết.
- **Failed**: PV đã gặp lỗi và không thể được sử dụng. PV sẽ không được gán cho bất kỳ PVC nào cho đến khi lỗi được khắc phục hoặc PV được xóa.

# Setup

Cài đặt và cấu hình NFS server (Thực hiện trên database-server)

```bash
# sudo apt install nfs-server -y
# sudo mkdir /data
# sudo chown -R nobody:nogroup /data
# sudo chmod -R 777 /data
# sudo vi /etc/exports
/data *(rw,sync,no_subtree_check)
# sudo exportfs -rav
# sudo systemctl restart nfs-server
```

Cài đặt và cấu hình NFS client (Thực hiện trên cả 3 servers k8s-master-1, k8s-master-2, k8s-master-3)
```bash
sudo apt install nfs-common -y
```

Cấu hình PV
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteMany
  nfs:
    path: /data
    server: 192.168.1.115 #chú ý thay đổi địa chỉ IP tương ứng của bạn
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs-storage
```

Cấu hình PVC
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-pvc
  namespace: ecommerce
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
  storageClassName: nfs-storage
```
Tạo đến PVC rồi thì sẽ bị pending cho tới khi có Pod nginx mount dữ liệu từ Pod vào thư mục /data của NFS server
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-nginx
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
        claimName: nfs-pvc
```

![](./pv.png)
![](./pvc.png)
![](./nginx_pod_mount_data.png)
![](./checkdata_nfs_server.png)