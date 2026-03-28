https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/

Rancher:
Edit Config -> General -> Resources


| Thuộc tính | Request (yêu cầu) | Limit (giới hạn) |
|------------|------------------|------------------|
| Mục đích | Đảm bảo container có tài nguyên tối thiểu để chạy | Giới hạn lượng tài nguyên tối đa container có thể sử dụng |
| Scheduling | Dùng để quyết định nếu Node có thể chạy container lên đó | Không ảnh hưởng đến việc lập lịch triển khai container |
| CPU | Container có thể sử dụng nhiều hơn request nếu có tài nguyên thừa | CPU sẽ bị "Throttled" nếu vượt quá ngưỡng |
| Memory | Container có thể sử dụng nhiều hơn request nếu có tài nguyên thừa | Container sẽ bị kill (status restart) nếu vượt quá ngưỡng |


```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: ecommerce-backend
    objectset.rio.cattle.io/hash: 20c5ab1f146fcd16ce8f2ec5e0842275201c565d
  name: ecommerce-backend-deployment
  namespace: ecommerce
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 11
  selector:
    matchLabels:
      app: ecommerce-backend
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: ecommerce-backend
      namespace: ecommerce
    spec:
      containers:
        - envFrom:
            - secretRef:
                name: ecommerce-backend-database-connection
                optional: false
          image: lcaohoanq/ecommerce-backend:v2
          imagePullPolicy: Always
          name: ecommerce-backend
          ports:
            - containerPort: 8080
              name: tcp
              protocol: TCP
          resources:
            limits:
              cpu: '1'
              memory: 1028Mi
            requests:
              cpu: 500m
              memory: 512Mi
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
          volumeMounts:
            - mountPath: /config/application.yml
              name: ecommerce-backend-application-yml-config-volume
              subPath: application.yml
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
      volumes:
        - configMap:
            defaultMode: 420
            name: ecommerce-backend-application-yml-configmap-v2
          name: ecommerce-backend-application-yml-config-volume
```