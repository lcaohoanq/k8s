![](./2_scale.png)

HPA (Horizontal Pod Autoscale) là một tính năng của Kubernetes cho phép tự động điều chỉnh số lượng pod trong một deployment, statefulset hoặc replicaset dựa trên các chỉ số như CPU, memory hoặc custom metrics. HPA giúp đảm bảo rằng ứng dụng của bạn có đủ tài nguyên để xử lý tải công việc mà không cần phải can thiệp thủ công.

- Điểm mạnh: HPA giúp tối ưu hóa việc sử dụng tài nguyên và đảm bảo hiệu suất của ứng dụng. Nó có thể tự động tăng hoặc giảm số lượng pod dựa trên nhu cầu thực tế, giúp tiết kiệm chi phí và cải thiện trải nghiệm người dùng.
- Điểm yếu: Cần phải metrics rất nhiều, giám sát lưu lượng mạng, độ trễ, v.v... để HPA hoạt động hiệu quả. Nếu không có đủ dữ liệu hoặc nếu dữ liệu không chính xác, HPA có thể không hoạt động đúng cách, dẫn đến việc tăng hoặc giảm số lượng pod không phù hợp với nhu cầu thực tế của ứng dụng.

CHI TIẾT

Kiến thức thêm: các tham số liên quan đến HPA trong Kubernetes:

horizontal-pod-autoscaler-upscale-delay: Khoảng thời gian tối thiểu giữa các lần scale up (mặc định là 3 phút).
horizontal-pod-autoscaler-downscale-delay: Khoảng thời gian tối thiểu giữa các lần scale down (mặc định là 5 phút).
horizontal-pod-autoscaler-sync-period: Chu kỳ mà HPA kiểm tra lại tài nguyên và cập nhật trạng thái (mặc định là 15 giây).
 

Cài đặt metric server

```bash
# helm repo add  metric-server https://kubernetes-sigs.github.io/metrics-server/
# helm pull metric-server/metrics-server
# tar -xvf metrics-server-*
# helm install metric-server metrics-server -n kube-system
```

Cấu hình HPA
```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: ecommerce-backend-autoscaling
  namespace: ecommerce
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: deployment
    name: ecommerce-backend-deployment
  minReplicas: 2
  maxReplicas: 4
  targetCPUUtilizationPercentage: 50
```

Mặc định k8s cần 300s (5 phút) để scale down, nếu muốn giảm thời gian này có thể thêm tham số `--horizontal-pod-autoscaler-downscale-delay` vào kube-controller-manager.

```bash
kube-controller-manager --horizontal-pod-autoscaler-downscale-delay=30s
```