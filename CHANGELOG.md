# 更新日志

## 下载（v1.0.0）

- GitHub Release：<https://github.com/WhiteLonelyzx/Lonix-Keybox-Sync/releases/tag/v1.0.0>
- 自有服务器：<https://lonixbox.xyz/mods/root/lonix_kb/>
- 123 云盘：<https://1843738095.share.123pan.cn/123pan/12QbTd-bmsXv>（提取码：`yRJo`）

## v1.0.0 — 2026-12-26

首个公开版本。纯 shell + awk + 本地 WebUI，无二进制；**只做 keybox 同步/校验/回滚，需要搭配受支持后端**。

**同步与校验**

- 从 `lonixbox.xyz/kb` 同步 `latest.json` / `history.json` / `keybox-*.xml` / `keybox.xml`；
- 整文件 SHA-256 与 history 元数据交叉核对；XML/ASCII/DTD 检查；每 Key 证书数一致；≥3 张证书；
- 纯 awk DER 解析：全链有效期、issuer/subject 衔接、根自签且为 Google 根（拒绝 AOSP 软件根）、私钥↔叶公钥匹配；
- 全链序列号 Google CRL 检查（在线/本地缓存/内置 1660 条快照）；可选 openssl 链验签；
- 校验失败不碰现有 keybox；原子写 + 写前备份 5 份 + 一键回滚。

**模式与后端**

- 默认 `auto`：当前 keybox 有效且未吊销就保持不变；失效/吊销/剩余 <24h 才替换；
- 支持 `latest` / `fixed` / `pinned`；
- 自动识别 TrickyStore / TEESimulator-RS / TEESimulator / OhMyKeymint；
- 活跃 XPY Keystone / Specter / 多后端冲突时 `auto` 拒绝写入；不修改后端模块文件。

**WebUI 与性能**

- 状态、设置、历史版本、立即同步、回滚、重启 keystore2、日志、doctor；
- 状态读取快速路径：目标文件未变时复用上次校验结果（只做到期/吊销快速判断），实测 0.9s（原 3.9s）；
- 历史版本默认 30 分钟缓存（「重新拉取」强制联网），实测 0.1s（原 8.4s）；
- 「立即同步」显示进度文案后执行；CRL 超时 6s，失败后 30 分钟内先用缓存/快照，实测 1.3s（原约 41s）；
- 配置/状态/JSON 输出改为纯 shell 处理、模块扫描合并为一次 awk。

**修复**

- Android 17 toybox `tr` 不解析八进制转义导致 ASCII 检查误判 → 优先使用 busybox `tr`；
- `customize.sh` 的 `ui_print` 包装递归导致 ksud 安装失败 → 仅在无内置 `ui_print` 时定义兜底；
- 服务器 `/kb/keybox.xml` 软链过期 → 2026-12-26 已改指向 `evoker-202612241825`。

**实机验证**

- 一加 Ace 5 竞速版 PLF110 / Android 17 / KernelSU + TEESimulator-RS v6.0.1-282；
- 自动同步写入 `evoker-202612241825`（4 证书，到期 2027-01-04 00:28 UTC），WebUI 显示剩余约 9 天 7 小时；重启后保持有效；
- TEE 保持稳定版 282，未升级 prerelease 307。
