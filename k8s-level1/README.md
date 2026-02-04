# Deployment -> Service -> Ingress

```yml
apiVersion:
kind:
metadata:
  name:
spec:
```

## Deployment - “Tôi muốn có app”

```yml
kind: Deployment
```

Deployment = ông quản lý Pod.

```yml
replicas: 1
image: nginxdemos/hello
```

> “K8s, chạy cho tao 1 container từ image này”

```css
Deployment
   ↓
ReplicaSet
   ↓
Pod
   ↓
Container
```

Pod = đơn vị nhỏ nhất k8s chạy được
Trong pod có container.

📌 Quan trọng:
Pod có IP nội bộ, **không dùng để truy cập trực tiếp**.

- Demo

```bash
lcaohoanq@k3s-master:~$ kubectl get pods
NAME                            READY   STATUS    RESTARTS   AGE
hello-deploy-5d8487f96d-k5kfd   1/1     Running   0          12m
hello-deploy-5d8487f96d-xhbn8   1/1     Running   0          12m
lcaohoanq@k3s-master:~$ kubectl get pods -o wide
NAME                            READY   STATUS    RESTARTS   AGE   IP           NODE         NOMINATED NODE   READINESS GATES
hello-deploy-5d8487f96d-k5kfd   1/1     Running   0          12m   10.42.0.28   k3s-master   <none>           <none>
hello-deploy-5d8487f96d-xhbn8   1/1     Running   0          12m   10.42.0.27   k3s-master   <none>           <none>
lcaohoanq@k3s-master:~$ kubectl describe hello-deploy-5d8487f96d-k5kfd 
error: the server doesn't have a resource type "hello-deploy-5d8487f96d-k5kfd"
lcaohoanq@k3s-master:~$ kubectl describe pod hello-deploy-5d8487f96d-k5kfd 
Name:             hello-deploy-5d8487f96d-k5kfd
Namespace:        default
Priority:         0
Service Account:  default
Node:             k3s-master/192.168.88.134
Start Time:       Wed, 04 Feb 2026 23:12:48 +0700
Labels:           app=hello
                  pod-template-hash=5d8487f96d
Annotations:      <none>
Status:           Running
IP:               10.42.0.28
IPs:
  IP:           10.42.0.28
Controlled By:  ReplicaSet/hello-deploy-5d8487f96d
Containers:
  hello:
    Container ID:   containerd://d5663c308f3111588b4bfda28477bba3d16f0d2f35a95d54decc4bfeb7f4439a
    Image:          nginxdemos/hello
    Image ID:       docker.io/nginxdemos/hello@sha256:b28d1e16c676896aaa98ed9c36d406cc4f4289558487f15e37e04354720f807a
    Port:           80/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Wed, 04 Feb 2026 23:12:51 +0700
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-pv8sv (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  kube-api-access-pv8sv:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  13m   default-scheduler  Successfully assigned default/hello-deploy-5d8487f96d-k5kfd to k3s-master
  Normal  Pulling    13m   kubelet            Pulling image "nginxdemos/hello"
  Normal  Pulled     13m   kubelet            Successfully pulled image "nginxdemos/hello" in 1.882s (1.882s including waiting). Image size: 22480048 bytes.
  Normal  Created    13m   kubelet            Created container: hello
  Normal  Started    13m   kubelet            Started container hello
```

Tên của pod được format theo
```php-template
<deployment-name>-<replicaset-hash>-<random>
```

như trên là

```bash
hello-deploy-5d8487f96d-k5kfd
```

với cụm `hello-deploy-5d8487f96d` là `Controlled By:  ReplicaSet/hello-deploy-5d8487f96d`

## Service - “Cho người ngoài gọi vào Pod”

Pod:

- IP thay đổi
- Chết là đổi IP

=> Không thể dùng Pod trực tiếp

Service = **cái cầu nối**

```yml
kind: Service
```

Dùng

```yml
selector:
  app: hello
```

> “Service này trỏ tới tất cả Pod có label `app: hello`”

Service có:

- IP ổn định (ClusterIP)
- Port ổn định

Xem chi tiết:

```bash
lcaohoanq@k3s-master:~$ kubectl describe svc hello-svc
Name:                     hello-svc
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=hello
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.43.188.66
IPs:                      10.43.188.66
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
Endpoints:                10.42.0.27:80,10.42.0.28:80
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
```

Nhưng Service chỉ dùng **trong cluster**, máy ngoài không gọi được.

## Ingress - “Cho domain bên ngoài vào Service”

```yml
kind: Ingress
```

Ingress = router HTTP

```yml
host: hello.local
path: /
→ hello-svc:80
```

> “Ai gọi hello.local thì chuyển vào service hello-svc”

Ingress không tự chạy
Nó cần **Ingress Controller**
→ k3s dùng Traefik mặc định

```css
Browser
   ↓
Traefik (Ingress Controller)
   ↓
Ingress rule
   ↓
Service
   ↓
Pod
   ↓
Container (nginx)
```

Xem chi tiết:

```bash
lcaohoanq@k3s-master:~$ kubectl describe ingress hello-ingress
Name:             hello-ingress
Labels:           <none>
Namespace:        default
Address:          192.168.88.134
Ingress Class:    traefik
Default backend:  <default>
Rules:
  Host        Path  Backends
  ----        ----  --------
  hello.test  
              /   hello-svc:80 (10.42.0.27:80,10.42.0.28:80)
Annotations:  <none>
Events:       <none>
```

## Các lệnh cần nhớ

```bash
kubectl get pods
# kubectl get pods -o wide

kubectl logs <pod-name>
# kubectl logs -l app=hello

kubectl exec -it pod -- sh

kubectl apply -f .

kubectl delete pod <tên-pod>
```

```bash
lcaohoanq@k3s-master:~$ kubectl get ingress
NAME            CLASS     HOSTS        ADDRESS          PORTS   AGE
hello-ingress   traefik   hello.test   192.168.88.134   80      25h
lcaohoanq@k3s-master:~$ kubectl get svc
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
hello-svc    ClusterIP   10.43.188.66   <none>        80/TCP    25h
kubernetes   ClusterIP   10.43.0.1      <none>        443/TCP   36h
```

```bash
# 3 pod, IP khác nhau
kubectl scale deployment hello-deploy --replicas=3
```

- Update app (rolling update)

```bash
# Đổi sang dùng image khác
# Từ nginxdemos/hello:latest -> nginxdemos/hello:plain-text
kubectl set image deployment hello-deploy hello=nginxdemos/hello:plain-text

# Đảm bảo rằng đã chuyển thành công
kubectl rollout status deployment hello-deploy
```
