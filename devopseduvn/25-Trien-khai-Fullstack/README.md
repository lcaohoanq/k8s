- Launch một instance dbserver trên Proxmox, rồi cài MariaDB

```bash
apt update
apt install mariadb-server -y
systemctl start mariadb
systemctl enable mariadb
# update to allow all IPs to connect
# change from 127.0.0.1 to 0.0.0.0
vi /etc/mysql/mariadb.conf.d/50-server.cnf
```

- scp project lên dbserver, install docker, rồi build + push image lên dockerhub

- Vào rancher tạo project `ecommerce` và namespace `ecommerce`, apply 2 file `ecommerce-be-deployment.yaml` và `ecommerce-fe-deployment.yaml` để deploy backend và frontend lên cluster kubernetes