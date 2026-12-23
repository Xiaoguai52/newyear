# 零点之前 · BEFORE ZERO

2027 跨年倒计时：倒数到 2027-01-01 00:00（Asia/Shanghai）。轻点夜空放一朵烟花，愿望抽屉本地保存，零点全屏庆祝。预览零点效果：打开 `?preview=1`（10 秒后触发）或点页脚「预览零点」。

设计：电影感夜空 + 高级编辑排版，金/白/铜三色烟花（香槟金/月光白/暖铜）。页面零外部请求、单文件自包含。

声音（V5）：真实烟花录音采样，base64 内嵌于 index.html（源文件副本在 `audio/`），首次轻点解锁，右下角可关。采样经切片、响度归一、淡入淡出处理；播放时随机变体/音高/声像，远景带低通与延迟，齐射经压缩限幅。

录音来源与许可证：
- "fireworks exploding 1.wav" by soundmary — CC0 1.0 — https://freesound.org/people/soundmary/sounds/117616 （burst1/burst2/small3）
- "Fireworks Crackle" by 16FThumaF — CC0 1.0 — https://freesound.org/people/16FThumaF/sounds/505264 （crackle2）
- "Fireworks, Crackle, A.wav" by InspectorJ — CC BY 4.0 — https://freesound.org/people/InspectorJ/sounds/328864 （burst3/crackle1/crackleSmall1）
- "Fireworks, Close, A (H1).wav" by InspectorJ — CC BY 4.0 — https://freesound.org/people/InspectorJ/sounds/410347 （burst4/distant1/distant2）
- "fireworks 3bursts sizzle.wav" by atomwrath — CC BY 3.0 — https://freesound.org/people/atomwrath/sounds/56579 （small1/small2）
- "Firework - Take off - Small pop.wav" by Quistard — CC BY 3.0 — https://freesound.org/people/Quistard/sounds/237753 （lift1/lift2）

烟花引擎：Firework Simulator v2 by Caleb Miller (MIT License)，配色与节奏为本页定制。
