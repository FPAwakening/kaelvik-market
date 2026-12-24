# Runtime extensions (v1) / 运行时扩展

This is a separate, versioned community review channel. Accepted types are MCP references (`mcp`), tool guards (`hook`), read-only specialists (`subagent`), and authorized procedure references (`sop`). They are data, not executable plugins. Stable skills, themes, and hero cards remain in the root market; the integration channel is maintained separately.

本目录是独立社区审核通道，只接收已声明类型的纯数据包：MCP 工具引用、工具调用拦截、只读专员和已授权流程引用。不接收脚本、可执行应用、服务器安装命令或权限配置覆盖。原有主索引以及集成索引保持不变。

Use the same [community submission procedure](../community/README.md) and select **runtime-v1** in the submission form. The author file and reviewed digest bind the declared type, permissions and every source byte. A different type cannot be approved in this channel. Maintainers run the review and publisher against this directory, not the root market:

```text
node scripts/market/community.mjs inspect incoming.json --extract reviewed
node scripts/market/community.mjs approve incoming.json /path/to/kaelvik-market/runtime-v1 --digest <reviewed-sha256> --author <verified-login> --github-id <numeric-account-id> --issue <number>
node scripts/market/publish.mjs /path/to/kaelvik-market/runtime-v1
```

The last command requires the maintainer's protected signing-key file via the normal environment configuration. Never use a real release key in a rehearsal. The directory may initially contain no signed index; until explicitly released, it is not an available remote market.

实际签名和维护者发布后，新版客户端用户可在扩展中心的市场源添加 `runtime-v1/index.json` 的实际托管 URL，核对独立来源的公钥/指纹，或由管理员配置组织签名策略。不要把新版索引替换旧版客户端的根索引，也不要添加尚未部署的地址。下载、签名、策略校验和后续执行权限始终由客户端检查。
