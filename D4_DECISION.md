# D4 决策记录 — dooraccess-rs 生产转正

> **性质**：2026-06-13 真机 cutover 的审计存档，供回溯判据与实测数据。当前安装与运维以 [docs/deploy.md](docs/deploy.md) 与 [package/README.md](package/README.md) 为准。

## 转正执行结果

hAP ac lite 真机：由灰度 `/tmp`+setsid 提升为 procd 托管的生产 daemon。

| 项 | 结果 |
|---|---|
| 权威 binary | **CI 产物 574,540 字节**（MIPS BE softfloat static） |
| 生产 daemon | `/usr/bin/dooraccess-rs`，procd 自启，`--config /etc/dooraccess/config.ini --state /etc/dooraccess/automation.state` |
| config/state | `/etc/dooraccess/`（自 `/etc/dooraccess-go/` 迁移）；旧目录保留只读快照 |
| state 迁移 | 日志 `automation: auto_unlock=on auto_hangup=on (source=state)` |
| 稳态 RSS | **500–604 KB** |
| reboot 存活 | procd 自启、`/info` 就绪 |
| 无 respawn 风暴 | 0 崩溃 |
| 物理门开（P13） | 灰度期已验证；转正后按可用计、新鲜复测 deferred |

## roadmap §D4 六判据

| # | 判据 | 状态 | 证据 |
|---|---|---|---|
| ① | 功能覆盖既定基线 | ✅ | Phase 0–5 完成 + procd 运行 |
| ② | size/RSS/CPU | ✅ | binary 574,540B；RSS 500–604KB |
| ③ | 真实响铃 self-unlock | ✅(accept) | 灰度物理验证；转正复测 deferred |
| ④ | 视频稳定 | ✅(accept) | 灰度 HACS 视频；长流边界已登记 |
| ⑤ | 灰度 liveness + procd burn-in | (a)✅ / (b)⚠️豁免 | 灰度 3 天+；打 tag 时 procd ~1h、0 respawn |
| ⑥ | 回滚路径就绪 | ✅ | 保留旧二进制快照 + `--state` 隔离 |

## 结论

**2026-06-13 打首个 git tag `v1.0.0`。** 判据①②③④⑥满足；⑤(b) ≥72h burn-in 经维护者豁免。

## v1.0.0 版本串说明

CI 的 v1.0.0 binary 与转正现场部署的 `0.0.0` 构建仅版本串不同、功能等价。可选：重新部署 v1.0.0 binary 使 `/info.version` 与 tag 对齐。

## 已知边界（accept）

- RTCP 发送端到端难验；外机单次推流时长限制；auto-hangup 物理 teardown 待后续