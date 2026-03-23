# Các lệnh triển khai trong Kubernetes

Cập nhật trực tiếp số lượng replicas

```bash
kubectl scale deployment <ten-deployment> --replicas=<so-replicas>
```

Xem chi tiết cụ thể về một Deployment

```bash
kubectl describe deployment -n <namespace>
```

Xem cấu hình YAML của một Deployment

```bash
kubectl get deployment <ten-deployment> -o yaml
```

Cập nhật Deployment bằng cách thay đổi hình ảnh container

```bash
kubectl set image deployment/<ten-deployment> <ten-container>=<ten-image>:<tag-moi>
```

Rollback Deployment về phiên bản trước

```bash
kubectl rollout undo deployment <ten-deployment>
```

Kiểm tra lịch sử các phiên bản của Deployment

```bash
kubectl rollout history deployment <ten-deployment>
```

Liệt kê các Pod được tạo bởi một Deployment cụ thể

```bash
kubectl get pods -l app=<ten-deployment> -n <namespace>
```

Cập nhật biến môi trường cho các container trong Deployment

```bash
kubectl set env deployment/<ten-deployment> <key>=<value>
```
