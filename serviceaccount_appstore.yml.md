```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: appstore
---
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: appstore
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: appstore
  namespace: default
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: appstore
spec:
  selector:
    matchLabels:
      name: appstorebusiness
  replicas: 1
  template:
    metadata:
      labels:
        name: appstorebusiness
    spec:
      serviceAccount: appstore
      containers:
      - name: appstorebusiness
        image: chengf:5000/appstore-business:R1.0.0
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8080
          name: web
          protocol: TCP
        resources:
          limits:
            cpu: 1000m
            memory: 1Gi
          requests:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 60
          timeoutSeconds: 5
          failureThreshold: 12
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 60
          timeoutSeconds: 5
          failureThreshold: 12
        env:
        - name: CUSTOM_PARAMS
          value: --chengf.kubernetes.config.clientCertFile=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt  --chengf.kubernetes.config.oauthTokenFile=/var/run/secrets/kubernetes.io/serviceaccount/token
---
apiVersion: v1
kind: Service
metadata:
  name: appstorebusiness
  labels:
    name: appstorebusiness
spec:
  selector:
    name: appstorebusiness
  type: NodePort
  ports:
  - name: web
    port: 8080
    targetPort: web
    nodePort: 8888
```