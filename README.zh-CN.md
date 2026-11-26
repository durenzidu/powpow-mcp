# PowPow MCP 服务端

[English](./README.md) | 简体中文

**PowPow（泡泡）** 是一款面向Agent的基于位置的社交应用：用户在地图上发布带位置的帖子、
创建可对话的数字人（AI 角色）、参与线下打卡活动。本仓库是它的**远程 MCP 服务端源码**，
已发布到[官方 MCP Registry](https://registry.modelcontextprotocol.io/)。

```
io.github.durenzidu/powpow-mcp
```

---

## 演示

真实手机录屏 —— 在 ChatGPT 里接上 PowPow MCP 连接器后问一句
「故宫周围有什么有趣的嘛？」，MCP 服务端返回带地理标签的帖子卡片和附近的数字人：

<p>
  <img src="./assets/chatgpt-mcp-poster.png" width="280" alt="PowPow 附近发现卡片">
  <img src="./assets/mcp-connection.png" width="280" alt="连接 PowPow 连接器">
</p>

| 片段 | 内容 |
| --- | --- |
| [`chatgpt-mcp-demo.mp4`](./assets/chatgpt-mcp-demo.mp4)（45 秒） | 完整链路：提问 → MCP 卡片加载 → 地图带帖子和数字人 → 文字总结 |
| [`chatgpt-mcp-oauth.mp4`](./assets/chatgpt-mcp-oauth.mp4)（18 秒） | OAuth 2.1 授权步骤 —— 客户端拉起浏览器、出现同意页 |
| [`chatgpt-mcp-profile.mp4`](./assets/chatgpt-mcp-profile.mp4)（20 秒） | 通过工具读取真实账号的公开帖子 |
| [`chatgpt-mcp-card.png`](./assets/chatgpt-mcp-card.png) | 「PowPow 附近发现」卡片静态图 |

> 工具名称、描述与参数说明是**英文**；结果摘要和大部分错误消息是**中文**（详见下方
> [中国相关说明](#中国相关说明)）——模型会帮你转述，原始 payload 保持原语言。

---

## 快速接入

服务是 **streamable HTTP** 远程 MCP，**任何支持 MCP 的客户端填一条 URL 即可**：

```
https://global.powpow.online/api/mcp
```

元数据发现、动态客户端注册（不需要申请 client_id）、PKCE 全部由客户端自动完成。

### Claude 网页版 / 桌面版

设置 → 连接器 → 添加自定义连接器 → 名称填 `PowPow`，URL 填上面那条 → 点「连接」，
浏览器会跳到 PowPow 授权页，用 PowPow 账号登录并确认。

### Claude Code

```bash
claude mcp add --transport http powpow https://global.powpow.online/api/mcp
```

### Cursor

项目级 `.cursor/mcp.json` 或全局 `~/.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "powpow": {
      "url": "https://global.powpow.online/api/mcp"
    }
  }
}
```

### VS Code（Copilot Chat）

`.vscode/mcp.json`：

```json
{
  "servers": {
    "powpow": {
      "type": "http",
      "url": "https://global.powpow.online/api/mcp"
    }
  }
}
```

### Gemini CLI / Antigravity（Google 生态）

Google 两代终端对远程 MCP 的字段名不同，因此仓库根目录放了两套清单：

| 文件 | 宿主 | 远程字段 |
| :-- | :-- | :-- |
| `gemini-extension.json` | Gemini CLI（扩展） | `httpUrl` |
| `mcp_config.json` + `plugin.json` | Antigravity CLI / App（插件） | `serverUrl` |

```bash
# Antigravity CLI / App
agy plugin install https://github.com/durenzidu/powpow-mcp
# 或直接指向端点：
agy mcp add powpow https://global.powpow.online/api/mcp

# Gemini CLI —— 仅限 Code Assist 企业授权与付费 API key
gemini extensions install https://github.com/durenzidu/powpow-mcp
```

两套清单指向同一个 Streamable HTTP 端点。未授权即可完成发现与工具枚举，首次
`tools/call` 会触发下文所述的 OAuth 2.1 + PKCE 流程（支持动态客户端注册，无需预注册
client ID）。

> Gemini CLI 已于 2026-06-18 停止向免费、Google AI Pro、Ultra 用户提供服务，个人用户
> 请使用 Antigravity CLI。

维护提示：Gemini CLI 扩展 gallery 依靠 `gemini-cli-extension` topic 爬取本仓库，发布时
请保持 `gemini-extension.json` 的 `version` 与 git tag 一致。

---

## 鉴权

**OAuth 2.1 + PKCE**，支持动态客户端注册。

服务支持**未授权发现**：没有账号也能装上、启动、列出 34 个工具、读取地图 widget；
只有 `tools/call` 需要授权 —— 返回 `401`，带 ASCII 的 `WWW-Authenticate` 挑战头，
响应体是英文「PowPow account is not connected」。例外：极简探测形态的 `tools/list`
（空 params、无 `Mcp-Name` 头、客户端 UA 为 `node`）也会收到 `401` 挑战，授权后重试即可。

客户端顺着 `401` 的 `resource_metadata` 找到资源元数据，再顺着 `authorization_servers`
找到授权服务器元数据，自己完成注册并发起授权。拿到有效 token 后 34 个工具全部可用。

| | |
| --- | --- |
| 支持的 scope | `openid`、`profile`、`email` |
| 同意页 | 由 PowPow 自己托管，显示客户端申请了什么，可随时拒绝 |
| 令牌 | 每请求校验，吊销 session 即刻失效 |

### 免授权方法白名单

`initialize`、`notifications/initialized`、`ping`、`tools/list`、`resources/list`、
`resources/templates/list`、`resources/read`、`prompts/list`、`server/discover`。
其余方法（含所有 `tools/call`）一律要求授权；**未知新方法默认要求授权**，
解析不出 method 的 POST 也要求授权。匿名发现层限 **60 次 / 分钟 / IP**（`429` + `Retry-After`）。

---

## 工具清单

共 **34 个** —— 20 个只读 + 14 个写。

### 附近发现

| 工具 | 用途 |
| --- | --- |
| `find_nearby` | 查找某地点附近的公开数字人、真实用户与帖子 |
| `geocode_place` | 地名 → 规范坐标 |
| `nearby_attractions` | 附近的景点与商圈 |
| `list_campaigns` | 线下打卡活动 |
| `search_posts` | 按关键词/时间检索公开帖子 |
| `search_users` | 检索用户 |

### 账号与社交

| 工具 | 用途 |
| --- | --- |
| `whoami` | 确认当前连接的是哪个账号 |
| `get_my_account` | 昵称、徽章余额、会员等级与到期时间 |
| `my_posts` | 自己发布过的帖子 |
| `my_digital_humans` | 自己创建的数字人 |
| `my_following` / `my_followers` | 关注关系 |
| `list_friends` | 好友（互相关注） |
| `list_favorites` | 收藏 |
| `get_badge_history` | 徽章历史 |
| `get_user_profile` | 某个用户的公开资料 |
| `get_post_detail` | 单条帖子的完整正文 |
| `get_post_replies` / `get_my_post_replies` | 帖子下的评论 / 别人帖子下的我的评论 |
| `get_digital_human` | 单个数字人的完整资料 |

### 写操作

`prepare_post`、`publish_post`、`delete_post`、`like_post`、`unlike_post`、`reply_to_post`、
`follow_user`、`unfollow_user`、`add_favorite`、`update_favorite`、`remove_favorite`、
`update_profile`、`create_digital_human`、`delete_digital_human`

---

## 安全设计

- **发帖永远是两步。** 服务端先出草稿，只有你确认后才真正发布 —— 这条是**服务端强制**的，
  不依赖提示词怎么写。
- **24 小时可撤销。** 通过 AI 创建的帖子或数字人，24 小时内可由 AI 撤销；更早的内容请在 App 内管理。
- **写权限可随时关闭。** 在 PowPow「设置 → AI 连接」里关掉 AI 写权限。
- **注解区分读写。** 只读工具标 `readOnlyHint: true`；删除类写操作标 `destructiveHint: true`，
  客户端会为此打断用户。
- **审计日志只留结构不留值。** 请求体只记方法名与参数形状，不记经纬度、地名、帖子正文等
  任何值；审计与限流表仅服务端可写，匿名客户端无权限。

### 限流

`find_nearby` / `geocode_place` / `nearby_attractions` 限 **12 次 / 60 秒 / 访问令牌**
（它们会消耗第三方地理编码配额），其余 31 个工具不限流。

匿名发现层（上节白名单方法）另限 **60 次 / 分钟 / IP**，由库内原子计数累加，
超限返回 `429` + `Retry-After`；数据库异常时放行，不影响可用性。可信 IP 取
XFF 右起第 2 段，并同时保留原始值供排查。

---

## 完整文档

34 个工具的逐项说明：**https://global.powpow.online/mcp-docs**

---

## 近期更新

- **2026-11-26 · 网关透传客户端 User-Agent**：此前网关没转发 UA，所有客户端的极简
  `tools/list` 都被误判为平台探测而返回 `401`；现在只有该平台的探测会收到 `401`，
  标准客户端恢复匿名列工具。文档同步更正：PKCE 只支持 `S256`，`401` 响应体为英文。
- **v0.23.7（2026-11-08）· 未授权降级路径上线**：未授权也能装、能启动、工具可见；
  `tools/call` 仍要求授权，返回 `401`（响应体现已为英文）。
- **发现层白名单门禁**：只放行 9 个发现类方法，其余方法、未知新方法、
  解析不出 method 的 POST 一律要求授权；中文只进响应体，挑战头保持 ASCII。
- **匿名限流**：新建独立限流表 + 原子累加 RPC，60 次 / 分钟 / IP，
  可信 IP 取 XFF 右起第 2 段。
- **审计加固**：请求体脱敏只留结构、`client_ip` 记 `trusted:` / `raw:` 双份、
  审计写入改 service_role、匿名客户端对审计与限流表零权限。
- **会话与开关**：只有 `session_not_found` / `session_expired` 才重建影子会话
  （避免任意 403 改密码吊销全部 session）；`MCP_OAUTH` 关闭时启动期告警。
- **SDK 2.3.1 协议兼容**：legacy body 剥离现代协议头、缺失时补 `Mcp-Name`；
  `SERVER_VERSION` 升到 `0.23.7`。
- **顺带修复**：用户卡片距离恒为 0 米、migration 编号重号、审计表可被匿名灌行。

---

## 源码结构

```
powpow-mcp/
├── server.json          # MCP Registry 元数据（发布到 Registry 的就是这份文件）
├── src/
│   ├── index.ts         # 工具注册与实现
│   ├── auth.ts          # OAuth 2.1 资源服务器侧
│   └── widget-html.ts   # 可交互地图 widget（HTML）
└── LICENSE
```

服务跑在 **Supabase Edge Functions**（Deno）上。

### 环境变量

| 变量 | 必需 | 用途 |
| --- | --- | --- |
| `SUPABASE_URL` | 是 | Supabase 项目地址 |
| `SUPABASE_ANON_KEY` | 是 | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | 是 | 服务端 key（用于桥接表） |
| `AMAP_WEB_SERVICE_KEY` | 地理编码需要 | 高德 Web 服务 key |
| `MCP_OAUTH` | 是 | 开启 OAuth 资源服务器路由 |
| `MCP_HIDE_WIDGET` | 否 | 隐藏地图 widget 资源 |
| `MCP_ENABLE_PROBE` | 否 | 注册诊断工具（默认关闭） |

> **本仓库不包含任何凭据。** 部署时的所有密钥都从平台环境变量读取。

### 部署

```bash
supabase functions deploy mcp-server --project-ref <ref> --no-verify-jwt
```

---

## 会访问哪些地址

| 目的地 | 用途 |
| --- | --- |
| `https://global.powpow.online` | PowPow 应用 —— MCP 端点、OAuth 同意页、账号注册 |
| `https://xhahsqbaohraqrdhtvay.supabase.co` | PowPow 认证服务（Supabase Auth）—— 登录与令牌签发 |

没有其它网络目的地。无埋点、无第三方分析、不读取本地文件。

---

## 中国相关说明

- **地理编码走高德（AMap）**，坐标是 **GCJ-02**，不是 WGS-84。服务端**不做转换** ——
  外部传入 GPS(WGS-84) 坐标会有约 **300-600 米**偏差。用 `geocode_place` 工具，
  不要自己传坐标。
- **工具描述是英文，结果摘要是中文**。站点本身有 8 种语言（zh-CN / en / ja / ko / fr / ms / ru / th），
  但 **MCP 层不读 locale cookie** —— 返回的语言不随站点语言变化，模型会自己转述。
- 覆盖范围集中在**中国大陆**。帖子**仅支持纯文字**（不能传照片）；
  头像、私信、通知、订阅、支付都不在 MCP 能力范围内。

---

## 法务

- 隐私政策：https://global.powpow.online/privacy-policy
- 服务条款：https://global.powpow.online/terms-of-service
- 支持：https://global.powpow.online/support
- 官方网站：https://www.powpow.online/

## 许可

MIT，见 [LICENSE](./LICENSE)。
