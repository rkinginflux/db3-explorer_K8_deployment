## If anyone wants to deploy Influxdb3-Explorer into K8

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db3-explorer-pvc
  namespace: db3-ui
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
---
apiVersion: v1
kind: Secret
metadata:
  name: influxdb3-explorer-session
  namespace: db3-ui
type: Opaque
stringData:
  SESSION_SECRET_KEY: "0zmvGmKUtn4J985MKDg+mfMN8pD7k8a+rqLlZvYAHgw="
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: influxdb3-explorer
  namespace: db3-ui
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
      securityContext:
        runAsUser: 1500
        runAsGroup: 1500
        fsGroup: 1500
        fsGroupChangePolicy: OnRootMismatch
      initContainers:
        - name: fix-db-perms
          image: busybox:1.36
          securityContext:
            runAsUser: 0
            runAsGroup: 0
          command:
            - sh
            - -c
            - mkdir -p /db && chown -R 1500:1500 /db && chmod 770 /db
          volumeMounts:
            - name: data
              mountPath: /db
      containers:
        - name: influxdb3-explorer
          image: influxdata/influxdb3-ui
          imagePullPolicy: Always
          args:
            - --mode=admin
          env:
            - name: DATABASE_URL
              value: /db/sqlite.db
            - name: SESSION_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: influxdb3-explorer-session
                  key: SESSION_SECRET_KEY
          ports:
            - name: ui
              containerPort: 8080
              protocol: TCP
            - name: api
              containerPort: 8888
              protocol: TCP
          volumeMounts:
            - name: data
              mountPath: /db
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: db3-explorer-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: influxdb3-explorer
  namespace: db3-ui
  labels:
    app: influxdb3-explorer
spec:
  type: ClusterIP
  selector:
    app: influxdb3-explorer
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
