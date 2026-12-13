# Surge Rules & Modules

A maintained Surge configuration, rule sets, and modules collection for iOS/macOS — self-contained rule lists (no third-party RULE-SET references at runtime), per-service policy groups, and locally-decrypted YouTube enhancement modules.

一套持续维护的 Surge 配置、规则集与模块合集：规则全部收进本仓库自包含引用，不依赖第三方 RULE-SET 地址；按服务拆分策略组；附本地解密的 YouTube 增强模块。

## Features 特性

- **Self-contained rules 自包含规则** — 23 rule lists (~29,000 lines) vendored into `Rules/`, deduplicated and merged; the `.conf` never points at third-party raw URLs, so upstream deletions or changes cannot break your setup.
- **Per-service policy groups 按服务分流** — dedicated groups for AI services, Google, Meta, streaming (Netflix / Disney+ / YouTube), crypto exchanges (Bybit / Kraken), banking & fintech (Schwab / Wise / iFAST, pinned DIRECT or to specific regions), Apple, Microsoft, Telegram, games, and China direct routing.
- **YouTube enhancement modules** — ad-blocking, picture-in-picture, subtitle translation, background play; UMP decryption runs locally on-device, no third-party Worker involved.
- **Native icons** — policy-group icons from native App Store artwork, 512×512, transparent background.

## Quick Start 快速开始

1. Download `Surge-CN-SanJose-Chuncheon-upload.conf` and import it into Surge.
2. Replace the `YOUR_PRIVATE_SUBSCRIPTION_URL` placeholder with your own subscription URL.
3. Install modules separately from the module card (modules are not written into the `.conf`), e.g. YouTube:
   `https://raw.githubusercontent.com/kobelalala/surge/main/Modules/YouTube.Enhance.iKeLee.sgmodule`
   Enable MITM, Rewrite, and Scripting before use; enable only one YouTube module at a time.

下载配置导入 Surge，把订阅占位符换成自己的订阅链接；模块在模块卡片里单独安装。

## Structure 仓库结构

| Path | Contents |
| --- | --- |
| `Surge-CN-SanJose-Chuncheon-upload.conf` | Main Surge profile (single maintained config) |
| `Rules/` | 23 self-contained rule lists; provenance in `Rules/SOURCES.md` |
| `Modules/` | Surge modules (`.sgmodule`); provenance in `Modules/SOURCES.md` |
| `Scripts/` | Scripts referenced by modules |
| `Icons/` | Policy-group icons (512×512, transparent) |

## Maintenance 维护

- Rule lists are reviewed and updated as services change domains (e.g. exchange rule sets expanded after regional-domain changes broke routing).
- Modules are tested on a real device before being marked enabled; broken upstream builds are removed rather than left to fail silently.
- Issues and pull requests are welcome — please include the service name, the domain that mis-routed, and your Surge version.

规则随服务域名变化持续更新；模块上真机实测后才标记启用。欢迎提 Issue / PR，注明服务名、误分流域名和 Surge 版本。

## Related 相关仓库

- [kobelalala/adblock-scripts](https://github.com/kobelalala/adblock-scripts) — 275 Loon ad-blocking plugins, references rewritten to be fully self-hosted; Surge ports are added here after on-device testing.

## Notes 说明

- The public profile uses a subscription placeholder; never commit a profile containing a private subscription URL.
- Third-party rule/module provenance and licenses are documented in `Rules/SOURCES.md` and `Modules/SOURCES.md`; original authors retain their rights.
