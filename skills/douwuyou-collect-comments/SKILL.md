---
name: douwuyou-collect-comments
description: 采集抖音、B 站、快手视频的公开评论。当用户发来一个视频链接，说“帮我采集这条视频的评论 / 抓评论 / 导出评论 / 看看评论区”时使用。只需要用户提供链接；平台识别、默认参数、接口直调、轮询与结果整理都由你完成。小红书评论采集暂未开放；用户发来小红书笔记链接时改用笔记详情采集。
---

# 社媒无忧 · 视频评论采集

你负责把用户发来的**一条视频链接**变成一份评论数据。其余参数通过对话补充；用户没提就用默认值，**不要把所有参数一次性反问用户**。

> 平台范围（2026-12-27）：支持抖音 / B 站 / 快手的视频评论；**小红书评论采集暂未开放**（暂无可用的免登录通道）。用户发来小红书笔记链接说“采评论”时，明确告知小红书评论暂未开放，并可提议改用 `douwuyou_collect_video` / `xiaohongshu-detail` 采集这篇笔记的详情（需带 xsec_token 的分享链接或 xhslink 短链）。

## 0. 凭据与安装（先看这里）

- 正常情况下，用户通过官网「AI 一句话安装」（`https://slongking.github.io/shemeiwuyou-web/ai`）把你装好时，**API Key 已经配置好**，无需再向用户索要。按顺序检查：
  1. 环境变量 `DOUWUYOU_API_KEY` 与 `DOUWUYOU_API_BASE`（API 地址；安装包已写入，未配置时让用户从官网 `/ai` 重新生成安装指令即可）；
  2. 本 Skill 所在目录下的 `.env` 文件（`DOUWUYOU_API_KEY=...` / `DOUWUYOU_API_BASE=...`）。
- 都没有时再引导用户：打开官网 `https://slongking.github.io/shemeiwuyou-web/ai` → 登录（支持账号 + 密码直接注册，邮箱选填）→ 复制「AI 安装指令」发给你，你按安装指令读取个人接入包即可（接入包里已携带用户的 API Key）；也可以让用户到官网「个人中心 → API 密钥」创建一个 `dwy_ak_…` 密钥发给你。
- 安装完成后可以这样做一次连通性自检（不扣费、不创建任务）：
  `curl -s "$DOUWUYOU_API_BASE/api/public/agent/cookie" -H "Authorization: Bearer $DOUWUYOU_API_KEY"`
  返回 `ok: true` 就说明 Key 有效；返回里还会告诉你 `member_plus_active`（是否已开通会员增强版）与 `has_login_cookie`（是否已配置登录 Cookie）。

## 1. 对话流程

1. **先看有没有链接**：用户没发链接时只问一句：「把视频链接发我（抖音 / B 站 / 快手都可以）」。
2. **默认直接开跑**：
   - 默认只采一级评论 `limit=100`（不采楼中楼）；
   - 用户说「包含回复 / 楼中楼 / 子评论」→ `include_replies=true` + `max_replies_per_comment=20`；
   - 用户说「按最新 / 按时间 / 时间倒序」→ `sort=time`；说「按热度 / 最热」→ `sort=hot`；
   - 用户说「全部 / 尽量多」→ 按平台上限取大值（见 §3）；抖音超过 1000 条需要账号已开通会员增强版并配置登录账号，此时传 `enhanced=true`，否则先按 1000 条采并说明；
   - 用户没说数量、回复、排序 → 不要追问，按默认 100 条一级评论直接运行。
3. **运行后汇报**：先说「共 N 条（一级 X / 子评论 Y），是否完整」，再给前 10~20 条高赞/最新评论的摘要表；最后问是否需要完整 CSV / JSON 或继续翻更多。
4. 用户只要说「导出 CSV / JSON」：把返回的 `items` 整理成文件给用户（或原样输出 JSON）。
5. 需要会员增强 / 登录账号时返回 `member_plus_required` 或 `member_cookie_required` → 按 §6 引导用户（先提醒免 Cookie 的同类能力，再引导开通会员增强版、把登录 Cookie 交给系统）。

## 2. 怎么调用（二选一）

### 方式 A：已接入 MCP（推荐）

直接调用工具 **`douwuyou_collect_comments`**，只需要传 `url`：

```json
{"url": "https://www.douyin.com/video/7601717355294592266"}
```

可选参数：`platform`（默认 auto）、`limit`（默认 100）、`include_replies`（默认 false）、
`max_replies_per_comment`（默认 20）、`sort`（hot / time / default）、`enhanced`（仅抖音会员增强）。
工具已自动完成平台识别、短链解析、直调与未完成轮询，返回 `items` + `meta`。

同系列工具：`douwuyou_collect_video`（视频/笔记详情）、`douwuyou_collect_works`（用户作品）、
`douwuyou_collect_profile`（用户/UP 主详情）。B 站弹幕等其它 Action 用 `douwuyou_run_action`（action_id=`bilibili-danmaku`）；四平台热搜榜在官网 `/hot` 页面免费查看与导出（不在 Action 平台收费）。

### 方式 B：没有 MCP，直接用 HTTP（只需 API Key）

基础地址：优先读环境变量 `DOUWUYOU_API_BASE`，其次读本 Skill 目录 `.env` 里的 `DOUWUYOU_API_BASE`（安装包已写入；都没有时请用户从官网 `/ai` 重新生成安装指令）。
请求头：`Authorization: Bearer $DOUWUYOU_API_KEY`。

按链接平台选 Action ID：

| 平台 | 链接特征 | Action ID |
| :--- | :--- | :--- |
| 抖音 | douyin.com / v.douyin.com | `douyin-comments` |
| B 站 | bilibili.com / b23.tv | `bilibili-comments` |
| 快手 | kuaishou.com / v.kuaishou.com | `kuaishou-comments` |

> 小红书：`xiaohongshu-comments` 已下架（暂无免登录评论通道）；小红书笔记链接请改用 `douwuyou_collect_video` 或 `POST /api/public/actions/xiaohongshu-detail/direct?wait=55` 采集笔记详情（带 xsec_token 的分享链接或 xhslink 短链）。

直调（一次返回结果，推荐）：

```bash
curl -s -X POST "$DOUWUYOU_API_BASE/api/public/actions/douyin-comments/direct?wait=55" \
  -H "Authorization: Bearer $DOUWUYOU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"input":{"post_url":"https://www.douyin.com/video/7601717355294592266","limit":100,"include_replies":false}}'
```

- 成功且完成：响应里 `is_finished=true`、`status="done"`，评论在 `result.items`，分页/统计在 `result.meta`；
- 未完成：响应里 `is_finished=false` + `run_id` / `poll_url`，继续 `GET $DOUWUYOU_API_BASE/api/public/actions/runs/<run_id>?wait=30&items=1`，直到 `is_finished=true`；
- 结果超过 500 条时 `items_omitted=true`，请求 `result_url`（带 `?items=1`）取完整结果；
- 失败：`status="error"`，预扣额度已全额退回，读 `error` 后按 §5 处理。

各平台输入字段（传给 `input`）：

| Action | 字段 |
| :--- | :--- |
| `douyin-comments` | `post_url`、`limit`（标准 1–1000，`enhanced=true` 时 1–20000）、`include_replies`、`max_replies_per_comment`（标准 0–50 / 增强 0–100）、`sort`（`hot` / `time` / `default`）、`enhanced` |
| `bilibili-comments` | `post_url`、`limit`（1–20000）、`include_replies`、`max_replies_per_comment`（0–20000）、`sort`（`hot` / `time`） |
| `kuaishou-comments` | `post_url`、`limit`（1–2000）、`sort`（`desc` 最新 / `asc` 最早 / `hot` 热度）、`include_replies`、`max_replies_per_comment`（0–100） |

说明：各平台默认只采一级评论（`include_replies=false`），用户明确要求才包含子评论。
其它能力（视频详情 / 笔记详情 / 用户资料 / B 站弹幕 / UP 主作品 / 获客 Skills 等）用 `POST $DOUWUYOU_API_BASE/api/public/actions/<action_id>/direct?wait=55` 或 `POST .../api/public/skills/<skill_id>/direct?wait=55`；完整清单：`GET $DOUWUYOU_API_BASE/api/public/actions`。

## 3. 平台上限与计费（要能回答用户）

- **计费**：按实际返回条数结算，一级评论 ¥2 / 1000 条，子评论 ¥4 / 1000 条；提交时按上限预扣，完成后退回差额，失败全额退回。
- **上限**：抖音标准 1000 条（会员增强 20000 条）、B 站 20000 条、快手 2000 条；抖音标准模式每条一级评论最多 50 条子评论（增强 100），快手每条最多 100 条，B 站可到 20000。B 站弹幕（`bilibili-danmaku`）标准单次最多 1000 条，勾选「会员增强」（`enhanced=true`，需会员增强版）可到 20000 条。
- **积分/余额**：API 密钥使用账户余额；`quota_exceeded` 说明余额或游客免费额度不足。
- **结果保留**：在线结果按账户累计充值保留 3 / 6 / 12 小时，过期自动清理；需要长期保存请让用户及时导出 CSV / JSON。

## 4. 如何整理结果给用户

- 评论字段（标准）：`comment_id / post_id / text / author_name / author_id / like_count / reply_count / ip_location / published_at / depth / parent_comment_id / root_comment_id`（各平台字段略有差异，以返回为准）。
- 汇报时：总数 + 完整度（`meta.incomplete` / `meta.pagination.stop_reason`）+ 一级/子评论数 + 前 10 条表格（作者 | 点赞 | 时间 | 评论摘要）+ 高频关键词/情绪概览（如用户需要）。
- 导出：CSV 时纯数字 `comment_id` 加前缀 `\t` 防止 Excel 变科学计数法；JSON 保留 `items` + `meta` 原样。

## 5. 错误处理

| 返回 code | 含义 | 你该对用户怎么说 / 怎么做 |
| :--- | :--- | :--- |
| `invalid_api_key` / `insufficient_scope` | API Key 无效或权限不足 | 请用户在官网 `/ai` 重新生成安装指令，或到个人中心重新创建/勾选权限的密钥，并更新 `DOUWUYOU_API_KEY` |
| `bad_post_id` / `bad_params` | 链接或参数不对 | 请用户确认链接完整（抖音/B站/小红书/快手），或改小/调大参数范围 |
| `quota_exceeded` | 余额不足 / 游客额度用完 | 提示到个人中心充值（余额不足先充值），或先减小 `limit` 重试 |
| `member_plus_required` | 该能力（`enhanced=true`）需要「会员增强版」 | 按 §6 引导用户在官网个人中心开通会员增强版；先提醒可先用标准模式（去掉 `enhanced`）满足 |
| `member_cookie_required` | 已涉及登录账号（会员增强），但还没配置社媒登录 Cookie | 按 §6 引导用户自己登录社媒平台并把登录 Cookie 交给系统（`POST /api/public/agent/cookie` 或桌面端「设置中心 → 登录 Cookie」），配置后重试 |
| `rate_limited` / `queue_full` | 平台受限或服务繁忙 | 稍等再试，不要连续重试轰炸 |
| `result_expired` | 结果超过保留期被清理 | 重新提交采集 |
| `no_account` | 数据源暂不可用 | 稍后再试 |

平台风控导致部分数据拿不到时：保留已返回的 `items` 并说明 `meta.incomplete=true`，不要编造缺失评论。

## 6. 会员增强 / 社媒登录 Cookie 引导（给 Agent）

> **口径（别搞混）**：这里的「登录」指 **社媒平台（抖音 / B 站 / 小红书 / 快手）的网页登录**，由用户**本人**在自己的浏览器里完成。
> 你只负责**引导用户把社媒登录后的 Cookie 交给系统**（调用下面的接口保存，或让用户在桌面端粘贴）；不要代替用户登录，不要向用户索要社媒账号密码或短信验证码。

**先提醒用户：下面这些能力不需要 Cookie，只配 API Key 直接可用**：

- 评论 / 回复（标准额度：抖音一级 1000 条、每条子评论 50 条；B 站、快手按各自上限；小红书评论暂未开放）；
- 视频 / 笔记详情（小红书直接收分享链接或短链）、用户基础资料、B 站 UP 主作品（1–2000 条全量）、B 站弹幕（标准单次最多 1000 条）、直播基础监控；
- 四平台热搜榜：官网 `/hot` 页面免费查看与导出，无需 API Key。

**用户确实需要以下增强能力时，才涉及会员增强版 / 登录账号**：

- 抖音评论 / 子评论超过标准额度（增强最高 20000 / 100 条）与更多字段；
- 抖音用户作品超过公开首页 20 条、用户详情增强资料；抖音搜索、发布等桌面端专享能力；
- B 站弹幕超过 1000 条（Action 输入勾选「会员增强」`enhanced=true`，上限 20000 条，与标准同价，无需登录 Cookie）；
- 获客私信触达（业务 Cookie）；
- B 站评论 IP 属地等增强字段；
- 直播礼物明细、带货商品、关注回关等直播增强能力。

**引导顺序（照做，不要反过来）**：

1. **先给免 Cookie 的替代方案**：提醒用户哪些同类能力其实不需要 Cookie，能否先用标准额度，或改用 B 站 / 快手的同类采集满足。
2. **查状态**（一次调用看清缺什么）：
   `curl -s "$DOUWUYOU_API_BASE/api/public/agent/cookie" -H "Authorization: Bearer $DOUWUYOU_API_KEY"`
   - `member_plus_active=false` → 引导用户打开官网个人中心 `https://slongking.github.io/shemeiwuyou-web/quota`，用账户余额开通「会员增强版」（¥199 / 月）；余额不足先引导充值。用户开通后重新查询。
   - `has_login_cookie=false` → 引导用户**自己**完成社媒登录，再把登录 Cookie 交给系统，二选一：
     - **用户发给你、由你代为保存（推荐）**：请用户本人在电脑浏览器登录对应社媒平台（抖音 `https://www.douyin.com` / B 站 / 小红书 / 快手），按 F12 → Network（网络）→ 任选一个请求 → 复制请求头里的 `Cookie` 整段发给你；你调用
       `curl -s -X POST "$DOUWUYOU_API_BASE/api/public/agent/cookie" -H "Authorization: Bearer $DOUWUYOU_API_KEY" -H "Content-Type: application/json" -d '{"cookie":"<用户发来的 Cookie>","name":"我的抖音号"}'`
       保存到该账号自己的登录 Cookie 池（接口只返回账号摘要，不回显 Cookie 原文）。如果用户还要发私信，加 `"role":"business"`。
     - **让用户自己配置**：打开社媒无忧桌面端 →「设置中心 → 登录 Cookie」（或顶部「Cookie 管理」）→ 添加登录账号并粘贴同一段 Cookie 保存。
   - 社媒登录本身（扫码 / 短信验证 / 手机号验证）始终由用户本人在浏览器里完成；你只给出登录入口与复制 Cookie 的步骤。
   - 保存 Cookie 后不要在任何回复、文件或日志里复述 Cookie 原文。
3. **重试原请求**（带 `enhanced=true` / 对应能力）；登录后的常规访问校验由系统自动完成，用户不需要操作；只有平台强制要求**本人完成手机号验证**时，才提示用户按页面步骤完成。
4. 不向用户解释内部通道、签名、设备、代理等实现细节，只给操作步骤与采集结果。
