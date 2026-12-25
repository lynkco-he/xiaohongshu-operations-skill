# 小红书产品账号运营 Skill

> Xiaohongshu (RED) product account operations skill for AI agents — topic planning, cover images, human-sounding copy, comment engagement and data review, distilled from real day-to-day operations.

一些在真实运营里打磨出来的 AI Skill，目标不是凑数量，是拿来就能用。适合摄影器材等产品类小红书账号，也适合任何需要产品图和真实使用判断的账号。

## 这个 Skill 解决什么问题

用 AI 发小红书，最容易翻车的是这几件事，这个 Skill 把它们写成了硬规则：

- 产品推文没有产品图，只有文字卡片
- 封面大字用了日文字形，简体字写错
- 产品盖住标题，或者铭牌颜色被处理错
- 每篇同一个模板，一眼看出是 AI 发的
- 评论回复每条同一个句式
- 只看评论量，不看点赞、收藏和涨粉

## 内容

### 主 Skill

`skills/xiaohongshu-product-operations/SKILL.md`

- 选题配比：新品讲解、技术讲解、产品对比、产品推荐
- 配图制作：产品图、场景图、官方图加标题、风格轮换
- 文案去 AI 味：具体场景、真实取舍、像真人随手发
- 评论互动：及时回复、长短交错、不套模板
- 数据复盘：点赞、收藏、评论、涨粉分开看

### 检查清单

`skills/xiaohongshu-product-operations/references/checklist.md` — 发布前逐项过，任一不过不发。

### 模板

- `templates/post-brief.md`：单篇推文 brief
- `templates/daily-report.md`：每日数据汇报
- `templates/comment-reply.md`：评论回复参考

### 示例

- `examples/example-post.md`：一篇产品对比推文的完整示例

## 使用方式

把 `SKILL.md` 交给你的 AI 助手（Claude Code、Codex、Cursor 等），并先填好账号自己的规则：

- 可以发什么、不能发什么
- 哪些品牌和素材有授权
- 哪些评论必须由本人处理
- 发布前要不要人工确认

规则越具体，产出越像真人运营。

## English

An agent skill for running a product-focused Xiaohongshu account: what to post, how to make cover images that do not look templated, how to write copy that sounds human, how to reply to comments without a detectable pattern, and how to review likes, saves, comments and follower growth separately.

Keywords: xiaohongshu, RED, social media operations, content operations, agent skills, AI agent, prompt engineering, Claude Code, Codex, Cursor.

---

觉得有用欢迎点个 Star ⭐，也欢迎提 Issue，说说你运营账号时最头疼的是哪一步，我按真实需求继续更新。

## v1.0 更新（2026-12-25）
五层闭环：发现→策划→创作→发布→归因。选题7维评分、内容日历、Hook多变体、文案七轮去AI味、发布门禁四合一、评论五类分层、双视觉配图（深色影棚/电子杂志）、文字压图避主体、活人感总原则：办法灵活配置，不要每篇全套。
