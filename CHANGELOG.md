# Changelog

本文件记录 dooraccess-rs 的版本变更。pre-1.0 阶段不维护 CHANGELOG（git 历史为准）；
`v1.0.0` 是首个 git tag、生产基线。

## Unreleased

### 变更

- `GET /info` 的 `daemon` 由 `"dooraccess-go"` 改为 `"dooraccess-rs"`（与当前守护进程一致；配套 HACS 集成单独更新）。
- 移除 CI `golden-drift` job（不再对拍私有 dooraccess-go）；`testdata/golden/` 由本仓 `cargo test` 守护。

> **v1.0.0 闸门说明**：原定真机转正 + procd burn-in（≥72h）通过后才打 tag。
> 2026-06-13 打 v1.0.0 时 procd burn-in 约 1h（0 respawn）；≥72h 门槛经维护者豁免
> （依据：灰度稳定运行 + procd reboot 自启验证）。详见 `D4_DECISION.md`。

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