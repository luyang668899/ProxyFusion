# 使用说明

## 基本配置

### 服务器配置 (frps.ini)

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

### 客户端配置 (frpc.ini)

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
```

## 功能配置

### 1. WebSocket增强

```ini
[ws_proxy]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = example.com
websocket = true
```

### 2. gRPC支持

```ini
[grpc_proxy]
type = tcp
local_ip = 127.0.0.1
local_port = 9000
remote_port = 9000
grpc = true
```

### 3. MQTT协议

```ini
[mqtt_proxy]
type = tcp
local_ip = 127.0.0.1
local_port = 1883
remote_port = 1883
mqtt = true
```

### 4. QUIC协议

```ini
[common]
server_addr = your_server_ip
server_port = 7000
quic = true

[quic_proxy]
type = tcp
local_ip = 127.0.0.1
local_port = 8080
remote_port = 8080
```

### 5. 分布式追踪

```ini
[common]
tracing = true
tracing_jaeger_endpoint = http://localhost:14268/api/traces

[proxy]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = example.com
```

### 6. 异常检测

```ini
[common]
anomaly_detection = true
anomaly_threshold = 1000

[proxy]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = example.com
```

## 命令行参数

### 服务器启动

```bash
# 基本启动
./frps -c frps.ini

# 启用调试模式
./frps -c frps.ini -v

# 指定配置文件路径
./frps -c /path/to/frps.ini
```

### 客户端启动

```bash
# 基本启动
./frpc -c frpc.ini

# 启用调试模式
./frpc -c frpc.ini -v

# 指定配置文件路径
./frpc -c /path/to/frpc.ini

# 仅运行指定代理
./frpc -c frpc.ini -s proxy_name
```

## 高级功能

### 1. 负载均衡

```ini
[common]
server_addr = your_server_ip
server_port = 7000

[load_balance]
type = http
local_ips = 127.0.0.1,127.0.0.2
local_ports = 8080,8081
custom_domains = example.com
balance_strategy = round_robin
```

### 2. 连接池优化

```ini
[common]
server_addr = your_server_ip
server_port = 7000
pool_size = 10
pool_idle_timeout = 300s

[proxy]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = example.com
```

### 3. 多租户支持

```ini
[common]
server_addr = your_server_ip
server_port = 7000

[tenant1_proxy]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = tenant1.example.com
tenant = tenant1

[tenant2_proxy]
type = http
local_ip = 127.0.0.1
local_port = 8081
custom_domains = tenant2.example.com
tenant = tenant2
```

### 4. 边缘计算支持

```ini
[common]
server_addr = your_server_ip
server_port = 7000
edge_computing = true

[edge_proxy]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = edge.example.com
edge_node = node1
```

### 5. 云服务集成

```ini
[common]
server_addr = your_server_ip
server_port = 7000
cloud_integration = true
cloud_provider = aws

[cloud_proxy]
type = http
local_ip = 127.0.0.1
local_port = 8080
custom_domains = cloud.example.com
cloud_resource = ec2_instance
```
