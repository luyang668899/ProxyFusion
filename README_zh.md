# ProxyFusion

[![Build Status](https://circleci.com/gh/luyang668899/ProxyFusion.svg?style=shield)](https://circleci.com/gh/luyang668899/ProxyFusion)
[![GitHub release](https://img.shields.io/github/tag/luyang668899/ProxyFusion.svg?label=release)](https://github.com/luyang668899/ProxyFusion/releases)

## 项目简介

ProxyFusion是一个功能强大的反向代理工具，基于frp开发，添加了丰富的新功能和特性，包括：

- **安全增强**：JWT认证、基于角色的访问控制(RBAC)、审计日志、威胁检测
- **协议扩展**：WebSocket增强、gRPC支持、MQTT协议、QUIC协议优化
- **监控和优化**：分布式追踪、异常检测、连接池优化
- **高级功能**：负载均衡、多租户支持、边缘计算支持、云服务集成

## 快速开始

### 安装

```bash
# 从GitHub下载预编译二进制文件
wget https://github.com/luyang668899/ProxyFusion/releases/latest/download/frp_${version}_${platform}_${arch}.tar.gz

# 解压
 tar -xzf frp_${version}_${platform}_${arch}.tar.gz
cd frp_${version}_${platform}_${arch}
```

### 服务器配置

创建 `frps.ini` 文件：

```ini
[common]
bind_port = 7000
token = your_token

# JWT认证配置
[jwt]
enable = true
secret_key = your_jwt_secret

# RBAC配置
[rbac]
enable = true
admin_role = admin
user_role = user

# 审计日志配置
[audit]
enable = true
log_file = audit.log

# 威胁检测配置
[threat]
enable = true
block_threshold = 5
```

启动服务器：

```bash
./frps -c frps.ini
```

### 客户端配置

创建 `frpc.ini` 文件：

```ini
[common]
server_addr = your_server_ip
server_port = 7000
token = your_token

# JWT认证
[jwt]
enable = true
secret_key = your_jwt_secret

# 健康检查
[health]
enable = true
check_interval = 30s

# 示例代理配置
[web]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = example.com
```

启动客户端：

```bash
./frpc -c frpc.ini
```

## 文档

- [开发计划](DEVELOPMENT_PLAN.md) - 详细的开发计划和技术架构
- [项目结构](PROJECT_STRUCTURE.md) - 项目目录结构和核心组件
- [使用说明](USAGE.md) - 配置示例和使用指南

## 功能特性

### 1. 安全增强
- **JWT认证**：基于JSON Web Token的身份验证
- **RBAC**：基于角色的访问控制
- **审计日志**：详细的操作审计记录
- **威胁检测**：实时检测和阻止恶意行为

### 2. 协议扩展
- **WebSocket增强**：支持WebSocket协议的优化
- **gRPC支持**：原生支持gRPC协议
- **MQTT协议**：支持MQTT物联网协议
- **QUIC协议**：基于QUIC的高速传输

### 3. 监控和优化
- **分布式追踪**：基于OpenTelemetry的分布式追踪
- **异常检测**：实时检测异常流量和行为
- **连接池优化**：提高连接效率和性能

### 4. 高级功能
- **负载均衡**：支持多后端服务器负载均衡
- **多租户支持**：隔离不同租户的流量
- **边缘计算支持**：支持边缘节点部署
- **云服务集成**：与主流云服务提供商集成

## 开发

### 构建

```bash
# 构建所有二进制文件
make all

# 仅构建服务器
make frps

# 仅构建客户端
make frpc
```

### 测试

```bash
# 运行单元测试
make test

# 运行端到端测试
make e2e

# 运行所有测试
make alltest
```

### 代码质量

```bash
# 格式化代码
make fmt

# 运行代码检查
make vet

# 运行全面的代码分析
golangci-lint run
```

## 贡献

欢迎提交Issue和Pull Request来帮助改进ProxyFusion！

## 许可证

本项目基于MIT许可证开源。
