# dooraccess-rs 安装

在 hAP ac lite（MIPS 大端 / softfloat / OpenWrt musl / 64MB RAM）上将 dooraccess-rs 安装为 **procd 托管的生产守护进程**。

采用单设备直接安装（scp 二进制 + init 脚本），**不构建 OpenWrt `.ipk`**（全静态单文件，`DEPENDS` 为空）。分发到多台设备时再评估 ipk。

部署安全约束见 [docs/deploy.md](../docs/deploy.md)（OOM 红线、SSH 超时、禁止 checksum 整文件）。**任何 scp / restart / 替换 binary / 修改 enable 位应在本地终端分步执行**，勿在单条 SSH 里串联多步。

## 产物

| 文件 | 说明 |
|---|---|
| `/usr/bin/dooraccess-rs` | 全静态 MIPS BE softfloat binary |
| `/etc/init.d/dooraccess-rs` | procd init script（本目录 `files/etc/init.d/dooraccess-rs`） |
| `/etc/dooraccess/config.ini` | 主配置 |
| `/etc/dooraccess/automation.state` | automation flag 持久态（init 经 `--state` 传入） |

## 构建（开发机）

```sh
make build-mips     # nightly + build-std + OpenWrt SDK musl sysroot + 全静态
make dist           # verify-mips + 复制到 dist/dooraccess-rs-mips
```

**生产二进制以 CI 为准**：从 `release-on-tag` workflow（或 tag 对应 Release）下载 `dooraccess-rs-mips`，与真机验收、发布的为同一 artifact。本机 `make dist` 字节数可与 CI 不同（nightly 漂移）。

```sh
# 示例：下载某次 workflow 产物
gh run download <run-id> -n dooraccess-rs-mips
```

## 安装步骤

1. **上传二进制**  
   `scp -O dooraccess-rs-mips root@<router>:/usr/bin/dooraccess-rs`（`-O` 为旧版 scp 协议，部分 OpenWrt 需要）  
   在路由器上：`chmod 755 /usr/bin/dooraccess-rs`，用 `ls -l` 记录字节数（勿 sha256sum）。

2. **安装 init 脚本**  
   将 `files/etc/init.d/dooraccess-rs` 放到 `/etc/init.d/dooraccess-rs`，`chmod 755`。

3. **配置**  
   `mkdir -p /etc/dooraccess`  
   写入 `config.ini`；首次安装可无 `automation.state`（daemon 用 `[automation]` 默认值）。

4. **启停**  
   ```sh
   /etc/init.d/dooraccess-rs enable
   /etc/init.d/dooraccess-rs start
   logread -e dooraccess
   wget -qO- http://127.0.0.1:8080/info
   ```

5. **回滚 / 升级**  
   停服务 → 替换 `/usr/bin/dooraccess-rs` → `start`。保留上一份二进制副本可在同目录命名为 `dooraccess-rs.bak` 以便快速换回。

从 `/etc/dooraccess-go/` 迁配置时：复制 `config.ini` 与 `automation.state` 到 `/etc/dooraccess/`，并确保 init 使用 `--config` / `--state` 指向新路径。

## 进程身份

判断运行中的是 dooraccess-rs 宜用 `pgrep -a dooraccess-rs` 或 procd 状态，勿单独依赖 `/info` 的 `daemon` 字段（其为 HACS 兼容常量，见 [docs/usage.md](../docs/usage.md)）。