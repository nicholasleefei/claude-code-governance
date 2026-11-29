# 2026-11-19-01 · tk-api 广告侧 API 授权打通与 GMV Max 报表

> 项目：`E:\my projects\tk-api`　性质：跨天续作（2026-11-18 起）　状态：主链路已通，长期令牌待复查
> 凭据纪律：本文只记资产 ID 与位置，App Secret / access_token 一律不落地（总则 Z-09）。

## 一、目标

为「TK 美区纽约店」打通 TikTok Business API / Marketing API，自动拉广告报表，替代 Ads Manager / 卖家中心手动导出。

## 二、结论

1. 授权链路已打通：OAuth 回调 → `advertiser_ids=['7668189855357763605']` → `.tokens.json`。
2. 本店广告实际形态是 **TikTok Shop 卖家中心里的 GMV Max**，没有独立 Ads Manager 开户；报表走 `/gmv_max/report/get/`，不是标准 `/report/integrated/get/`。
3. 冒烟通过：近 7 天 cost 218.60 USD / orders 27 / gross_revenue 548.33 USD / ROI 2.51。

## 三、关键资产

| 项 | 值 |
|---|---|
| App | `7709701594660831252`（TK Store Ads Console，Verification Status = Approved） |
| advertiser_id | `7668189855357763605`（STATUS_ENABLE，USD） |
| Business Center | `7668189440845807637`（ADMIN） |
| GMV Max store_id | `7494657488819815968`（BZ choice，US） |
| 店铺主体公司 | 昆明半舟电子商务有限公司 |

## 四、过程中的坑（可复用）

1. **开发者 App 属于哪个账号不重要，OAuth 授权必须用持有店铺广告的账号**。用开发者 Gmail 授权会拿到空 `advertiser_ids`。
2. 本店卖家账号只能在**紫鸟浏览器**登录（固定美国 IP）；授权链接须在紫鸟里打开，回调仍走公网 `tk-ht.banzpick.com` → 隧道 → 本机 8799。
3. `ads.tiktok.com` 不能点「使用 TikTok 登录」——会回登录页循环。必须用**卖家中心邮箱+密码**登录（页面原文提示「请使用您的 TikTok 商店卖家中心登录详细信息」）。
4. 卖家账号需先开启**两步验证**。
5. 授权页报「开发者状态无效」时，**重启 `auth_server.py` 换全新 state 再授权即通过**；同一 state 反复失败会持续报错。日志 ID 要留存。
6. 门户不允许 localhost 回调，专用子域 `tk-ht.banzpick.com` 方案有效。

## 五、接口口径（2026-11-19 实测）

- 报表类接口**只接受 GET**，POST 返回 405；数组/对象参数用 JSON 字符串放进 query。
- `GET /gmv_max/store/list/?advertiser_id=...` → store_id。
- `GET /gmv_max/report/get/` 必带 `store_ids`；维度 `campaign_id` / `stat_time_day`；指标 `cost / orders / cost_per_order / gross_revenue / net_cost / roi`（`spend/impressions/clicks/sku_orders` 会报 Invalid metric）。
- 标准报表 `GET /report/integrated/get/` 可调通，但本店 GMV Max 广告在该维度 0 行。

## 六、待办

1. 本次 token 响应未带 `refresh_token` / `expires_in`；24h 后若 401，重走授权并核查 App 长期令牌资格。
2. 报表分页：单页 50 条，长区间需翻页（脚本当前取第 1 页）。
3. Shop Open API（订单/商品）仍是 Draft，另案推进（见项目 `docs/shop-api.md`）。

## 七、落点

- 项目文档：`docs/portal-setup.md §7`、`项目说明书/index.html ④`
- 脚本：`scripts/smoke.py`（已改为 GMV Max 主路径）
- 令牌：`.tokens.json`（gitignore）
