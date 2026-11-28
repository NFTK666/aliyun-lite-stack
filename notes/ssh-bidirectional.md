# 双向 SSH 验收记录

两段通道都走 Tailscale 虚拟内网，**不依赖任何公网端口**。

## 拓扑

```
你的电脑 100.123.240.61 (specialone, Windows 11)
        ↑↓  Tailscale WireGuard
服务器   100.78.46.10  (aliyun-lite, Ubuntu 24.04)
```

## 方向一：电脑 → 服务器

```bash
ssh -i ~/.ssh/aliyun.pem ops@100.78.46.10
```

实测：

| 检查 | 结果 |
|---|---|
| `hostname` | `iZ2vcbiqvykucy8e52l003Z` |
| `whoami` | `ops` |
| `sudo -n true` | `sudo: a password is required`（无 sudo 权限） |
| `touch /home/ops/probe` | 成功（家目录可写） |
| `touch /etc/probe` | `Permission denied`（系统文件只读） |

这正是「新建一个账户，限制系统文件只读、其他权限正常」的落地效果：
`ops` 属于 `adm` / `systemd-journal` 组，能读日志，但**不在 sudoers 里**，所以 `/etc`、`/usr` 这些系统目录天然只读。

## 方向二：服务器 → 电脑

```bash
ssh -i ~/.ssh/id_ed25519 svcdeploy@100.123.240.61
```

实测：

| 检查 | 结果 |
|---|---|
| `hostname` | `SpecialOne` |
| `whoami` | `specialone\svcdeploy` |

Windows 侧配置：

- 账户：`svcdeploy`，**标准用户**（不在 Administrators 组），所以系统目录只读、自己的用户目录可写
- 认证：仅公钥，`AllowUsers svcdeploy` 限定只有这个账户能登录
- 防火墙：入站 22 端口**只放行 `100.64.0.0/10`**（Tailscale 网段），公网 IP 打不进来
- `Match User svcdeploy` 显式指定 `AuthorizedKeysFile` 绝对路径

## 踩过的坑

1. **`authorized_keys` 的 ACL 太松** → Windows sshd 直接拒绝登录，必须 `icacls /inheritance:r` 再加三个主体（用户 / SYSTEM / Administrators）。
2. **账户从未登录过，没有用户配置文件目录** → sshd 解析不到 `%USERPROFILE%`，找不到密钥文件，报 `Permission denied (publickey)`。补 `ProfileList` 注册项 + 显式 `AuthorizedKeysFile` 才通。
3. **公网 22 端口始终没开**，两段全靠 tailnet，这是刻意的：SSH 暴露在公网会每天被爆破。
