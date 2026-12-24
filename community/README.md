# Community submissions / 社区投稿

The stable index accepts data-only **skills**, **themes**, and **hero cards**. The separate [runtime-v1 review channel](../runtime-v1/README.md) accepts the four new declarative runtime types. The integrations index is maintained by the project. Submission is public and does not install, sign, trust or list an extension.

主索引目前接受纯数据 **Skill、主题、首页卡片**；新的运行时类型通过独立的 runtime-v1 通道审核，禁止混入主索引。集成插件使用项目维护的独立索引。投稿不等于授权安装或审核通过。

## Author / 作者

1. Use a stable `x.y.z` version and an ID starting with your lowercase GitHub login (for example `octocat.meeting-notes`). Declare the real permissions and a distribution license for all text and assets. Do not include confidential instructions, account data, credentials or installers. Raw files, including `extension.json`, must total at most 8 MiB.
2. On a client with community submission support, use the Extension Center's author tools to inspect your source and export a submission. Alternatively, in a client source checkout with the community tools, run `pnpm market submit ./source ./new-submission.json`. The file must be new and outside the source. The output is a complete, **unsigned** source snapshot; base64 is not encryption. Inspect every included file before sharing.
3. Open the [submission form](https://github.com/FPAwakening/kaelvik-market/issues/new?template=extension-submission.yml). State the exact package digest, ID, version, permissions, license and what changed. Attach the snapshot or link to it in a public repository at a **full commit SHA**. Only the person publishing the issue sends this data. An edited attachment or new digest needs a new review.

使用本人 GitHub 登录名的小写形式作为 ID 的第一段，版本号采用稳定的 `x.y.z`。先确认全部内容可以公开并注明许可；在支持投稿的客户端中，从扩展中心的作者工具检查并导出投稿文件，或使用上述命令在源码目录之外生成新文件。JSON 包含源文件的全部内容，**不是加密包**。填写表单并附上该文件或固定提交的链接，才能送审；客户端不会代为上传。

## Review and release / 审核与签名

Use trusted local tools from the client checkout. Never run tools from an author, a fork or an attachment. Never automatically download issue links, render active content, run commands from the submission, or expose a signing key to issue-driven automation.

1. Review the issue manually: confirm the authenticated author (not a name in the text), their numeric GitHub account ID, namespace, ownership of prior versions, distribution license, and the reason each permission is needed. Download just the public snapshot, not an installer. Decline by explaining the issue and closing the submission; do not create an approval.
2. Run `node scripts/market/community.mjs inspect incoming.json --extract new-review-folder`. Inspect the extracted manifest, **all** localized text, assets and any changed permissions as data; inspect the hash printed by the tool against the author's public digest. Fetch no suggested URLs automatically. Use the digest of the exact bytes actually reviewed. Request changes rather than accepting a new digest on an old approval.
3. After a human decision, run the following locally. The signer must control the market checkout and its approved records. Inputs include the issue number and the account ID independently verified by the reviewer. The command does **not** authenticate a GitHub identity by itself.

   ```text
   node scripts/market/community.mjs approve incoming.json /path/to/kaelvik-market --digest <reviewed-sha256> --author octocat --github-id <account-id> --issue <issue-number>
   ```

   For a runtime-v1 package, specify the separate `/path/to/kaelvik-market/runtime-v1` market directory instead. The tool checks the declared type against the channel. The command binds the approval to the ID, version, permissions, digest and account. The trusted record and exact source bytes go into that channel's `community/approved/<id>/<version>.json`; do not copy author-supplied approvals here. New versions need a new approval. An older version cannot be silently replaced. An account rename or transfer requires a separate ownership review, not a new author claiming the namespace.
4. In the protected offline signing workspace, inspect changes to the **entire approved ledger, policy and first-party sources**. Use the current client publisher against the relevant market checkout. It rejects unlisted first-party sources, rechecks the approved data, builds against the original manifest and updates the index last. No issue action can sign anything. Use an independent offline rehearsal key **only in a fresh test market**, never to replace a live release. Reconcile any retained review lock after a crashed build before retrying. Only a maintainer may separately publish the checked output and mark the issue listed after verifying the public index.

维护者应核对发帖的真实 GitHub 账号、稳定数字 ID、许可和权限，逐文件检查解包内容。先离线 `inspect`，人工决定后用精确摘要 `approve`。官方源的投稿记录和政策只能由维护者写入，不能复制投稿者提供的“批准文件”。再到可信的离线签名工作区核对差异，使用新版发布工具构建并独立发布。生成回执、测试签名、生成本地索引都不代表公开上架成功。
