<div align="center">

# 🤖 geekmbot

**基于 Cloudflare Workers & D1 的高可用 Telegram 双向私聊机器人**

*零服务器成本 · 隐私优先不存正文 · 三页合一主小程序 · 一键自更新*

<p>
  <a href="https://workers.cloudflare.com/"><img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" /></a>
  <a href="https://developers.cloudflare.com/d1/"><img src="https://img.shields.io/badge/Database-Cloudflare%20D1-0051C3?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare D1" /></a>
  <a href="https://core.telegram.org/bots/api"><img src="https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot API" /></a>
  <img src="https://img.shields.io/badge/Core-3.0.5%20%E5%A2%9E%E5%BC%BA%E7%89%88%20(v1.8.0)-6366F1?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Server-Zero%20Cost-10B981?style=flat-square" alt="Zero Server Cost" />
</p>

<p>
  <a href="#-核心亮点">核心亮点</a> •
  <a href="#-界面预览">界面预览</a> •
  <a href="#-架构一览">架构一览</a> •
  <a href="#-快速部署">快速部署</a> •
  <a href="#-功能全景">功能全景</a> •
  <a href="#-命令速查">命令速查</a> •
  <a href="#-仓库文件说明">仓库文件</a> •
  <a href="#-鸣谢">鸣谢</a>
</p>

</div>

---

> **💡 推荐入口**
> 本仓库默认推荐使用增强版核心代码 [`TGbot-D1创新版本3.0.5-增强版.js`](TGbot-D1创新版本3.0.5-增强版.js)。
> 新手部署请直接阅读专为增强版编写的 [**📘 小白向增强版部署教程**](部署教程-增强版.md)，完整功能差异与变更细节可查阅 [**📄 README-增强版.md**](README-增强版.md)。

---

## ✨ 核心亮点

<table>
  <tr>
    <td width="50%">
      <h3>🆙 一键自更新与回滚</h3>
      <p>无需打开电脑或手动改代码，在机器人菜单内点一下即可自动拉取最新版并部署；上线后自动自检，失败自动退回上一版本，也支持随时一键回滚。</p>
    </td>
    <td width="50%">
      <h3>📱 三页合一主小程序</h3>
      <p>支持通过 BotFather 配置 Main App，直接从 Telegram 聊天列表或机器人资料页打开；集成<b>访客列表、网页管理台、新手引导</b>三页，跟随深浅色主题且自动续期。</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🛡️ 四档人机验证 + 通行证 + 暂存补发</h3>
      <p>支持 <b>Cloudflare Turnstile</b>、<b>顺序点击（3×3 Emoji）</b>、<b>随机选择题（内置 15 题 / 支持自定义题库）</b>、<b>静态问答（防穷举锁定）</b> 四档验证；验证期间发送的普通消息仅暂存 <code>message_id</code>，通过后自动补发；个别访客验证受阻时可签发<b>一次性通行证</b>。</p>
    </td>
    <td width="50%">
      <h3>🔁 聊天般自然的双向体验</h3>
      <p>每位访客映射至管理群独立话题（Topic），支持整段/片段引用转发、<b>媒体组（相册）<code>copyMessages</code> 双向聚合转发</b>、消息编辑原地同步（附 <code>✍🏼已编辑</code> 标识）、双向表情反应与 <code>/delete</code> 连带删消息。</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🔒 隐私优先 · 不存正文</h3>
      <p>D1 数据库仅持久化同步所需的消息配对关系，<b>不落盘任何访客聊天正文与文件</b>；配对与去重记录默认 90 天自动清扫，并历经十轮安全审计加固。</p>
    </td>
    <td width="50%">
      <h3>💸 免费跑 · 零服务器</h3>
      <p>纯 Cloudflare Workers + D1 SQLite 架构，完全运行在 Cloudflare 免费额度之内；内置服务熔断、转发限流、成员看门狗与多协管员协同。</p>
    </td>
  </tr>
</table>

---

## 🖼️ 界面预览

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/miniapp.png" alt="主小程序（三页合一）" width="100%" />
      <br /><sub><b>主小程序（三页合一）</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/visitor-list.png" alt="访客列表" width="100%" />
      <br /><sub><b>网页版访客列表</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/panel.png" alt="网页管理台" width="100%" />
      <br /><sub><b>网页管理台</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/stats.png" alt="数据统计" width="100%" />
      <br /><sub><b>数据统计总览</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/topic-chat.png" alt="话题内接待" width="100%" />
      <br /><sub><b>话题内双向接待</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/topics.png" alt="话题列表" width="100%" />
      <br /><sub><b>备注前缀话题列表</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/stats-level2.png" alt="统计二级名单页" width="100%" />
      <br /><sub><b>统计下钻二级名单</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/main-menu.png" alt="机器人主菜单" width="100%" />
      <br /><sub><b>管理员主菜单</b></sub>
    </td>
  </tr>
</table>

<details>
<summary><b>🔎 展开查看更多界面截图（Turnstile 人机验证 / 一次性通行证 / 服务熔断）</b></summary>
<br />
<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/verify-chat.png" alt="验证提示消息" width="100%" />
      <br /><sub><b>私聊验证引导卡</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/verify-page.png" alt="Turnstile 验证页" width="100%" />
      <br /><sub><b>Cloudflare Turnstile 验证页</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/pass-chat.png" alt="通行证消息" width="100%" />
      <br /><sub><b>一次性通行证私聊下发</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/pass-page.png" alt="通行证确认页" width="100%" />
      <br /><sub><b>通行证核验确认页</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/images/pause.png" alt="服务熔断" width="48%" />
      <br /><sub><b>一键服务熔断与定时恢复</b></sub>
    </td>
  </tr>
</table>
</details>

---

## 🏗️ 架构一览

```mermaid
flowchart LR
    U["👤 访客私聊"] <-->|"消息 / 编辑 / 反应 / 验证"| TG["✈️ Telegram Bot API"]
    TG <-->|"POST /webhook<br/>(Secret Token 校验)"| W["⚡ Cloudflare Worker<br/>geekmbot"]
    W <-->|"用户状态 / 话题映射 / 配置<br/>(不存消息正文)"| D1[("🗄️ Cloudflare D1<br/>SQLite")]
    W <-->|"Turnstile 校验"| CF["🛡️ Cloudflare Turnstile"]
    W <-->|"独立话题双向中继"| G["💬 管理员超级群 (Topics)"]
    W <-->|"签名链接 / Main App (/app)"| M["📱 主小程序 & 网页管理台"]
```

---

## 🚀 快速部署

全程可通过 **Cloudflare Dashboard 网页界面** 完成，无需本地开发环境或服务器。详细图文步骤请查阅 [**📘 部署教程-增强版.md**](部署教程-增强版.md)。

### 1. 准备工作
- 在 [@BotFather](https://t.me/BotFather) 创建机器人并获取 `BOT_TOKEN`。
- 创建一个 Telegram 群组，升级为**超级群组**并开启**话题（Topics）**功能，将机器人拉入群并授予管理员权限（需包含**管理话题**、**置顶消息**、**删除消息**等权限）。
- 获取管理员用户 ID（数字 ID）与超级群组 ID（以 `-100` 开头）。

### 2. 创建 D1 数据库与 Worker
1. 登录 Cloudflare Dashboard，进入 **存储和数据库 → D1**，创建数据库（例如 `tg-bot-db`）。增强版具备**自动建表与自动迁移**能力。
2. 进入 **Workers 和 Pages → 创建 Worker**，将 [`TGbot-D1创新版本3.0.5-增强版.js`](TGbot-D1创新版本3.0.5-增强版.js) 的完整代码粘贴并部署。
3. 在 Worker 的 **设置 → 绑定** 中添加 D1 绑定，变量名称必须严格填写为 `TG_BOT_DB`。

### 3. 配置环境变量

| 变量名 | 必填 | 类型 | 说明 |
| :--- | :---: | :---: | :--- |
| `BOT_TOKEN` | ✅ | Secret | Telegram Bot Token |
| `ADMIN_IDS` | ✅ | Text | 主管理员 Telegram 数字 ID，多个 ID 使用英文逗号分隔 |
| `ADMIN_GROUP_ID` | ✅ | Text | 开启话题功能的超级群组 ID（必须以 `-100` 开头） |
| `WEBHOOK_SECRET` | ✅ | Secret | 自定义高强度随机字符串，用于校验 Telegram Webhook 来源 |
| `TURNSTILE_SITE_KEY` | ⬜ | Text | Cloudflare Turnstile 站点密钥（启用 Turnstile 验证时填写） |
| `TURNSTILE_SECRET_KEY` | ⬜ | Secret | Cloudflare Turnstile 服务端密钥（启用 Turnstile 验证时填写） |
| `LINK_SECRET` | ⬜ | Secret | 网页签名链接专用密钥（不填则默认复用 `WEBHOOK_SECRET`） |
| `PUBLIC_URL` | ⬜ | Text | 自定义访问域名，用于覆盖自动推导的 Worker 地址 |
| `API_BASE` | ⬜ | Text | 自定义 Telegram Bot API 地址（如反代或自建 Bot API Server，强制 HTTPS，默认 `https://api.telegram.org`） |
| `CF_ACCOUNT_ID` | ⬜ | Text | 启用**一键自更新**时填写：Cloudflare 账号 ID |
| `CF_WORKER_ID` | ⬜ | Text | 启用**一键自更新**时填写：当前 Worker 名称/ID |
| `CF_API_TOKEN` | ⬜ | Secret | 启用**一键自更新**时填写：具备「编辑 Cloudflare Workers」权限的 API Token |

### 4. 注册 Webhook（关键步骤）

> ⚠️ **注意**：增强版 Webhook 路径固定为 `/webhook`，且必须携带 `secret_token` 与完整的 `allowed_updates`，否则编辑同步、表情反应、拉黑提醒或成员看门狗将无法生效。

在浏览器地址栏访问以下链接（替换尖括号内容）：

```text
https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://<你的Worker域名>/webhook&secret_token=<WEBHOOK_SECRET>&allowed_updates=["message","edited_message","callback_query","message_reaction","my_chat_member","chat_member"]
```

看到返回 `{"ok":true,"result":true,"description":"Webhook was set"}` 即表示成功。此时由主管理员**私聊机器人**发送 `/start` 即可唤出主菜单。

### 5. 配置主小程序入口（推荐）

在 [@BotFather](https://t.me/BotFather) 中依次进入：
`/mybots` → 选择你的机器人 → `Bot Settings` → `Main App` → 填入 `https://<你的Worker域名>/app`。

配置完成后，即可直接从 Telegram 聊天列表或机器人资料页点击「打开」进入三页合一主小程序。

---

## ⚙️ 功能全景

<details open>
<summary><b>🛡️ 验证体系、暂存补发与一次性通行证</b></summary>

- **四档验证方式自由切换**：
  - **Cloudflare Turnstile**：HMAC 签名验证页、绑定访客 Telegram 身份与 `hostname` 严格校验、链接有效期可调。
  - **顺序点击验证**：3×3 Emoji 按钮盘，无需跳转网页与 Turnstile 密钥，每步洗牌防脚本。
  - **随机选择题验证（v1.8.0）**：2×2 按钮单选（选项随机洗牌），内置 15 道中文常识默认题库，支持在 Mini App 管理台可视化增删自定义题库（上限 50 题）与一键恢复内置题库；答错原地换题并共用防穷举锁定。
  - **静态问答验证**：支持自定义问答与防穷举锁定（连错阈值与锁定时长均可调）。
- **验证期消息暂存与自动补发（v1.8.0）**：在 Turnstile / 顺序点击 / 随机选择题模式下，未验证访客直接发送的普通消息仅暂存 `message_id`（不存正文，默认最多 5 条、10 分钟内有效），验证通过后自动按序补发至访客话题并下发回执（开关、上限与文案均可在管理台配置）。
- **一次性通行证**：主管理员可在访客列表直接向待验证访客签发绑定本人的临时通行证，用后即焚。
- **验证调试与清理**：支持 `/testverify` 无痕自测与 `/reverify` 重置验证；验证流程产生的临时消息与 `/start` 命令自动清理，保持对话清爽。

</details>

<details>
<summary><b>🔁 消息转发、相册聚合、编辑与表情同步</b></summary>

- **媒体组（相册）双向聚合转发（v1.8.0）**：访客与管理员双方发送的多图/视频相册在短暂聚合（约 1.8 秒）后采用 `copyMessages` 原样保持排版转发，并按返回结果逐条写入 `rxmap` 双向配对（**不存说明文字与文件 ID**）；失败时自动降级逐条补发不丢图，可在管理台开关。
- **整段与片段引用保留**：双向转发自动换算消息配对关系，保留回复引用及框选的局部文字引用。
- **消息编辑原地同步**：双方修改文字、媒体说明或替换媒体时原地更新对侧副本，并自动附上不可伪造的 `✍🏼已编辑` 内联标记；原地编辑失败时智能回退，绝不丢消息。
- **表情反应双向同步**：支持普通 Emoji 贴/取消反应同步，兼容匿名管理员与付费星标反应。
- **特殊消息占位卡与连带删除**：投票、位置、名片、受保护内容等无法直接复制的消息自动生成摘要占位卡；在话题中回复消息发送 `/delete` 可连带删除访客私聊原消息。

</details>

<details>
<summary><b>👥 访客管理、备注、信任与群安全</b></summary>

- **管理员私有备注**：使用 `/note` 或在网页列表编辑访客备注，自动同步至话题资料卡与话题标题前缀（如 `备注｜昵称 (ID)`），支持按备注搜索。
- **工单式软结单（v1.8.0）**：支持话题命令 `/close`、`/open` 与 Mini App 访客列表「🔒 结单 / 🔓 重开」按钮，结单时同步关闭话题并通知访客（结单期间访客发新消息按 3 分钟节流提示且不转发）；管理台可配置手动关闭话题时是「自动重开（默认）」还是「关闭即结单」。
- **失效话题巡检清理（v1.8.0）**：提供 Mini App 管理台「🧹 失效话题巡检」分批探测工具与主管理员 `/cleanup` 群命令，无副作用识别并清理群内已被手动删除的孤儿话题映射（保留访客档案与备注）。
- **信任例外开关**：开启「🤝 信任」即可为指定访客豁免验证、转发限流、类型过滤、关键词拦截与超时清理（支持话题命令 `/trust`、`/untrust`、资料卡按钮与网页访客列表操作）。
- **静默拦截访客未知 `/` 命令（v1.8.0）**：管理台可选开启，静默丢弃普通访客发送的非 `/start` 的 `/` 命令，避免误发进话题。
- **拉黑联动与重验**：支持话题命令、资料卡、网页列表与关键词自动触发五路统一拉黑；访客主动拉黑机器人时即时提醒并自动重置验证状态。
- **超时自动清理**：支持温和版（超期改回待验证，保留档案与话题）与彻底删档版双策略叠加。
- **管理群成员看门狗**：非授权账号进入管理群或机器人掉权时立即私聊告警全体主管理员，支持配置白名单豁免与成员数基线对账。

</details>

<details>
<summary><b>⏸️ 服务熔断、抗刷屏与高可靠投递</b></summary>

- **一键服务熔断**：遭遇刷屏或临时离线时，通过 `/pause [分钟]`、主菜单或网页管理台暂停接待；熔断期间自动删除访客新消息、拒收编辑/反应并下发提示卡，恢复后原地翻牌为「✅ 服务已恢复」。
- **至少送达一次（At-Least-Once）**：Webhook 处理完成后才回执，集成两阶段更新去重、429 限流智能分流与死信私聊告警。
- **多层防护**：支持转发令牌桶限流、8 类内容类型粒度过滤、正则安全检查、自动回复规则与关键词黑名单。

</details>

<details>
<summary><b>📱 主小程序、网页管理台与安全审计</b></summary>

- **全量网页化配置**：告别繁琐的聊天按钮翻页，基础配置、参数开关（含暂存补发、相册聚合、话题关闭联动、拦截访客未知 `/` 命令）、随机选择题题库管理、22 项文案模板、话题名样式、协管员与豁免名单均在管理台一站式完成。
- **访客列表与数据统计**：服务端游标/页码分页、六视图横滑切换（全部 / 已验证 / 待验证 / 已拉黑 / 被拉黑 / 数据统计）、访客卡片「🔒 已结单」徽章与结单/重开按钮、十项统计数字点击下钻二级名单（含已结单）、浮动搜索胶囊与位置记忆。
- **内置新手引导**：11 章节小白向使用指南内置于机器人网页与主小程序，随时查阅。
- **安全与审计中心**：支持按页面一键吊销已发出的签名链接、失效话题分批巡检清理、敏感操作一次性凭据防重放、90 天管理操作审计日志（支持按管理员/动作/目标筛选，含结构化 JSON 运行日志）。

</details>

---

## ⌨️ 命令速查

命令菜单已按身份自动隔离注册：访客仅可见 `/start`，管理员命令仅在对应场景生效。

### 管理员私聊命令

| 命令 | 说明 |
| :--- | :--- |
| `/start` | 唤出主管理员菜单（自动清理旧菜单保持整洁） |
| `/panel` | 临时直达网页管理台（即使隐藏了主菜单按钮也可用） |
| `/testverify` | 生成测试用 Turnstile 验证链接（不写入访客数据） |
| `/version` | 查看当前版本、检查更新或触发一键自更新/回滚 |
| `/pause [分钟]` | 开启服务熔断（默认 60 分钟，上限 10080 分钟） |
| `/resume` | 立即解除服务熔断并翻牌通知访客 |

### 管理群话题命令

| 命令 | 说明 |
| :--- | :--- |
| `/note <内容>` | 为当前话题访客添加或修改管理员备注（不带内容则查看） |
| `/notedelete` | 删除当前访客备注 |
| `/ban` / `/unban` | 拉黑或解除拉黑当前访客 |
| `/close` / `/open` | 关闭当前访客对话（工单结单）或重新开启对话，同步开关话题 |
| `/trust [用户ID]` | 将当前访客设为信任访客（仅主管理员，未验证者直接通过并补发暂存消息） |
| `/untrust [用户ID]` | 取消当前访客的信任标记（仅主管理员） |
| `/cleanup` | 分批巡检并清理群内已删除的失效话题映射（仅主管理员，通用话题也可发） |
| `/reverify` | 重置当前访客为待验证状态（连带撤销信任） |
| `/card [用户ID]` | 重新生成当前话题资料卡，或重新绑定指定用户 ID |
| `/delete` | 回复某条消息发送，连带删除话题副本与访客私聊消息 |
| `/clear` | 整段清空当前会话的双向聊天记录（保留话题与档案，仅主管理员） |
| `/terminate [ID]` | 彻底清除访客（连同话题、私聊副本、档案与未用通行证，仅主管理员） |
| `/pause` / `/resume` | 在任意话题内快捷开启或解除服务熔断 |

---

## 📂 仓库文件说明

| 文件 | 用途 | 推荐度 |
| :--- | :--- | :---: |
| [`TGbot-D1创新版本3.0.5-增强版.js`](TGbot-D1创新版本3.0.5-增强版.js) | **主力增强版 Worker 核心代码（v1.8.0）**，包含全部新特性与十轮安全审计加固 | ⭐ 推荐 |
| [`部署教程-增强版.md`](部署教程-增强版.md) | 专为增强版编写的小白向完整部署指南 | ⭐ 必读 |
| [`README-增强版.md`](README-增强版.md) | 增强版完整更新日志与各版本详细功能说明 | 📘 参考 |
| [`TGbot-D1创新版本3.0.5.js`](TGbot-D1创新版本3.0.5.js) | 上游原版 3.0.5 创新版本代码（未改动保留） | 历史归档 |
| [`TGbot-D1创新版本2.6.2.js`](TGbot-D1创新版本2.6.2.js) | 上游 2.6.2 创新版本代码 | 历史归档 |
| [`worker-D1稳定版本.js`](worker-D1稳定版本.js) | 上游早期 D1 稳定版本代码 | 历史归档 |
| [`3.0.0创新版部署教程.md`](3.0.0创新版部署教程.md) | 上游原版 3.0.0 部署教程（**勿与增强版混用**） | 历史归档 |
| [`基于D1的cloudflare创建的双向机器人保姆级教程.pdf`](基于D1的cloudflare创建的双向机器人保姆级教程.pdf) | 上游原版图文 PDF 教程（**勿与增强版混用**） | 历史归档 |

---

## ❓ 常见问题

<details>
<summary><b>1. 提示「创建话题失败」怎么办？</b></summary>

请按顺序排查以下三项：
1. 确认目标群组是已开启**话题（Topics）**的超级群组，其 `ADMIN_GROUP_ID` 必须以 `-100` 开头。
2. 确认已将机器人设为群组管理员，并授予**管理话题、删除消息、置顶消息**等权限。
3. 确认环境变量 `ADMIN_GROUP_ID` 填写无误，前后没有多余空格。

</details>

<details>
<summary><b>2. 为什么消息编辑同步、表情反应或拉黑提醒没有生效？</b></summary>

通常是注册 Webhook 时漏传了 `allowed_updates` 参数，或 Webhook 路径没有以 `/webhook` 结尾。请严格按照上文「注册 Webhook」中的完整链接重新执行一次 `setWebhook`。

</details>

<details>
<summary><b>3. 为什么管理员私聊发送 <code>/start</code> 没有反应？</b></summary>

- 请确认是在**私聊机器人**（而非群组中）发送 `/start`。
- 检查 `BOT_TOKEN`、`ADMIN_IDS`（必须为纯数字用户 ID，非 `@username`）与 `WEBHOOK_SECRET` 是否配置正确。
- 检查 Worker 是否已正确绑定名称为 `TG_BOT_DB` 的 D1 数据库。

</details>

<details>
<summary><b>4. 在话题群里关闭话题等于拉黑访客吗？</b></summary>

不等于。默认行为（`reopen`）下，如果访客未被拉黑，再次发消息时机器人会自动重新打开话题继续投递；如需将「关闭话题」联动为工单结单（暂拒收新消息并提示访客），可在 Mini App 网页管理台将「手动关闭话题时的联动行为」切换为「关闭即结单」（`close_chat`）。如需彻底禁止对方发消息，请使用 `/ban`、资料卡按钮或访客列表中的拉黑开关。

</details>

---

## 🙏 鸣谢

本项目基于以下优秀开源项目构建与整理，特此向原作者与维护者致以诚挚感谢：

- **[realadmin/TGbot-D1](https://github.com/realadmin/TGbot-D1)** — 提供了功能完备的 3.0.5 增强版核心代码、Turnstile 人机验证、三页合一主小程序、一键自更新、十轮安全审计加固及详尽文档。
- **[moistrr/TGbot-D1](https://github.com/moistrr/TGbot-D1)** — 原创打造了基于 Cloudflare Workers + D1 的 Telegram 话题双向机器人架构与系列创新版本，奠定了整个项目的坚实基础。

<div align="center">
  <sub>如果觉得本项目对你有帮助，欢迎点亮右上角的 ⭐ Star，也请一并支持上述上游原项目！</sub>
</div>
