# 消息来源和工具清单 / Sources & Tools

这份清单是作者实际在用的获取方式：消息从哪里来、用什么工具刷、条件和坑是什么。照着装，整套就能跑起来。

This is the actual setup behind the workbench: where messages come from, which tools fetch them, and the conditions and pitfalls of each.

## 整体流程

每小时一个定时任务统一跑一轮：刷下面所有渠道 → 去重 → 逐条写入消息工作台 → 对话里只报一句新增几条。每天上午另有一个 GitHub 日报任务，同样写进工作台。筛选标准：监控不要替自己全筛掉，有新东西都进工作台先看一眼，由自己判断值不值得分享；免费福利类标注类型、条件和坑；真正好玩有用的放前面。

## 渠道清单

### 1. X 官方号和关键人物（必看）

先扒时间线，再读原帖和评论区。关注：Gemini（@GeminiApp）、Google DeepMind、OpenAI、ChatGPT、OpenAIDevs、Codex 相关账号、Tibo（@thsottiaux，OpenAI Codex 负责人）、Anthropic（@AnthropicAI）、Claude（@claudeai）。重点是新模型、新功能开放、用量和订阅规则变化。官方口径和社区实测要分清。

### 2. X 一手搜索

英文/日文关键词轮换：just shipped、just launched、I built、open sourced、now free、free credits、no credit card required、public beta、early access、proof of concept。切最新，保留只有几个赞的低赞新帖，顺作者主页和评论区找独立开发者。中文区交叉搜，确认是否已有人发，避免发重复的。

### 3. GitHub

trending / explore / topics，加老项目的 Releases、Issues、Pull Requests、Forks、开发者主页。重点 AI 工具、技能、视频和自媒体工具。每天上午单独跑一轮日报，四类轮换：AI 智能体工具、自媒体创作、生活化工具、真正爆火的通用工具；疑似刷星的过滤标注。

### 4. 社区和论坛

Reddit（r/ChatGPT、r/OpenAI、r/ClaudeAI、r/LocalLLaMA、r/singularity、r/SideProject、r/selfhosted、r/opensource 等）、Hacker News、Product Hunt、Hugging Face；中文社区 LINUX DO、V2EX、NodeSeek、美卡论坛，定位是交叉验证和避坑，标注二手还是源头。

### 5. AIHOT 精选（补漏）

aihot.news 是数字生命卡兹克做的 AI 热点站，本身开源（github.com/KKKKhazix/AIHOT，MIT）。我们是轻量接入：每轮看一眼当天精选，只取前面渠道没报过的，标注「AIHOT 精选」。它是二手聚合，关键数字要回原始出处核对，不要拿摘要当一手事实。

### 6. 官方博客和更新日志

产品官方博客、更新日志、开发者文档。Telegram、Discord 目前刷不到，不要假装看过。

## 工具清单

### muse-xkit（刷 X 的主力）

github.com/Jonnyhlkw/muse-xkit，MIT，装进 Muse 的自定义技能。能关键词搜 X 原帖、读帖/评论/时间线、看热榜。坑：搜索靠 Nitter 实例和 Exa 等通道，通道不稳、经常限流，刷之前先跑 status 看通道；纯中文词组效果差，带英文产品名更稳；搜不到不等于没有，要标注快照时间和通道状态。

### x-post-reader（读帖备份）

github.com/escape9th/x-post-reader，MIT。走 FxEmbed 免费镜像 API（api.fxtwitter.com），免登录免 key，读单帖全文、评论区、串文和长文都行。坑：搜索接口上游不可用，只能读已知链接；公共实例限流每 IP 每分钟 1000 次，一般够用。

### FxEmbed（上面两个的共同源头）

github.com/FxEmbed/FxEmbed，MIT。本职是修复 Discord/Telegram 里 X 链接的嵌入预览，顺带开放公开 JSON API，muse-xkit 和 x-post-reader 读帖都走它。自托管不配 X 账号凭据解决不了搜索；配凭据要交浏览器登录 Cookie，有账号被限制和泄露风险，不建议，主账号 Cookie 不要往里放。

### GitHub 公开 API

查仓库星数、许可证、README 用公开 API。坑：未登录限流（核心 60 次/小时、搜索 10 次/分钟），限流时改读 raw README 原文核对，宁可少推也不要交只有名字的清单。

### unslop（界面优化）

github.com/heydamir/unslop，CC BY 4.0。去 AI 味的界面优化技能，工作台的简约排版、卡片和颜色标识按它的思路改的，中文界面看它的 cjk 规则。

## 写作和交付规范

- 每条消息写清：是什么、原始链接、发布时间、为什么可能有用、条件和坑（登录/付费/API Key/地区/硬件/绑卡/自动续费）、类型、中文区是否已有人发、未实测标注
- 最值得发的一条附 280 字以内可复制文案，开头要有惊讶/原来如此的钩子，条件和坑照样写清
- 推荐工具必须把使用条件和坑写清楚，不能只夸好处
- 分享标准和监控标准分开：监控都进工作台先看一眼；真正写成分享帖时，按「对大家有用」筛，免费额度、限免这类领完就忘的不要当主推

## 条件总览

- 需要 Muse 订阅，免费账号用不了空间和定时任务
- 刷 X 的工具免登录免 key，但通道不稳是常态，要接受搜不到、刷不全
- 所有渠道只读公开内容，不登录、不发帖、不领取、不绑卡

## 版本更新

工作台会检查 GitHub 仓库 bray8en-ux/muse-message-workbench 有没有新版本，有更新时在工作台里提示，点一下就能按新版提示词更新自己，不用手动去仓库看。
