# Muse 消息工作台（muse-message-workbench）

[中文](#中文) · [English](#english)

![工作台示意](assets/preview.svg)

## 中文

## 一键安装复刻 / One-prompt install

复制下面这段，发给你的 Muse，它就会把同款工作台建好并验证，你什么都不用改：

> 帮我建一个「消息工作台」空间，收纳定时监控刷到的资讯，不要让消息堆在对话里。卡片式列表按类型颜色标识（官方动态蓝、一手工具青、好玩玩法紫、免费福利橙、避坑提醒红），卡片默认只显示标题、一行摘要、来源时间，点开看条件和坑、可复制文案、原始链接。顶部只显示未读、收藏、今日新增；全部/未读/已处理/收藏单选互斥，来源、类型、社区/网站收进默认收起的筛选，可叠加搜索。星标收藏持久保存且不置顶，列表按时间排。支持手动添加、全部标已读，发布 addmessage 接口供定时任务写入（title 必填，source/type/summary/conditions/url/copy_text/published_at/community 可选，同链接自动去重）。界面简约、字少重点突出，手机电脑适配。建好后写入一条测试消息实际验证收藏、筛选、展开、复制都正常。

完整版提示词和监控任务模板见 `INSTALL_PROMPT.md`、`CRON_TEMPLATE.md`，消息来源和工具清单见 `SOURCES.md`。


一个自己收消息、自己筛选的工作台。让 Muse 每小时帮你监控一手资讯、每天刷 GitHub 爆火工具，消息逐条写进工作台，不再堆在对话里。你打开就能按状态、来源、类型、社区筛选，收藏值得发的，复制现成的发帖文案。

### 它解决什么问题

监控消息一条一条堆在对话里，翻起来很累，错过就找不回来。这个工作台把消息收成一个收件箱：

- 每条消息一张卡片，按类型颜色标识（官方动态蓝、一手工具青、好玩玩法紫、免费福利橙、避坑提醒红）
- 卡片默认只显示标题、一行摘要、来源和时间，点开看条件和坑、可复制文案、原始链接
- 按全部 / 未读 / 已处理 / 收藏筛选，可叠加来源、类型、社区/网站和搜索
- 星标收藏，状态持久保存，刷新不丢失；收藏不置顶，列表按时间排
- 同一原始链接自动去重

### 使用方法

1. **建工作台**：需要 Muse 订阅。把 `INSTALL_PROMPT.md` 里的提示词整段复制，发给你的 Muse，它会把工作台建好并实际验证。
2. **接消息来源**：工作台本身只是收件箱。把 `CRON_TEMPLATE.md` 里的每小时监控任务模板发给 Muse 建成定时任务，来源换成你自己关注的（X 官方号、GitHub、Reddit 和中文社区、AIHOT 精选补漏等，完整清单见 `SOURCES.md`）。任务每轮把新消息逐条写入工作台，对话里只报一句新增几条。
3. **日常使用**：打开工作台，先看未读，扫颜色分类型；点开卡片看条件和坑；值得发的点星标收藏，文案一键复制；处理完标已处理。想找旧消息用搜索或筛选。

### 条件和坑

- 只能在 Muse 里用，需要 Muse 订阅，免费账号用不了空间和定时任务；其他 AI 平台没有这个机制，提示词发过去建不出同样的东西
- 装好是空的，不会自动有内容，消息来源要自己接监控任务
- 监控刷到的内容要自己判断，工作台只负责收纳和筛选，不保证消息准确；发帖前条件和坑要再核一遍原始出处

### 许可证

MIT。随便用、随便改，换上你自己的名字就行。

---

## English

A message workbench for Muse. Let Muse monitor first-hand sources every hour and scan GitHub for trending tools every day; each finding lands in the workbench as a card instead of piling up in your chat. Open it to filter by status, source, type and community, star what is worth posting, and copy ready-made post copy.

### What it solves

Monitoring results buried in chat history are hard to scan and easy to lose. This workbench turns them into an inbox:

- One card per message, color-coded by type (official updates blue, first-hand tools teal, fun finds purple, freebies orange, warnings red)
- Cards show only title, one-line summary, source and time; expand for conditions and pitfalls, copy-ready post text, and the original link
- Filter by All / Unread / Done / Starred, combined with source, type, community/site and search
- Stars and read states persist across refreshes; starring does not pin, the list stays in time order
- Duplicate original links are deduplicated automatically

### How to use

1. **Create the workbench**: requires a Muse subscription. Copy the whole prompt in `INSTALL_PROMPT.md` and send it to your Muse; it will build the space and verify it works.
2. **Connect a message source**: the workbench is just an inbox. Use the hourly monitoring template in `CRON_TEMPLATE.md` to create a scheduled task, swapping in the sources you follow (X official accounts, GitHub, Reddit and Chinese communities, AIHOT picks as a backstop; full list in `SOURCES.md`). Each run writes new messages into the workbench and reports one short line in chat.
3. **Daily use**: open the workbench, scan unread cards by color, expand a card to check conditions and pitfalls, star what is worth posting, copy the post text in one tap, and mark items done when handled. Use search and filters to find older messages.

### Conditions and pitfalls

- Muse only, subscription required; free accounts cannot use spaces and scheduled tasks. Other AI platforms do not have this mechanism, so the prompt will not build the same thing there
- It starts empty; nothing arrives until you connect your own monitoring task
- Judge the content yourself; the workbench only collects and filters, it does not guarantee accuracy. Recheck conditions and pitfalls against the original source before posting

### License

MIT. Use it, change it, put your own name on it.
