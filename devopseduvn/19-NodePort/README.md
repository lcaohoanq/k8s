- https://kubernetes.io/docs/concepts/services-networking/service/

Range port (default: 30000-32767)

# NodePort

Exposes the Service on each Node's IP at a static port (the NodePort). To make the node port available, Kubernetes sets up a cluster IP address, the same as if you had requested a Service of type: ClusterIP. You'll be able to contact the NodePort Service, from outside the cluster, by requesting <NodeIP>:<NodePort>.

![](./node_port.png)

Các cụm k8s đều có thể truy cập được qua NodePort

- Cụm k8s-master-1 (192.168.27.170)
![](./k8sm1.png)

- Cụm k8s-master-2 (192.168.27.171)
![](./k8sm2.png)

- Cụm k8s-master-3 (192.168.27.172)
![](./k8sm3.png)