# 2026-11-18-03 · Banzpick 企业邮箱 AgentMail 接入

> 只增不改 · 交接纪要
> 域名：`banzpick.com`（D-005 / SITE-004）
> 流程：`E:\my projects\网站部署\流程\03-企业邮箱接入.md`
> 台账：`E:\my projects\网站部署\台账\域名台账.md` / `.yml`

## 1. 任务与选型

- 用户要求：给 `banzpick.com` 配企业邮箱，**免费优先、AI/后端能收发**；传统邮箱界面不是硬需求，云盘/日历可后补。
- 对比过的方案：
  - **AgentMail Free**：1 自定义域名 / 3 inbox / 3 GB / 3,000 月 / 100 日；API + MCP；带 `Sent via AgentMail` 页脚
  - **Resend Free**：3,000 月 / 100 日 / 3 域名 / 3 inbox；API + Webhook；无 MCP
  - **Cloudflare Email Routing + Resend**：收信无限别名 + Resend 发信；需 Worker/后端
  - **腾讯企业邮免费版**：真实邮箱 + IMAP/SMTP；AI 走 IMAP/SMTP
  - **Zoho Mail Free**：免费版不含 IMAP/POP/SMTP/API，不适合 AI
- 用户拍板：**AgentMail**（免费 + MCP 最顺；接受 API-first 与页脚）。

## 2. 已完成

| 项 | 结果 |
|---|---|
| AgentMail 账号 | `1398234769@qq.com`，组织 `fei’s organization`，Free Tier |
| 自定义域名 | `banzpick.com` 已加，状态 **VERIFIED** |
| DNS（Cloudflare） | BIND zone file 一次导入 5 条：`@` MX、`mail` MX、`mail` SPF、`agentmail._domainkey` DKIM、`_dmarc` DMARC；全部 `VALID`，DoH 回读正确 |
| Inbox | `info@banzpick.com`、`admin@banzpick.com`、`ai@banzpick.com`（默认 `banzpick@agentmail.to` 已删） |
| API Key | `banzpick-admin`（Organization / Full Access），只进用户环境变量 `AGENTMAIL_API_KEY`，未落盘 |
| MCP | `https://mcp.agentmail.to/mcp`，user scope 已注册；`initialize` + `tools/list` 实测 **54 工具** |
| CLI 薄壳 | `E:\my projects\网站部署\工具\agentmail.py`（inboxes / domains / messages / send / create-inbox） |
| 内部收发 | `ai@` → `info@` 成功；`authentication_results`：SPF `pass` / DKIM `pass` / DMARC `pass` |
| 外部发信 | `info@` → `1398234769@qq.com` 测试已发，`info@` 的 Sent 里有记录 |

## 3. 待确认 / 待办

1. 用户确认 QQ 邮箱收到 `Banzpick 邮箱测试`。
2. 用户从 QQ 回一封到 `info@banzpick.com`，确认外部入站与 MX 生效。
3. 重启 Claude Code，让 MCP 读到 `AGENTMAIL_API_KEY`；当前会话 MCP 会报 missing env。
4. 可选：给后端加 AgentMail Webhook，收到新邮件自动通知/入库。
5. 可选：在网站联系板块把邮箱写成 `info@banzpick.com`。

## 4. 边界

- 免费版 3 个 inbox、100 封/天、3 GB、带 `Sent via AgentMail` 页脚；不够再升级或换服务商。
- 一个域名只能有一套 MX；换服务商要先改 MX，不能用两套并存（除非用子域）。
- 凭据只进环境变量；不要写进脚本、台账、聊天或提交。

## 5. 关联文件

- 流程：`E:\my projects\网站部署\流程\03-企业邮箱接入.md`
- 汇件：`E:\my projects\网站部署\公共调用汇件.md` §9
- 台账：`E:\my projects\网站部署\台账\域名台账.md` / `.yml`（邮箱服务段）
- 工具：`E:\my projects\网站部署\工具\agentmail.py`
- 站点：`E:\my projects\banzpick官网`
