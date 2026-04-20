## If anyone wants to deploy Influxdb3-Explorer into K8

```yaml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db3-explorer-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: influxdb3-explorer
  labels:
    app: influxdb3-explorer
spec:
  replicas: 1
  selector:
    matchLabels:
      app: influxdb3-explorer
  template:
    metadata:
      labels:
        app: influxdb3-explorer
    spec:
      containers:
        - name: influxdb3-explorer
          image: influxdata/influxdb3-ui
          args:
            - --mode=admin
          ports:
            - name: ui
              containerPort: 8080
              protocol: TCP
            - name: api
              containerPort: 8888
              protocol: TCP
          volumeMounts:
            - name: data
              mountPath: /app/data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: db3-explorer-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: influxdb3-explorer
  labels:
    app: influxdb3-explorer
spec:
  selector:
    app: influxdb3-explorer
  type: ClusterIP
  ports:
    - name: ui
      port: 8888
      targetPort: 8080
      protocol: TCP
    - name: api
      port: 8889
      targetPort: 8888
      protocol: TCP
```
