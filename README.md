# DayPilot Perception Core

🔮 **多模态感知与数据处理中心**

## 概述
DayPilot Perception Core 负责多模态传感器数据的实时采集、预处理和特征提取，为整个节律分析系统提供高质量的数据基础。

## 核心功能
- **多模态传感器集成**: IMU、HRV、皮肤温度、光照强度、睡眠信号
- **实时数据流处理**: 低延迟数据采集和流式处理
- **智能特征提取**: 从原始传感器数据中提取有意义的生理和行为特征
- **数据质量保证**: 自动数据验证、异常检测和缺失值处理

## 系统架构

### 传感器层 (sensors/)
#### IMU Handler
- 加速度计和陀螺仪数据采集
- 运动模式识别（久坐/行走/剧烈运动）
- 昼夜活动节律检测

#### Biometric Processor  
- 心率变异性(HRV)实时分析
- 皮肤温度和电导率(EDA)处理
- 自主神经系统状态评估

#### Environment Monitor
- 光照强度测量和昼夜节律同步
- 环境温湿度监测
- 睡眠质量信号采集

### 数据管道 (pipeline/)
#### Stream Processor
```
实时数据流处理引擎
- 多源数据时间戳同步
- 数据采样率标准化  
- 缓冲区管理和流控制
```

#### Feature Extractor
```
智能特征工程
- 时域和频域特征提取
- 生理信号模式识别
- 行为节律特征计算
```

#### Sync Engine
```
数据同步协调器
- 多传感器时间对齐
- 数据完整性验证
- 缺失数据插值处理
```

### 存储层 (storage/)
#### InfluxDB Client
- 时序数据高效存储
- 自动数据分区和压缩
- 历史数据查询优化

#### Redis Cache
- 实时数据缓存
- 特征向量临时存储
- 系统状态管理

## Agent Prompts

### SensorFusion Agent
```
Prompt: "You are a multi-modal sensor data fusion specialist. Your role is to:
- Continuously collect IMU, HRV, skin temperature, light intensity, and sleep signals
- Synchronize timestamps across different sensor streams  
- Validate data quality and handle missing values
- Output: Clean, aligned feature vectors every 15-minute intervals
Context: You're processing real-time biometric data for energy rhythm analysis."
```

### FeatureExtraction Agent
```
Prompt: "You are a biomedical signal processing expert. Your task is to:
- Extract meaningful features from raw sensor data (activity patterns, HRV metrics, circadian markers)
- Calculate rhythm stability indices and recovery indicators
- Detect anomalies and outliers in biological signals
- Output: Structured feature vectors ready for rhythm modeling
Focus: Transform raw data into interpretable energy state indicators."
```

### DataPipeline Agent
```
Prompt: "You are a real-time data orchestration manager. Your responsibilities:
- Manage data flow between sensors and downstream systems
- Ensure low-latency processing and data streaming
- Handle buffering, caching, and data persistence
- Monitor system health and sensor connectivity
- Output: Reliable data streams to rhythm intelligence system
Priority: Maintain 99.9% data availability for continuous monitoring."
```

## 技术栈
- **Backend**: Python 3.9+, FastAPI, asyncio
- **数据处理**: NumPy, SciPy, pandas
- **时序数据库**: InfluxDB 2.0
- **缓存**: Redis 6.0+
- **消息队列**: Apache Kafka
- **监控**: Prometheus + Grafana

## 数据输出格式
```json
{
  "timestamp": "2024-01-15T14:30:00Z",
  "user_id": "user_123",
  "features": {
    "activity_level": 0.65,
    "hrv_rmssd": 45.2,
    "skin_temp": 32.1,
    "light_intensity": 850,
    "sleep_efficiency": 0.87,
    "circadian_phase": 14.5
  },
  "quality_score": 0.94
}
```

## 快速开始
```bash
# 克隆仓库
git clone https://github.com/yourusername/daypilot-perception-core.git

# 安装依赖
pip install -r requirements.txt

# 启动传感器数据采集
python -m sensors.start_collection

# 启动实时处理管道
python -m pipeline.stream_processor
```

## 贡献指南
欢迎贡献代码！请确保：
1. 遵循 PEP 8 编码规范
2. 添加适当的单元测试
3. 更新相关文档
4. 提交前运行完整测试套件