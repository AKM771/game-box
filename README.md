# 小游戏合集 Game Box

五十八个纯前端 HTML5 小游戏：贪吃蛇 / 2048 / 打砖块 / 俄罗斯方块 / 扫雷 / 飞翔的小鸟 / 记忆翻牌 / 数字华容道 / 五子棋 / 打地鼠 / 汉诺塔 / 色彩记忆 / 井字棋 / 双人贪吃蛇 / 接水果 / 黑白棋 / 推箱子 / 别踩白块 / 躲避来车 / 算 24 点 / 记数字 / 打字测试 / 消消乐 / 数独 / 石头剪刀布 / 跳一跳 / 飞机大战 / 猜数字 / 乒乓 Pong / 纸牌接龙 / 合成大西瓜 / 走迷宫 / 数字顺序点击 / 四子棋 / 反应测试 / 泡泡龙 / 投篮 / 数织 / 华容道 / 吃豆人。打开即玩，不用安装、不用注册、不用后端；手机浏览器可玩（滑屏操作）。

在线玩：`https://akm771.github.io/game-box/`（GitHub Pages）

界面三模式（电脑 / 平板 / 手机）：导航右侧一键切，自动按屏宽检测，存 localStorage；横竖屏自适应（横屏压头、竖屏适配刘海）。

## 本地跑

双击 `docs/index.html` 就行（file:// 直开），或者：

```
python -m http.server 8000
# http://127.0.0.1:8000/
```

## 文件

| 文件 | 说明 |
|---|---|
| index.html | 首页卡片墙 |
| snake.html | 贪吃蛇（方向键/滑屏，最高分 localStorage） |
| 2048.html | 2048（方向键/WASD/滑屏） |
| breakout.html | 打砖块（鼠标/滑屏挡板，3 命进关） |
| tetris.html | 俄罗斯方块（←→↑空格 P/R，手机滑屏） |
| minesweeper.html | 扫雷（三档难度，右键/长按插旗，首点安全） |
| flappy.html | 飞翔的小鸟（点/空格扇翅膀，钻管道） |
| memory.html | 记忆翻牌（4×4/6×6 配对，步数计数） |
| puzzle.html | 数字华容道（3×3/4×4 滑块，必可解洗牌） |
| gomoku.html | 五子棋（人机三档难度，黑先手） |
| whack.html | 打地鼠（30 秒抢分，金色 +3，递进加速） |
| hanoi.html | 汉诺塔（3/4/5 层，悔棋+最短解演示） |
| simon.html | 色彩记忆（Simon，逐关加一盏灯，简单/普通/困难三档，困难含隐藏灯） |
| tic.html | 井字棋（对战电脑/双人同屏） |
| snake2.html | 双人贪吃蛇（P1=WASD，P2=方向键） |
| fruit.html | 接水果（左右移篮子，躲炸弹） |
| othello.html | 黑白棋（对战电脑/双人同屏） |
| sokoban.html | 推箱子（6 关，撤销+最短步参考） |
| piano.html | 别踩白块（经典/限时，慢中快三档） |
| dodge.html | 躲避来车（悠闲/繁忙/噩梦三档） |
| points24.html | 算 24 点（两两合并到 24，简单/普通/含王） |
| digit.html | 记数字（默写记忆，数字/数字+字母） |
| typing.html | 打字测试（中英文，实时速度/准确率） |
| match3.html | 消消乐（点两格交换，连 3 即消，连锁加分） |
| sudoku.html | 数独（简单/中/难，冲突标红，数字键+方向键） |
| rps.html | 石头剪刀布（一局定胜/三局两胜/五局三胜/无尽，历史+最高连胜） |
| jump.html | 跳一跳（按住蓄力松手跳，踩方块心加分） |
| shooter.html | 飞机大战（拖动+自动开火，♥ 回血，越打越密） |
| guess.html | 猜数字 3A2B（3/4/5 位无重复，A 位对 B 数对，最少次数） |
| pong.html | 乒乓 Pong（AI/双人，先 5 分） |
| solitaire.html | 纸牌接龙（克朗代克，撤销/提示/回转） |
| watermelon.html | 合成大西瓜（丢水果合成 11 级到西瓜） |
| maze.html | 走迷宫（递归回溯生成，答案/一步提示） |
| sequence.html | 数字顺序点击（正/倒/混乱，点错罚时） |
| connect4.html | 四子棋（AI/双人，连四胜） |
| reaction.html | 反应测试（灰变绿点击，毫秒计时+历史） |
| bubble.html | 泡泡龙（同色连消、整串掉落、压线结束） |
| basket.html | 投篮（蓄力+角度，打板/空心，10 球连中） |
| nonogram.html | 数织 Nonogram（10×10 随机图，行列线索） |
| klotski.html | 华容道（4 关盘面，横竖向限制，曹操出底部） |
| pac.html | 吃豆人（迷宫+4 鬼 AI，大力豆反杀，隧道） |
| link.html | 连连看（12×8 配对，≤2 拐，卡死自动重排）
| blackjack.html | 21 点（要牌/停牌，庄家 17 必停，黑杰克 1.5×）
| cps.html | 手速测试（5/10/30s CPS + 3 秒总时长）
| run.html | 恐龙跑酷（空格跳、长按高跳、↓ 蹲、越来越快）
| pinball.html | 弹球（双挡板弹珠台，金球 50 分 3 命）
| fish.html | 大鱼吃小鱼（吃小长大，被大鱼咬掉命）
| jigsaw.html | 图片拼图（程序生成图案，4/6/8 阶，常驻缩略图）
| checkers.html | 黑白跳棋（跳吃连跳，变 ★王，AI/双人）
| bowling.html | 保龄球（力度扫条，10 格 20 投，全中 +30）
| duck.html | 打鸭子（3 轮 ×10 发，鸭子变向）
| golf.html | 迷你高尔夫（5 球场拖拽蓄力）
| mem2.html | 双人记忆对战（轮翻续走，12/16/20 张）
| billiard.html | 台球（拖拽蓄力，7 彩球，白球落袋罚杆）
| moku.html | 电子木鱼（+1 功德，频率统计，鎏金款）
| wheel.html | 转盘抽奖（自定义格子内容）
| diff.html | 找不同（5 差异，简单/困难）
| dice.html | 骰子猜大小（两颗/三颗，豹子通杀）
| chess.html | 中国象棋（AI/双人，悔棋）
| mdi_icons.txt | 首页卡片图标 path（Google MDI，Apache-2.0，来源 Templarian/MaterialDesign） |

零依赖、零构建、零请求——每页自包含（内联样式脚本），推 GitHub Pages 即上线。

## 许可

GPL-3.0（见 LICENSE），禁止闭源商用。反馈：jjonju361999@qq.com
