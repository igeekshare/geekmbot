<div align="center">

<p>
  <img src="docs/images/cover.jpg" alt="geekmbot — 基于 Cloudflare 的 Telegram 双向聊天机器人" width="100%" />
</p>

# 🤖 geekmbot

**基于 Cloudflare Workers & D1 的高可用 Telegram 双向私聊机器人**

*零服务器成本 · 隐私优先不存正文 · 三页合一主小程序 · 一键自更新*

<p>
  <a href="https://workers.cloudflare.com/"><img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" /></a>
  <a href="https://developers.cloudflare.com/d1/"><img src="https://img.shields.io/badge/Database-Cloudflare%20D1-0051C3?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare D1" /></a>
  <a href="https://core.telegram.org/bots/api"><img src="https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot API" /></a>
  <img src="https://img.shields.io/badge/Version-v1.8.1-D43B34?style=flat-square" alt="Version" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3B82F6?style=flat-square" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Server-Zero%20Cost-10B981?style=flat-square" alt="Zero Server Cost" />
  <a href="https://nodegram.cc/?utm_source=github&utm_medium=readme&utm_campaign=geekmbot"><img src="https://img.shields.io/badge/TG%20%E9%A2%91%E9%81%93%E5%AF%BC%E8%88%AA-Nodegram.cc-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Nodegram.cc" /></a>
</p>

<p>
  <a href="#-核心亮点">核心亮点</a> •
  <a href="#-界面预览">界面预览</a> •
  <a href="#-架构一览">架构一览</a> •
  <a href="#agent-install">AI 一键安装</a> •
  <a href="#-快速部署">快速部署</a> •
  <a href="#-功能全景">功能全景</a> •
  <a href="#-命令速查">命令速查</a> •
  <a href="#-常见问题">常见问题</a> •
  <a href="#-生态推荐">生态推荐</a> •
  <a href="#-鸣谢">鸣谢</a> •
  <a href="#-开源许可">开源许可</a>
</p>

</div>

---

## ✨ 核心亮点

<table>
  <tr>
    <td width="50%">
      <h3>🆙 一键自更新与回滚</h3>
      <p>在机器人菜单内点一下即可自动拉取最新 Release 并部署；上线后自动自检，失败自动回滚上一版，也支持随时手动回滚。</p>
    </td>
    <td width="50%">
      <h3>📱 三页合一主小程序（管理员专属隔离）</h3>
      <p>自动通过 <code>setChatMenuButton</code> 仅在主管理员私聊左下角挂载「管理台」按钮，访客侧不展示小程序入口；采用 <b>GEEK 珊瑚红 × PCB 电路</b>品牌视觉，集成<b>访客列表、网页管理台、新手引导</b>三页，支持双主题切换、自动续期与访客误入友好引导。</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🛡️ 四档人机验证 + 通行证 + 暂存补发</h3>
      <p>支持 <b>Turnstile</b>、<b>顺序点击</b>、<b>随机选择题</b>（内置 15 题 / 可自定义题库）、<b>静态问答</b>四档验证；验证期消息仅暂存 <code>message_id</code>、通过后自动补发；支持签发<b>一次性通行证</b>。</p>
    </td>
    <td width="50%">
      <h3>🔁 自然流畅的双向体验</h3>
      <p>每位访客对应管理群独立话题（Topic），支持整段/片段引用转发、<b>媒体组（相册）双向聚合转发</b>、编辑原地同步（附 <code>✍🏼已编辑</code> 标识）、双向表情反应与 <code>/delete</code> 连带删除。</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🔒 隐私优先 · 极简落库</h3>
      <p>D1 仅持久化转发所需的消息配对关系，<b>不落盘任何已验证对话正文与文件</b>（待验证访客仅临时保留首条非 <code>/start</code> 消息短摘要用于甄别，通过验证即自动清空）；配对、去重与管理审计日志默认 90 天自动清扫。</p>
    </td>
    <td width="50%">
      <h3>💸 免费跑 · 零服务器</h3>
      <p>单文件纯 ESM Worker（<a href="worker.js"><code>worker.js</code></a>），零外部依赖，运行在 Cloudflare 免费额度内；内置服务熔断、限流、看门狗、工单结单与 <b>Cloudflare 免费额度剩余进度条</b>。</p>
    </td>
  </tr>
</table>

---

## 🖼️ 界面预览

管理员专属三页合一主小程序（**GEEK CONSOLE**，支持深浅双主题），一站式完成访客接待、首条消息广告甄别、数据统计与后台配置。

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/visitor-verified.jpg" alt="已验证访客列表与快捷操作" width="100%" />
      <br /><sub><b>访客列表 · 快捷操作</b><br />备注 / 话题 / 私聊 / 结单 / 拉黑</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/visitor-pending.jpg" alt="待验证首条消息预览与广告拦截" width="100%" />
      <br /><sub><b>待验证预览 · 拦截广告</b><br />首条消息甄别与通行证签发</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/stats-overview.jpg" alt="数据统计与访客总览" width="100%" />
      <br /><sub><b>数据统计 · 下钻总览</b><br />多维访客状态与新增趋势</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/stats-quota.jpg" alt="消息量统计与 Cloudflare 免费额度进度条" width="100%" />
      <br /><sub><b>消息量 · CF 免费额度</b><br />Workers 与 D1 实时余量监控</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/panel-basic.jpg" alt="网页管理台基础配置与验证方式" width="100%" />
      <br /><sub><b>管理台 · 基础与验证</b><br />欢迎语模板与四档验证切换</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/panel-filter.jpg" alt="管理台内容类型过滤" width="100%" />
      <br /><sub><b>管理台 · 类型过滤</b><br />8 类媒体与转发消息按需开关</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/panel-keywords.jpg" alt="管理台屏蔽关键词与自动回复" width="100%" />
      <br /><sub><b>管理台 · 关键词与回复</b><br />正则拦截阈值与自动回复规则</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/panel-security.jpg" alt="管理台安全审计与失效话题巡检" width="100%" />
      <br /><sub><b>管理台 · 安全与审计</b><br />分权链接吊销与失效话题巡检</sub>
    </td>
  </tr>
</table>

---

## 🏗️ 架构一览

```mermaid
flowchart LR
    U["👤 访客私聊"] <-->|"消息 / 编辑 / 反应 / 验证"| TG["✈️ Telegram Bot API"]
    TG <-->|"POST /webhook<br/>(Secret Token 校验)"| W["⚡ Cloudflare Worker<br/>geekmbot"]
    W <-->|"用户状态 / 话题映射 / 配置<br/>(不存消息正文)"| D1[("🗄️ Cloudflare D1<br/>SQLite")]
    W <-->|"Turnstile 校验"| CF["🛡️ Cloudflare Turnstile"]
    W <-->|"独立话题双向中继"| G["💬 管理员超级群 (Topics)"]
    W <-->|"签名链接 / 管理员专属小程序 (/app)"| M["📱 主小程序 & 网页管理台"]
```

---

## 🚀 快速部署

支持 **AI Agent 全自动部署**（推荐，复制提示词即可完成）与 **Cloudflare Dashboard 网页手动部署**（零本地环境、无需绑定信用卡）两种方式。部署完成后可在机器人内随时打开内置 **📖 新手引导** 查阅详细用法。

<a id="agent-install"></a>

### 🤖 方式一：AI Agent 一键安装（推荐）

如果你正在使用 **Codex**、**反重力（Antigravity）** 或 **Claude Code**，只需提前准备好以下信息（本地需有 Node.js 与 Cloudflare 账号），将下方提示词完整复制发送给 Agent，即可自动完成「拉取代码 → 登录 Cloudflare → 创建 D1 → 部署 Worker → 写入 Secret → 注册并校验 Webhook」全流程：

| 支持的 AI Agent | 使用方式 | 说明 |
| :--- | :--- | :--- |
| **Codex**（OpenAI Codex CLI / App） | 新建会话或终端运行 `codex`，直接粘贴下方提示词 | 全程自动执行 `wrangler` 与 `curl` 命令并交互收集参数 |
| **反重力**（Google Antigravity） | 新建对话直接粘贴下方提示词 | 自动通过终端完成部署，需要 Cloudflare 网页授权时可配合浏览器平滑完成 |
| **Claude Code**（Anthropic） | 终端运行 `claude` 或在 IDE 侧栏新建会话，直接粘贴下方提示词 | 自动校验环境、生成本地部署配置、安全写入机密并验证 Webhook |

> **部署前准备**：
> 1. 在 [@BotFather](https://t.me/BotFather) 创建机器人获取 `BOT_TOKEN`；
> 2. 获取主管理员的 Telegram 纯数字 ID（`ADMIN_IDS`）；
> 3. 新建群组并**先开启「话题（Topics）」**，拉入机器人设为管理员（授予**管理话题、删除消息、置顶消息**权限），获取群 ID（以 `-100` 开头）。

点击代码块右上角一键复制，直接发给 **Codex / 反重力 / Claude Code**：

```text
请帮我部署开源 Telegram 双向私聊机器人 geekmbot（仓库：https://github.com/igeekshare/geekmbot.git）到我的 Cloudflare 账号（Cloudflare Workers + D1）。
你可以通过终端命令（git、node/npx wrangler、curl 等）自动完成全流程部署，请严格按以下步骤执行：

1. 检查环境与登录状态
   - 检查本机 node、npx、curl、git 是否可用。
   - 运行 `npx wrangler whoami` 检查 Cloudflare 登录态；如果未登录，请引导我执行 `npx wrangler login` 完成 OAuth 授权后再继续。

2. 向我收集部署参数（不要猜测或编造）
   - 必填参数：
     - `BOT_TOKEN`（Telegram Bot Token）
     - `ADMIN_IDS`（主管理员纯数字 ID，多个用英文逗号分隔）
     - `ADMIN_GROUP_ID`（已开启「话题 Topics」的超级群 ID，必须以 `-100` 开头，且机器人已是群管理员并拥有管理话题、删除消息、置顶消息权限）
   - 可选参数（先询问我是否需要配置，不需要则跳过）：
     - Cloudflare Turnstile 密钥（`TURNSTILE_SITE_KEY`、`TURNSTILE_SECRET_KEY`）
     - 一键自更新与额度进度条（`CF_API_TOKEN`、`CF_ACCOUNT_ID`、`CF_WORKER_ID`）
     - 自定义域名 `PUBLIC_URL` 或独立签名密钥 `LINK_SECRET`
   - 自动生成一个 >=32 字符的高强度随机字符串作为 `WEBHOOK_SECRET`（如使用 `openssl rand -hex 24`），不要让我手动输入弱口令。

3. 拉取代码并创建 D1 数据库
   - 克隆 `https://github.com/igeekshare/geekmbot.git` 到本地目录（如 `geekmbot`），确认 `worker.js` 存在。
   - 执行 `npx wrangler d1 create geekmbot-db` 创建 D1 数据库（若同名已存在可询问我复用或换名），记录返回的 `database_id`。（无需手动建表，首次运行自动建表与迁移。）

4. 生成本地部署配置并部署 Worker
   - 在本地生成独立部署文件 `wrangler.local.toml`（不要提交到 Git），包含：
     - `name = "geekmbot"`（如 Worker 名已被占用则换名）
     - `main = "worker.js"`
     - `compatibility_date = "2025-01-01"`
     - `[[d1_databases]]` 块：`binding = "TG_BOT_DB"`（绑定名必须严格为 `TG_BOT_DB`）、`database_name` 与 `database_id`
     - `[vars]` 块：写入 `ADMIN_IDS`、`ADMIN_GROUP_ID` 以及我选择配置的非敏感文本变量（如 `TURNSTILE_SITE_KEY`、`PUBLIC_URL`、`CF_ACCOUNT_ID`、`CF_WORKER_ID`）
   - 先执行 `npx wrangler deploy -c wrangler.local.toml` 创建并部署 Worker，记录实际访问域名（`https://<worker>.workers.dev` 或自定义 `PUBLIC_URL`）。
   - 再使用 `npx wrangler secret put <KEY> -c wrangler.local.toml` 通过标准输入静默写入机密变量：`BOT_TOKEN`、`WEBHOOK_SECRET`（以及我选择配置的可选 Secret：`TURNSTILE_SECRET_KEY`、`LINK_SECRET`、`CF_API_TOKEN`），不要在终端或回复中明文回显任何 Token 或密钥。

5. 注册并校验 Telegram Webhook（关键步骤）
   - 调用 `https://api.telegram.org/bot<BOT_TOKEN>/setWebhook`，参数如下：
     - `url`: `https://<实际Worker域名>/webhook`
     - `secret_token`: `<生成的WEBHOOK_SECRET>`
     - `allowed_updates`: `["message","edited_message","callback_query","message_reaction","my_chat_member","chat_member"]`
   - 调用 `getWebhookInfo` 核验 Webhook URL 已生效且无 `last_error_message`。

6. 安全收尾与交付
   - 确认 `wrangler.local.toml` 未被纳入 Git 暂存区，不在对话中泄露任何敏感密钥。
   - 向我汇报部署结果（Worker 地址、D1 数据库名、Webhook 校验状态），并提示我：
     1) 用主管理员账号私聊机器人发送 `/start` 唤出主菜单，左下角会自动挂载「管理台」小程序入口；
     2) 如果未配置 Turnstile，请进入管理台将默认验证方式切换为「顺序点击」「随机选择题」或「静态问答」。
```

---

### ☁️ 方式二：Cloudflare Dashboard 手动部署

全程可通过 **Cloudflare Dashboard 网页界面** 完成，无需本地环境或绑定信用卡。

#### 1. 准备机器人与管理群
1. 在 [@BotFather](https://t.me/BotFather) 执行 `/newbot` 创建机器人并保存 `BOT_TOKEN`。
2. 新建一个 Telegram 群组，**先在群设置中开启「话题（Topics）」**，再将机器人拉入群并设为管理员，至少授予 **管理话题**、**删除消息**、**置顶消息** 三项权限。
3. 获取管理员数字用户 ID，以及该话题超级群的群 ID（以 `-100` 开头）。

#### 2. 创建 D1 数据库并部署 Worker
1. 在 Cloudflare Dashboard 进入 **存储和数据库 → D1**，创建一个数据库（如 `geekmbot-db`）。**无需手动建表**，首次运行自动建表与迁移。
2. 进入 **Workers 和 Pages → 创建 Worker**，将 [`worker.js`](worker.js) 完整粘贴并部署，记下 Worker 域名（如 `https://xxx.workers.dev`）。
3. 在 Worker 的 **设置 → 绑定** 中添加 D1 绑定，变量名称必须严格填为 `TG_BOT_DB`。

#### 3. 配置环境变量

在 Worker 的 **设置 → 变量和机密** 中按需添加：

| 变量名 | 必填 | 类型 | 说明 |
| :--- | :---: | :---: | :--- |
| `BOT_TOKEN` | ✅ | Secret | Telegram Bot Token |
| `ADMIN_IDS` | ✅ | Text | 主管理员 Telegram 数字 ID，多个以英文逗号分隔 |
| `ADMIN_GROUP_ID` | ✅ | Text | 开启话题的超级群 ID（必须以 `-100` 开头） |
| `WEBHOOK_SECRET` | ✅ | Secret | 自定义随机字符串（≥16 字符），用于校验 Webhook 来源 |
| `TURNSTILE_SITE_KEY` | ⬜ | Text | Turnstile 站点密钥（小部件主机名仅填 Worker 域名；默认启用 Turnstile，不配请在管理台切换其他验证方式） |
| `TURNSTILE_SECRET_KEY` | ⬜ | Secret | Turnstile 服务端密钥 |
| `LINK_SECRET` | ⬜ | Secret | 网页签名链接专用密钥（不填默认复用 `WEBHOOK_SECRET`） |
| `PUBLIC_URL` | ⬜ | Text | 自定义访问域名，覆盖自动推导的 Worker 地址 |
| `API_BASE` | ⬜ | Text | 自定义 Telegram Bot API 地址（强制 HTTPS，默认 `https://api.telegram.org`） |
| `CF_ACCOUNT_ID` | ⬜ | Text | 一键自更新：Cloudflare 账号 ID |
| `CF_WORKER_ID` | ⬜ | Text | 一键自更新：目标 Worker 名称 / ID |
| `CF_API_TOKEN` | ⬜ | Secret | 一键自更新：使用「编辑 Cloudflare Workers」模板创建的 API Token（追加 `Account Analytics: Read` 权限后，可在数据统计页查看 Cloudflare 免费额度剩余进度条） |

#### 4. 注册 Webhook（关键步骤）

> ⚠️ Webhook 路径固定为 `/webhook`，必须携带 `secret_token` 与完整 6 项 `allowed_updates`，否则编辑同步、表情反应、拉黑提醒或成员看门狗将不生效。建议在终端执行，避免将 Token 留在浏览器历史记录中。

```bash
TG_BOT_TOKEN='<你的BOT_TOKEN>'
curl -X POST "https://api.telegram.org/bot$TG_BOT_TOKEN/setWebhook" \
  --data-urlencode "url=https://<你的Worker域名>/webhook" \
  --data-urlencode "secret_token=<你的WEBHOOK_SECRET>" \
  --data-urlencode 'allowed_updates=["message","edited_message","callback_query","message_reaction","my_chat_member","chat_member"]'
```

返回 `{"ok":true,"result":true}` 即成功，可执行 `curl "https://api.telegram.org/bot$TG_BOT_TOKEN/getWebhookInfo"` 自查状态。随后用主管理员账号**私聊机器人**发送 `/start` 即可唤出主菜单。

#### 5. 使用主小程序入口（自动注册，无需配置 Main App）

部署完成且机器人收到首次请求（或主管理员私聊发送 `/start`）后，Worker 会自动调用 `setChatMenuButton` **仅在主管理员的私聊输入框左下角**挂载常驻「管理台」按钮，一键打开 `/app` 三页合一主小程序；访客侧保持普通对话界面，不会看到「打开」按钮。

> **提示**：如果你此前在 [@BotFather](https://t.me/BotFather) 中手动配置过全局 `Main App`（`/mybots` → 选择机器人 → `Bot Settings` → `Main App`），Telegram 会向所有访客在聊天列表显示「打开」按钮，建议在 BotFather 中将其停用或移除。即便保留，普通访客误点进入 `/app` 后也会看到简洁的状态提示与「返回聊天」按钮，不会暴露后台页签或弹出报错。

#### 6. 升级版本

- **一键自更新**：已配置 `CF_*` 变量时，在主菜单点击「🔄 检查更新」即可一键升级与自动自检回滚。
- **手动升级**：直接用最新版 [`worker.js`](worker.js) 覆盖 Worker 代码部署即可，D1 数据库自动幂等迁移，历史数据完整保留。

---

## ⚙️ 功能全景

<details open>
<summary><b>🛡️ 验证体系、暂存补发与一次性通行证</b></summary>

- **四档验证方式自由切换**：
  - **Cloudflare Turnstile**：HMAC 签名页、绑定访客身份与 `hostname` 校验、有效期可调。
  - **顺序点击**：3×3 Emoji 按钮盘，无需 Turnstile 密钥，每步洗牌防脚本。
  - **随机选择题**：2×2 按钮单选，内置 15 题常识题库，支持在管理台可视化增删自定义题库（上限 50 题）。
  - **静态问答**：自定义问答与连错防穷举锁定。
- **验证期消息暂存补发**：未验证访客发出的普通消息仅暂存 `message_id`（不存正文，默认上限 5 条、10 分钟有效），验证通过后自动按序补发入话题。
- **待验证首条消息预览**：未验证访客发送的首条非 `/start` 消息会自动提取摘要（上限 240 字，支持文本及图片/视频/语音/贴纸/文件/转发类型标签）并在访客列表「待验证」卡片展示（仅发送 `/start` 时自动隐藏），通过验证后自动清空。
- **一次性通行证 & 调试**：主管理员可在访客列表签发用后即焚的通行证；支持 `/testverify` 无痕自测与 `/reverify` 重置验证，流程消息自动清理。

</details>

<details>
<summary><b>🔁 消息转发、相册聚合、编辑与表情同步</b></summary>

- **媒体组（相册）双向聚合转发**：多图/视频相册短暂聚合后以 `copyMessages` 原样排版转发，逐条写入 `rxmap` 双向配对，失败自动降级逐条补发。
- **整段与片段引用保留**：双向转发自动换算消息配对，保留回复引用与局部引用片段。
- **消息编辑原地同步**：双向编辑文字、媒体说明或替换媒体时原地更新对侧副本，自动附 `✍🏼已编辑` 标识；失败时智能回退不丢消息。
- **表情反应与特殊消息**：支持普通 Emoji 反应双向同步；投票、位置、名片等无法复制的消息自动生成摘要占位卡；回复消息发 `/delete` 连带删除私聊原消息。

</details>

<details>
<summary><b>👥 访客管理、工单结单与群安全</b></summary>

- **管理员备注与话题前缀**：`/note` 或网页列表编辑备注，自动同步资料卡与话题标题前缀（如 `备注｜昵称 (ID)`），支持按备注搜索。
- **工单式软结单**：支持 `/close`、`/open` 与访客列表按钮，同步开关话题并通知访客；管理台可切换手动关闭话题时为「自动重开」或「关闭即结单」。
- **失效话题巡检清理**：管理台分批巡检工具与 `/cleanup` 命令，无副作用清理已被手动删除的孤儿话题映射（保留档案与备注）。
- **信任例外与防打扰**：支持 `/trust` / `/untrust`、资料卡与列表开关，豁免验证、限流、过滤、关键词拦截与超时清理；可选静默拦截访客未知 `/` 命令。
- **拉黑联动与看门狗**：多入口统一拉黑；访客主动拉黑机器人时即时告警并自动重置验证；管理群成员看门狗监测非授权进群与机器人掉权。

</details>

<details>
<summary><b>⏸️ 服务熔断、抗刷屏与高可靠投递</b></summary>

- **一键服务熔断**：支持 `/pause [分钟]`、主菜单或网页管理台暂停接待；熔断期间自动删除访客新消息、拒收编辑/反应，恢复后提示卡原地翻牌为「✅ 服务已恢复」。
- **At-Least-Once 可靠投递**：处理完成后回执 `200`，内置两阶段去重、429 限流分流与死信告警；提供令牌桶限流、8 类内容过滤、正则安全校验、自动回复与关键词黑名单。

</details>

<details>
<summary><b>📱 主小程序、网页管理台与安全审计</b></summary>

- **一站式网页管理台**：基础配置、参数开关、选择题题库、文案模板、话题名样式、协管员与豁免名单全量网页化，支持未保存防丢提醒。
- **访客列表与数据统计**：服务端分页、六视图横滑切换（全部 / 已验证 / 待验证 / 已拉黑 / 被拉黑 / 数据统计）、统计数字下钻二级名单（含已结单）、可拖动浮动搜索胶囊；待验证卡片支持首条消息摘要预览（长文本默认两行折叠、点击可展开），设置了公开 `@username` 的访客卡片提供「👤 私聊」按钮一键直达对方对话框。
- **Cloudflare 免费额度进度条**：数据统计页内置免费额度剩余进度条与状态徽章（仅主管理员可见），实时呈现 Workers 今日请求、D1 今日读取/写入及当前 D1 数据库容量余量；复用 `CF_API_TOKEN`（追加 `Account Analytics: Read` 权限），内置 3 分钟缓存与 30 秒刷新防抖，每日额度于北京时间 08:00 自动重置。
- **安全与审计中心**：三页分权签名与按页一键吊销、敏感写操作一次性 Nonce 防重放、90 天管理操作审计日志与结构化 JSON 运行日志。

</details>

---

## ⌨️ 命令速查

命令菜单按身份自动隔离注册：访客仅可见 `/start`，管理员命令仅在对应场景生效。

### 管理员私聊命令

| 命令 | 说明 |
| :--- | :--- |
| `/start` | 唤出主管理员菜单（自动清理旧菜单） |
| `/panel` | 临时直达网页管理台 |
| `/testverify` | 生成测试用 Turnstile 验证链接（不写入访客数据） |
| `/version` | 查看当前版本、检查更新或触发一键自更新/回滚 |
| `/pause [分钟]` | 开启服务熔断（默认 60 分钟，上限 10080 分钟） |
| `/resume` | 立即解除服务熔断并翻牌通知访客 |

### 管理群话题命令

| 命令 | 说明 |
| :--- | :--- |
| `/note <内容>` | 添加或修改当前访客备注（不带内容则查看） |
| `/notedelete` | 删除当前访客备注 |
| `/ban` / `/unban` | 拉黑或解除拉黑当前访客 |
| `/close` / `/open` | 关闭（工单结单）或重开当前访客对话，同步开关话题 |
| `/trust [用户ID]` | 设为信任访客（仅主管理员，未验证者直接通过并补发暂存消息） |
| `/untrust [用户ID]` | 取消信任标记（仅主管理员） |
| `/cleanup` | 分批巡检并清理失效话题映射（仅主管理员，通用话题也可发） |
| `/reverify` | 重置当前访客为待验证状态（连带撤销信任） |
| `/card [用户ID]` | 重建当前话题资料卡，或重新绑定指定用户 ID |
| `/delete` | 回复某条消息发送，连带删除话题副本与访客私聊消息 |
| `/clear` | 整段清空双向聊天记录（保留话题与档案，仅主管理员） |
| `/terminate [ID]` | 彻底清除访客（话题、私聊副本、档案与未用通行证，仅主管理员） |
| `/pause` / `/resume` | 在任意话题内快捷开启或解除服务熔断 |

---

## ❓ 常见问题

<details>
<summary><b>1. 提示「创建话题失败」或私聊 <code>/start</code> 没反应？</b></summary>

1. 确认群组已开启**话题（Topics）**且 `ADMIN_GROUP_ID` 以 `-100` 开头，机器人为群管理员并具备**管理话题 / 删除消息 / 置顶消息**权限。
2. 确认已在**私聊机器人**发送 `/start`，且 `BOT_TOKEN`、`ADMIN_IDS`（纯数字）、`WEBHOOK_SECRET` 与 D1 绑定名 `TG_BOT_DB` 配置正确。
3. 运行 `getWebhookInfo` 检查是否有 `401` 错误（通常为 `secret_token` 与 `WEBHOOK_SECRET` 不一致或路径未以 `/webhook` 结尾）。

</details>

<details>
<summary><b>2. 为什么消息编辑同步、表情反应、拉黑提醒或成员看门狗不生效？</b></summary>

通常是注册 Webhook 时漏传了完整的 `allowed_updates` 参数。请按上文「注册 Webhook」命令重新执行一次 `setWebhook`。

</details>

<details>
<summary><b>3. 访客提示「验证服务尚未配置完成」怎么办？</b></summary>

默认验证方式为 Turnstile；若未配置 `TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY`，机器人不会自动回退问答。请补齐密钥，或在网页管理台将验证方式切换为**顺序点击**、**随机选择题**或**静态问答**（若选静态问答请务必修改默认答案）。

</details>

<details>
<summary><b>4. 手动关闭话题等于拉黑访客吗？</b></summary>

不等于。默认策略（`reopen`）下未拉黑访客发消息时会自动重开话题；如需将关闭话题联动为工单结单，可在网页管理台切换为「关闭即结单」（`close_chat`）。彻底禁止发消息请使用 `/ban` 或拉黑开关。

</details>

---

## 🧭 生态推荐

<p>
  <a href="https://nodegram.cc/?utm_source=github&utm_medium=readme&utm_campaign=geekmbot">
    <img src="docs/images/nodegram.jpg" alt="Nodegram — 发现值得长期关注的 Telegram 中文频道" width="100%" />
  </a>
</p>

> **[Nodegram (nodegram.cc)](https://nodegram.cc/?utm_source=github&utm_medium=readme&utm_campaign=geekmbot)** — 同样由本项目作者维护的 **Telegram 优质中文频道导航与发现平台**
>
> - **精选分类**：聚焦 AI、独立开发、科技数码、出海、SaaS、投资理财等高质量信息源。
> - **数据驱动**：基于真实活跃度、增长趋势与质量评分筛选频道，拒绝低质营销号。
> - **快捷检索与收录**：支持按频道名、`@username`、`t.me` 链接与 `Cmd/Ctrl + K` 秒搜；如果你也在运营自己的 TG 频道，欢迎前来浏览或提交收录 👉 [nodegram.cc](https://nodegram.cc/?utm_source=github&utm_medium=readme&utm_campaign=geekmbot)

---

## 🙏 鸣谢

本项目基于以下开源项目构建与迭代，特此向原作者与维护者致谢：

- **[realadmin/TGbot-D1](https://github.com/realadmin/TGbot-D1)** — 提供了 3.0.5 增强版核心代码、Turnstile 验证、三页合一主小程序、一键自更新与多轮安全审计加固。
- **[moistrr/TGbot-D1](https://github.com/moistrr/TGbot-D1)** — 原创打造了基于 Cloudflare Workers + D1 的 Telegram 话题双向机器人架构。
- **[jikssha/telegram_private_chatbot](https://github.com/jikssha/telegram_private_chatbot)** — 提供了验证期消息暂存自动补发、媒体组相册聚合转发、工单软结单、本地随机选择题验证与失效话题清理等功能设计灵感。

---

## 📄 开源许可

本项目基于 [MIT License](LICENSE) 开源，版权归 **GEEKSHARE** 所有。在保留原始版权声明与许可声明的前提下，你可以自由使用、复制、修改、合并、发布与分发本项目代码。

> 注：本项目基于上述鸣谢列出的上游项目衍生构建，上游相关代码与设计的归属及许可说明以其各自仓库原始声明为准。

<div align="center">
  <sub>如果觉得本项目对你有帮助，欢迎点亮 ⭐ Star，也请一并支持上述上游项目！</sub>
</div>
