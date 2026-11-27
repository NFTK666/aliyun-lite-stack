# aliyun-lite-stack

阿里云轻量应用服务器（Ubuntu 24.04，2C / 1.7G）上的个人服务栈。

## 组成

| 组件 | 作用 | 监听 |
|---|---|---|
| nginx | 反向代理 + Basic Auth | 127.0.0.1:8080, 100.78.46.10:8080 |
| Beszel hub | 监控面板 | 127.0.0.1:8090 |
| Beszel agent | 采集本机指标 | :45876 |
| ntfy | 推送通知服务 | 127.0.0.1:2586 |
| Tailscale | 虚拟内网 + Funnel 公网入口 | 100.78.46.10 |
| OpenClaw | AI agent（内嵌模式，按需运行） | 本地 CLI |

## 访问

- 公网（Funnel，受 Basic Auth 保护）：https://aliyun-lite.tail2ee234.ts.net/
- 内网（tailnet）：http://100.78.46.10:8080
- ntfy 主题：`beszel-alerts`

## 目录

- `nginx/beszel.conf` — 反代配置（含 Authorization 剥离，避免上游误判）
- `systemd/` — beszel / beszel-agent / ntfy 的 unit
- `ntfy-server.yml.example` — ntfy 配置模板（含认证与邮件转发注释）
- `notes/http-basics.md` — HTTP/HTTPS/WS/WSS/TCP/UDP 与状态码笔记

## 运维

```bash
systemctl status beszel beszel-agent ntfy nginx tailscaled
tailscale funnel status
journalctl -u beszel-agent -f
```

## 注意

- 密钥、`.env`、`.htpasswd`、证书一律不入库（见 .gitignore）
- OpenClaw gateway 常驻需要 >1GB 内存，2G 机器上使用内嵌模式 `oc ...`，
  或升级到 4GB 后再 `systemctl enable --now openclaw-gateway`

## mihomo（代理内核）

已安装 Mihomo v1.19.34，当前**无机场订阅**，按直连模式运行（`127.0.0.1:7890`）。
拿到订阅后编辑 `mihomo/config.yaml` 的 `proxy-providers` 段并 `systemctl restart mihomo` 即可启用。
