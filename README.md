# Lonix Keybox Sync（lonix_kb）

纯 shell（零二进制）的 KernelSU / Magisk / APatch 模块：定时从 `lonixbox.xyz/kb` 同步 keybox，先在本地严格校验，再原子写入受支持的 keybox 后端。

- 版本：**v1.0.0**（versionCode 10000）
- 刷入包：`01-必装文件（刷这个）/lonix_kb-v1.0.0.zip`（67,683 B，sha256 `daea3eb1…502f`）
- 实测组合：一加 Ace 5 竞速版 PLF110 / Android 17 / KernelSU + **TEESimulator-RS v6.0.1-282**
- 许可：MIT（`lib/der.awk` 等第三方声明见 `04-源码与许可/NOTICE.txt`）

> **它不是伪装 / keystore hook 模块**，只负责“下载 + 校验 + 写入 + 回滚”。
> 需要先安装一个受支持的后端：TrickyStore / TEESimulator-RS / TEESimulator / OhMyKeymint。
> 单独刷入本模块不会生效（会提示未检测到后端，不会写坏现有文件）。

## 下载

- GitHub Release：<https://github.com/WhiteLonelyzx/Lonix-Keybox-Sync/releases/tag/v1.0.0>
- 自有服务器：<https://lonixbox.xyz/mods/root/lonix_kb/>
- 123 云盘：<https://1843738095.share.123pan.cn/123pan/12QbTd-bmsXv>（提取码：`yRJo`）
- 自建 Gitea：<https://git.lonixbox.xyz/lonix/Lonix-Keybox-Sync/releases>

## 它做什么

- 从 `lonixbox.xyz/kb` 拉取 `latest.json` / `history.json` / `keybox-*.xml` / `keybox.xml`；
- 写入前在本地完整校验：
  - 整文件 SHA-256 与 `history.json` 元数据交叉核对（certs、叶 serial/指纹/到期、链指纹、根指纹）；
  - XML 结构 / ASCII / 拒绝 DTD；每 Key 私钥与证书数量一致；≥3 张证书；
  - 纯 awk DER 解析：全链有效期、issuer/subject 衔接、根自签且为 Google 根（拒绝 AOSP 软件根）、私钥↔叶公钥匹配；
  - 全链序列号查 Google CRL（在线更新；不可达时用缓存/内置 1660 条快照并告警）；
  - 设备有 openssl 时追加链验签（没有则跳过）。
- 校验失败绝不碰现有 keybox；同目录临时文件 + 原子 `mv`；写前备份保留 5 份，可一键回滚。
- 模式：`auto`（默认，有效就保持、失效/吊销/临期才换）、`latest`、`fixed`、`pinned`。
- 后端：自动识别唯一启用的后端；检测到活跃 XPY Keystone / Specter 或多后端时 auto 拒绝写入。
- WebUI：状态（约 0.9s）、设置、历史版本（30 分钟缓存，约 0.1s）、立即同步（显示进度文案；CRL 失败缓存生效时约 1.3s）、回滚、重启 keystore2、日志、doctor。
- 调度：开机 45s 后首次同步，每 5 分钟轻量 tick，每 2 小时完整同步，每 30 分钟 CRL/临期快检。

## 安装（先装后端）

1. 安装并启用一个后端（实测推荐 **TEESimulator-RS v6.0.1-282**：<https://github.com/Enginex0/TEESimulator-RS/releases/tag/v6.0.1-282>）；
2. 如果之前装过 XPY Keystone / Specter 等，先卸载并清理旧 keybox 残留；
3. 刷入 `lonix_kb-v1.0.0.zip` → 重启；
4. 模块页「执行」或打开 WebUI 点「立即同步」；默认开机 45 秒后也会自动同步。

实测结果：自动同步写入 `evoker-202612241825`（4 证书，到期 2027-01-04 00:28 UTC），WebUI 显示剩余约 9 天 7 小时；重启后保持有效。

## 为什么默认 auto

构建时服务器 `/kb/keybox.xml` 软链指向旧版 `meow-202612020405`（叶证书 2026-12-10 已过期），而 `latest.json` 的 `evoker-202612241825` 有效期到 2027-01-04。默认 `fixed` 会失败，所以默认 `auto`：有效就保持不动（避免频繁换 keybox 导致应用重登），失效/被吊销/剩余不足 24h 才换 `history.json` 里最新的有效且未吊销版本。2026-12-26 已把服务器软链修到 `evoker-202612241825`，现在 `fixed` 也可用，但仍推荐 `auto`。

## 安全与隐私

- 模块与发布包不含任何 keybox、私钥或服务器凭据；
- 状态/备份在 `/data/adb/lonix_kb`（700），备份文件 600，退出即清理临时目录；
- WebUI 严格 CSP、无内联脚本、无 `innerHTML`、无外部资源；只调用固定 `kb-ctl.sh` 命令并做参数白名单；
- 只 GET `lonixbox.xyz/kb/*` 与 Google 吊销列表；不带 Cookie/鉴权，不上传设备信息；
- 不修改任何后端模块自身文件（避免触发完整性自检）。

## 已知限制

- 设备无 curl/openssl 时退回 KernelSU busybox `wget`；实测其 HTTPS 不校验证书（传输层残余风险），模块依靠内容级校验兜底。
- 当前网络访问 `android.googleapis.com` 可能超时，此时 CRL 使用内置快照，可能滞后于最新吊销。
- 必须安装受支持后端后本模块才生效；不同后端/机型/系统版本需自行验证；切换 keybox 可能导致应用重登。

## 文档

| 文件 | 内容 |
|---|---|
| `00-先看这里（发布说明）.txt` | 发布包结构、安装步骤、默认配置、验证状态 |
| `03-技术文档/使用说明.md` | 完整使用说明（安装/模式/WebUI/CLI/排错） |
| `03-技术文档/上机前风险评估与恢复指南.md` | 风险清单与恢复步骤 |
| `03-技术文档/上机前评估报告-PLF110-20261226.md` | PLF110 实机预检/干跑/上机结果 |
| `03-技术文档/后端安装说明.md` | 支持的后端与推荐组合 |
| `04-源码与许可/` | 源码包、LICENSE、NOTICE、许可说明 |
| `发布记录-v1.0.0.txt` | 本版内容、修复、验证与已知限制 |

## 许可

本模块代码采用 MIT License（Copyright 2026 Lonix）。
`lib/der.awk` 改编自 Keybox Warden（MIT，Copyright 2026 mcjosh），头部署名保留；
`etc/crl-snapshot.json` 为 Google 公开吊销列表数据快照。详见 `04-源码与许可/`。
