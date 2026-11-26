# 网络基础笔记：HTTP / HTTPS / WS / WSS / TCP / UDP 与状态码

> 配套实验环境：`https://aliyun-lite.tail2ee234.ts.net/`
> （Tailscale Funnel → nginx(Basic Auth) → Beszel）
> 每条结论都在这个真实链路上验证过，不是抄的。

---

## 一、五个概念，一句话说清

### TCP —— 可靠的水管

- **面向连接**：先三次握手建立连接，再传数据，最后四次挥手断开。
- **可靠**：每个字节有序号，丢了重传，收到的顺序和发出的一致。
- **字节流**：没有"消息边界"，应用层要自己切分（这也是 HTTP 要 `Content-Length` 的原因）。

三次握手：`SYN → SYN+ACK → ACK`。
四次挥手：`FIN → ACK → FIN → ACK`。

```bash
# 看谁在监听 TCP
ss -tlnp

# 抓一次三次握手
tcpdump -i any -n 'tcp port 22' -c 10
```

### UDP —— 不可靠的快递

- **无连接**：直接发，不握手、不确认、不重传、不排序。
- **快**：省掉建立连接的往返，头部只有 8 字节（TCP 20 字节起）。
- 丢了就丢了，要么应用层自己补，要么业务本身不在乎（视频、语音、DNS）。

```bash
ss -ulnp          # 监听中的 UDP 端口
```

### HTTP —— 明文对话

一次请求 = 请求行 + 头 + 空行 + 体：

```
GET /api/health HTTP/1.1
Host: aliyun-lite.tail2ee234.ts.net
User-Agent: curl/8.5.0
Accept: */*
```

一次响应 = 状态行 + 头 + 空行 + 体：

```
HTTP/1.1 401 Unauthorized
Server: nginx
Content-Type: application/json
Content-Length: 71
```

- **无状态**：服务端不记得你上次来过，靠 Cookie / Token 维持身份。
- 跑在 TCP 上（HTTP/3 例外，跑在 UDP 上的 QUIC）。

### HTTPS —— HTTP + TLS

在 HTTP 和 TCP 之间插了一层 TLS：

```
TCP 三次握手
  ↓
TLS 握手（ClientHello + SNI → 服务端证书 → 密钥协商 → 双方确认）
  ↓
加密的 HTTP 请求/响应
```

TLS 同时解决三件事：

| 目标 | 手段 |
|---|---|
| 机密性 | 对称加密（握手阶段协商出的会话密钥） |
| 完整性 | AEAD / MAC，改一个字节就校验失败 |
| 身份认证 | 证书链，由受信任的 CA 签发 |

**SNI**：TLS 握手时浏览器用明文告诉服务器"我要访问哪个域名"，服务器据此选证书。一台服务器托管多个 HTTPS 站点就靠它。

```bash
# 看证书链和 SNI
openssl s_client -connect aliyun-lite.tail2ee234.ts.net:443 \
  -servername aliyun-lite.tail2ee234.ts.net </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

端口常识：80 = HTTP，443 = HTTPS，22 = SSH，53 = DNS。

### WS —— WebSocket

HTTP 只能"客户端问、服务端答"，服务端不能主动推。WebSocket 在 HTTP 之上做一次**协议升级**，之后变成全双工长连接：

```
GET /ws HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

服务端同意就回 **101 Switching Protocols**，此后这条 TCP 连接上跑的不再是 HTTP，而是 WebSocket 帧。

用途：聊天、实时行情、协同编辑、通知推送。

### WSS —— WS over TLS

`wss://` 就是 WebSocket 套在 TLS 上，和 `https://` 的关系一模一样。
浏览器在 HTTPS 页面里只允许连 `wss://`（混合内容限制）。

**反代要点**：nginx 必须转发 `Upgrade` 和 `Connection` 头，否则升级请求到不了后端，表现为"握手 400/连接一直 pending"。

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

---

## 二、放在一起看

| 名称 | 传输层 | 加密 | 连接方向 | 典型端口 |
|---|---|---|---|---|
| HTTP | TCP | 否 | 短连接（请求-响应） | 80 |
| HTTPS | TCP | TLS | 短连接 | 443 |
| WS | TCP | 否 | 长连接、双向 | 80 |
| WSS | TCP | TLS | 长连接、双向 | 443 |
| TCP | — | 否 | 双向字节流 | 任意 |
| UDP | — | 否 | 无连接数据报 | 任意 |

本项目里的实际分布：

| 链路 | 协议 |
|---|---|
| 手机/浏览器 → Tailscale Funnel 边缘 | HTTPS（TLS 1.3） |
| Funnel 边缘 → 本机 nginx:8080 | 走 tailnet 内的加密隧道（WireGuard，UDP 承载） |
| nginx → Beszel hub:8090 | HTTP/1.1（仅回环） |
| 浏览器 ↔ Beszel 实时数据 | HTTP SSE（Server-Sent Events） |
| Beszel hub → agent:45876 | SSH（TCP，密钥认证） |
| 你 ↔ 服务器 | SSH over TCP |

> 注意：Beszel 的实时数据用的是 **SSE**（服务端单向推流，`Content-Type: text/event-stream`），
> 不是 WebSocket。所以 nginx 那边要 `proxy_buffering off`，否则数据会被缓冲住、页面看着像卡死。

---

## 三、HTTP 状态码

### 分类

| 段 | 含义 | 记忆点 |
|---|---|---|
| 1xx | 信息 | 101 = 协议切换（WS 升级成功） |
| 2xx | 成功 | 200 拿到了 |
| 3xx | 重定向 | 资源搬家了 |
| 4xx | 客户端错 | 你请求得不对 |
| 5xx | 服务端错 | 服务器自己出问题 |

### 常用的十几个

| 码 | 名称 | 什么时候出现 |
|---|---|---|
| 200 | OK | 正常返回 |
| 301 | Moved Permanently | 永久搬家，浏览器会缓存这个跳转 |
| 302 | Found | 临时跳转（登录后回首页） |
| 304 | Not Modified | 资源没变，用本地缓存 |
| 307/308 | 临时/永久重定向 | 和 302/301 一样，但**保持原方法和请求体** |
| 400 | Bad Request | 参数缺失、JSON 格式坏 |
| 401 | Unauthorized | **没认证**（没带凭证，或凭证错了） |
| 403 | Forbidden | **认证过了但没权限** |
| 404 | Not Found | 路径不存在 |
| 405 | Method Not Allowed | 路径在，但不支持这个 method |
| 408 | Request Timeout | 客户端发太慢 |
| 429 | Too Many Requests | 限流 |
| 500 | Internal Server Error | 应用抛异常 |
| 502 | Bad Gateway | 网关连上了上游，但上游返回了坏响应 |
| 503 | Service Unavailable | 上游过载/维护中 |
| 504 | Gateway Timeout | 网关等上游超时 |

### 401 和 403 的区别（最容易混）

- **401 = "你是谁？"** —— 没提供身份，或被拒绝。响应应带 `WWW-Authenticate` 头。
- **403 = "我知道你是谁，但你不能看。"** —— 身份成立，权限不够。

### 502 / 503 / 504 的区别（运维最常面对）

- **502**：nginx 找到了后端，但后端回了个看不懂的东西 —— 最常见是**后端进程死了**。
- **503**：后端明确说自己现在不服务 —— 过载或维护。
- **504**：nginx 等到超时也没等到响应 —— 后端**卡住了**（死锁、慢查询）。

排障顺序永远是：`ss -tlnp`（端口在不在）→ `systemctl status`（进程活没活）→ `journalctl`（日志说什么）→ `curl` 直连后端（绕过 nginx）。

---

## 四、用真实链路做实验

环境：`https://aliyun-lite.tail2ee234.ts.net/`，nginx 上有 Basic Auth，后端是 Beszel。

```bash
# 1) HTTP 打 HTTPS 的站 —— 看 301/308（Funnel 边缘会把你重定向到 https）
curl -i http://aliyun-lite.tail2ee234.ts.net/

# 2) 不带凭证 —— 401，并观察 WWW-Authenticate 头
curl -i https://aliyun-lite.tail2ee234.ts.net/

# 3) 带凭证 —— 200
curl -i -u beszel:密码 https://aliyun-lite.tail2ee234.ts.net/

# 4) 不存在的路径 —— 404
curl -i -u beszel:密码 https://aliyun-lite.tail2ee234.ts.net/nope

# 5) 制造 502：把后端停掉再请求
systemctl stop beszel
curl -i -u beszel:密码 https://aliyun-lite.tail2ee234.ts.net/
systemctl start beszel

# 6) 看证书链
openssl s_client -connect aliyun-lite.tail2ee234.ts.net:443 \
  -servername aliyun-lite.tail2ee234.ts.net </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# 7) 看监听
ss -tlnp | grep -E '8080|8090|2586|45876|22'
ss -ulnp | grep -E '41641|53'
```

### 预期结果对照表

| 实验 | 预期 | 含义 |
|---|---|---|
| 1 | 301/308 → https | 边缘强制加密 |
| 2 | 401 + `WWW-Authenticate: Basic realm="Beszel"` | nginx 要求认证 |
| 3 | 200 + HTML | 过了 nginx，后端正常 |
| 4 | 404 | 后端说没这个路径 |
| 5 | 502 | nginx 连不上 8090 |
| 6 | 证书 subject 是你的 ts.net 域名，issuer 是 Let's Encrypt | Funnel 在边缘终止 TLS |

---

## 五、一句话总结

- **TCP** 保证"送得到、按顺序"，**UDP** 只保证"发出去"。
- **HTTP** 是"一问一答"的文本协议，**HTTPS** 是在它下面垫了一层 TLS。
- **WS** 是把一条 HTTP 连接"升级"成双向长连接，**WSS** 是升级后的加密版。
- **状态码** 前一位决定责任方：4xx 是你错，5xx 是它错；502/504 是网关的两个方向（连不上 / 等不到）。
