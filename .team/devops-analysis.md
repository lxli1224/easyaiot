# EasyAIoT 部署运维分析报告

> 生成日期: 2026-06-01  
> 分析范围: Docker 编排、部署脚本、Dockerfile、平台部署文档

---

## 目录

1. [整体架构概览](#1-整体架构概览)
2. [各模块 Docker 编排分析](#2-各模块-docker-编排分析)
3. [构建流水线与 Dockerfile 分析](#3-构建流水线与-dockerfile-分析)
4. [部署脚本分析](#4-部署脚本分析)
5. [RK3588 边缘部署适配分析](#5-rk3588-边缘部署适配分析)
6. [统一日志方案](#6-统一日志方案)
7. [监控告警体系建设方案](#7-监控告警体系建设方案)
8. [一键部署优化建议](#8-一键部署优化建议)
9. [风险与改进项汇总](#9-风险与改进项汇总)

---

## 1. 整体架构概览

### 1.1 项目结构

```
easyaiot-main/
├── .scripts/docker/          # 中间件基础服务 (Docker Compose)
│   ├── docker-compose.yml    # 15个中间件容器编排
│   ├── install_middleware_linux.sh  # 中间件部署脚本 (~6600行)
│   └── *.sh                  # 辅助脚本 (fix_*, diagnose_*, etc.)
│
├── DEVICE/                   # Java Spring Cloud 微服务 (12子模块)
│   ├── Dockerfile            # 多阶段 multi-target 构建
│   ├── Dockerfile.base       # 第一阶段 Maven 构建
│   ├── docker-compose.yml    # 12个Java微服务编排
│   └── install_linux.sh
│
├── AI/                       # Python AI 推理服务
│   ├── Dockerfile            # GPU镜像, PyTorch 2.9
│   ├── Dockerfile.arm        # ARM64镜像, manylinuxaarch64-builder
│   ├── docker-compose.yaml   # 2个服务 (ai-service + auto-labeling)
│   └── install_linux.sh / install_linux_arm.sh
│
├── VIDEO/                    # Python 视频处理服务
│   ├── Dockerfile            # GPU镜像, PyTorch 2.9
│   ├── Dockerfile.arm        # ARM64镜像
│   ├── docker-compose.yaml   # 1个主服务 + 3个子服务
│   └── install_linux.sh / install_linux_arm.sh
│
├── WEB/                      # Vue 3 前端
│   ├── Dockerfile            # pnpm + nginx 多阶段构建
│   ├── docker-compose.yaml
│   └── install_linux.sh
│
├── TASK/                     # C++ 底层任务 (cpp-httplib)
│   └── 3rdparty/cpp-httplib/  # 单 Dockerfile
│
├── install_linux.sh          # 统一入口脚本 (x86_64)
└── install_linux_arm.sh      # 统一入口脚本 (ARM)
```

### 1.2 部署总览

| 模块 | 技术栈 | 服务数 | 网络模式 | 基础镜像 | 架构 |
|------|--------|--------|----------|----------|------|
| **中间件 (15)** | Docker Compose | 15 | bridge | 官方镜像 | amd64/arm64 |
| **DEVICE (12)** | Java 21 + Spring Cloud | 12 | **host** + bridge 混合 | bellsoft/liberica-openjdk:21 | amd64 |
| **AI (2)** | Python + PyTorch 2.9 | 2 | **host** | pytorch/pytorch:2.9.0-cuda12.8 | amd64 + arm64 |
| **VIDEO (4)** | Python + PyTorch 2.9 | 4 | **host** | pytorch/pytorch:2.9.0-cuda12.8 | amd64 + arm64 |
| **WEB (1)** | Vue 3 + nginx | 1 | bridge | nginx:1.29.2-alpine | amd64/arm64 |

### 1.3 部署依赖关系

```
install_linux.sh
├── 1. 检查 Docker + Docker Compose
├── 2. 创建统一网络 easyaiot-network
├── 3. 中间件 (Nacos → PostgreSQL → TDengine → Redis → Kafka → MinIO → Milvus → SRS → ...)
│   └── 子脚本: install_middleware_linux.sh
├── 4. DEVICE (iot-gateway → iot-system → iot-infra → iot-* → ...)
│   └── 子脚本: DEVICE/install_linux.sh
├── 5. AI (ai-service + auto-labeling)
│   └── 子脚本: AI/install_linux.sh 或 install_linux_arm.sh
├── 6. VIDEO (video-service + frame-extractor + pusher + sorter)
│   └── 子脚本: VIDEO/install_linux.sh 或 install_linux_arm.sh
└── 7. WEB (web-service)
    └── 子脚本: WEB/install_linux.sh
```

---

## 2. 各模块 Docker 编排分析

### 2.1 中间件编排 (`.scripts/docker/docker-compose.yml`)

#### 服务清单 (15个容器)

| 服务名 | 镜像 | 端口 | 关键配置 |
|--------|------|------|----------|
| Nacos | nacos/nacos-server:v2.5.1 | 8848, 9848, 9849 | 鉴权令牌, JVM 512m |
| PostgresSQL-init | postgres:18 | - | 一次性初始化容器 |
| PostgresSQL | postgres:18 | 5432 | 自定义 entrypoint, root 启动再降权, max_connections=10240 |
| TDengine | tdengine/tsdb:3.3.8.4 | 6030, 6041, 6060, 6043-6049 | privileged, nofile=65536 |
| TDengine-init | tdengine/tdengine:3.3.0.0 | - | 健康依赖初始化 |
| Redis | redis:7.4.8 | 6379 | 密码, AOF, maxclients=10000, allkeys-lru |
| Kafka | apache/kafka:3.8.0 | 9092-9094 | KRaft 模式, 64分区, 大消息体 |
| MinIO | minio/minio:RELEASE.2025-04-22 | 9000, 9001 | 控制台 + API |
| Milvus | milvusdb/milvus:v2.6.0 | 19530, 9091 | 单机 standalone, 内嵌 etcd |
| SRS | ossrs/srs:5 | 1935, 1985, 8000 | **host 网络模式** |
| NodeRED | nodered/node-red:latest | 1880 | user: 1000:1000 |
| EMQX | emqx/emqx:5.8.7 | 1883, 8883, 8083, 8084, 18083 | 静态集群, 密码 |
| ZLMediaKit | zlmediakit/zlmediakit:master | 6080, 4443, 10935, 5540, 10000, 8001, 9002, 10001-10003, 30000-30500 | 多协议, RSS 端口范围 |
| GPUStack | gpustack/gpustack:v2.1.2 | 10180, 10161 | 挂载 docker.sock |
| Dify | (独立 compose 部署) | 10190 | LLM 应用平台 |

#### 优点
- ✅ **健康检查全覆盖**: 每个服务都有 healthcheck
- ✅ **依赖顺序明确**: TDengine-init 依赖 TDengine health
- ✅ **权限修复完备**: PostgreSQL-init 容器、自定义 entrypoint、TDengine entrypoint 都做了权限修复
- ✅ **SRS/Dify/GPUStack 统一管理**: 纳入同一编排体系
- ✅ **Kafka 多监听器策略**: INTERNAL/EXTERNAL/CONTROLLER 分离

#### 问题与建议

**问题 2.1.1 — 数据持久化绑定目录不足**  
- PostgreSQL, TDengine, Redis, Kafka 等使用 `./{name}_data` 绑定挂载到工作目录
- 生产环境建议使用命名卷 (named volumes) 或独立数据盘绑定

**建议 2.1.2 — SRS host 网络模式的替代方案**  
SRS 使用 host 网络模式是因为需要映射大量 UDP 端口。建议评估 macvlan 或专用 bridge + 端口映射，避免 host 模式带来的端口冲突风险。

**问题 2.1.3 — PostgresSQL 密码硬编码**  
密码 `iot45722414822` 等敏感信息在 docker-compose.yml 中明文硬编码，应使用 Docker secrets 或 .env 文件注入。

**问题 2.1.4 — PostgreSQL 需 root 启动**  
```
user: "0:0"
entrypoint: ["/bin/bash", "/postgresql-entrypoint.sh"]
```
这种 root 启动再降权模式增加了攻击面，建议直接在 Dockerfile 中预修复权限。

### 2.2 DEVICE 微服务编排 (`DEVICE/docker-compose.yml`)

#### 服务清单 (12个微服务)

| 服务 | 端口 | 网络模式 | 健康检查 |
|------|------|----------|----------|
| iot-gateway | 48080 | **host** | - |
| iot-system | 48099 | bridge | ✅ /actuator/health |
| iot-infra | 48082 | bridge | ✅ /actuator/health |
| iot-device | 48083 | bridge | ✅ /actuator/health |
| iot-dataset | 48087 | bridge | ✅ |
| iot-file | 48090 | bridge | - |
| iot-tdengine | 48091 | bridge | - |
| iot-sink | 48092 | bridge | - |
| iot-message | 48093 | bridge | - |
| iot-gb28181 | 48088 | bridge | - |
| … (更多子模块) | | | |

#### 优点
- ✅ **多阶段构建分离**: Dockerfile.base (Maven 编译) + 各模块 Dockerfile (运行时)
- ✅ **build-cache 机制**: 宿主机 `.build-cache/device/m2/repository` 挂载复用 Maven 缓存
- ✅ **SkyWalking 预留**: 注释中准备好了 APM 接入参数
- ✅ **depends_on + condition: service_healthy**: 服务间依赖按健康检查等待

#### 问题与建议

**问题 2.2.1 — Gateway 使用 host 网络模式，其余使用 bridge**  
iot-gateway 使用 host 网络直接访问宿主机端口，而其他微服务使用 bridge 通过 Nacos:8848 等服务名通信。这种混合模式增加了网络排查复杂度。

**建议**: 将 iot-gateway 也迁移到 bridge 网络，通过 extra_hosts 或内部 DNS 解析中间件。

**问题 2.2.2 — 大量环境变量硬编码**  
每个服务的环境变量（数据库连接串、Redis 密码等）直接在 docker-compose.yml 中硬编码。Docker Compose 本身支持 `env_file` 引用，DEVICE 未使用此机制。

**建议**: 定义全局 `.env.docker` 文件供所有 DEVICE 服务引用。

**问题 2.2.3 — 日志挂载路径不一致**  
```yaml
volumes:
  - ${HOME}/docker/iot-device/logs:/root/logs/
```
不同模块的日志路径不同，且依赖 `${HOME}` 环境变量，首次部署容易漏配。

**建议**: 统一日志挂载基路径，或使用 Docker 的 `docker logs` 驱动输出。

### 2.3 AI/VIDEO 服务编排

#### 优点
- ✅ **离线 pip 安装支持**: OFFLINE_MODE 和 pip-wheels 离线包
- ✅ **BuildKit cache mount**: apt 和 pip 缓存跨构建复用
- ✅ **GPU 支持**: `runtime: nvidia` 注释就绪，安装脚本自动检测启用
- ✅ **AI + auto-labeling 统一编排在一个 compose 中**
- ✅ **VIDEO 服务拆分为4个子服务**: main + frame-extractor + pusher + sorter

#### 问题与建议

**问题 2.3.1 — AI/VIDEO 使用 host 网络模式的深层问题**  
AI 和 VIDEO 两个模块都使用 `network_mode: host`，原因是为了 ONVIF 设备发现和 SRS 访问。但 host 网络模式：
1. 丧失了 Docker 网络隔离能力
2. 端口冲突风险（多个服务都需要并发端口）
3. 容器间通信只能通过宿主机 IP 而非服务名

**建议**: 评估 macvlan / ipvlan 或 Docker 的 `--network host` 替代方案——对于 ONVIF，可以考虑使用宿主机上的独立 discovery agent；对于 SRS 录像访问，可通过 NFS 或卷共享。

**问题 2.3.2 — AI 服务 .env.docker 包含密码**  
AI 模块的 `.env.docker` 包含 Nacos、MinIO、Redis 等明文密码，`.env.arch` 指定的 `BASE_IMAGE` 也与 `Dockerfile` 不协同。

**建议**: 使用 Docker secrets 或 HashiCorp Vault 管理敏感配置。

### 2.4 WEB 前端编排

#### 优点
- ✅ **pnpm 缓存 mount**: `/pnpm/store` 复用，构建加速
- ✅ **CACHE_BUST ARG**: 支持强制重新构建
- ✅ **npm 镜像源配置**: `registry.npmmirror.com`
- ✅ **nginx 多阶段**: builder → nginx runtime，体积最小化

#### 问题与建议

**问题 2.4.1 — extra_hosts 手动配置风险**  
```yaml
extra_hosts:
  - "gateway:host-gateway"
  - "video-host:host-gateway"
  - "ai-host:host-gateway"
  - "srs-host:host-gateway"
```
注释中还有大量手动 IP 配置示例。当宿主机 IP 变更或 Docker 网络变化时，nginx 反向代理会 499 错误。

**建议**: 
- 在 WEB 容器中使用 DNS 服务发现替代 extra_hosts
- 或在容器启动脚本中动态获取宿主机 IP 并写入 /etc/hosts

---

## 3. 构建流水线与 Dockerfile 分析

### 3.1 DEVICE 多阶段构建

```
Dockerfile.base (Maven 包装+编译)
  └─→ builder 阶段: 生成所有 *.jar
  └─→ output 阶段: 收集 Jar 到 /target/jars/
  
Dockerfile (multi-target 运行时封装)
  ├── builder 阶段: 同上（一体构建）
  └── runtime-base → iot-gateway | iot-system | iot-xxx
      每个 target:
      - COPY --from=builder JAR
      - 设置 SERVER_PORT
      - HEALTHCHECK + curl
      - USER appuser (非 root)
      - EXPOSE + ENTRYPOINT ["java -jar"]
```

#### 优点
- ✅ `bellsoft/liberica-openjdk-rocky:21.0.8-cds` 作为运行时基础——CDS (Class Data Sharing) 加速 JVM 启动
- ✅ 非 root 用户运行 (USER appuser)
- ✅ 完善的 JVM 参数和健康检查

#### 问题

**问题 3.1.1 — Dockerfile.base 的 `cp -a` 缓存回写**  
```dockerfile
RUN --mount=type=bind,from=maven-repo,source=.,target=/m2/host-cache,rw \
    mvn ... package && \
    cp -a /m2/host-cache/. /m2/repository/
```
`cp -a` 将宿主机缓存整体写入镜像层，导致 builder 镜像膨胀。建议分析是否需要保留完整 .m2 仓库。

**问题 3.1.2 — 子模块 Dockerfile 重复**  
DEVICE/ 下 12 个目录各有一个独立的 Dockerfile，逻辑几乎完全一致（仅 JAR 路径和端口不同）。

**建议**: 集中为 `Dockerfile.modules` 并通过 `docker build --target` 参数选择模块。

### 3.2 AI/VIDEO Dockerfile 分析

#### 优点
- ✅ **共享 apt 缓存 ID**: AI 和 VIDEO 使用相同的 `apt-cache-ai-video-devel` ID，构建一次缓存两模块受益
- ✅ **离线包 + 在线源双模式**: OFFLINE_MODE=1 使用本地 wheel，否则 fallback 清华 PyPI
- ✅ **架构区分**: `Dockerfile` (amd64 GPU) 和 `Dockerfile.arm` (arm64) 分离

#### 问题

**问题 3.2.1 — AI/VIDEO 基础镜像体积巨大**  
`pytorch/pytorch:2.9.0-cuda12.8-cudnn9-devel` 约 6-8 GB。安装的 apt 包清单中 `vim`、`htop`、`x11-apps`、`libgl1-mesa-glx` 等对生产运行环境非必需。  

**建议**: 拆分为 devel 构建阶段和 slim 运行阶段，运行时使用 `pytorch/pytorch:2.9.0-cuda12.8-cudnn9-runtime`。

**问题 3.2.2 — Dockerfile.arm 使用 manylinuxaarch64-builder 的风险**  
`pytorch/manylinuxaarch64-builder:cuda12.9` 是基于 CentOS 的构建镜像，仅用于编译 wheel，不适合作为运行镜像。Dockerfile.arm 在最终阶段未切换到 slim 运行镜像。

**建议**: ARM 构建也拆分两阶段：builder (manylinuxaarch64) → runtime (arm64v8/pytorch-runtime 或 Ubuntu-arm64)。

### 3.3 WEB Dockerfile

**优点**: ✅ pnpm store cache mount, ✅ CACHE_BUST arg, ✅ nginx 1.29.2-alpine 极小运行镜像

**建议 3.3.1**: 当前 `pnpm fetch → pnpm install → pnpm run build` 三步可合并，避免重复层。但当前设计利用了 DOCKER 层缓存，可以保留。

---

## 4. 部署脚本分析

### 4.1 统一入口脚本 (`install_linux.sh` / `install_linux_arm.sh`)

**规模**: 主脚本约 900 行，各平台变体间有大量代码重复。

#### 优点
- ✅ **模块化执行**: 按 `MODULES=(.scripts/docker DEVICE AI VIDEO WEB)` 顺序安装
- ✅ **完善的预检**: Docker 版本检查、Docker Compose 版本检查、权限检测、systemd 诊断
- ✅ **IP 自动检测**: `detect_host_ip()` 多策略探测宿主机 IP
- ✅ **RTP 端口预留**: `configure_rtp_port_reservation()` 固化 30000-30500
- ✅ **一键全生命周期**: install/start/stop/restart/status/logs/build/clean/update/verify/check
- ✅ **日志完备**: 每次执行记录时间戳日志到 `.scripts/docker/logs/`
- ✅ **Docker 镜像源配置**: 自动设置 `docker.1ms.run` 镜像源（Python 精确检查）
- ✅ **网络自动修复**: 检测 easyaiot-network 异常时自动重建
- ✅ **CRLF 修复**: 自动修复 Windows 换行符问题

#### 问题

**问题 4.1.1 — 脚本间代码大量重复**  
- `install_linux.sh` (900行) 和 `install_linux_arm.sh` (950行) 有约 80% 相同代码
- 各模块独立的 `install_linux.sh` 也有大量重复逻辑

**建议**: 提取公共函数库到 `.scripts/lib/common.sh`：
```bash
# .scripts/lib/common.sh
source .scripts/lib/colors.sh
source .scripts/lib/docker_check.sh
source .scripts/lib/logging.sh
source .scripts/lib/network.sh
```

**问题 4.1.2 — ARM 脚本的特殊处理逻辑分散**  
ARM 版本对 AI/VIDEO 使用 `install_linux_arm.sh`，对其他模块用标准版本。逻辑分布在条件判断中：

```bash
if [ "$module" = "AI" ] || [ "$module" = "VIDEO" ]; then
    # use install_linux_arm.sh
fi
```

**建议**: 统一为带架构参数的单一脚本：
```bash
./install_linux.sh --arch arm64 install
```

**问题 4.1.3 — 等待基础服务是顺序阻塞的**  
`wait_for_base_services()` 依次等待 PostgreSQL → Nacos → Redis，串行 150+ 秒。如果某服务卡住，整个部署流程阻塞。

**建议**: 使用 `wait-for-it.sh` 并行等待多个服务，设定统一超时:
```bash
wait-for-it.sh postgres-server:5432 -t 60 &
wait-for-it.sh nacos-server:8848 -t 60 &
wait-for-it.sh redis-server:6379 -t 30 &
wait
```

**问题 4.1.4 — 清理操作的确认不够严格**  
`clean_all()` 仅单次 `read -r response` 确认，建议使用二次确认或 `--force` 模式。

### 4.2 中间件部署脚本 (`install_middleware_linux.sh`)

**规模**: ~6600 行（最长的脚本）

#### 优点
- ✅ GPUStack Worker 自动注册：API token 动态获取 → 注册本地 Worker
- ✅ Dify 独立 compose 部署：完整的 docker-compose.yaml 下载和配置
- ✅ 多系统架构兼容：x86 + arm64 条件判断

#### 问题

**问题 4.2.1 — 脚本过长，可维护性差**  
6600 行的 bash 脚本已经超出合理维护范围。建议拆分为：
- `install_middleware_linux.sh` — 入口
- `install_gpustack.sh` — GPUStack 相关 (约 600 行)
- `install_dify.sh` — Dify 相关 (约 800 行)

**问题 4.2.2 — 中间件日志独立但不统一**  
主日志 + GPUStack 日志 + Dify 日志三个独立文件，排查问题时需要查看多个日志。

**建议**: 使用统一的日志工具（如 `logrotate`）将所有日志汇集，或使用 ELK/Fluentd 集中采集。

### 4.3 业务模块部署脚本 (`install_business_linux.sh`)

**优点**: 
- ✅ 支持模块选择（`-m DEVICE,WEB`）
- ✅ 支持 `clean-all` 完全清理（含 DEVICE 镜像）
- ✅ 支持 `--continue-on-error` 容错模式
- ✅ 自动依赖顺序执行

---

## 5. RK3588 边缘部署适配分析

### 5.1 当前支持情况

| 能力 | 状态 | 说明 |
|------|------|------|
| ARM64 镜像 | ✅ | `Dockerfile.arm` 使用 manylinuxaarch64-builder |
| AI 推理 ARM | ✅ | PyTorch 2.1.0-cpu 基础镜像 (.env.arch) |
| VIDEO 处理 ARM | ✅ | 自定义 ffmpeg ARM64 静态编译 |
| GPU/算力管理 | ✅ | GPUStack 支持 arm64 worker |
| TDengine ARM | ✅ | tdengine/tsdb:3.3.8.4 多架构镜像 |
| NPU 加速 (RK3588) | ❌ | 无 RKNN 工具链集成 |
| 硬件编解码 | ❌ | 无 MPP/RGA 库集成 |

### 5.2 RK3588 适配建议

**建议 5.2.1 — 集成 RKNN 工具链**

RK3588 的 6 TOPS NPU 需要通过 RKNN Toolkit 使用。当前 `.env.arch` 指定 `pytorch/pytorch:2.1.0-cpu`，但未集成 RKNN。

```dockerfile
# RK3588 专属 Dockerfile (Dockerfile.rk3588)
FROM arm64v8/ubuntu:22.04 AS rknn-runtime

# 安装 RKNN Runtime
COPY rknn-toolkit2/rknpu2_1.6.0 /opt/rknpu2
RUN echo "/opt/rknpu2/lib" > /etc/ld.so.conf.d/rknpu2.conf && ldconfig

# 安装 RK3588 MPP (硬件编解码)
COPY rk-mpp/rkmpp /opt/rkmpp
```

**建议 5.2.2 — RK3588 边缘部署的限制**

| 资源项 | 推荐配置 | 说明 |
|--------|----------|------|
| 内存 | ≥ 16 GB | 12 个中间件 + 业务服务需要 |
| 存储 | ≥ 128 GB | Docker 镜像 + 数据 |
| NPU 内存 | 动态分配 | 通过 `rknn_server` 配置 |
| 网络 | 千兆以太网 | 视频流传输要求 |

**建议 5.2.3 — RK3588 裁剪部署方案**

对于 RK3588 边缘节点，建议简化部署栈：
1. **最小中间件**: Redis + Kafka + MinIO (去除 Nacos/PostgreSQL/Milvus/GPUStack)
2. **核心服务**: VIDEO 视频分析 + AI 轻量推理
3. **数据回传**: 通过 MinIO Client (mc) 回传云端

---

## 6. 统一日志方案

### 6.1 当前日志现状

| 模块 | 日志方式 | 位置 | 问题 |
|------|----------|------|------|
| 中间件 | Docker json-file driver | `docker logs` | 日志轮转配置不全 |
| DEVICE | 文件挂载 `${HOME}/docker/iot-device/logs` | 宿主机目录 | 路径分散 |
| AI | Docker json-file driver (max-size 10m, max-file 3) | `docker logs` | 无持久化 |
| VIDEO | Docker json-file driver | `docker logs` | 无持久化 |
| WEB | `docker logs` + `/app/logs` | 容器 + 文件 | 两路重复 |
| 部署脚本 | 文本文件 `logs/*.log` | `.scripts/docker/logs/` | 无轮转 |

### 6.2 建议方案：ELK/EFK  + Docker 日志驱动

```
                        ├─→ Filebeat / fluent-bit → Elasticsearch → Kibana
                        │             (容器内 DaemonSet/K8s)
所有容器日志 ───────────┤
                        │
                        └─→ docker logs (本地调试)
```

**实施步骤**:

1. **统一 Docker 日志配置**
```yaml
# 在 docker-compose.yml 顶层的 logging 中设置
x-logging: &default-logging
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "5"
    tag: "{{.Name}}/{{.ImageName}}"  # 明确标识来源
```

2. **部署 Fluentd 日志采集容器**
```yaml
fluentd:
  image: fluent/fluentd:v1.18
  container_name: fluentd
  volumes:
    - ./fluentd/conf:/fluentd/etc
    - ./fluentd/log:/fluentd/log
  ports:
    - "24224:24224"
```

3. **日志结构化要求**

建议各服务输出 JSON 格式日志：
```json
{"timestamp":"2026-06-01T12:00:00Z","level":"INFO","service":"iot-gateway","module":"auth","message":"用户登录成功","user_id":"u123","request_id":"req-abc"}
```

4. **日志轮转策略**

| 日志类型 | 保留策略 | 压缩 |
|----------|----------|------|
| 访问日志 (nginx) | 7天 | gzip |
| 业务日志 (Java/Python) | 30天 | gzip |
| 系统日志 (Docker) | 7天 | 轮转 |
| 部署日志 | 90天 | gzip |

---

## 7. 监控告警体系建设方案

### 7.1 建议架构

```
                    ┌─────────────┐
                    │   Grafana    │ ← 可视化仪表板
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              │                         │
        ┌─────┴─────┐           ┌───────┴───────┐
        │ Prometheus │           │  AlertManager │
        └─────┬─────┘           └───────┬───────┘
              │                         │
    ┌─────────┼─────────┐              │
    │         │         │              │
  cAdvisor  Node-Exporter  Blackbox-Exporter  ... → 通知渠道
  (容器指标)  (主机指标)   (端点探测)          (钉钉/飞书/邮件)
```

### 7.2 组件部署

**建议 7.2.1 — 添加 Prometheus + Grafana 到中间件编排**

```yaml
# .scripts/docker/prometheus/docker-compose.yml
services:
  prometheus:
    image: prom/prometheus:v2.55.0
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:11.1.0
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=basiclab@iotmonitor
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3000:3000"

  node-exporter:
    image: prom/node-exporter:v1.8.0
    network_mode: host
    privileged: true
    
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.49.1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /sys:/sys
    privileged: true
```

### 7.3 关键监控指标

| 指标类别 | 具体指标 | 告警阈值 | 严重级别 |
|----------|----------|----------|----------|
| **CPU** | node_cpu_seconds_total | > 80%持续5min | WARNING |
| **内存** | node_memory_MemAvailable_bytes | < 2GB | CRITICAL |
| **磁盘** | node_filesystem_avail_bytes | < 10% | CRITICAL |
| **容器** | container_cpu_usage_seconds_total | 各服务 > 90% | WARNING |
| **Nacos** | 服务注册数 | 异常波动 | WARNING |
| **Kafka** | kafka_server_BrokerTopicMetrics | 消费延迟 > 10000 | WARNING |
| **PostgreSQL** | pg_stat_activity_count | 连接数 > 8000 | WARNING |
| **Redis** | redis_memory_used_bytes | > 80% maxmemory | WARNING |
| **MinIO** | 存储使用量 | > 80% | WARNING |
| **业务 5xx** | HTTP 状态码 | 5xx率 > 1% | CRITICAL |
| **容器重启** | container_last_seen | 非预期重启 | CRITICAL |

### 7.4 告警通知渠道

| 渠道 | 用途 | 配置方式 |
|------|------|----------|
| **飞书 Bot** | 严重/警告告警 | Webhook URL |
| **邮件** | 每日巡检报告 | SMTP 配置 |
| **短信** | CRITICAL 级别 | 第三方 API |
| **DingTalk** | 值班人员 | Webhook |

### 7.5 Grafana 仪表板推荐

| 仪表板 | 数据源 | 用途 |
|--------|--------|------|
| Node Exporter Full | Prometheus | 基础设施监控 |
| Docker Monitoring | cAdvisor | 容器资源监控 |
| Kafka Dashboard | JMX Exporter | Kafka 队列深度 |
| PostgreSQL | postgres_exporter | DB 连接/慢查询 |
| 业务服务健康 | Blackbox | HTTP 端点探测 |

### 7.6 当前可复用组件

项目已包含：
- ✅ **GPUStack** (10180) — GPU/算力监控和管控，可作为 Prometheus metrics 源
- ✅ **各服务 healthcheck** — Nacos/PostgreSQL/TDengine/Redis/Kafka/MinIO/Milvus/EMQX 等均有健康检查端点
- ✅ **Spring Boot Actuator** — DEVICE 各微服务都有 `/actuator/health` 和 `/actuator/metrics`
- ✅ **EMQX Dashboard** (18083) — MQTT 消息监控

---

## 8. 一键部署优化建议

### 8.1 总体建议优先级

| 优先级 | 改进项目 | 预计工作量 | 影响范围 |
|--------|----------|------------|----------|
| 🔴 P0 | 添加 Prometheus + Grafana 监控 | 1-2天 | 全线 |
| 🔴 P0 | 敏感信息外部化 (.env + secrets) | 0.5天 | 安全 |
| 🟡 P1 | 安装脚本公共函数库抽取 | 1天 | 开发体验 |
| 🟡 P1 | 并行等待服务就绪 | 0.5天 | 部署速度 |
| 🟡 P1 | 日志统一管理方案 | 1-2天 | 运维效率 |
| 🟢 P2 | 多架构统一安装脚本 | 1天 | 维护成本 |
| 🟢 P2 | RK3588 NPU 适配 | 3-5天 | 边缘部署 |
| 🟢 P2 | Dockerfile 运行时瘦身 | 2天 | 镜像大小 |
| 🔵 P3 | DEVICE 网络模式统一 | 2天 | 架构优化 |
| 🔵 P3 | 安装脚本单元测试 | 3天 | 质量 |

### 8.2 立即可以实施的优化

**优化 8.2.1 — .env 文件替代硬编码**

将 docker-compose.yml 中的密码、连接串全部提取到 `.env`:

```env
# .scripts/docker/.env
POSTGRES_PASSWORD=iot45722414822
NACOS_AUTH_TOKEN=SecretKey345901234567890126785678901234567890123901234567890123445678
REDIS_PASSWORD=basiclab@iot975248395
MINIO_ROOT_PASSWORD=basiclab@iot975248395
GPUSTACK_BOOTSTRAP_PASSWORD=basiclab@iotp4JWmQSvzdh0z4mF
EMQX_DASHBOARD_PASSWORD=basiclab@iot6874125784
```

并在 docker-compose.yml 中引用 `${POSTGRES_PASSWORD}` 等变量。

**优化 8.2.2 — 并行化部署**

当前串行部署 15+ 中间件 + 业务服务，全流程约 15-30 分钟。通过并行化可缩短：

```bash
# 并行启动中间件（无依赖的组）
parallel_start() {
    docker compose up -d Redis MinIO EMQX NodeRED &
    docker compose up -d Nacos &
    docker compose up -d TDengine &
    docker compose up -d Kafka &
    wait
    
    # 串行启动有依赖的
    docker compose up -d PostgresSQL
    docker compose up -d Milvus
    docker compose up -d SRS ZLMediaKit GPUStack
}
```

**优化 8.2.3 — ShellCheck 和 CI 集成**

在 `.scripts/docker/` 添加：
```bash
# 安装脚本质量检查
shellcheck install_linux.sh install_middleware_linux.sh
```

### 8.3 一键部署环境清单

建议添加 `preflight_check.sh` 预检脚本，一次性检查所有依赖：

```bash
# preflight 清单
✅ Docker ≥ v29.0.0
✅ Docker Compose ≥ v2.35.0
✅ 磁盘剩余 ≥ 50GB
✅ 内存 ≥ 16GB
✅ curl/wget 命令
✅ git 命令
✅ 当前用户在 docker 组
✅ systemd Docker 服务运行中
✅ 网络连通性 (docker.1ms.run, hub.docker.com)
✅ 宿主机 IP 可自动检测
⚠️ NVIDIA Container Toolkit (可选, GPU 加速)
⚠️ 端口可用性 (8848, 5432, 6379, 9092, 9000, ...)
```

---

## 9. 风险与改进项汇总

### 9.1 安全风险

| 风险 | 严重性 | 位置 | 建议 |
|------|--------|------|------|
| 密码硬编码 | 🔴 HIGH | docker-compose.yml, .env.* | 使用 Docker secrets 或 Vault |
| PostgreSQL root 启动 | 🟡 MEDIUM | docker-compose.yml | 预修复权限后使用 postgres 用户 |
| GPUStack docker.sock 挂载 | 🟡 MEDIUM | docker-compose.yml | 限制进程权限 |
| DEVICE 日志挂载 | 🟢 LOW | DEVICE/docker-compose.yml | 确认日志目录存在 |

### 9.2 架构风险

| 风险 | 严重性 | 说明 |
|------|--------|------|
| host 网络模式滥用 | 🟡 MEDIUM | AI/VIDEO/DEVICE-gateway/SRS 都使用 host 模式 |
| 无资源限制 | 🟡 MEDIUM | 中间件无 cpu/memory limits |
| 无健康检查告警 | 🔴 HIGH | healthcheck 仅用于 depends_on，无告警联动 |
| 无持久存储卷 | 🟢 LOW | 大部分使用 bind mount 到工作目录 |

### 9.3 运维风险

| 风险 | 严重性 | 说明 |
|------|--------|------|
| 无监控告警 | 🔴 HIGH | 无 Prometheus/Grafana |
| 日志分散 | 🟡 MEDIUM | 5种不同日志方式 |
| 脚本膨胀 | 🟡 MEDIUM | install_middleware_linux.sh 6600行 |
| 无备份方案 | 🟡 MEDIUM | PostgreSQL/MinIO 数据无备份脚本 |
| 无升级策略 | 🟢 LOW | 仅 `update` 命令重新构建，无滚动升级 |

---

## 附录

### A. 端口使用汇总

| 端口 | 服务 | 协议 |
|------|------|------|
| 8848 | Nacos | HTTP |
| 9848, 9849 | Nacos gRPC | gRPC |
| 5432 | PostgreSQL | TCP |
| 6030 | TDengine | TCP |
| 6041 | TDengine REST | HTTP |
| 6060 | TDengine | TCP |
| 6043-6049 | TDengine | TCP/UDP |
| 6379 | Redis | TCP |
| 9092-9094 | Kafka | TCP |
| 9000 | MinIO API | HTTP |
| 9001 | MinIO Console | HTTP |
| 19530 | Milvus gRPC | TCP |
| 9091 | Milvus Health | HTTP |
| 1935, 1985, 8000 | SRS | RTMP/HTTP/WebRTC |
| 1880 | Node-RED | HTTP |
| 1883, 8883, 8083, 8084, 18083 | EMQX | MQTT/WS/Dashboard |
| 6080, 4443, 5540, 8001, 9002 | ZLMediaKit | HTTP/RTSP/WebRTC/SRT |
| 30000-30500 | ZLMediaKit RTP | UDP/TCP |
| 48080 | iot-gateway | HTTP |
| 48082-48099 | DEVICE 微服务 | HTTP |
| 5000 | AI Service | HTTP |
| 8000 | Auto-Labeling | HTTP |
| 6000 | VIDEO Service | HTTP |
| 8888 | WEB Nginx | HTTP |
| 10180 | GPUStack | HTTP |
| 10190 | Dify | HTTP |

### B. 相关文件清单

| 文件 | 行数 | 用途 |
|------|------|------|
| `.scripts/docker/docker-compose.yml` | 450+ | 中间件编排 |
| `.scripts/docker/install_middleware_linux.sh` | ~6600 | 中间件部署 |
| `.scripts/docker/install_linux.sh` | ~900 | 统一入口 (x86_64) |
| `.scripts/docker/install_linux_arm.sh` | ~950 | 统一入口 (ARM) |
| `.scripts/docker/install_business_linux.sh` | ~320 | 业务模块统一管理 |
| `DEVICE/docker-compose.yml` | ~500 | DEVICE 微服务编排 |
| `DEVICE/Dockerfile` | ~180 | DEVICE 多阶段构建 |
| `AI/docker-compose.yaml` | ~200 | AI 服务编排 |
| `AI/Dockerfile` | ~120 | AI GPU 构建 |
| `AI/Dockerfile.arm` | ~280 | AI ARM64 构建 |
| `VIDEO/docker-compose.yaml` | ~180 | VIDEO 服务编排 |
| `VIDEO/Dockerfile` | ~150 | VIDEO GPU 构建 |
| `WEB/docker-compose.yaml` | ~80 | WEB 前端编排 |
| `WEB/Dockerfile` | ~80 | WEB 前端构建 |
| `.doc/部署文档/平台部署文档.md` | ~1000 | 部署指南 |

---

*本报告由 EasyAIoT DevOps 机器人生成，基于 `.scripts/`、各模块 Dockerfile/docker-compose、部署文档的全面分析。建议以周为单位 Review 改进项执行进度。*
