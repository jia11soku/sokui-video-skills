# 视频制作流水线

## 先策划再生成

- Read [the source notes](references/source-29-repos.md) when choosing community video skills or citing repository details.

- Treat the listed repositories as community references. Do not call them official Muse features and do not call copying a skill one click installation.

- Verify the current repository page before citing stars, prices, availability or capability claims. Treat dated snapshots in the source notes as stale until checked.

- Write the script and shot plan first for product videos. Wait for the user to confirm the script before generation when the user asks for that gate.

- Lock the product identity, model identity, scene, action order, duration, aspect ratio, subtitles and voiceover before generating. Name every deliberate change from a reference video.

## 导演式提问（原创/创意片，2026-12-10 抖音提示词导演 skill 借鉴）
- 原创创意片（非一比一复刻）开工前先给 3 个视角/机位方案让用户选，再补光线、表情、接触细节；复刻片不提问，按原片拆解走。
- 提示词完整性自检：机位、光线、动作方向、接触、表情各一句硬指令即可；禁止上千字双语长提示词喂本地模型（超载必穿模），英文单段短指令优先。
- 首帧先行确认再生成（已有规则），不满意改提示词重跑单镜，不整条重来。

## 选择生成路线

- Use the planning layer for idea, script, storyboard and art direction. Use the generation layer for prompts, clips, stitching and frame based quality control.

- Use the finishing layer to reach a complete MP4 when the task needs more than a single clip. Cover editing, music beats, subtitles, voiceover and export as the task requires.

- Use the user's local ComfyUI MiniMax route when it is connected and the user asks for local generation. Check the host and service are online before promising a result.

- Use a local rendering route such as Remotion when coded animation fits better than generated footage. Use FFmpeg for assembly and export checks.

- Do not convert unverified token or price claims into a promised number of videos. State the source and date when a cost figure matters.

## 逐帧质检

- Extract frames densely enough to catch clipping and morphing. Do not claim a video has no clipping from sparse thumbnails.

- Check hands, fingers, faces, product shape, logos, text, props, contact points and object continuity across the whole clip.

- Check that actions actually happen in order. Flag objects that appear, vanish, teleport, change size, change material or stick to the wrong surface.

- Report defects with timestamps before delivery when defects remain. Regenerate or repair only within the scope the user approved.

- Verify the final file plays and matches the requested duration, dimensions and format before delivery.

## 爆款拆解复刻（Gemini4 拆解法并入）

- Watch the full reference video / dense frames, not sparse screenshots. Break down each shot by: 时间段、景别、机位与运镜方向、主体动作及方向、接触/碰撞、光线色调、环境音效。
- Write actions as 时间 + 机位 + 动作方向 + 接触. Ban empty adjectives like 很丝滑/很实用/很唯美.
- Filter out original watermark, subtitles, stickers, trademarks and PiP talking heads unless user explicitly keeps them; name deliberate changes （产品/人物/场景/CTA） and keep everything else one-to-one.
- Split by shot into segments within the target model's limit: Seedance storyboard 15s/段接龙， Gemini Omni 4–20s, local MiniMax short shots matched to action duration. Do not overload one generation with product+face+scene+full causality.
- Sound: specify environmental sound, 无背景音乐、无台词 unless user asks otherwise; subtitles/voiceover/CTA in post.
- Batch work: build tasks.md （参考路径、提示词文件、目标模型、成片路径、预估费用） and stop for user confirmation before any paid/free-quota generation. Never spend TK极光 free uses or credits without confirmation; breakdown first.
- Route choice by cost/quality: TK极光 Gemini Omni （文生/参考图/首帧/首尾帧， 720p, daily free limited, watermark unconfirmed), Seedance storyboard chaining, or local ComfyUI MiniMax 720×1280. State route, duration, cost and QA plan before generating.

## 关键帧与真实感教训

- Keyframes must be photorealistic and integrated: real reference frames or fully generated scenes. Never use cut-out product pasted on a background, cartoon/flat props, white edges or missing contact shadow as first/last frames; FL2VA will faithfully animate the fake look.
- QA must check realism and product integration, not only clipping/freeze/scale. Report residual defects with timestamps; do not call a version publishable if user-visible morphing, sticker look or leftover text/stickers remain.
- Local MiniMax: native 736×1280 center-crop to 720×1280, ~24fps, ~10 steps, variable frame counts matched to action; unify camera scale/product proportion across shots.

## Available connectors

- [Tailscale](/opt/hatch/connectors/tailscale/CONNECTOR.md) for reaching the user's private local ComfyUI host when that route is set up.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) for planning, script, storyboard and art direction references. Verify the current repository before relying on it.

- [masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) for prompt, generation, stitching and frame quality control references. Verify the current repository before relying on it.

- [sonlovinbot-team/Muse-animated-short-film](https://github.com/sonlovinbot-team/Muse-animated-short-film) for an idea to finished MP4 workflow reference. Verify the current repository before relying on it.

- [CryptoYuyyy02/stickman-video-director](https://github.com/CryptoYuyyy02/stickman-video-director) for stickman animation references. Do not confuse it with the similarly named Claude and Codex repository.

## Alternatives for better results

- Split a complex action into shorter clips when one generation keeps breaking continuity. Stitch only after each clip passes frame quality control.

- Composite real product imagery or text in post production when generated logos and small text keep morphing. Do not ask the video model to invent exact brand text. Do not use cut-out composited stills as generation keyframes.

## 素材包（按模型评估，不盲从）
- User's prior workflow: 工业图、故事版图、人物图、出场道具图、使用图 + 提示词. Evaluate per model/product, do not apply blindly or dismiss it.
- Seedance storyboard (multi-material): pack helps lock product/person/props. Gemini Omni reference-image: unknown ref limit, text-heavy industrial sheets risk gibberish text, storyboard grids risk collage copying; prefer 1 clean product ref + prompt, or clean no-text three-view if product structure is complex. First/last-frame modes: usage keyframes matter most.
- Skip non-applicable items with reason （只露手脚不用人物图、道具简单不用道具图）. Preparing pack images costs time/quota; weigh against free-use scarcity. Cloud image generation costs Muse allowance; local generation costs electricity/time + small orchestration allowance. Prefer real product/reference frames cropped clean over generated industrial/storyboard images (generated three-view changed product structure in 鹰嘴钳 case).

## 自主复刻 SOP（鹰嘴钳教训并入，2026-12-09）
1. 拆解先识别道具本质：假脚/模型/硅胶道具、包装盒、背景道具逐个点名，不要只写动作。提示词设定必须与参考图一致（图是真脚特写就写 toe close-up no leg，不要写 silicone prop 反之亦然）。
2. 素材-提示词冲突检查（生成前必过）：提示词提到的每个重点物（盒子/道具/场景）必须有对应参考图，没有就补图或删镜头；各图产品外观必须统一（手柄有字 vs 无字不能混传，删冲突图）；标题/水印/营销字裁掉或不用。
3. TK极光 Gemini Omni 参考图上限实测 7 张（图片 x/7）。提示词用 @图1…@图N 逐张锚定角色（产品/接触/取景/盒子），结尾再列 References: @图1…。英文提示词，分段写时间+机位+动作+接触。
4. 分镜密度：20s 最多 4-5 个核心镜，每镜 3-5s；删重复镜头（如两次开盒只留收尾一次）；手/脚特写切换要写清 hard cut to hand/toe。物理分离动作（剪断/挑出/掉落）单条尽量 ≤3 个且每个给足秒数，写清另一只手固定物、断件落点；超载就拆 2 条 10s。
5. 收尾动作别挤：开盒+放三件+合盖 4s 太挤，优先写工具已在盒旁/盒内展示定格合盖。
6. 填表后核对：模型/模式/时长/比例/分辨率/条数、图片数量顺序与 @图编号对应、提示词全文、免费次数/积分；未确认不点生成。生成后逐帧质检报残余缺陷。
7. 云端参考图视频教训（2026-12-09鹰嘴钳v2）：参考图只锁风格不锁结构，10s多动作必穿模（玻璃锉变大片、钳头变老虎钳、接触漂移）。复杂产品优先首尾帧/短镜单动作；质检必须≥4fps抽帧+看动作连续性，1fps静帧合格≠合格，禁止据此宣称修好。

## Wan 2.2 Fun-Control 避坑（2026-12-10 反重力鹰嘴钳翻车并入）
- Fun-Control 是受控重绘模型，不是原生 I2V：没有 control_video 时画面几乎不动。控制源只能是真人实拍视频的连续动作流（原爆款片切 3–5s 段提取 Canny/DWPose/遮罩），新首帧图锁定新人物+新产品。严禁 用 OpenCV 2D 平移/旋转/扭曲静态图伪造 control_video（背景冻死、关节锁死，必出 PPT 纸片动画）。
- 模型特性与需求不匹配时立刻停下如实汇报（如单首帧自由生动作需要原生 Wan I2V 权重，本机未装），禁止用廉价图像处理硬凑假动态、禁止盲目交付。
- 有原爆款实拍片必须复用其真人运动节奏（手部发力、手持微晃），不要抛开原片凭空造动作。
- 首帧图要手机直出实拍感（Raw Smartphone UGC）：去滤镜、去磨皮、去商业棚拍/3D 渲染塑料感，保留手部纹理、关节褶皱、普通室内光；审图阶段见塑料感直接打回。
- 验收一票否决：动态真实感最高优先。背景死寂、动作像纸片平移、无真实三维关节与物理生命力，哪怕产品结构 100% 正确也判废片禁止交付。静态缩略图数零件合格 ≠ 视频合格，必须连播看动态。
- 本机 12GB 红线（AI.md）：14B 只开 480×832、CLIPLoader device=cpu、VAEDecodeTiled、单段 3–5s、不同时驻留两个 14B、14B 用 wan_2.1_vae。AI.md 的模型已就位说法未经 Muse 独立核验，跑前先查。
- 按段选模型（2026-12-10 鹰嘴钳 Wan 全片实测）：Canny 会锁死原片轮廓，首帧/提示词压不过。原片动作与产品轮廓都对、只换场景/颜色/人物的段用 Fun-Control；要改产品结构、原片产品前后不一致、要删字/删 LOGO 的段不用 Fun-Control，改 MiniMax 首尾帧重做后拼接。生成前逐段标注两类，禁止整条绑死一个模型；失败镜同法重跑前先判断是随机缺陷还是控制流锁错，锁错就换路线不盲重跑。

## 爆款复刻输入包与审图门（2026-12-15 抖音「努力呗」shop-video-remake 借鉴）
- 标准输入包：参考视频 1 条 + 产品图约 7 张（正/侧/开盒或开盖/细节/手持/包装/场景）+ 人物确认单 1 张 + 变量表。缺哪样先补哪样，不带病开工。
- 人物确认单：三视图 + 手部特写 + 脸部特写拼成一张，先生成验脸（与参考照对照，不像重生），验过才拆镜；同一确认单贯穿全部镜头。单张全身/半身照脸占比太小锁不住脸（2026-12-14 锁脸翻车教训），先裁头肩特写或做确认单。
- 变量表先行：产品/规格/价格/地区/语言/包装形态/出镜人物/场景逐项写死，保留原片节奏与镜头功能，只换变量。变量冲突（罐装写成袋价、撕袋动作套罐装）生成前必须清零，模型擅自拟包装是已知缺陷，审图逐镜核对真实包装。
- 台词落点对齐：拆解时记录每句台词接在哪一镜（切点+波形/字幕核对），口播按新产品/价格/地区/语言重写，不保留原声不克隆原主播声音；无口播版全程闭口微笑，配音后期加。
- 审图门不许跳：先出全部分镜图，逐镜查产品结构/包装形态/人物脸/动作逻辑/价格单位，改完才生视频。分镜图阶段的修正成本远低于视频重跑。
- 省积分拆法：拆镜与分镜在本地/工作区做完，只把分镜图+提示词喂给生成模型，不把整条参考片上传生成端（极光积分/免费次数先报后花规则不变）。
- 裂变复用同一拆解表换变量（人物/场景/语言/价格），不重拆；批量效果未实测前不宣称能批量。
