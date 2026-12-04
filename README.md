# dooraccess-rs

安居宝可视门禁守护进程，运行于 OpenWrt，将门铃事件、远程开锁与门口视频转发接入 [Home Assistant](https://www.home-assistant.io/)。配套 HACS 集成：[hacs-dooraccess](https://github.com/HerbertGao/hacs-dooraccess)。

仅支持安居宝设备。

## 目标平台

主要部署在 MikroTik hAP ac lite（RB952Ui-5ac2nD）：QCA9533（MIPS 24Kc 大端、无 FPU）、64MB RAM。安居宝室外机网线可提供 24V passive PoE；该机 ether1 接受 10–28V passive PoE，可由该网线供电。

发布产物为全静态、softfloat 的单文件二进制（体积约 570KB，以 CI 构建为准）。

## 功能

- 接收门铃事件并通知 Home Assistant
- 远程开锁；可在门铃触发时自动开锁
- 将门口视频转发为 FLV，供 Home Assistant 拉取
- 运行时切换自动开锁与自动挂断；状态持久化，重启后保留

## 文档

| 内容 | 位置 |
|---|---|
| 配置与 HTTP 接口 | [docs/usage.md](docs/usage.md) |
| 部署 | [docs/deploy.md](docs/deploy.md) |
| 构建与开发 | [docs/develop.md](docs/develop.md) |
| OpenWrt 安装包与 procd 脚本 | [package/README.md](package/README.md) |

## 配置示例

配置为 INI。下列号码与地址均为占位值。

```ini
sip = 01020304@192.0.2.10:18022          ; 室内机
iface = br-door                          ; 门禁网卡

[listen]
addr = 0.0.0.0
port = 8080

[station "1"]                            ; 室外机，可配置多项
sip = 01020000@192.0.2.20:18022

[hass]
ipaddr = 192.0.2.30                      ; Home Assistant 主机
port = 8123
api = /api/dooraccess/<id>               ; 回调 path，与 HACS 集成一致（可由 PUT /hass 写入）
token = <HA Long-Lived Token>

[video]
forward = true
format = flv

[automation]
auto_unlock = false
auto_hangup = false
```

字段说明见 [docs/usage.md](docs/usage.md)。`[hass].api` 的 path 须与 HACS 集成中显示的回调 URL 一致。

## 构建

```bash
make build
make test
```

MIPS 交叉构建见 [docs/develop.md](docs/develop.md)。生产部署请使用 GitHub Actions 发布的 MIPS 二进制，见 [package/README.md](package/README.md)。

## 状态

v1.0.0 起在 hAP ac lite 上以 procd 服务运行。v1.0.1 修复约 16 秒后视频画面冻结的问题。