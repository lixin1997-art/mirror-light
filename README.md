[![make.fun · best-arcade-game-20261201-2000](https://make.fun/badge/best-arcade-game-20261201-2000.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000) [![rank](https://make.fun/badge/best-arcade-game-20261201-2000/lixin1997-art/mirror-light/rank.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000) [![reward](https://make.fun/badge/best-arcade-game-20261201-2000/lixin1997-art/mirror-light/reward.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000)

# 镜光谜阵 MIRROR LIGHT · 星光工坊大冒险

一款原创的激光镜面益智游戏。主角是提着小灯的小狐狸「光匠」（英文名 Lumi the Light Keeper）——玩家操控光匠在棋盘上走动，
走到镜子旁旋转它、朝镜子走过去推动它，把激光束引到每一颗水晶上，逐关点亮被黑暗吞没的星光工坊，
最后一关点亮工坊核心。

**双语界面**：开始界面和顶部 HUD 都有语言切换按钮（中文 / English），默认中文；
切换后全部界面文字、按钮、关卡名与台词、提示气泡、结算与结束画面都会变成对应语言，语言选择存 localStorage。

## 玩法

- **走动**：方向键 / WASD，或点击（触摸）目标格，光匠自动寻路走过去（墙、水晶、镜子会挡路）
- **旋转镜子**：走到镜子旁按空格，或直接点击镜子（光匠会自己走过去再转）
- **推镜子**：朝可动镜子走过去，把它推一格（固定镜子 ⚓ 推不动也转不动）
- **目标**：激光点亮全部水晶。彩色水晶需要同色光（先穿过变色器），带数字的水晶须按 1→2→3 顺序点亮（点亮后锁定）
- **步数与生命**：旋转、推镜子各算一步；每关步数上限 = 最优步数 + 8，超限扣一条命（共 3 条），命用完游戏结束
- **计分**：过关 500 + 步数奖励（越接近最优越高，达最优另 +200）+ 时间奖励 + 连对加成；最高分存 localStorage

## 机关

镜子（/ 与 \ 两种朝向）· 分光镜（一束变两束）· 变色器（红/绿/蓝/黄）· 单向门（光只许朝箭头方向过）·
固定镜 · 墙体（挡光也挡路）· 顺序水晶

## 关卡

12 关手工设计，难度递进：旋转入门 → 推镜子 → 绕墙 → 分光镜 → 变色 → 单行道 → 顺序水晶 →
固定镜+连推 → 红蓝双线 → 全机关组合 → 星光核心。每关开场光匠有一句台词推进剧情。

## 技术

- 单文件 HTML，零外部依赖，离线可玩；全部画面 Canvas 程序绘制（含光匠角色动画：走路、眨眼、摇尾、庆祝跳、沮丧脸）
- 音效 WebAudio 合成（脚步、旋转、推镜、点亮、过关、失败），无外部音频文件
- 操作：键盘（方向键/WASD/空格/R 重开/M 静音）+ 鼠标 + 触摸；点击寻路用 BFS
- 激光追踪支持多光束（分光）、变色、单向门、顺序锁定，带防环检测
- 中英双语 i18n 文案层（`I18N` 词典 + `t()`），玩法逻辑与文案分离；英文版游戏名 MIRROR LIGHT，主角 Lumi the Light Keeper

## 运行

浏览器直接打开 `index.html` 即可游玩。
