# 你是我的菜

一款用 three.js 做的 3D 菜市场小游戏。早市里住着八种 T，每人守着一个摊位：陪她们聊三轮，买齐今晚的菜，看看谁才是你的菜。

**在线游玩：** https://hungryfish007.github.io/ni-shi-wo-de-cai/

- ← → 或 A / D 走路，空格和摊主聊天，1 2 3 选回答；手机上点摊位就能走过去
- 每位摊主都有自己的配音（ElevenLabs 生成），腔调T说粤语
- 背景音乐和音效由 Web Audio 实时合成

技术：three.js 0.170（放在 `lib/`，不依赖外部 CDN）、站酷快乐体子集（放在 `fonts/`）、单个 `index.html`，配音在 `voice/` 目录。
