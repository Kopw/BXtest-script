# BXtest-script

一键安装与管理脚本：

```bash
wget -N https://raw.githubusercontent.com/Kopw/BXtest-script/master/install.sh && bash install.sh
```

## 默认优化项

- **本地 SmartDNS**：新装自动部署本地 SmartDNS（缓存 32768 条，按服务器是否有 IPv6 出站自动配置 DoT 上游），并接管全部 `hy2config*.yaml` 解析器到 `127.0.0.1:53`。
- **Hysteria2 默认配置（`hy2config.yaml`）**：
  - `congestion: bbr`（`bbrProfile: aggressive`）
  - 高 BDP `quic` 接收窗口（单流 16MB / 32MB，连接 32MB / 64MB，`maxIdleTimeout: 60s`，启用 Path MTU Discovery）
  - `sniff.rewriteDomain: true` 全端口嗅探并按 IPv4 解析
  - `udpForwardingRedundancy`（排除 DNS/NTP/QUIC/STUN 等端口）与 `reject(all, udp/443)` ACL
  - 既有节点可执行 `BXtest hy2yaml` 一键补齐上述默认项。
- **短期 IP 证书**：仅在临近过期时续期。

## 配套推荐

- TCP 拥塞控制与队列：配合 [Kopw/tcp_bbr_aggr](https://github.com/Kopw/tcp_bbr_aggr)（v0.4+）与 `fq flow_limit 4096`（小内存机 `2048`）及 16~32MB Socket 缓冲。
- Hysteria2 端口跳跃：可在服务端通过 `nftables` `inet` 表将 UDP 端口段重定向到主监听端口，客户端配合 `hop-interval: 30` 缓解运营商 UDP QoS。
