# 零点之前 · BEFORE ZERO

2027 跨年倒计时：倒数到 2027-01-01 00:00（Asia/Shanghai）。轻触夜空放一朵烟花，愿望抽屉本地保存，零点全屏庆祝。预览零点效果：打开 `?preview=1`（10 秒后触发）或点页脚「预览零点」。

设计（V9 · 海报版心：倒计时为发丝线框定的数字带、全页一条左基线、信件不透明纸面+朱红小印；V7 真实烟花视频主视觉保留）：墨蓝夜空 #04060A→#0D1421 + 胶片噪点，上半屏舞台留空、中下倒计时、底部交互；烟花过曝白→香槟金→琥珀→余烬，爆炸照亮夜空（skyFlash）；开场黑寂后一发点亮页面；愿望提交后文字光球升空炸成专属烟花；声音带光声延迟（150–450ms）与最后 10 秒心跳闷响。主视觉为同域 fireworks.mp4 真实烟花视频循环（20 秒、720×1280、约 4.8MB、无音频、首尾淡化）；Canvas 引擎降级为点击/愿望/零点互动层，日常不再自动放粒子。

声音（V5）：真实烟花录音采样，base64 内嵌于 index.html（源文件副本在 `audio/`），首次轻点解锁，右上角 SOUND ON/OFF 可关。采样经切片、响度归一、淡入淡出处理；播放时随机变体/音高/声像，远景带低通与延迟，齐射经压缩限幅。

录音来源与许可证：
- "fireworks exploding 1.wav" by soundmary — CC0 1.0 — https://freesound.org/people/soundmary/sounds/117616 （burst1/burst2/small3）
- "Fireworks Crackle" by 16FThumaF — CC0 1.0 — https://freesound.org/people/16FThumaF/sounds/505264 （crackle2）
- "Fireworks, Crackle, A.wav" by InspectorJ — CC BY 4.0 — https://freesound.org/people/InspectorJ/sounds/328864 （burst3/crackle1/crackleSmall1）
- "Fireworks, Close, A (H1).wav" by InspectorJ — CC BY 4.0 — https://freesound.org/people/InspectorJ/sounds/410347 （burst4/distant1/distant2）
- "fireworks 3bursts sizzle.wav" by atomwrath — CC BY 3.0 — https://freesound.org/people/atomwrath/sounds/56579 （small1/small2）
- "Firework - Take off - Small pop.wav" by Quistard — CC BY 3.0 — https://freesound.org/people/Quistard/sounds/237753 （lift1/lift2）

烟花引擎：Firework Simulator v2 by Caleb Miller (MIT License)，配色与节奏为本页定制。

视频素材："Fireworks at Night" by Denys Gromov — Pexels License（免费商用、无需署名）— https://www.pexels.com/video/fireworks-at-night-14875800/ （截取 20 秒、转 30fps、去音频、压缩）


## V8（GPT 二轮克制/删减）
第一屏只留无边框入口「✦ 轻点夜空，放一朵烟花」；愿望入口后置信件区；声音改右上角极小图标；倒计时只留中文单位、统一象牙白淡冒号；金色只留烟花/极小标签/零点；GPT 色板 #05070C/#070A12/#0D1320/#F2EDE3/#C8A96A；最后10秒背景变暗、元素淡出、倒计时放大；零点停顿→00:00→HELLO, 2027；愿望仪式补「愿它在新的一年发生」。
