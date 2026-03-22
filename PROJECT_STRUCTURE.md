# 项目结构

## 目录结构

```
ProxyFusion/
├── client/              # 客户端代码
│   ├── connector.go     # 客户端连接器
│   ├── health/          # 健康检查模块
│   └── ...
├── server/              # 服务器代码
│   ├── controller.go    # 服务器控制器
│   ├── health/          # 健康检查模块
│   └── ...
├── pkg/                 # 公共包
│   ├── auth/            # 认证模块
│   │   ├── jwt.go       # JWT认证
│   │   └── rbac.go      # 基于角色的访问控制
│   ├── audit/           # 审计日志模块
│   ├── threat/          # 威胁检测模块
│   ├── protocol/        # 协议实现
│   ├── websocket/       # WebSocket增强
│   ├── grpc/            # gRPC支持
│   ├── mqtt/            # MQTT协议
│   ├── quic/            # QUIC协议优化
│   ├── tracing/         # 分布式追踪
│   ├── anomaly/         # 异常检测
│   └── pool/            # 连接池优化
├── cmd/                 # 命令行入口
├── conf/                # 配置文件
├── doc/                 # 文档
├── test/                # 测试代码
├── web/                 # Web界面
├── DEVELOPMENT_PLAN.md  # 开发计划
├── PROJECT_STRUCTURE.md # 项目结构
└── USAGE.md             # 使用说明
```

## 核心组件

### 1. 客户端 (client/)
- **connector.go**: 负责与服务器建立和维护连接
- **health/**: 客户端健康检查模块
- **protocol/**: 客户端协议实现

### 2. 服务器 (server/)
- **controller.go**: 服务器核心控制器
- **health/**: 服务器健康检查模块
- **protocol/**: 服务器协议实现

### 3. 认证模块 (pkg/auth/)
- **jwt.go**: JWT认证实现
- **rbac.go**: 基于角色的访问控制

### 4. 安全模块 (pkg/audit/, pkg/threat/)
- **audit/**: 审计日志模块
- **threat/**: 威胁检测模块

### 5. 协议扩展 (pkg/protocol/, pkg/websocket/, pkg/grpc/, pkg/mqtt/, pkg/quic/)
- **protocol/**: 基础协议实现
- **websocket/**: WebSocket增强
- **grpc/**: gRPC支持
- **mqtt/**: MQTT协议
- **quic/**: QUIC协议优化

### 6. 监控和优化 (pkg/tracing/, pkg/anomaly/, pkg/pool/)
- **tracing/**: 分布式追踪
- **anomaly/**: 异常检测
- **pool/**: 连接池优化

### 7. 命令行工具 (cmd/)
- 提供服务器和客户端的命令行入口

### 8. 配置文件 (conf/)
- 包含默认配置和示例配置

### 9. 文档 (doc/)
- 项目文档和使用说明

### 10. 测试 (test/)
- 单元测试和端到端测试

### 11. Web界面 (web/)
- 管理控制台和监控界面
