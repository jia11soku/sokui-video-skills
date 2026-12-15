# Muse 视频 Skill 库：29 个仓库

资料来源：2026-12-07 深度研究报告，价格/星标为当时快照，录制前以官网/仓库当前页为准。

## 一句话结论

Muse 官方只解决“生成单条 clip”，成片能力要靠大量 Skill 往里接。Muse 没有官方 Skill 商店，装法不是“一键安装”，而是打开 GitHub 仓库，复制整份 `SKILL.md`，粘贴进 Muse 对话，并加一句“以后视频相关都用这个 Skill”。Skill 本质上是提示词模板，不是软件包。

## 29 个仓库出自哪里

29 个仓库的分层、星标核查出自 Jiazhuang AI 的核查文章（verified live，2026-12-07）：

- https://www.jiazhuangai.com/en/articles/muse-video-skills-github-29-repos-2026-en

该文把 29 个仓库分四层，并做了星标核查与两个死链纠错。完整 29 个仓库见原文链接，本文只写报告里已逐个核实的几个，不自行补名字。

## 报告里已核实的几个仓库

| 分工 | 仓库 | 星标（2026-12 月初快照） | 作用 |
|---|---|---|---|
| 策划 | LuoJiangYong/muse-video-skill | 233★ | 创意 → 剧本 → 分镜 → 美术；38 个案例技法库、6 个角色 |
| 生成 + 质检 | masonmosen/muse-video-prompt-skill | 388★ | 提示词、生成、拼接、抽帧 QC |
| 成片 | sonlovinbot-team/Muse-animated-short-film | 203★ | 创意到成品 MP4 |
| 火柴人 | CryptoYuyyy02/stickman-video-director | 238★ | 火柴人动画短片。注意与 9,007★ 的 Claude/Codex 版同名仓库区分，不要认错仓库 |

链接：

- https://github.com/LuoJiangYong/muse-video-skill
- https://github.com/masonmosen/muse-video-prompt-skill
- https://github.com/sonlovinbot-team/Muse-animated-short-film
- https://github.com/CryptoYuyyy02/stickman-video-director

## 一条能跑通的流水线

按报告里的分层，社区 Skills 补上的环节是：策划、分镜、美术、提示词、拼接、抽帧质检、配乐卡点、字幕、导出。

1. **策划**：用 LuoJiangYong 的 Skill 做创意、剧本、分镜、美术。
2. **生成 + 质检**：用 masonmosen 的 Skill 做提示词、生成、拼接、抽帧 QC。
3. **成片**：用 sonlovinbot-team 的 Skill 从创意走到成品 MP4。
4. **本地渲染（另一条路）**：Remotion + three.js 本地渲染 55–70 秒竖屏卡通短片，本地 Piper TTS 配音、本地 faster-whisper 对词、代码合成音乐音效，全程不上云、不花钱；报告里有完整示例《伦敦啤酒洪水》64.5 秒。Remotion 官方 Skills、Remotion 本体见下方链接。
5. **剪辑收尾**：librosa 检出音乐节拍点、whisperX 做词级字幕时间轴、FFmpeg 合成导出；Manim 做公式/几何讲解动画。

## 关于 Muse Video 本身（不要换算）

- 第三方 API 文档称单条 5–10 秒、720p、带声音，约 $0.30/条（非官方价）。
- Meta 官方 Model API 列表中当时无视频模型。
- App 内视频生成的 token 消耗官方未公布，不要换算成“1 亿额度够多少条视频”。报告里另有一条中文博客说法“每周 1 亿免费额度够生成五六十个 10 秒视频”，标注为**未核实**，不要直接引用。

## 后续可以做资料包的方向

这 29 个仓库就是资料包的底子：按“策划 / 生成 / 质检 / 成片 / 本地渲染 / 收尾”六层归档，每个仓库保留原文链接与星标快照，录制前再逐个打开仓库当前页复核一次（星标会变，仓库也可能改名、归档或失效）。不要把 Skill 说成官方功能，也不要说“一键安装”。

## 来源链接

- Jiazhuang AI：29 个仓库核查文章：https://www.jiazhuangai.com/en/articles/muse-video-skills-github-29-repos-2026-en
- LuoJiangYong/muse-video-skill：https://github.com/LuoJiangYong/muse-video-skill
- masonmosen/muse-video-prompt-skill：https://github.com/masonmosen/muse-video-prompt-skill
- sonlovinbot-team/Muse-animated-short-film：https://github.com/sonlovinbot-team/Muse-animated-short-film
- CryptoYuyyy02/stickman-video-director：https://github.com/CryptoYuyyy02/stickman-video-director
- Remotion 本地渲染示例（AwesomeSkills）：https://www.awesomeskills.dev/en/skill/muse-animated-shorts-muse-animated-shorts
- Remotion 官方 Skills：https://github.com/remotion-dev/skills
- Remotion 本体：https://github.com/remotion-dev/remotion
- librosa：https://github.com/librosa/librosa
- whisperX：https://github.com/m-bain/whisperX
- FFmpeg：https://github.com/FFmpeg/FFmpeg
- Manim：https://github.com/ManimCommunity/manim
- Muse Video 第三方 API 文档（非官方价，仅作参考）：https://docs.laozhang.ai/en/api-capabilities/muse-video-generation
