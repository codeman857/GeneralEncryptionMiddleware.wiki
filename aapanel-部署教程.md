# 加密中间件教程 (简易版 + 进阶版)

本教程以 **中间件和 V2Board 管理员后端在同一服务器 (宝塔面板)** 搭建为例。  
如果你的后端和中间件在不同服务器上，方法类似。

---

## 一、新手小白：直接下载 Release 产物 (推荐)

无需安装 Go 环境，直接使用作者编译好的二进制文件即可。

### 1. 下载 Release 产物 (以 AMD64 为例)

[去下载](https://github.com/codeman857/GeneralEncryptionMiddleware/releases)

```bash
# 切换到 root 目录
cd /root

# 赋予执行权限 ez-api 为可执行文件名，你可以随意修改
chmod 777 ez-api
```

> ⚠️ 注意：如果你的服务器是 ARM 架构，请在 Release 页面选择对应的 `arm64` 版本。

---

### 2. 配置 `.env` 文件

进入目录并编辑配置文件：

```bash
nano .env
```

参考配置：

```bash
# 1. 基础服务器设置
PORT=3939                                  # 中间件监听端口
BACKEND_API_URL=https://api.xxx.com        # 后端真实 API 根地址 (不带 /api/v1，无尾斜杠)
PATH_PREFIX=/ez/ez                         # 路径前缀；为空 "" 则处理所有请求

# API 路径前缀：解密后的普通请求会拼上此前缀再转发到后端
# 不同面板按需修改，如 /api/v1、/api/v2 等
API_PREFIX=/api/v1

# 订阅请求标记前缀
# 客户端加密订阅路径前会加上此前缀，中间件检测到后去掉前缀直接转发（不拼 API_PREFIX）
SUBSCRIPTION_PREFIX=/sub

# 2. CORS / 安全设置
CORS_ORIGIN=*                              # 允许的 CORS 源
ALLOWED_ORIGINS=*                          # 请求来源白名单
REQUEST_TIMEOUT=30000                      # 请求超时(ms)
ENABLE_LOGGING=false                       # 是否输出请求日志
DEBUG_MODE=false                           # 是否输出调试日志

# 3. 支付回调免验证路径 (可选)
ALLOWED_PAYMENT_NOTIFY_PATHS=

# 4. AES 加解密配置
AES_KEY=4c6f8e5f9467dc71                   # 必须与前端一致 (16 位 16进制字符串)
```

---

### 配置项详解

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `PORT` | `3000` | 中间件监听端口 |
| `BACKEND_API_URL` | *(必填)* | 后端真实 API 根地址，不带 `/api/v1`，无尾斜杠 |
| `PATH_PREFIX` | `""` (空) | 路径前缀，为空则处理所有请求，否则只处理匹配前缀的路径 |
| `API_PREFIX` | `/api/v1` | 解密后普通请求转发时拼接的路径前缀，按后端面板版本修改 |
| `SUBSCRIPTION_PREFIX` | `/sub` | 订阅请求标记前缀，客户端会在订阅路径前加上此前缀 |
| `AES_KEY` | *(必填)* | 16 位 16 进制加密密钥，必须与前端一致 |
| `CORS_ORIGIN` | `*` | 允许的 CORS 源 |
| `ALLOWED_ORIGINS` | `*` | 请求来源白名单，逗号分隔或 `*` 通配 |
| `REQUEST_TIMEOUT` | `30000` | 请求超时，单位 ms |
| `ENABLE_LOGGING` | `false` | 是否输出请求日志 |
| `DEBUG_MODE` | `false` | 是否输出调试日志 |
| `ALLOWED_PAYMENT_NOTIFY_PATHS` | `""` (空) | 支付回调免验证路径，多条用逗号分隔 |

---

### 请求转发规则

中间件会根据解密后的请求路径自动判断转发方式：

1. **普通 API 请求**：拼接 `API_PREFIX` 后转发  
   `解密路径 /user/info` → 转发到 `BACKEND_API_URL + API_PREFIX + /user/info`  
   即 `https://api.xxx.com/api/v1/user/info`

2. **订阅请求**：如果路径以 `SUBSCRIPTION_PREFIX` 开头，则去掉前缀后直接转发（不拼 `API_PREFIX`）  
   `解密路径 /sub/api/v1/client/subscribe` → 去掉 `/sub` → 转发到 `BACKEND_API_URL + /api/v1/client/subscribe`  
   即 `https://api.xxx.com/api/v1/client/subscribe`

> 💡 **为什么需要订阅前缀？**  
> Atlas 等客户端的订阅链接本身已包含完整路径 (如 `/api/v1/client/subscribe`)，不需要再拼 `API_PREFIX`。通过 `SUBSCRIPTION_PREFIX` 标记，中间件能区分普通 API 和订阅请求，分别采用不同的转发策略。

---

### 3. 宝塔进程守护管理器

添加进程守护，让中间件常驻运行：

```
# Name
ez-api

# Run User
root

# Process directory
/root/

# Start command
/root/ez-api
```

<img width="1180" height="599" alt="image_2025-09-04_10-49-17" src="https://github.com/user-attachments/assets/bbb5335d-0a29-4ef4-bc27-f6fbb4b1914c" />
---

### 4. 宝塔反向代理

新建站点 (域名如 `ez.api`)，解析到 VPS，并配置反向代理：

```
Target URL: http://127.0.0.1:3939
```

并申请 SSL 证书。

<img width="701" height="628" alt="添加静态站点" src="https://github.com/user-attachments/assets/97255110-ae81-4ca3-b001-2ba95e2b3d69" />

<img width="859" height="738" alt="设置反向代理" src="https://github.com/user-attachments/assets/9bf2ca73-927c-4c67-a2a6-cdea56763123" />

---

### 5.1 【EZ主题】修改前端配置 `/src/config/index.js`

```js
API_MIDDLEWARE_URL: "https://ez.api"
API_MIDDLEWARE_KEY: "4c6f8e5f9467dc71"
```

<img width="1095" height="330" alt="修改前端配置文件" src="https://github.com/user-attachments/assets/2e7891a4-63d8-49b2-b927-56c2cfe4b485" />

---

### 5.2 Atlas 客户端 OSS 配置

在 Atlas 配置页面中填写以下字段：

- **中间件地址**：`https://ez.api`（你的中间件反代域名）
- **中间件密钥**：与 `.env` 中 `AES_KEY` 保持一致
- **API 路径前缀**：与 `.env` 中 `API_PREFIX` 保持一致（如 `/api/v1`）
- **订阅路径前缀**：与 `.env` 中 `SUBSCRIPTION_PREFIX` 保持一致（如 `/sub`）

> ⚠️ 中间件密钥、API 路径前缀和订阅路径前缀必须与中间件 `.env` 文件中的配置完全一致，否则请求将无法正确转发。

<img width="1878" height="724" alt="image" src="https://github.com/user-attachments/assets/fcb3c4d3-8b58-4da7-a016-cb0ca756fa46" />

---

## 二、进阶高手：自行编译

<details>
<summary>展开查看进阶版教程 (Go 环境 + 自行编译)</summary>

### 1. 安装 Go 1.24

```bash
wget https://go.dev/dl/go1.24.0.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.24.0.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
go version
```

---

### 2. 下载并编译

```bash
git clone https://github.com/codeman857/GeneralEncryptionMiddleware.git
cd GeneralEncryptionMiddleware/
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o ez-api
chmod 777 ez-api
```

---

### 3. 使用打包脚本 (可选)

项目提供了 `build.sh` 脚本，可一键构建 **amd64** 和 **arm64** 双架构产物：

```bash
chmod +x build.sh
./build.sh
```

构建产物会输出到 `dist/` 目录：
```
dist/
├── proxy-server-amd64    # Linux x86_64 架构
├── proxy-server-arm64    # Linux ARM64 架构
└── .env.example          # 配置文件示例
```

---

编译完成后，步骤与 **新手小白版** 完全一致：  
配置 `.env` → 添加进程守护 → 配置反向代理 → 修改前端配置。

</details>
