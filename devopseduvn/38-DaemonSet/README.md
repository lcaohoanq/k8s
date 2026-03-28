https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/

```bash
devops@k8s-master-1:~/redis$ kubectl get ds -A
NAMESPACE     NAME          DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
kube-system   calico-node   3         3         3       3            3           kubernetes.io/os=linux   14d
kube-system   kube-proxy    3         3         3       3            3           kubernetes.io/os=linux   14d
```

DaemonSet là một loại tài nguyên trong Kubernetes được sử dụng để đảm bảo rằng một bản sao của một Pod cụ thể chạy trên tất cả các Node trong một cluster hoặc trên một nhóm Node được chỉ định. DaemonSet thường được sử dụng để triển khai các ứng dụng hoặc dịch vụ mà cần phải chạy trên tất cả các Node, chẳng hạn như các agent giám sát, các công cụ quản lý log, hoặc các dịch vụ mạng.

Calico là một giải pháp mạng phổ biến được sử dụng trong Kubernetes để cung cấp kết nối mạng giữa các Pod và các Node. Calico sử dụng DaemonSet để triển khai các agent trên mỗi Node, giúp quản lý và điều phối lưu lượng mạng giữa các Pod và đảm bảo rằng các chính sách mạng được áp dụng đúng cách.

![](./calico.png)

Có xóa đi cũng tự tạo lại, vì DaemonSet sẽ đảm bảo rằng một bản sao của Pod luôn chạy trên tất cả các Node. Nếu bạn xóa một Pod được quản lý bởi DaemonSet, Kubernetes sẽ tự động tạo lại nó để đảm bảo rằng số lượng bản sao mong muốn luôn được duy trì. Điều này giúp đảm bảo tính sẵn sàng và độ tin cậy của các ứng dụng hoặc dịch vụ mà DaemonSet đang quản lý.

# Taints and Tolerations

Taints và Tolerations là hai khái niệm quan trọng trong Kubernetes được sử dụng để kiểm soát việc lên lịch (scheduling) của các Pod trên các Node trong một cluster. Chúng giúp đảm bảo rằng các Pod chỉ được lên lịch trên các Node phù hợp với yêu cầu của chúng.

- Taints: Taints là các thuộc tính được gán cho một Node để chỉ định rằng Node đó không phù hợp để chạy các Pod trừ khi các Pod đó có Tolerations tương ứng. Taints có thể được sử dụng để ngăn chặn việc lên lịch của các Pod trên các Node không mong muốn, chẳng hạn như các Node có tài nguyên hạn chế hoặc đang trong quá trình bảo trì.

- Tolerations: Tolerations là các thuộc tính được gán cho một Pod để chỉ định rằng Pod đó có thể được lên lịch trên các Node có Taints tương ứng. Tolerations cho phép các Pod vượt qua các Taints và được lên lịch trên các Node mà bình thường sẽ bị ngăn chặn bởi Taints.