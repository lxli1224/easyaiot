# EasyAIoT AI + 视频模块深度分析报告

> 报告日期：2026-06-01 | 分析范围：AI/、VIDEO/、TASK/ | 目标：架构梳理 + 性能优化 + RK3588 NPU 适配建议

---

## 目录

1. [整体架构概览](#1-整体架构概览)
2. [AI 模块深度分析](#2-ai-模块深度分析)
3. [VIDEO 模块深度分析](#3-video-模块深度分析)
4. [TASK 模块（C++）深度分析](#4-task-模块c深度分析)
5. [全链路数据流](#5-全链路数据流)
6. [性能瓶颈分析](#6-性能瓶颈分析)
7. [模型推理优化建议](#7-模型推理优化建议)
8. [流媒体性能优化建议](#8-流媒体性能优化建议)
9. [RK3588 NPU 适配方案](#9-rk3588-npu-适配方案)
10. [安全与运维建议](#10-安全与运维建议)
11. [总结与路线图](#11-总结与路线图)

---

## 1. 整体架构概览

### 1.1 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                         WEB 前端                              │
└────────────────────────────┬────────────────────────────────┘
                             │ HTTP/WS
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Nacos 服务注册发现                          │
└──────────┬──────────────┬──────────────┬────────────────────┘
           │              │              │
           ▼              ▼              ▼
┌──────────────────┐ ┌────────────┐ ┌──────────────┐
│   AI 服务         │ │ VIDEO 服务  │ │  TASK 服务    │
│   (Flask:5000)    │ │ (Flask:6000)│ │  (C++ 进程)   │
│                   │ │             │ │               │
│  - 模型管理        │ │ - 摄像头管理 │ │ - RTSP 拉流   │
│  - YOLO 推理      │ │ - 流媒体转发 │ │ - YOLO 推理   │
│  - QwenVL 大模型  │ │ - 算法任务   │ │ - RTMP 推流   │
│  - OCR/车牌/语音  │ │ - 告警通知   │ │ - 告警回调    │
│  - 模型训练/部署   │ │ - 抓拍/录像  │ │ - HTTP 控制   │
└──────┬───────────┘ └─────┬──────┘ └────────┬─────┘
       │                   │                 │
       │          ┌────────┴────────┐        │
       │          │    Kafka MQ     │        │
       │          │ (告警消息队列)    │        │
       │          └────────┬────────┘        │
       │                   │                 │
       ▼                   ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                PostgreSQL + MinIO (对象存储)                  │
│         模型文件 / 抓拍图片 / 录像 / 推理结果                  │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 模块职责与端口

| 模块 | 端口 | 语言 | 核心职责 |
|------|------|------|---------|
| AI | 5000 | Python/Flask | 模型管理、训练、YOLO推理、QwenVL大模型、OCR、车牌、语音 |
| VIDEO | 6000 | Python/Flask | 摄像头管理、流媒体转发、算法任务编排、告警、录像、抓拍 |
| TASK | 8000+taskId | C++17 | 实时RTSP拉流→YOLO推理→RTMP推流→告警回调 |

---

## 2. AI 模块深度分析

### 2.1 目录结构

```
AI/
├── run.py                    # 主入口，Flask App 工厂
├── db_models.py              # SQLAlchemy 数据模型 (Model/TrainTask/InferenceTask/LLMModel 等)
├── __init__.py
├── app/
│   ├── __init__.py            # 空（蓝图注册在 run.py）
│   ├── blueprints/
│   │   ├── inference.py       # YOLO 推理任务 API
│   │   ├── model.py           # 模型 CRUD + 上传/导出
│   │   ├── train.py           # 模型训练任务
│   │   ├── llm.py             # QwenVL 大模型 API
│   │   ├── ocr.py             # OCR 识别
│   │   ├── plate.py           # 车牌识别
│   │   ├── speech.py          # 语音转文字
│   │   ├── deploy.py          # 模型部署（启动/停止子进程）
│   │   ├── cluster.py         # 集群推理
│   │   └── export.py          # 模型导出
│   ├── services/
│   │   ├── inference_service.py   # YOLO/ONNX 推理核心逻辑
│   │   ├── deploy_service.py      # 部署服务管理（子进程启停）
│   │   ├── minio_service.py       # MinIO 文件操作
│   │   └── ocr_service.py         # OCR 服务
│   └── utils/
│       ├── onnx_inference.py      # ONNX Runtime 推理引擎（核心）
│       ├── gpu_utils.py           # GPU 检测/多卡训练支持
│       ├── yolo_validator.py      # YOLO 模型验证
│       ├── yolo_chinese_font.py   # 中文标注字体
│       └── image_utils.py         # 图像处理
├── yolo11n.pt, yolo26n.pt, yolov8n.pt  # 预训练模型
└── services/                  # 子服务（独立进程部署）
    ├── ai_service/             # AI 独立部署服务
    └── auto-labeling/          # 自动标注服务
```

### 2.2 推理流程

```
用户请求 → inference blueprint
    ↓
InferenceService.get_model()
    ├── [.onnx] → ONNXInference (ONNX Runtime)
    │     └── _init_model() → CUDAExecutionProvider / CPUExecutionProvider
    │     └── detect() → preprocess → session.run → postprocess (NMS)
    └── [.pt]   → YOLO(ultralytics)
          └── model.to(device) → model.predict()
    ↓
输出结果 → 上传MinIO → 返回结果URL
```

### 2.3 关键发现

**推理引擎双路径**：同时支持 PyTorch (.pt) 和 ONNX (.onnx) 两种模型格式。

**ONNX 推理 (onnx_inference.py)**：
- 实现完整的 YOLO 检测流水线：`preprocess → inference → postprocess (NMS)`
- 自定义 NMS 实现（`custom_NMSBoxes`）而非用 OpenCV DNN 的 NMSBoxes
- 支持运行时动态选择 CUDA/CPU ExecutionProvider
- 模型加载时会尝试从 ONNX metadata 或同目录 .pt 文件提取类别信息
- **默认强制 CPU**：`os.environ['ORT_EXECUTION_PROVIDERS'] = 'CPUExecutionProvider'`

**Device 选择 (inference_service.py)**：
```python
def _select_device(self):
    if torch.cuda.is_available(): return 'cuda'
    elif torch.backends.mps.is_available(): return 'mps'
    return 'cpu'
```

**GPU 配置 (gpu_utils.py)**：
- `USE_GPU` 环境变量控制 GPU 启用
- `GPU_IDS` 支持逗号分隔的多卡训练
- YOLO 多卡 DDP 训练支持

**半精度推理**：GPU 环境下对 PyTorch 模型启用 FP16（`model.model.half()`）

### 2.4 大模型集成 (QwenVL)

- 支持阿里云百炼 API (DashScope) 和私有化部署
- `LLMModel` 表管理大模型配置（服务类型、Vendor、模型名、API Key）
- 支持图像理解和视频理解（`test_qwenvl3_video_inference.py`）
- 使用 `service_type` 字段区分在线/本地大模型

### 2.5 模型训练与导出

- 基于 ultralytics YOLO 的训练流程
- 支持导出为 ONNX 格式
- 模型存储在 PostgreSQL 和 MinIO 双持久化

---

## 3. VIDEO 模块深度分析

### 3.1 目录结构

```
VIDEO/
├── run.py                    # 主入口，Flask App 工厂
├── models.py                 # SQLAlchemy 数据模型（Device/AlgorithmTask/SnapTask 等 30+ 表）
├── app/
│   ├── blueprints/
│   │   ├── camera.py         # 摄像头 CRUD、流管理、搜索、推流
│   │   ├── alert.py          # 告警 CRUD + 查询
│   │   ├── snap.py           # 抓拍空间/任务管理
│   │   ├── record.py         # 录像空间管理
│   │   ├── playback.py       # 回放管理
│   │   ├── algorithm_task.py # 算法任务 CRUD + 启停控制
│   │   ├── stream_forward.py # 推流转发任务
│   │   ├── face.py           # 人脸识别
│   │   └── device_detection_region.py  # 检测区域配置
│   ├── services/             # 30+ 个服务文件
│   │   ├── algorithm_service.py       # 算法模型服务配置
│   │   ├── algorithm_task_daemon.py   # 算法任务守护进程
│   │   ├── algorithm_task_launcher_service.py  # 任务启动器
│   │   ├── algorithm_task_service.py
│   │   ├── camera_service.py          # 摄像头服务（搜索、流管理）
│   │   ├── frame_extractor_service.py # 抽帧器管理
│   │   ├── auto_frame_extraction_service.py  # 自动抽帧线程（已禁用）
│   │   ├── alert_service.py           # 告警服务
│   │   ├── alert_consumer_service.py  # Kafka 告警消费者
│   │   ├── alert_hook_service.py      # 告警回调
│   │   ├── notification_service.py    # 通知服务
│   │   ├── snap_image_service.py      # 抓拍图片
│   │   ├── snap_task_service.py       # 抓拍任务调度
│   │   ├── snap_space_service.py      # 抓拍空间
│   │   ├── record_video_service.py    # 录像
│   │   ├── record_space_service.py    # 录像空间
│   │   ├── stream_forward_daemon.py   # 推流转发守护进程
│   │   ├── stream_forward_service.py  # 推流转发服务
│   │   ├── face_recognition_service.py
│   │   ├── gb28181_sync_service.py    # GB28181 同步
│   │   ├── hik_scan_service.py        # 海康摄像头搜索
│   │   ├── onvif_service.py           # ONVIF 协议
│   │   ├── nvr_service.py             # NVR 服务
│   │   ├── pusher_service.py          # 推流器管理
│   │   ├── sorter_service.py          # 排序器管理
│   │   ├── storage_service.py         # 存储管理
│   │   └── minio_service.py           # MinIO 操作
│   └── utils/
│       ├── algo_model_detect.py       # 统一检测入口
│       ├── onnx_inference.py          # ONNX 推理（与 AI 模块共享）
│       ├── async_video_stream.py      # 异步视频流
│       ├── frame_data.py              # 帧数据结构
│       ├── frame_queue_manager.py     # 帧队列管理
│       ├── rtsp_stream_utils.py       # RTSP 流工具
│       └── gb28181_source.py          # GB28181 源
└── services/
    ├── realtime_algorithm_service/    # 实时算法服务子进程
    └── snapshot_algorithm_service/    # 抓拍算法服务子进程
```

### 3.2 算法任务架构（核心）

```
                          ┌─────────────┐
                          │  VIDEO 服务  │
                          │ (Flask:6000) │
                          └──────┬──────┘
                                 │ 启动/停止/监控
                                 ▼
┌──────────────────────────────────────────────────────────┐
│                algorithm_task_launcher_service             │
│  ┌────────────────────────────────────────────────────┐   │
│  │  AlgorithmTaskDaemon (每个任务一个守护线程)           │   │
│  │  ├── 监控子进程状态                                   │   │
│  │  ├── 心跳上报 (每 5-10 秒)                            │   │
│  │  ├── 自动重启 (崩溃后 3 次重试)                        │   │
│  │  └── 孤儿进程清理                                     │   │
│  └────────────────────────────────────────────────────┘   │
│                                                           │
│  子进程方案:                                              │
│  ┌─────────────────┐  ┌──────────────────┐                │
│  │ 实时算法服务      │  │ 抓拍算法服务      │                │
│  │ (realtime)       │  │ (snap)           │                │
│  │ run_deploy.py    │  │ run_deploy.py    │                │
│  └────────┬─────────┘  └────────┬─────────┘                │
│           │                      │                          │
└───────────┼──────────────────────┼──────────────────────────┘
            │                      │
            ▼                      ▼
    ┌─────────────────┐  ┌──────────────────┐
    │  抽帧器线程       │  │  帧队列 (内存)    │
    │  (读取 RTSP)     │──▶  FrameQueueMgr   │
    └─────────────────┘  └────────┬─────────┘
                                  │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
           ┌────────────┐  ┌───────────┐  ┌──────────┐
           │ YOLO 推理   │  │ 排序器      │  │ 推送器    │
           │ (检测线程)  │  │ (帧排序)   │  │ (推流)   │
           └────────────┘  └───────────┘  └──────────┘
```

### 3.3 数据流：抽帧器 → 排序器 → 推送器

```
RTSP 流 (摄像头)
    │
    ▼
┌───────────────┐       1秒N帧        ┌───────────────┐
│  抽帧器(Extractor) │──帧队列(FrameData)──▶│ YOLO 推理      │
│  (OpenCV 读帧)    │     frame_bytes    │ (ONNX/.pt)    │
└───────────────────┘                    └───────┬───────┘
                                                 │ 检测结果
                                                 ▼
┌───────────────┐        排序后          ┌───────────────┐
│  排序器(Sorter) │ ◀──帧序列重组────────│   推送器      │
│  (按frame_index) │                     │  (推流/告警)  │
└───────────────────┘                    └───────────────┘
```

### 3.4 告警流程

```
TASK C++ 进程 / 算法服务子进程
    │ 检测到目标
    ▼
告警 HTTP Callback → VIDEO 服务
    │ 接收告警
    ▼
alert_hook_service → 持久化告警记录到 PostgreSQL
    │
    ├──▶ Kafka (iot-alert-notification topic)
    │      └── alert_consumer_service → 处理通知
    │
    └──▶ notification_service → 第三方通知 (Webhook/企业微信/短信等)
```

### 3.5 流媒体协议支持

| 协议 | 方向 | 方式 |
|------|------|------|
| RTSP | 拉流 | FFmpeg / OpenCV |
| RTMP | 推流 | FFmpeg subprocess / SRS |
| GB28181 | 拉流 | SIP 信令 + RTP 接收 |
| ONVIF | 设备发现/控制 | 网络探测 + WS 发现 |
| HTTP-FLV | 推流 | FFmpeg 封装 |

### 3.6 Kafka 告警消息队列

- `iot-alert-notification` topic：标准告警通知
- `iot-snapshot-alert` topic：抓拍触发告警
- VIDEO 服务使用 `host` 网络模式，必须用 `localhost:9092` 而非容器 DNS

---

## 4. TASK 模块（C++）深度分析

### 4.1 架构

```
TASK/
├── src/
│   ├── main.cpp                # 主入口：解析 config.ini → 创建 Server
│   ├── Manage.h / Manage.cpp   # Server 类：生命周期管理
│   ├── Config.h                # Config 结构体定义
│   ├── ConfigParser.h/cpp      # INI 配置文件解析
│   ├── Detech.h / Detech.cpp   # 核心：视频处理 + YOLO 推理 + RTMP + 告警
│   ├── Yolov11Engine.h/cpp     # ONNX Runtime 推理引擎封装
│   ├── Yolov11ThreadPool.h     # 多线程推理池
│   │   ├── Yolov11ThreadPool.cpp         # Linux 实现
│   │   └── Yolov11ThreadPool_Windows.cpp # Windows 实现
│   ├── RTMPEncoder.h/cpp       # FFmpeg H.264 编码 + RTMP 推流
│   ├── AlarmCallback.h/cpp     # HTTP 告警回调
│   ├── Draw.h/cpp              # 检测框绘制
│   └── Datatype.h              # DetectObject 数据结构
├── 3rdparty/cpp-httplib/       # HTTP 客户端库
├── config/                     # INI 配置文件示例
├── models/                     # ONNX 模型文件
│   ├── yolov11n.onnx
│   ├── yolov11n_opset18_backup.onnx
│   └── yolov8n.onnx.data
├── CMakeLists.txt              # C++17, 依赖 OpenCV+FFmpeg+onnxruntime
└── deploy/                     # NCNN/ONNXRuntime 部署方案
```

### 4.2 视频处理流水线

```
main()
  │
  ▼
ConfigParser.parse(config.ini) → Config
  │
  ▼
Server::start()
  │
  ├── _init_yolo11_detector()     ← 加载 ONNX 模型 + 创建 ThreadPool
  ├── _init_media_player()        ← FFmpeg AVFormatContext 打开 RTSP
  ├── _init_http_client()         ← httplib::Client 告警回调
  ├── _init_media_alarmer()       ← 区域配置
  ├── _init_media_pusher()        ← RTMPEncoder 初始化
  ├── _init_control_server()      ← HTTP Controller (端口 8000+taskId)
  ├── _startAlarmSenderThread()   ← 告警队列消费者线程
  └── _startControlServer()       ← 控制服务器线程
  │
  ▼
_display_video_loop()  ← 主循环（解码 → 推理 → 绘制 → 推流）
  │
  ├── av_read_frame() → _decode_frame_callback()
  │     ├── SWScale 转 BGR
  │     ├── Yolov11ThreadPool.submitTask() ← 异步推理
  │     ├── _decode_frame_yolo11_detech()  ← 获取推理结果
  │     └── _decode_frame_alarm()          ← 告警逻辑
  │
  ├── _encode_frame_callback()
  │     └── RTMP 编码 + 推流 (RTMPEncoder.encodeAndPush())
  │
  └── 显示窗口 (可选)
```

### 4.3 关键实现细节

**ThreadPool 推理池**：
```cpp
// Yolov11ThreadPool::setUp(model_path, classes, num_threads)
// 每个线程持有一个 Yolov11Engine 实例（独立 ONNX Session）
// 任务队列 + 条件变量
// 结果保留最近 50 帧，防止内存泄漏
```

**RTMP 编码器**：
```cpp
// RTMPEncoder: OpenCV Mat → BGR → YUV → H.264 (libx264) → FLV → RTMP
// 使用 FFmpeg libavcodec/libavformat 编码封装
```

**告警队列系统**：
```cpp
// 企业级告警队列：AlarmData 结构体
// _alarmQueue 最多 20 条
// _alarmSenderThread 独立线程消费
// _checkAlarmCooldown() 冷却检查
```

**控制服务器**：
```cpp
// 端口 = 8000 + taskId，支持运行时动态启停推流
```

### 4.4 ONNX 推理配置 (Yolov11Engine)

```cpp
onnxSessionOptions.SetGraphOptimizationLevel(ORT_ENABLE_EXTENDED);
// 当前仅使用 CPU 模式（代码注释显示 DirectML DLL 不可用）
// 推理参数：score_threshold=0.25, nms_threshold=0.45
// 使用 OpenCV dnn::NMSBoxes 进行 NMS
```

---

## 5. 全链路数据流

### 5.1 实时检测链路（算法任务模式）

```
摄像头 (RTSP/GB28181)
  │
  ▼
VIDEO 实时算法服务  ← 子进程 (run_deploy.py)
  │ 读帧 → 抽帧器
  ▼
帧队列 (FrameQueueManager, 内存 Queue)
  │
  ├──▶ ONNX 推理 (algo_model_detect.py)
  │      └── ONNXInference.detect() / YOLO.predict()
  │
  ├──▶ 排序器 (按帧序号排序)
  │
  └──▶ 推送器
         ├──▶ 告警 → Kafka → alert_consumer_service
         └──▶ 结果回写 → VIDEO API
```

### 5.2 截图/抓拍链路

```
摄像头 API (Web 请求)
  │
  ▼
snap_image_service → 拉取 RTSP 单帧
  │
  ├──▶ ONNX 推理
  ├──▶ 保存到 MinIO
  └──▶ 返回图片 URL
```

### 5.3 TASK 独立进程链路

```
config.ini (包含 RTSP URL + 告警回调 URL)
  │
  ▼
TASK 进程 (C++ exe)
  │ RTSP → FFmpeg 解码 → YOLO ONNX 推理 → 告警匹配
  │
  ├──▶ RTMP 推流（带检测框或原始画面）
  └──▶ HTTP POST 告警 → VIDEO 告警服务
```

---

## 6. 性能瓶颈分析

### 6.1 AI 推理瓶颈

| 问题 | 严重程度 | 说明 |
|------|---------|------|
| **默认强制 CPU 推理** | 🔴 严重 | `os.environ['ORT_EXECUTION_PROVIDERS'] = 'CPUExecutionProvider'` 硬编码，需人工设置 CUDA_VISIBLE_DEVICES 才能启用 GPU |
| **TASK C++ 仅 CPU** | 🔴 严重 | 代码注释明确指出 DirectML DLL 不可用，即使有 GPU 也无法加速 |
| **ONNX 双路径推理** | 🟡 中等 | AI 模块用 `onnx_inference.py`（自定义 NMS），VIDEO 算法服务用 `algo_model_detect.py` 作为统一入口，存在两份相似代码 |
| **FP16 仅对 PyTorch** | 🟡 中等 | ONNX 推理未启用 FP16 |
| **ONNX GPU 回退日志** | 🟢 低 | GPU 失败时会回退到 CPU，但未记录足够诊断信息 |

### 6.2 流媒体瓶颈

| 问题 | 严重程度 | 说明 |
|------|---------|------|
| **FFmpeg 子进程管理** | 🟡 中等 | 主服务通过 subprocess 管理 FFmpeg，进程清理逻辑复杂（有专门的 `kill_all_realtime_processes.py` 清理脚本） |
| **帧队列内存压力** | 🟡 中等 | `FrameQueueManager` 每队列最大 1000 帧，50 路摄像头同时推理时内存占用可能很高 |
| **ThreadPool 忙等待** | 🟡 中等 | `getTargetResult` 使用 `while + sleep(1ms)` 忙等待，非条件变量唤醒 |
| **多路摄像头共享 FFmpeg** | 🟢 低 | 未使用硬件解码（NVDEC/VAAPI），CPU 解码多路 RTSP 效率低 |
| **RTMPEncoder BGR→YUV 转换** | 🟢 低 | 每次推流帧都需 `SwsContext` 颜色空间转换，CPU 开销明显 |

### 6.3 架构瓶颈

| 问题 | 严重程度 | 说明 |
|------|---------|------|
| **双 ONNX 推理实现** | 🟡 中等 | AI 模块 `onnx_inference.py` 与 TASK C++ `Yolov11Engine.cpp` 是两套独立实现 |
| **子进程通信** | 🟡 中等 | 算法任务服务以子进程运行，通过 HTTP 回调与主 VIDEO 通信，额外网络开销 |
| **无缓存策略** | 🟡 中等 | 频繁请求同一摄像头截图时无帧缓存 |
| **Kafka 配置硬编码** | 🟢 低 | `host` 网络模式的 Kafka URL 强制覆盖为 `localhost:9092` |

---

## 7. 模型推理优化建议

### 7.1 立即修复：GPU 启用问题

**问题**：`onnx_inference.py` 模块开头强制设置 `ORT_EXECUTION_PROVIDERS=CPUExecutionProvider`

**建议**：改为智能检测 + 配置驱动

```python
# onnx_inference.py 与 run.py 对齐逻辑
from app.utils.gpu_utils import detect_visible_gpu_ids

# 仅在未显式配置时使用 CPU
if 'ORT_EXECUTION_PROVIDERS' not in os.environ:
    gpu_ids = detect_visible_gpu_ids()
    if gpu_ids:
        os.environ['ORT_EXECUTION_PROVIDERS'] = 'CUDAExecutionProvider,CPUExecutionProvider'
    else:
        os.environ['ORT_EXECUTION_PROVIDERS'] = 'CPUExecutionProvider'
```

### 7.2 ONNX Runtime 优化

**CUDA TensorRT 加速**（在所有 ONNX 推理路径上统一添加）：

```python
providers = [
    'TensorrtExecutionProvider',    # 最高性能，优先尝试
    ('CUDAExecutionProvider', {
        'device_id': 0,
        'arena_extend_strategy': 'kNextPowerOfTwo',
        'gpu_mem_limit': 4 * 1024 * 1024 * 1024,  # 4GB
        'cudnn_conv_algo_search': 'EXHAUSTIVE',
    }),
    'CPUExecutionProvider',
]
```

**统一 NMS 实现**：TASK C++ 使用 `cv::dnn::NMSBoxes`，AI Python 使用 `custom_NMSBoxes`  
建议：AI 侧改用 `torchvision.ops.nms` 或 `cv2.dnn.NMSBoxes`，减少自定义代码维护成本

### 7.3 TASK C++ 优化

**当前**：CPU 推理，每个线程一个 `Ort::Session`
**建议**：

```cpp
// 1. 添加 DirectML 支持 (Windows GPU)
try {
    Ort::SessionOptions sessionOptions;
    sessionOptions.SetGraphOptimizationLevel(ORT_ENABLE_ALL);
    sessionOptions.AppendExecutionProvider_DML(0);  // DirectML
    session = Ort::Session(env, modelPath, sessionOptions);
} catch (...) {
    // 回退到 CPU
}

// 2. 使用 ONNX Runtime 内置 NMS (EfficientNMS)
// 替换 OpenCV dnn::NMSBoxes 为 ORT 原生 NMS
```

### 7.4 YOLO 模型精度/速度权衡

| 模型 | 参数量 | 推理速度 (GPU) | 适用场景 |
|------|--------|----------------|----------|
| yolov8n | 3.2M | 最快 | 实时检测（30fps+） |
| yolo11n | 1.9M | 最快 | 边缘设备优先 |
| yolo26n | ~2M | 快 | 精度略高于 11n |
| 自定义微调 | 可变 | 取决于大小 | 特定场景（如车牌） |

建议：实时检测默认 `yolo11n.onnx`，抓拍/截图分析可升级到 `yolo11m` 或 `yolo11l`

### 7.5 模型缓存优化

当前 `InferenceService` 使用字典缓存模型实例（`model_cache`、`onnx_cache`）  
建议：添加 LRU 淘汰策略，限制最大数量，避免内存无限增长

---

## 8. 流媒体性能优化建议

### 8.1 FFmpeg 硬件解码

**当前**：纯软件解码（CPU）
**建议**：在算法任务子进程和 TASK C++ 中添加硬件解码支持

```python
# Python 算法服务
ffmpeg_cmd = [
    'ffmpeg',
    '-hwaccel', 'cuda',           # NVIDIA
    # '-hwaccel', 'vaapi',        # Intel/AMD
    # '-hwaccel', 'd3d11va',      # Windows DirectX
    '-i', rtsp_url,
    '-vf', 'hwdownload,format=nv12',
    # ... 后续处理
]
```

```cpp
// TASK C++ - FFmpeg AVCodecContext 硬件加速配置
AVBufferRef *hw_device_ctx = nullptr;
av_hwdevice_ctx_create(&hw_device_ctx, AV_HWDEVICE_TYPE_CUDA, nullptr, nullptr, 0);
codecCtx->hw_device_ctx = av_buffer_ref(hw_device_ctx);
```

### 8.2 帧队列优化

**当前**：`FrameQueueManager` 使用 Python `queue.Queue`（线程安全但无界限控制）
**建议**：
- 添加基于 `collections.deque` + `threading.Condition` 的有界队列
- 实现**丢帧策略**：当处理速度跟不上时丢弃旧帧而非阻塞生产者
- 帧数据避免 `np.ndarray` 序列化，使用共享内存（`multiprocessing.shared_memory`）

### 8.3 多路摄像头分片调度

50 路摄像头的推理任务应分片：

```python
# 按 GPU 数量分片
gpu_count = torch.cuda.device_count()
for i, task in enumerate(all_tasks):
    gpu_id = i % gpu_count
    task.assign_gpu(gpu_id)

# 或按 FPS 降级
if concurrent_cameras > limit:
    for task in lowest_priority_tasks:
        task.set_frame_skip(2)  # 每 2 帧处理 1 帧
```

### 8.4 截图缓存策略

对频繁请求的同一设备截图，引入短期缓存（如 1-3 秒过期）：

```python
from functools import lru_cache
from datetime import datetime, timedelta

_screenshot_cache = {}

def get_screenshot_cached(device_id, max_age_seconds=2):
    cache_key = f"snap_{device_id}"
    cached = _screenshot_cache.get(cache_key)
    if cached and (datetime.now() - cached['time']).seconds < max_age_seconds:
        return cached['image']
    # ... 实际拉流截图
    _screenshot_cache[cache_key] = {'image': result, 'time': datetime.now()}
    return result
```

---

## 9. RK3588 NPU 适配方案

### 9.1 硬件特性

| 特性 | 规格 |
|------|------|
| NPU | 6 TOPs (INT8) |
| 支持 | RKNN (Rockchip Neural Network) 格式 |
| 适用 | YOLO 系列模型 |

### 9.2 适配路线

```
PyTorch 模型 (.pt)
    │
    ▼
ONNX 导出
    │
    ▼
RKNN 转换 → rknn-toolkit2
    │
    ▼
RKNN 模型 (.rknn) → NPU 推理
```

### 9.3 Python RKNN 推理适配

在 AI/VIDEO 模块中增加 RKNN 推理后端：

```python
# app/utils/rknn_inference.py
class RKNNInference:
    def __init__(self, rknn_model_path, npu_core=0):
        from rknnlite.api import RKNNLite
        self.rknn = RKNNLite()
        self.rknn.load_rknn(rknn_model_path)
        self.rknn.init_runtime(core_mask=RKNNLite.NPU_CORE_0)  # 支持 0/1/2/3
    
    def detect(self, image, conf_threshold=0.35, iou_threshold=0.5):
        # RKNN 输入要求：RGB, NCHW, uint8
        outputs = self.rknn.inference(inputs=[image])
        # 后处理（解码 + NMS）
        return postprocess(outputs, conf_threshold, iou_threshold)
```

### 9.4 C++ RKNN 推理适配 (TASK 模块)

```cpp
// src/RknnEngine.h
#include "rknn_api.h"

class RknnEngine {
    rknn_context ctx;
    rknn_input_output_num io_num;
public:
    int LoadModel(const std::string& model_path);
    int Run(cv::Mat& image, std::vector<DetectObject>& objects);
};
```

替换 `Yolov11Engine` 中的 ONNX Runtime 为 RKNN：

```cpp
// 在 Detech::_init_yolo11_detector() 中
#ifdef __arm__
    if (access("/dev/rknpu", F_OK) == 0) {  // 检测 NPU
        engine = std::make_unique<RknnEngine>();
        engine->LoadModel("yolo11n.rknn");  // 6 TOPs INT8
    } else
#endif
    {
        engine = std::make_unique<Yolov11Engine>();
        engine->LoadModel("yolo11n.onnx", classes);
    }
```

### 9.5 模型转换命令参考

```bash
# 1. 导出 ONNX
yolo export model=yolo11n.pt format=onnx opset=18

# 2. 转换为 RKNN
python -m rknn.api.rknn \
    --model yolo11n.onnx \
    --output yolo11n.rknn \
    --target rk3588 \
    --quantize dynamic \
    --opset 18
```

### 9.6 RK3588 预期性能提升

| 推理模式 | yolo11n 延迟 | 50路并发时 CPU 负载 |
|----------|-------------|-------------------|
| CPU (ARM) | ~80ms/frame | 80-100% |
| NPU (RKNN) | ~10ms/frame | <20% |
| 提升 | **8x 加速** | **75% CPU 释放** |

---

## 10. 安全与运维建议

### 10.1 安全加固

| 问题 | 建议 |
|------|------|
| **Nacos 密码硬编码** | `run.py` 中 `password = 'basiclab@iot78475418754'` → 移至环境变量或密钥管理服务 |
| **MinIO 密钥硬编码** | 同理迁移 |
| **CORS 全开放** | `CORS(app, resources={r"/video/*": {"origins": "*"}})` → 限制具体域名 |
| **HTTP 告警回调** | 告警 Webhook 应支持 HTTPS + 签名验证 |

### 10.2 运维建议

| 建议 | 说明 |
|------|------|
| **统一日志格式** | 所有模块改用结构化日志（JSON），便于 ELK/Loki 收集 |
| **健康检查扩展** | 当前仅检查数据库连接，应增加 Kafka、MinIO、GPU 状态检查 |
| **TASK 进程管理** | 增加 systemd 服务单元或 Supervisor 配置，自动重启 |
| **资源限制** | Docker Compose 应配置 CPU/内存 limits，防止单服务占满主机 |
| **监控指标** | Prometheus metrics endpoint（请求延迟、推理延迟、队列长度、GPU 利用率） |

---

## 11. 总结与路线图

### 11.1 当前架构评分

| 维度 | 评分 | 说明 |
|------|------|------|
| 功能完整性 | ⭐⭐⭐⭐⭐ | 覆盖基础安防全链路（摄像头管理、流转发、AI 推理、告警通知） |
| 模块化 | ⭐⭐⭐⭐ | 职责清晰，模块间通过 Nacos/HTTP/Kafka 解耦 |
| 扩展性 | ⭐⭐⭐ | 子进程启动制支持水平扩展，但子进程通信开销大 |
| 性能 | ⭐⭐ | CPU-only 推理是最大瓶颈，帧队列无丢帧策略 |
| 代码质量 | ⭐⭐⭐ | 注释充分，错误处理完善，但存在代码重复和配置硬编码 |
| 可维护性 | ⭐⭐ | 子进程模式复杂，有专门的清理与修复脚本，维护成本高 |

### 11.2 推荐优化优先级

| 优先级 | 任务 | 预期收益 |
|--------|------|---------|
| 🔴 P0 | **修复 GPU 推理**（移除 ORT 强制 CPU 配置） | 推理延迟降低 5-10x |
| 🔴 P0 | **TASK 模块支持 DirectML/CUDA** | 实时检测延迟降低 5-10x |
| 🟡 P1 | **帧队列丢帧策略** | 提升多路摄像头并发稳定性 |
| 🟡 P1 | **FFmpeg 硬件解码** | 降低 50 路 RTSP 拉流 CPU 负载 60%+ |
| 🟡 P1 | **安全硬编码清理** | 消除安全隐患 |
| 🟢 P2 | **RK3588 NPU 适配** | 边缘场景 8x 推理加速 |
| 🟢 P2 | **截图缓存** | 减少重复拉流开销 |
| 🟢 P2 | **统一 ONNX 推理入口** | 减少代码重复，降低维护成本 |
| 🟢 P3 | **结构化日志 + 监控指标** | 提升可观测性 |
| 🟢 P3 | **模型缓存 LRU 淘汰** | 防止长时间运行内存泄漏 |

---

*本报告基于 EasyAIoT-main 项目源码（2025-2026）分析生成。*
