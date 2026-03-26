- https://kubernetes.io/docs/concepts/configuration/configmap/

Lưu key-value hoặc file, tạo bằng kind ConfigMap hoặc trên giao diện rancher

```yml
    spec:
      containers:
        - image: lcaohoanq/ecommerce-backend:v2
          imagePullPolicy: Always
          name: ecommerce-backend
          ports:
            - containerPort: 8080
              name: tcp
              protocol: TCP
          resources: {}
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
            name: ecommerce-backend-application-yml-configmap
          name: ecommerce-backend-application-yml-config-volume
```