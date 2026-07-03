# K8S Demo 平台搭建全记录

> **环境：** 腾讯云 8C/32G 服务器 + 域名服务器（分离部署）
> **集群：** Kind 1主3从
> **域名：** k8s.lingxiyuchen.cn → A记录 43.140.34.30

---

## 目录

1. [整体架构](#一整体架构)
2. [环境准备](#二环境准备)
3. [搭建过程](#三搭建过程)
   - [3.1 Docker](#31-安装-docker)
   - [3.2 Kind](#32-安装-kind)
   - [3.3 Helm](#33-安装-helm)
   - [3.4 Prometheus + Grafana](#34-部署-prometheus--grafana)
   - [3.5 端口转发与 Nginx 反代](#35-端口转发与-nginx-反代)
   - [3.6 Grafana 配置](#36-grafana-配置)
   - [3.7 Node Exporter](#37-node-exporter-部署)
   - [3.8 MySQL + Redis](#38-mysql--redis-部署)
   - [3.9 Demo App](#39-demo-app-部署)
   - [3.10 HPA 自动扩容](#310-hpa-自动扩容)
   - [3.11 GPU 模拟器](#311-gpu-模拟器)
4. [重启恢复清单](#四重启恢复清单)
5. [常见问题汇总](#五常见问题汇总)

---

## 一、整体架构

```
域名服务器
  └── k8s.lingxiyuchen.cn → A 43.140.34.30
        └── 资源服务器
              └── Kind 集群 (1主3从)
                    ├─ worker       → Prometheus + Grafana + Node Exporter
                    ├─ worker2      → MySQL + Redis + Demo App + Node Exporter
                    ├─ worker3      → GPU 模拟器 + Node Exporter
                    └─ control-plane → 管理节点 + Node Exporter
```

---

## 二、环境准备

```bash
# 系统信息
cat /etc/os-release
uname -r
free -h
df -h
```

---

## 三、搭建过程

### 3.1 安装 Docker

```bash
apt-get update
apt-get install -y apt-transport-https ca-certificates curl software-properties-common
```

**🐛 问题：** 国内服务器拉不了 Docker Hub 官方镜像
**✅ 解决：** 更换阿里云镜像源

```bash
echo "deb [arch=amd64] https://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list
apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
docker --version
```

---

### 3.2 安装 Kind

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
chmod +x ./kind
mv ./kind /usr/local/bin/
```

创建 1主3从 集群：

```yaml
# k8s-cluster.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
```

```bash
kind create cluster --config /root/k8s-cluster.yaml --name k8s-demo
kubectl get nodes
```

**🐛 问题：** 创建集群时拉取 K8S 镜像被墙
**✅ 解决：** 更换多个镜像源，找到可用的 registry

---

### 3.3 安装 Helm

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

---

### 3.4 部署 Prometheus + Grafana

#### Prometheus

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      nodeName: k8s-demo-worker
      containers:
        - name: prometheus
          image: registry.cn-hangzhou.aliyuncs.com/google_containers/prometheus:v2.45.0
          ports:
            - containerPort: 9090
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: monitoring
spec:
  selector:
    app: prometheus
  ports:
    - port: 9090
      targetPort: 9090
  type: NodePort
```

#### Grafana

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      nodeName: k8s-demo-worker
      containers:
        - name: grafana
          image: grafana/grafana:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          env:
            - name: GF_SECURITY_ADMIN_USER
              value: admin
            - name: GF_SECURITY_ADMIN_PASSWORD
              value: admin
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
  namespace: monitoring
spec:
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
  type: NodePort
```

**🐛 问题：** 镜像拉到宿主机了，但 Kind 容器里拉不了
**💡 原因：** Kind 节点是 Docker 容器，有自己的文件系统，宿主机镜像不会自动同步
**✅ 解决：** 手动导入镜像到 Kind 节点

```bash
# 方案一（推荐，但有时报错）
kind load docker-image grafana/grafana:latest --name k8s-demo

# 方案二（手动导入，兼容性最好）
docker save grafana/grafana:latest -o /tmp/grafana.tar
docker exec -i k8s-demo-worker ctr --namespace=k8s.io images import < /tmp/grafana.tar
```

---

### 3.5 端口转发与 Nginx 反代

**架构：** Kind 内部 port-forward 暴露到宿主机 → Nginx 路径分发

```nginx
# /etc/nginx/sites-enabled/grafana
server {
    listen 80;
    server_name _;

    location /demo/ {
        proxy_pass http://127.0.0.1:5000/;
        proxy_set_header Host $host;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
    }
}
```

**🐛 问题：** 关掉终端端口转发就断
**✅ 解决：** `nohup` 忽略 SIGHUP

```bash
nohup kubectl port-forward -n monitoring service/grafana 3000:3000 > /tmp/grafana-pf.log 2>&1 &
nohup kubectl port-forward -n monitoring service/prometheus 9090:9090 > /tmp/prometheus-pf.log 2>&1 &
nohup kubectl port-forward -n demoapp service/demo-app 5000:5000 > /tmp/demoapp-pf.log 2>&1 &
```

**🐛 问题：** 服务器重启后端口转发全部丢失
**✅ 解决：** crontab @reboot 自动恢复

```bash
# crontab -e
@reboot sleep 30 && /home/ubuntu/start-tunnels.sh >> /tmp/startup.log 2>&1
```

---

### 3.6 Grafana 配置

| 项目     | 值                                                    |
| -------- | ----------------------------------------------------- |
| 数据源   | `http://prometheus.monitoring.svc.cluster.local:9090` |
| 节点面板 | Node Exporter Full (ID: 1860)                         |
| GPU 面板 | ID 14513                                              |

---

### 3.7 Node Exporter 部署

**方式：** DaemonSet，保证每节点一个 Pod

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  labels:
    app.kubernetes.io/name: node-exporter
  name: node-exporter
  namespace: node-exporter
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: node-exporter
  template:
    metadata:
      labels:
        app.kubernetes.io/name: node-exporter
    spec:
      containers:
        - args:
            - --path.sysfs=/host/sys
            - --path.rootfs=/host/root
            - --path.procfs=/host/proc
          image: quay.io/prometheus/node-exporter:v1.11.1-distroless
          imagePullPolicy: IfNotPresent
          name: node-exporter
          ports:
            - containerPort: 9100
              name: metrics
      hostNetwork: true
      hostPID: true
      tolerations:
        - operator: Exists
```

**RBAC 权限（Prometheus 发现 Pod 需要）：**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "endpoints"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: prometheus
subjects:
  - kind: ServiceAccount
    name: default
    namespace: monitoring
```

**⚠️ 注意点：**

- Prometheus 通过 `kubernetes_sd_configs role: pod` 自动发现带 `prometheus.io/scrape: true` 注解的 Pod
- 镜像使用 Kind 节点里已有的 `quay.io/prometheus/node-exporter:v1.11.1-distroless`

---

### 3.8 MySQL + Redis 部署

**设计思路：** 模拟有状态应用，使用 StatefulSet + hostPath 持久化存储

#### MySQL

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/mysql
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: demoapp
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  volumeName: mysql-pv
  storageClassName: ""
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  namespace: demoapp
spec:
  serviceName: mysql
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      nodeName: k8s-demo-worker2
      containers:
        - name: mysql
          image: mysql:8.0
          imagePullPolicy: IfNotPresent
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: "root123"
            - name: MYSQL_DATABASE
              value: "demo"
          ports:
            - containerPort: 3306
          volumeMounts:
            - mountPath: /var/lib/mysql
              name: mysql-storage
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pvc
```

#### Redis

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: redis-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/redis
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-pvc
  namespace: demoapp
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  volumeName: redis-pv
  storageClassName: ""
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: demoapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      nodeName: k8s-demo-worker2
      containers:
        - name: redis
          image: redis:7-alpine
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 6379
          volumeMounts:
            - mountPath: /data
              name: redis-storage
      volumes:
        - name: redis-storage
          persistentVolumeClaim:
            claimName: redis-pvc
```

**🐛 问题：** PVC 卡在 Pending
**💡 原因：** PV 没设 `storageClassName`，PVC 默认要求 `standard`
**✅ 解决：** PVC 指定 `volumeName: mysql-pv` 并设 `storageClassName: ""` 强制绑定

---

### 3.9 Demo App 部署

**功能：** Python Flask Web 应用，展示 MySQL/Redis 连接状态、用户数，自动生成数据
**注入方式：** ConfigMap 挂载代码到 Pod

```python
# /tmp/demo-app.py
from flask import Flask, jsonify, render_template_string
import pymysql
import redis as redis_lib
import time, threading, datetime

app = Flask(__name__)
MYSQL_HOST = "mysql.demoapp.svc.cluster.local"

def db():
    return pymysql.connect(host=MYSQL_HOST, user="root",
                           password="root123", database="demo",
                           connect_timeout=5)

def rc():
    return redis_lib.Redis(host="redis.demoapp.svc.cluster.local",
                           port=6379, decode_responses=True)

@app.route("/")
def index():
    """Web 页面：显示 MySQL/Redis 状态和用户数"""
    ...

@app.route("/users")
def list_users():
    """REST API：返回用户列表"""
    ...

@app.route("/metrics")
def metrics():
    """Prometheus 指标端点"""
    ...

def data_simulator():
    """后台线程：每10秒写一条用户记录 + Redis 计数"""
    time.sleep(5)
    while True:
        time.sleep(10)
        cur.execute("INSERT INTO users (name) VALUES (%s)", (f"user_{now}",))
        rc().incr("visit_count")

if __name__ == "__main__":
    threading.Thread(target=data_simulator, daemon=True).start()
    app.run(host="0.0.0.0", port=5000)
```

```bash
# 创建 ConfigMap
kubectl delete configmap -n demoapp demo-app --ignore-not-found
kubectl create configmap -n demoapp demo-app --from-file=app.py=/tmp/demo-app.py

# 部署应用
kubectl apply -f demo-app-deployment.yaml
```

**🐛 问题：** Prometheus 采集不到 Demo App 数据
**✅ 解决：** 在 Prometheus ConfigMap 追加采集 job

```yaml
- job_name: 'demo-app'
  kubernetes_sd_configs:
    - role: endpoints
      namespaces:
        names:
          - demoapp
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_name]
      action: keep
      regex: demo-app
```

**🐛 问题：** Nginx 反代 Demo App 502
**💡 原因：** Pod 重启后 port-forward 断了
**✅ 解决：** 重新挂载 port-forward + nginx reload

```bash
kill $(pgrep -f "port-forward.*5000") 2>/dev/null
nohup kubectl port-forward -n demoapp service/demo-app 5000:5000 > /tmp/demoapp-pf.log 2>&1 &
sudo nginx -s reload
```

---

### 3.10 HPA 自动扩容

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: demo-app-hpa
  namespace: demoapp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: demo-app
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

**前提：** 先装 Metrics Server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment -n kube-system metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

**🐛 问题：** HPA 显示 `<unknown>`
**💡 原因：** 没装 Metrics Server

---

### 3.11 GPU 模拟器

**背景：** 服务器没有真实 NVIDIA GPU，编写 Python 模拟器生成兼容 DCGM 格式的指标。

**模拟指标：**

| 指标                   | 说明       | 波动范围       |
| ---------------------- | ---------- | -------------- |
| `dcgm_gpu_utilization` | GPU 利用率 | 正弦波 20%~80% |
| `dcgm_fb_used`         | 显存占用   | 4GB~6GB        |
| `dcgm_gpu_temp`        | GPU 温度   | 跟利用率正相关 |
| `dcgm_power_usage`     | GPU 功率   | 跟利用率正相关 |

```python
from flask import Flask
import random, time, math

app = Flask(__name__)
start_time = time.time()

def generate_gpu_metrics():
    elapsed = time.time() - start_time
    # GPU 利用率：sin 波 + 随机抖动
    gpu_util = 30 + 40 * math.sin(elapsed / 60) + random.uniform(-10, 10)
    gpu_util = max(0, min(100, gpu_util))

    # 显存占用：缓慢升降
    mem_usage = 4096 + 2048 * math.sin(elapsed / 120)

    # GPU 温度
    gpu_temp = 55 + gpu_util * 0.3 + random.uniform(-3, 3)

    return gpu_util, mem_usage, gpu_temp, gpu_power

@app.route("/metrics")
def metrics():
    util, mem, temp, power = generate_gpu_metrics()
    return f"""# HELP dcgm_gpu_utilization GPU utilization rate
# TYPE dcgm_gpu_utilization gauge
dcgm_gpu_utilization{{gpu="0",model="A100-SXM-80GB"}} {util:.1f}
# HELP dcgm_fb_used GPU framebuffer memory used
# TYPE dcgm_fb_used gauge
dcgm_fb_used{{gpu="0"}} {mem:.0f}
# HELP dcgm_gpu_temp GPU temperature
# TYPE dcgm_gpu_temp gauge
dcgm_gpu_temp{{gpu="0"}} {temp:.1f}
"""
```

---

## 四、重启恢复清单

| 组件            | 恢复方式                  |
| --------------- | ------------------------- |
| K8S 集群        | Docker 自动拉起 Kind 容器 |
| MySQL 数据      | hostPath `/data/mysql`    |
| Redis 数据      | hostPath `/data/redis`    |
| Node Exporter   | DaemonSet 自动恢复        |
| Demo App        | Deployment 自动恢复       |
| GPU 模拟器      | Deployment 自动恢复       |
| 端口转发        | crontab @reboot 启动脚本  |
| Nginx 配置      | 宿主机持久文件            |
| Prometheus 配置 | ConfigMap（存储在 etcd）  |

---

## 五、常见问题汇总

### 1️⃣ 镜像拉取

**现象：** Kind 容器内拉不了 docker.io

**解决流程：**

```
宿主机 docker pull
     ↓
docker save → chmod 644
     ↓
docker exec ctr --namespace=k8s.io images import
```

```bash
# 完整命令示例
sudo docker pull mysql:8.0
sudo docker save mysql:8.0 -o /tmp/mysql.tar
sudo chmod 644 /tmp/mysql.tar
sudo docker exec -i --privileged k8s-demo-worker2 ctr --namespace=k8s.io images import --platform linux/amd64 - < /tmp/mysql.tar
```

> **注意：** 多架构镜像需加 `--platform linux/amd64`

### 2️⃣ PVC 绑定异常

| 状态        | 原因                    | 解决                                                         |
| ----------- | ----------------------- | ------------------------------------------------------------ |
| Pending     | storageClassName 不匹配 | PVC 指定 `volumeName` + `storageClassName: ""`               |
| Terminating | finalizers 残留         | `kubectl patch pvc ... -p '{"metadata":{"finalizers":null}}'` |

### 3️⃣ Prometheus 采集不到

**排查顺序：**

1. Pod 有没有 `prometheus.io/scrape: true` 注解？
2. Prometheus 配置有没有 `kubernetes_sd_configs`？
3. ServiceAccount 有没有对应的 RBAC 权限？
4. Prometheus 有没有重启加载新配置？
