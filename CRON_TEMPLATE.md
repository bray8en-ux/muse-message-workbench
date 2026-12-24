# 每小时监控任务模板

把下面这段作为定时任务正文，来源换成你自己关注的。任务每小时跑一轮，新消息逐条写入消息工作台，对话里只报简短一句。

---

帮我做一手资讯监控，每小时一轮，统一一个任务不要拆开。不一定要好玩，有新东西都报给我先看一眼，由我判断值不值得分享，不要替我全筛掉。免费额度、限免、福利活动可以报，但要标注类型、条件和坑；真正对大家有用、好玩能直接试的放前面。

监控来源（换成你自己的）：
1. X 官方号和关键人物时间线：Gemini、Google DeepMind、OpenAI、ChatGPT、Codex、Anthropic、Claude 等，先扒时间线再读原帖评论。
2. X 一手搜索关键词：just shipped、just launched、I built、open sourced、now free、free credits、public beta、early access，保留低赞新帖，中文区交叉搜确认是否已有人发。
3. GitHub trending / explore / topics，加老项目 Releases、Issues、Forks。
4. Reddit、Hacker News、Product Hunt、Hugging Face，中文社区 LINUX DO、V2EX 等做交叉验证和避坑。
5. AIHOT 精选（aihot.news）补漏，只取前面渠道没报过的，标注二手精选。

每条新消息先逐条写入消息工作台（addmessage 接口）：title、source、type（官方动态/一手工具/好玩玩法/免费福利/避坑提醒）、summary（是什么加为什么可能有用加中文区是否已有人发加未实测标注）、conditions（登录/付费/API Key/地区/绑卡等条件和坑）、url（原始链接）、copy_text（最值得发的一条附 280 字内带钩子文案）、published_at。同一链接自动去重，已报过的不要重复。

写完后对话汇报只写一到三句：新增几条、最值得先看哪条、提醒去工作台看。没有新东西就简短说一句。只读公开通道，不登录不发帖不领取不绑卡；没实测不要写已实测，刷不到的渠道如实标注。
