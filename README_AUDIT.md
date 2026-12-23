# Audit — 体感派对小游戏 / 动物派对大冒险

- 32 stages, 2-4 players, simultaneous same-stage competition (never turn-taking).
- One-screen true-3D floating-island adventure map home: 5 landmarks, central-plaza character select (熊猫/兔子/狐狸/企鹅/小猫/柴犬), same-island room, portrait before game / landscape in game.
- Landmarks: 体感乐园 9（倾斜高尔夫、点亮城堡、钉钉子、扭扭分类、太空飞船、迷你铁人三项、挖矿竞速、斗手腕、湖上钓鱼·体感版）；节奏厨房 6（切菜汤、芭菲勺、打奶油、抹黄油、煎饼翻面、串烧烤）；竞技擂台 6（兽人擂台、糖果障碍竞速、抢地盘、甩巴掌对决、皇冠大乱斗、超级躲闪）；桌游小镇 6（吹牛酒馆、彩宝工坊、雾湖圆桌、怪兽运动会、额头猜猜猜、三国萌将杀）；神秘剧场 5（谁是真人、骗子马戏、盲盒规则制造机、最后的电梯、逃离老宅）。
- Room protocol: PeerJS host-authoritative, protocolVersion=2, monotonic room.version, persistent playerId (per-tab sessionStorage seat), LOBBY → LOCKED → PLAYING, solo = one-person room / local mock host.
- Cut and not restored: 狗仔大乱斗、霓虹骰场、真假机器人、绝对安静、合体大雪球、多米诺、共享器官/共享感官、重力逆转快递员等已删游戏。
- Known unverified at preview e27705f: real-device frame rate, real multi-device join, iPhone landscape/motion feel. Art polish P1/P2/P3/P5 pending a later round (not blocking formal replacement per hang 2026-12-23).
- Rollback: formal commit 7cfde37.
