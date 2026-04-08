# Pod là gì

- Pod là đơn vị nhỏ nhất trong k8s.
- 1 pod có thể chứa 1 hoặc nhiều container. Các container trong cùng 1 pod sẽ chia sẻ chung network, volume, IP address,...
- 1 node có thể có 1 hoặc nhiều pod.

> Pod là môi trường chia sẻ máy chủ ứng dụng

![](./ex.png)

```yaml title="pod.yml
apiVersion: v1
kind: Pod
metadata:
  name: car-serv
  namespace: car-serv
spec:
  containers:
  - name: car-serv
    image: elroydevops/car-serv
    ports:
```
