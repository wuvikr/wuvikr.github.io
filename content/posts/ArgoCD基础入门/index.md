+++
date = '2026-10-10T09:33:28+08:00'
draft = false
title = 'ArgoCD 基础入门'
categories = ['DevOps']
tags = ['ArgoCD', 'GitOps', 'K8s', 'CICD']
+++

# 1. 什么是 ArgoCD

[ArgoCD](https://argo-cd.readthedocs.io/en/stable/) 是 CNCF 毕业级项目，面向 Kubernetes 的**声明式 GitOps 持续交付工具**。

GitOps 核心思想：**Git 仓库作为应用配置的唯一可信源**。ArgoCD 持续监听 Git 仓库内定义的应用目标状态，对比集群内资源的实际运行状态，自动完成应用部署、版本更新与故障回滚。

ArgoCD 原生支持多种配置编排方式：Helm Chart、Kustomize、Jsonnet、Ksonnet，以及原生 YAML/JSON Kubernetes 资源清单。

# 2. 架构原理

ArgoCD 以 Kubernetes 控制器形态运行，持续对应用做状态巡检：

1. 拉取 Git 仓库中声明的**期望状态（Target State）**
2. 采集集群内资源**实际运行状态（Live State）**
3. 对比两者差异，不一致时标记为 `OutOfSync`（不同步）
4. 可视化展示资源差异，支持**手动同步 / 自动同步**，将集群状态收敛到 Git 定义的目标状态

Git 仓库中修改清单后，ArgoCD 会感知变更并同步至目标集群，实现“改 Git 即发布”。

具体工作流程参见下面的图片：
![argocd工作流程图](./argocd工作流程示意图.png)

**核心组件**:

| 组件 | 核心作用 |
| :---: | :---: |
| `argocd-server` | ArgoCD API 服务，提供 REST API、Web UI，处理认证鉴权 |
| `argocd-repo-server` | Git 仓库管理服务，缓存仓库代码、渲染 Helm/Kustomize 生成K8s清单 |
| `argocd-application-controller` | 应用控制器，持续做状态比对，执行同步、健康检查 |
| `argocd-applicationset-controller` | ApplicationSet控制器，批量、模板化管理多环境/多集群 Application |
| `argocd-redis` | 缓存组件，存储仓库缓存、应用状态信息 |
| `argocd-dex-server` | 可选，Dex 身份代理，对接OIDC、LDAP等外部身份源 |
| `argocd-notifications-controller` | 可选，通知控制器，同步状态变更推送至邮件、Slack、Webhook等 |

# 3. 部署
部署前建议查阅[官方版本兼容矩阵](https://argo-cd.readthedocs.io/en/stable/operator-manual/installation/#supported-versions)，选择与K8s集群匹配的ArgoCD版本。

## 3.1 YAML 清单直接部署
```bash
# 下载官方安装清单（按需替换版本）
wget "https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.1/manifests/install.yaml"

# 创建命名空间
kubectl create namespace argocd

# 部署ArgoCD资源
kubectl apply -f install.yaml -n argocd
```

## 3.2 Helm Chart 部署（生产推荐）

### 3.2.1 添加 Helm 仓库

```bash
# 添加Argo官方Chart仓库
helm repo add argo "https://argoproj.github.io/argo-helm"

# 更新仓库索引
helm repo update

# 查询所有可用Chart版本
helm search repo argo/argo-cd -l

# 下载Chart包到本地
helm pull argo/argo-cd --untar
```

### 3.2.2 自定义 values-prod.yaml
> 方案说明：为了兼顾简单性和可维护性，这里选择**自建 Ingress、不使用 cert-manager，Ingress 承载自建证书；ArgoCD 后端保持默认自签 HTTPS，不干预 ArgoCD 内部证书与组件间 TLS 通信**。
>
>Ingress 资源单独维护，不依赖 Chart 内置 Ingress 渲染；证书提前生成、创建为 `kubernetes.io/tls` 类型 Secret，仅给 Ingress 使用，ArgoCD 自身证书由 ArgoCD 自动生成管理。

不同版本的 values 文件参数略有不同，以下文件基于`v3.6.1`版本：
```yaml
# ============================================================================
# Argo CD 生产环境 values（模板）
#   前置  : 1) 确认 chart 与 ArgoCD 版本
#           2) 渲染审查：helm template argocd ./argo-cd -n argocd -f values-prod.yaml | less
#           3) 变更对比：helm diff upgrade argocd ./argo-cd -n argocd -f values-prod.yaml
# ============================================================================

global:
  domain: argocd.wuvikr.top          # 全局域名：ingress / url / SSO 回调基准

  image:
    repository: quay.io/argoproj/argocd
    tag: "v3.6.1"                    # 生产环境建议固定版本，避免 chart 升级时意外滚动升级 argo。
    pullPolicy: IfNotPresent

  # 仅在需要拉取私有镜像时保留，且必须确认该 Secret 已存在于 argocd 命名空间
  imagePullSecrets: []
  # imagePullSecrets:
  #   - name: my-regcred

  logging:                           # [核对] 部分版本日志格式在各组件下（controller.logFormat 等）
    format: json
    level: info

  # revisionHistoryLimit: 5          # [核对] 不确定是否被消费，需要就 grep 确认
  # networkPolicy:                   # [核对] 真正要用才开
  #   enabled: true

crds:
  install: true                      # 集群已预装 CRD 时改 false，避免版本冲突
  keep: true                         # 卸载 release 时保留 CRD，防止误删 Application 数据

nameOverride: argocd
# fullnameOverride: ""               # 同集群多套 Argo CD 时才用
# namespaceOverride: ""

# ============================================================================
# 组件副本与资源（生产 HA 骨架）
#   注意：global.resources 粒度太粗，controller / repo-server 是内存大户，
#         务必按组件单独设置 requests/limits
# ============================================================================
server:
  certificate:
    enabled: false            # 关掉自动渲染 Certificate，稍后手动添加证书
  replicas: 3                 # UI/API，建议 3 副本
  service:
    type: ClusterIP           # 由 ingress 暴露，不直接开 LoadBalancer
  ingress:
    enabled: false            # 关闭 chart 内置ingress，稍后自己创建外部 ingress
  resources:
    requests: { cpu: 500m, memory: 512Mi }
    limits:   { cpu: "2", memory: 2Gi }
  # podDisruptionBudget:             # [核对] 键名随版本可能不同
  #   enabled: true
  #   minAvailable: 2

controller:
  replicas: 3                        # 同步控制器，HA 关键
  resources:
    requests: { cpu: 500m, memory: 1Gi }
    limits:   { cpu: "2", memory: 4Gi }
  metrics:
    enabled: true                    # 生产建议开，对接 Prometheus

repoServer:
  replicas: 3                        # 渲染/拉取仓库，最容易被 OOM 的组件
  resources:
    requests: { cpu: 300m, memory: 1Gi }
    limits:   { cpu: "2", memory: 4Gi }
  # 大 monorepo / 大量 Helm 渲染时优先加内存，必要时配 autoscaling
  # autoscaling:                     # [核对]
  #   enabled: true
  #   minReplicas: 3
  #   maxReplicas: 10

applicationSet:
  replicas: 2                        # 用到 ApplicationSet 才需要多副本
  resources:
    requests: { cpu: 200m, memory: 512Mi }
    limits:   { cpu: "1", memory: 2Gi }

notifications:
  enabled: true                     # 不用通知服务可以关掉，少一个组件

dex:
  # SSO 路线开关：走 Dex 联邦 → true；走直连 OIDC → false（否则 Dex 仍起 sidecar 打架）
  enabled: false
  resources:
    requests: { cpu: 100m, memory: 256Mi }
    limits:   { cpu: 500m, memory: 1Gi }

redis:
  enabled: true                      # 单实例，仅适合非关键场景
  resources:
    requests: { cpu: 100m, memory: 256Mi }
    limits:   { cpu: 500m, memory: 1Gi }
# redis-ha:                          # [核对] 生产建议开 HA Redis 或用 externalRedis
#   enabled: true
# externalRedis:
#   enabled: true
#   host: redis.prod.svc
#   port: 6379

# ============================================================================
# Argo CD 自身配置
#   configs.cm    → argocd-cm        ：UI / SSO / 资源定制 / settings
#   configs.params→ argocd-cmd-params-cm：各组件运行开关（insecure、logLevel…）
#   configs.rbac  → argocd-rbac-cm   ：策略与默认角色
# ============================================================================
configs:
  cm:
    url: https://argocd.wuvikr.top   # 非常关键，ArgoCD 生成的所有链接、回调地址都使用这个地址，必须和 Ingress 域名一致。
    application.instanceLabelKey: argocd.argoproj.io/instance
    timeout.reconciliation: 60s      # 调谐间隔，默认 3 分钟；调小可以更快感知 git 变更，代价是增加 repo-server、controller 负载。

  params:
    # ingress 做 TLS 终止，后端走 HTTP 时才需要开
    # server.insecure: "true"
    controller.log.level: info
    repo.log.level: info
    # application.namespaces: argocd,apps   # 限定 Application 可出现的命名空间（可选）

  rbac:
    # 接 SSO 后必须配策略，否则要么人人 admin、要么谁都进不来
    policy.default: role:readonly
    policy.csv: |
      g, system:cluster-admins, role:admin
      g, devops, role:admin
      p, role:developer, applications, get, */*, allow
      p, role:developer, applications, sync, */*, allow
      g, developers, role:developer
```

### 3.2.3 创建证书和 ingress
- 创建证书secret：
```bash
kubectl create secret tls argocd-server-tls -n argocd \
    --cert=./tls.crt \
    --key=./tls.key
```

- **创建 ingress**：
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server
  namespace: argocd
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
      - argocd.wuvikr.top
      secretName: argocd-ingress-tls        # 边缘 TLS（浏览器↔nginx）用的证书
  rules:
    - host: argocd.wuvikr.top
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  number: 443                                # ← 443，不是 80

```

### 3.2.4 执行安装
**校验**：
```bash
# 语法校验
helm lint . -f values-prod.yaml

# 模板渲染
helm template argocd . -n argocd -f values-prod.yaml

# 连接 API Server 模拟校验
helm install argocd . -n argocd --create-namespace \
  -f values-prod.yaml --dry-run=server --debug
```
**安装**：
```bash
helm upgrade --install argocd . -n argocd \
    --create-namespace -f values.yaml \
    --rollback-on-failure \
    --timeout 10m --wait
```

参数说明：

- `--dry-run=server`：会连接 API Server 做校验但不落库，能提前暴露 CRD 缺失、字段 schema 不合法、admission webhook 拒绝、命名空间已存在等问题。
- `helm upgrade --install`：统一执行升级或安装操作。如果 `argocd` Release 已存在，则执行升级；否则执行全新安装。
- `argocd`：指定 Helm Release 的名称。
- `.`：指定要部署的 Chart 来源为当前目录。
- `-n argocd`：将资源部署到 `argocd` 命名空间。
- `--create-namespace`：如果 `argocd` 命名空间不存在，则自动创建。
- `-f values.yaml`：加载 `values.yaml` 中的自定义配置值。
- `--rollback-on-failure`：升级失败时自动回滚到上一个可用版本。
- `--timeout 10m`：将操作超时时间设置为 10 分钟。
- `--wait`：等待相关资源、PVC 和 Pod 达到就绪状态后再完成部署。

## 3.3 获取 Admin 初始密码
默认管理员账号：`admin`
```bash
# 方式1：从Secret解析密码
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo

# 方式2：argocd CLI获取
argocd admin initial-password -n argocd
```

## 3.4 ArgoCD 客户端 CLI

[Github 下载地址](https://github.com/argoproj/argo-cd/releases)
[官方安装文档](https://argo-cd.readthedocs.io/en/stable/cli_installation/)

```bash
# github 下载
wget "https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64"
# 国内镜像加速
wget "https://gh-proxy.org/https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64"

# 赋予执行权限并放入PATH
chmod +x argocd-linux-amd64
mv argocd-linux-amd64 /usr/local/bin/argocd

# 登录ArgoCD服务端
argocd login argocd.wuvikr.top --username admin --password 'YWDGJ0GLYGNfLynq'

# 修改admin密码（生产必做）
argocd account update-password
```
**常用 CLI 命令**:

```bash
# 查看已接入集群列表
argocd cluster list

# 添加目标集群到ArgoCD管理
argocd cluster add

# 添加SSH协议私有Git仓库
argocd repo add git@gitlab.com:wuvikr-devops/argoapp.git \
  --insecure-ignore-host-key \
  --ssh-private-key-path /root/.ssh/id_rsa
```

# 4. GitOps 上手实战：部署Nginx应用
Git 仓库存放 Kustomize 清单，ArgoCD 自动同步到 K8s 集群。

## 4.1 仓库目录结构（Git仓库）

```bash
argo-apps/
└── nginx/
    ├── kustomization.yaml
    ├── deployment.yaml
    └── service.yaml
```

`kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```

`deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
      - name: nginx
        image: harbor.wuvikr.top/k8s/nginx:1.25
        ports:
        - containerPort: 80
```

`service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo
  namespace: demo
spec:
  selector:
    app: nginx-demo
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
```

## 4.2 创建 ArgoCD Application CR
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-demo
  namespace: argocd
spec:
  # 目标集群与命名空间
  destination:
    server: https://kubernetes.default.svc
    namespace: demo
  # 源：Git仓库地址与路径
  source:
    repoURL: git@gitlab.com:wuvikr-devops/argoapp.git
    targetRevision: main
    path: nginx
  # 同步策略
  syncPolicy:
    automated:
      prune: true # 删除Git中移除的资源
      selfHeal: true # 集群资源被手动篡改，自动修复回Git状态
    syncOptions:
      - CreateNamespace=true # 不存在命名空间则自动创建
```

应用部署命令：
```bash
kubectl apply -f nginx-app.yaml

# 查看应用状态
argocd app get nginx-demo

# 手动触发同步
argocd app sync nginx-demo
```
测试流程：修改 Git 仓库内 deployment 镜像版本，提交推送 → ArgoCD 检测变更 → 自动滚动更新集群 Nginx。

回滚：Git仓库恢复旧版本清单提交，ArgoCD自动回滚，或者CLI执行 `argocd app rollback nginx-demo`


# 5. 生产环境最佳实践

1. **权限安全**：
   - 禁用 admin 账号日常使用，对接 Dex+OIDC/LDAP，基于 RBAC 分配权限；
   - ArgoCD ServiceAccount 最小权限原则，不要给 cluster-admin；
   - 私有 Git 仓库使用 SSH 密钥或者 Secret 凭证，禁止明文密码写在 yaml。
2. **同步策略规范**：
   - 生产环境**不建议直接开启自动同步**，可使用手动同步+人工评审；测试环境开启`automated`；
   - `prune=true`谨慎开启，开启后Git删除资源会同步删除集群资源；
   - 设置合理的`appResyncPeriod`，不要过小，避免频繁API请求压集群。
3. **镜像与仓库**：
   - 镜像统一推送到私有 Harbor 仓库，清单内全部使用 Harbor 内网地址；
   - 遵循 GitOps 最佳实践，将应用源码仓库与 Kubernetes 清单配置仓库分开，互不影响。
4. **流水线逻辑**：推荐使用 GitOps 分层模型，即 **CI负责构建 + 镜像扫描，ArgoCD 负责部署**；
4. **高可用与存储**：
   - 生产部署使用 HA 模式，多副本argocd-server、application-controller；
   - Redis 必须开启持久化，使用集群可用 StorageClass，防止缓存丢失；
   - ArgoCD 数据库定期备份。
5. **告警与可观测**：
   - 开启`argocd-notifications`，应用OutOfSync、同步失败推送告警；
   - 接入Prometheus采集ArgoCD指标，Grafana配置大盘监控同步状态；
   - 所有变更保留Git提交记录，审计追溯发布历史。
6. **多环境管理**
   - 推荐使用`ApplicationSet`做多环境（dev/test/prod）批量管理，避免重复编写大量Application资源；
   - 环境隔离：不同环境使用独立K8s命名空间或独立集群，Git仓库目录按环境划分。


# 参考链接

1. ArgoCD 官方文档：https://argo-cd.readthedocs.io/en/stable/
2. ArgoCD Helm Chart：https://github.com/argoproj/argo-helm
3. GitOps 官方原则：https://opengitops.dev/
