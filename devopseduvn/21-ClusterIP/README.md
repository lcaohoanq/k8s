ClusterIP không cho phép truy cập trực tiếp từ bên ngoài như NodePort, mà chỉ cho phép truy cập từ bên trong cluster. ClusterIP tạo ra một địa chỉ IP ảo trong cluster để các Pod có thể giao tiếp với nhau thông qua địa chỉ này.

![](./image.png)

- https://rancher.devopsedu.vn/k8s/clusters/c-m-rc8hm59r/api/v1/namespaces/car-serv/services/http:car-serv1-service:80/proxy/

![](./2.png)