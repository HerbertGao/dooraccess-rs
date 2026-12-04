# 部署

目标平台为 MikroTik hAP ac lite：MIPS 大端、softfloat、OpenWrt musl、64MB RAM。产物为全静态单文件二进制。

安装步骤、procd 脚本与 CI 产物获取见 [package/README.md](../package/README.md)。本仓库 Makefile **不提供**远程 scp/ssh 目标；在路由器上替换二进制、启停服务须在本地终端分步执行。

## 部署形态

正式部署由 procd 托管：

| 路径 | 说明 |
|---|---|
| `/usr/bin/dooraccess-rs` | 守护进程二进制 |
| `/etc/init.d/dooraccess-rs` | procd 启动脚本（见 `package/files/`） |
| `/etc/dooraccess/config.ini` | 主配置 |
| `/etc/dooraccess/automation.state` | 自动开锁/挂断持久状态 |

开机自启；进程异常退出后 procd 按 `respawn 3600 5 5` 重新拉起。配置变更触发 reload。

### 获取二进制

生产部署使用 GitHub Actions 构建的 MIPS 产物（与 release / workflow artifact 一致），不要用开发机 `make dist` 的输出直接上生产（工具链 nightly 可能导致字节数漂移）。详见 [package/README.md](../package/README.md)。

### 安装概要

1. 将 `dooraccess-rs-mips` 上传到 `/usr/bin/dooraccess-rs` 并 `chmod +x`。
2. 安装 `package/files/etc/init.d/dooraccess-rs` 到 `/etc/init.d/dooraccess-rs`。
3. 准备 `/etc/dooraccess/config.ini`（参见 [README.md](../README.md) 配置示例）。
4. `enable` + `start` dooraccess-rs，确认 `GET /info` 可用。

从更早的 `-go` 配置目录迁移时，可将 `/etc/dooraccess-go/` 下文件复制到 `/etc/dooraccess/` 后再改 init 参数。

### 临时验证

不替换正式二进制时，可将文件复制到 `/tmp/dooraccess-rs`，用 `setsid` 在后台试跑（该机型 busybox 提供 `setsid`，无 `nohup`）。验证结束须停止试跑进程并恢复 procd 托管的服务。

## 约束（64MB RAM）

下列操作可能导致进程被 OOM 终止或 SSH 失联，务必遵守：

- **禁止**对二进制使用 `sha256sum` / `md5sum`（整文件读入内存；曾因此断网需物理重启）。核对部署用 `ls -l` 字节数。
- SSH 加 `-o ConnectTimeout=8 -o ServerAliveInterval=15`；连接失败停止，勿盲目重试。
- 不要在单次 SSH 会话中串联多步危险操作；每步独立连接，完成后断开。