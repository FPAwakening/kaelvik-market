# Kaelvik 扩展市场

[English](README.md) | [简体中文](README.zh-CN.md)

![Kaelvik 扩展市场](assets/poster-zh.svg)

[Kaelvik](https://github.com/FPAwakening/kaelvik) 企业级 AI Agent 桌面端的官方扩展市场。这是一个独立仓库，只放扩展市场的内容；桌面端默认从这里读取市场：

```
https://raw.githubusercontent.com/FPAwakening/kaelvik-market/main/index.json
```

设计说明见主仓库的 `docs/adr/0006-extension-market.md`。

## 现有扩展

| 扩展 | 类型 | 版本 | 说明 |
| --- | --- | --- | --- |
| `kaelvik.hero-card` 英雄卡 | hero-card | 1.0.3 | 工作台首页的英雄卡：可换颜色、立绘和文案，带指针视差效果，也能上传自己的图片。从桌面端内置功能拆分而来。 |
| `kaelvik.skill-decompile` 二进制分析 | skill | 1.0.3 | 教 Agent 分析 PE 二进制：PE 骨架、.NET 元数据、反汇编，用于自有或获授权资产的审计摸底。 |
| `kaelvik.skill-order-reconcile` 订单对账 | skill | 1.0.3 | 按订单号只读核对人民币订单和收款，列出缺单、重复记录和金额差异，支持按分设置容差。 |
| `kaelvik.theme-celadon` 青瓷 | theme | 1.0.2 | 示例主题，只含设计 token。 |

扩展名称和说明已做多语言（zh-CN、en、ja、ko），桌面端按界面语言显示。

**社区作者投稿：** 请使用[社区投稿与人工审核流程](community/README.md)。请勿将未审核包放入 `packages/`。下文源码目录的维护步骤适用于项目维护者。

## Magpie 集成

支持外部集成的桌面端随附 Magpie 1.0.0 签名包。在「扩展中心 → 外部集成」中安装后，可连接本机网关并选择模型、路由组、技能、共享指令和 MCP 路由。

[集成索引](integrations/index.json) 独立发布。更新时将发布脚本指向 `integrations/`，源码放在 `integrations/packages/` 下。根目录的 `index.json` 继续供旧版客户端使用。

[运行时扩展通道](runtime-v1/README.md) 独立审核、签名并发布 MCP 工具引用、工具调用拦截、只读专员和受管流程引用。该通道不能替换现有索引；实际发布后，新版客户端可显式添加托管索引地址。

## 目录

| 路径 | 内容 |
| --- | --- |
| `packages/<名称>/` | 扩展的源文件：`extension.json`（清单的可编辑部分）、入口文件和资源 |
| `extensions/<id>/<version>/` | 发布产物：签好名的 `manifest.json` 和包内文件，**不要手改** |
| `index.json` | 市场索引：每个扩展的最新版本、清单路径、清单的 SHA-256 |
| `schemas/` | 清单、索引和各类入口文件的 JSON Schema |
| `keys/<keyId>.pub` | 签名公钥（十六进制 Ed25519 原始公钥） |

## 新增或更新扩展

1. 在 `packages/` 下新建或修改目录，写好 `extension.json`。只需写 `id`、`name`、`version`、`type`、`description`、`author`、`engines`、`permissions`、`entry` 等字段；`files` 和 `signature` 由发布脚本生成。更新时必须提高 `version`。`name` 和 `description` 可以是纯字符串，也可以是按语言的映射（键形如 `"zh-CN"`、`"en"`），桌面端按界面语言显示；`tags` 只用于搜索，可以把各语言的关键词都放进去（最多 8 个）。skill 的正文按语言放在毗邻文件里：`SKILL.en.md` 是 `SKILL.md` 的英文版（键形与界面语言一致），桌面端把匹配界面语言的那份交给 agent；没有匹配时用入口文件本身。
2. 在主仓库的检出里运行发布脚本，参数指向本仓库的工作目录：

   ```
   KAELVIK_MARKET_KEY_FILE=/安全位置/kaelvik-official-2026.key \
     node scripts/market/publish.mjs /path/to/kaelvik-market --name Kaelvik官方市场 --key-id kaelvik-official-2026
   ```

   脚本会校验每个包、计算哈希、签名，重写 `extensions/`、`index.json`、`schemas/` 和 `keys/`。
3. 提交并推送本仓库。桌面端下次打开扩展市场时就能看到。

## 签名与密钥

- 私钥**永远不进任何仓库**。只通过 `KAELVIK_MARKET_KEY`（十六进制）或 `KAELVIK_MARKET_KEY_FILE` 传给发布脚本。
- 公钥 `kaelvik-official-2026` 内置在桌面端（`packages/extensions/src/sources.ts` 的 `OFFICIAL_KEYS`）。换密钥时要先发一版带新公钥的桌面端。
- 组织自建市场可以用自己的密钥，在组织策略的 `extensions.sources[].keys` 里写上公钥。

## 换文件时注意

`.gitattributes` 设为 `* -text`，Git 不会转换换行符，否则文件哈希会变，安装时会校验失败。

## 私有部署

raw.githubusercontent.com 对私有仓库需要凭据，桌面端读不到私有副本的默认地址。可以任选一种：

- 把本仓库的内容镜像到一个公开仓库，并把桌面端的 `OFFICIAL_SOURCE` 改到那里；
- 部署时用环境变量 `KAELVIK_MARKET_SOURCES` 指向内网镜像；
- 在组织策略里配置 `extensions.sources`。

签名与哈希保证镜像和传输通道不必可信，只要公钥可信。

## 链接

- 主仓库：[FPAwakening/kaelvik](https://github.com/FPAwakening/kaelvik)
- 发布页：https://github.com/FPAwakening/kaelvik/releases
