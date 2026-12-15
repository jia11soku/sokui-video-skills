# Sokui Video Skills / 视频拆解与制作技能

AI product-video breakdown, replication and production skills for Muse-style agents. Built from real cross-border e-commerce video work: viral-video teardown, one-to-one replication, storyboard review gates, and frame-by-frame QA.

面向 Muse 类智能体的 AI 产品视频拆解、复刻与制作技能。来自真实跨境带货视频实战：爆款拆解、一比一复刻、分镜审图门、逐帧质检。

## Contents / 目录

- [`skills/sokui_video_pipeline/SKILL.md`](skills/sokui_video_pipeline/SKILL.md) — 视频制作流水线（中文版）：先策划再生成、爆款拆解复刻、输入包与审图门、关键帧真实感、逐帧质检、Wan 2.2 Fun-Control 避坑。
- [`skills/sokui_video_pipeline/SKILL.en.md`](skills/sokui_video_pipeline/SKILL.en.md) — English version of the same skill.
- [`skills/sokui_video_pipeline/references/source-29-repos.md`](skills/sokui_video_pipeline/references/source-29-repos.md) — 社区视频技能仓库调研笔记 / research notes on community video-skill repositories.

## Core rules / 核心规则

1. Script and shot plan first; generate only after confirmation. / 先脚本分镜，确认后再生成。
2. Standard input pack: 1 reference video + ~7 product images + 1 character confirmation sheet (three-view + hand + face close-up, verify likeness first) + variable table. / 标准输入包：参考片 + 约7张产品图 + 人物确认单 + 变量表。
3. Storyboard-image review gate is never skipped. / 分镜图审图门不许跳。
4. Feed the generator storyboard images + prompts only, not the whole reference video, to save credits. / 只喂分镜图+提示词，不上传整条参考片，省积分。
5. Dense frame QA (≥4 fps) for clipping/morphing, hands, faces, product continuity and text/logos; report residual defects with timestamps. / ≥4fps 逐帧质检，残余缺陷报时间戳。
6. Never spend paid credits or free uses without confirmation. / 未经确认不花积分和免费次数。

## Install / 安装

Copy `skills/sokui_video_pipeline/` into your agent's skills directory, or send this repository URL to your Muse and ask it to install the skill.

把 `skills/sokui_video_pipeline/` 复制到智能体的技能目录，或把本仓库 URL 发给你的 Muse 让它自己安装。

## Credits & attribution / 来源与致谢

This is **sokui's own optimized version**, rewritten and extended from real production work. It is not a copy of any single upstream skill. Ideas and structure were informed by the following community authors — credit to them, and please visit the originals:

这是 **sokui 自己优化后的版本**，基于真实带货视频实战重写和扩展，不是任何单一上游技能的复制。思路和结构参考了以下社区作者，特此致谢，建议去看原作：

- [LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) — planning, script, storyboard, art direction / 策划、剧本、分镜、美术
- [masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) — prompts, generation, stitching, frame QA / 提示词、生成、拼接、抽帧质检
- [sonlovinbot-team/Muse-animated-short-film](https://github.com/sonlovinbot-team/Muse-animated-short-film) — idea to finished MP4 / 创意到成品
- [CryptoYuyyy02/stickman-video-director](https://github.com/CryptoYuyyy02/stickman-video-director) — stickman animation direction / 火柴人动画导演
- [Jiazhuang AI — 29 Muse video-skill repositories](https://www.jiazhuangai.com/en/articles/muse-video-skills-github-29-repos-2026-en) — repository survey and layering / 仓库调研与分层

Additional methods merged from sokui's own practice and public teardowns: shot-by-shot viral breakdown, character confirmation sheet, variable table, dialogue landing points, storyboard review gate, Wan 2.2 Fun-Control pitfalls, and dense frame QA rules.

另有方法来自 sokui 自身实战与公开拆解：逐镜爆款拆解、人物确认单、变量表、台词落点对齐、分镜审图门、Wan 2.2 Fun-Control 避坑、逐帧质检规则。

If you are an upstream author and want wording changed or attribution adjusted, open an issue.
如上游作者希望修改措辞或署名方式，请开 issue。
