# Changelog

本文件记录 dooraccess-rs 的版本变更。pre-1.0 阶段不维护 CHANGELOG（git 历史为准）；
`v1.0.0` 是首个 git tag、生产基线。

## Unreleased

> **v1.0.0 闸门说明**：原定真机转正 + procd burn-in（≥72h）通过后才打 tag。
> 2026-06-13 打 v1.0.0 时 procd burn-in 约 1h（0 respawn）；≥72h 门槛经维护者豁免
> （依据：灰度稳定运行 + procd reboot 自启验证）。详见 `D4_DECISION.md`。

## v1.2.0 — 2026-12-04 — `PUT /hass` HACS 握手与 `[hass]` 配置持久化

crate 版本升至 **1.2.0**（`CARGO_PKG_VERSION` 由启动 banner 与 `GET /info` 的 `version` 字段对外展示；对应 `main` 上 #24）。

### 新增

- `PUT /hass`：接受 HACS 集成下发的 JSON `{api, token}`，更新内存中的 Home Assistant 反向推送配置。
- 握手成功后仅原子改写配置文件中的 `[hass]` 段 `api` / `token` 键；其余段与 `automation.state` 不受影响。
- 段头解析与 `parse_ini` 对齐（支持行内注释；段头须以 `[` 起始，避免 `ipaddr=[::1]` 等值被误判为新段）。
- 并发握手时的配置文件持久化串行化，避免交错写入。

### Migration

- v1.1.0 生产环境对 `PUT /hass` 返回 **405**；升级本版本后，**hacs-dooraccess 0.5.0** 配置流握手可正常工作（#24）。
- 除此握手路径外，HTTP API 与配置契约无破坏性变更；除成功握手后写入 `[hass]` 的 `api` / `token` 外，无状态迁移。

## v1.1.0 — 2026-12-04 — `GET /info` 契约、文档与 CI 维护

crate 版本升至 **1.1.0**（`CARGO_PKG_VERSION` 由启动 banner 与 `GET /info` 的 `version` 字段对外展示；此前 v1.0.1 tag 时 manifest 仍为 1.0.0）。

### 变更

- `GET /info` 的 `daemon` 由 `"dooraccess-go"` 改为 `"dooraccess-rs"`（与当前守护进程一致）。
- 移除 CI `golden-drift` job（不再对拍私有 dooraccess-go）；`testdata/golden/` 由本仓 `cargo test` 守护。
- 文档：README 拆分至 `docs/`、示例改用占位号码；措辞整理并说明 hAP ac lite 选型；去除遗留 Go/doorlink 表述（`D4_DECISION.md`、`package/README.md`、`docs/deploy.md` 等）。
- Clippy 清理（`needless_borrows_for_generic_args` 等），无行为变更。

### CI

- `actions/checkout` 6 → 7（#16）
- `actions/cache` 5 → 6（#17）
- `actions/setup-go` 6 → 7（#18）

### 依赖

- `libc` 0.2.186 → 0.2.191（#19、#20、#21）

### Migration

- `GET /info` 现报告 `daemon: "dooraccess-rs"`。须同步更新配套 Home Assistant 集成（[HerbertGao/hacs-dooraccess#3](https://github.com/HerbertGao/hacs-dooraccess/pull/3)）；旧 Go daemon 不再受支持。
- HTTP API 与配置契约除此标识外无破坏性变更；无状态迁移。

## v1.0.1 — 2026-06-16 — 视频转发推流维持 + 消费端断开 teardown

修两个共享根因的视频转发缺陷：
① 外机对单 `req=704` 仅推约 16s 后自停，daemon 不重发 → 客户端约 16s 后冻帧；
② 消费端断开后连接堆 `CLOSE_WAIT`、session 僵尸。

### 新增

- 按需 re-invite 维持连续画面（session TTL monitor 内触发，不新增线程）
- FLV 时间轴跨 re-invite 连续（stream epoch + AVC sequence header）
- 消费端 FIN 检测与 teardown

### 不变

- RTCP 维持逻辑与显式 `/video/stop` 路径未改
- MIPS32：超时用 `Mutex<Instant>`，计数用 `AtomicU32`

### Migration

- `GET /video/<id>/stream.flv` 行为改善；`POST /video/start` / `POST /video/stop` 契约不变
- 无配置项变更，无状态迁移

### Known limitations

- 段间约 165ms 起播缝可接受
- 真机长时间验收可按 [docs/deploy.md](docs/deploy.md) 另行执行

## v1.0.0 — 2026-06-13（生产基线，首个 git tag）

hAP ac lite 上 procd 托管的正式生产 daemon，取代早期灰度 `/tmp` + setsid 形态。

### 新增

- `--state <path>`：automation.state 路径可显式指定
- `package/files/etc/init.d/dooraccess-rs`：procd 脚本
- `package/README.md`：安装说明
- `.github/workflows/release-on-tag.yml`：MIPS 交叉构建与 Release artifact

### 生产形态

- 配置与状态目录：`/etc/dooraccess/`（自早期 `/etc/dooraccess-go/` 迁移）
- init 显式传入 `--config` / `--state`

### 实测（2026-06-13，见 `D4_DECISION.md`）

- MIPS binary：**574,540** 字节（CI 产物）
- 稳态 VmRSS：约 **500–604 KB**
- reboot 后 procd 自启、`/info` 就绪、0 respawn
- procd burn-in：打 tag 时约 1h（≥72h 门槛豁免）