# 《哈利·波特与密室》第 14 章中文对齐报告

**Cornelius Fudge 康奈利·福吉** ｜ 对齐日期 2026-12-08 ｜ 方法：句级 DP（锚点 + 长度先验 + 局部修复，见 hp-ch1 对齐报告方法）

> 本次修正说明（总协调 2026-12-08 13:58）：英文 ch14 结尾已按原著补回（邓布利多讲话后半“you will find that I will…”起，经马尔福告别、海格“跟着蜘蛛走”提示、福吉带走海格，至牙牙狂吠，约 240 词；总协调逐句对照中文第 14 章 122–130 段核对过），块数 118→125。本章按最新 125 块重对，旧版孤儿尾段处理作废；末尾 blk 117–124 按新英文块重新分配，中文源不变，总字数仍 7870。

## 1. 对齐结果总览

- 英文块数：125 块
- 英文词数：3966 词
- 中文总字数：7870 字（源文本 zh_characters = 7870）
- DP 总分：905.8；跨块切分句：4 句（本章内句号 [32, 142, 180, 240]）；锚点不匹配块：7 块
- patch 文件：125 条，与 aligned 的 blocks 一一对应：✓

## 2. 核验红线

| 检查项 | 结果 |
|---|---|
| 中文总字数 = zh_characters（7870） | ✓ 7870 |
| 按块拼接与该章中文逐字相等 | ✓ |
| 无空块 | ✓ |
| en 与 blocks 文件逐字一致 | ✓ |
| idx 连续（0–124） | ✓ |
| patch 与 aligned 一一对应 | ✓ |
| 专名锚点抽查 | 7 块未中，逐块见 §3（均已人工核实，见原因） |

协调员独立核验脚本 `work/verify_align.py` 输出：

```
ch14 PASS: blocks=125 zh_chars=7870/7870
```

## 3. 专名锚点抽查（未中块逐个列出）

锚点检查方法：对每个英文块抽取专名/关键词概念（人名、地名、咒语、物品等），检查中文块内是否出现其译名变体。未中块全部人工核对过英文与中文原文，原因如下（✓* = 人工核实内容无误；◐ = 仍不确定，见 §4）。

- **blk 31**（✓*）cloak（en: cloak）：cloak→衣服：译者以“衣服”统称长袍/斗篷（本书译法）；内容无误。
  - EN：His cloak lay ripped on the floor. The bedclothes had been pulled …
  - ZH：他的衣服皱巴巴地躺在地板上。床单被人从他的四拄床上扯了下来，床头柜的抽屉被拉开了，里面的东西都散落在床垫上。…
- **blk 33**（✓*）robe（en: robe）：robe→衣服：译者以“衣服”译 robe；内容无误。
  - EN："What happened, Harry?" "No idea," said Harry. But Ron was examining Harry's …
  - ZH：“不知道。”哈利说。罗恩正在仔细查看哈利的衣服。所有的口袋都被翻在了外面。…
- **blk 41**（✓*）Quidditch（en: quidditch）：Quidditch→比赛物品：译者意译（“去收拾他的比赛物品”），未出现“魁地奇”三字；内容无误。
  - EN：As he left the Great Hall with Ron and Hermione to go …
  - ZH：哈利和罗恩、赫敏一起离开礼堂，去收拾他的比赛物品，这时，他已经纷乱不堪的心里又多了一份非常沉重的忧虑。…
- **blk 77**（✓*）tower（en: tower）：tower→城堡：英文块含 Gryffindor Tower，译者作“城堡”（本书译法）；内容无误。
  - EN："I can't believe it's him this time, but if he set the …
  - ZH：但是既然他上次把怪物放了出来，他一定知道怎样进入密室，这就是一个突破点。”“可是麦格教授说我们必须待在城堡里，除非在教室…
- **blk 95**（◐）Muggle-born（en: muggle born）：Muggle-born→麻瓜学生：译者意译（“在麻瓜身上发生了四起攻击事件”）；概念以“麻瓜”出现；内容无误。
  - EN："Bad business, Hagrid," said Fudge in rather clipped tones. "Very bad business. …
  - ZH：“真糟糕，海格，”福吉用一种清脆快速的语调说，“非常糟糕，我们不得不来。在麻瓜身上发生了四起攻击事件，…
- **blk 109**（✓*）Muggle-born（en: muggle born）：Muggle-born→麻瓜学生：同上（“霍格沃茨的麻瓜学生就会一个不剩了”）。
  - EN：Two more this afternoon, wasn't it? At this rate, there'll be no …
  - ZH：今天下午就是两起，是吗？照这个速度，霍格沃茨的麻瓜学生就会一个不剩了，我们都知道那将是学校的一个可怕的损失。”…
- **blk 115**（✓*）Muggle-born（en: muggle born）：Muggle-born→麻瓜们：同上（“麻瓜们就没有一点活路了”）。
  - EN："Take him away, an' the Muggle-borns won' stand a chance! There'll be …
  - ZH：“如果把他带走，麻瓜们就没有一点活路了！很快就会有杀人事件的！”“你冷静一点儿，海格。”邓布利多严厉地说。他看着卢修斯·…

## 4. 仍不确定的块（逐个列出）

◐ = 块内中英文对应关系不唯一或无英文对应，内容总量无损，但该块的归属需人工留意。

- **blk 14**：跨块切分句的边界块（本章切分句号 [32]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：Peeves had finally got bored of his "Oh, Potter, you rotter" song, …
  - ZH：皮皮鬼终于唱腻了他那首“哦，波特，你这个讨厌鬼”。一天在上草药课时，厄尼礼貌地请哈利把一小桶跳动的伞菌递给他。三月里，几…
- **blk 15**：跨块切分句的边界块（本章切分句号 [32]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：This made Professor Sprout very happy. "The moment they start trying to …
  - ZH：这使斯普劳特教授非常高兴。“等它们想移到别人的花盆里时，我们就知道它们完全成熟了。”她对哈利说，“然后我们就能使医院病房…
- **blk 53**：跨块切分句的边界块（本章切分句号 [142]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN："But, Professor!" he shouted. "We've got to play - the cup Gryffindor …
  - ZH：“可是教授！”他喊道，“我们必须比赛……学院杯……格兰芬多……”麦格教授没有理他，继续拿着麦克风喊话：…
- **blk 54**：跨块切分句的边界块（本章切分句号 [142]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN："All students are to make their way back to the House common …
  - ZH：“所有学生必须返回学院的公共休息室，在那里，学院的负责人会告诉你们更多的情况。请大家尽快离开！”…
- **blk 69**：跨块切分句的边界块（本章切分句号 [180]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：She climbed somewhat awkwardly out of the portrait hole, and the Gryffindors …
  - ZH：她有些笨拙地爬过肖像洞口，格兰芬多学生立刻就唧唧喳喳地议论开了。“已经有两个格兰芬多倒下了，还不算一个格兰芬多的鬼，还有…
- **blk 70**：跨块切分句的边界块（本章切分句号 [180]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN："Haven't any of the teachers noticed that the Slytherins are all safe? …
  - ZH：“有没有哪位老师注意到，斯莱特林们全都安然无恙？这不是显然这些玩艺儿都是从斯莱特林出来的吗？斯莱特林的继承人，斯莱特林的…
- **blk 95**：跨块切分句的边界块（本章切分句号 [240]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。 另：锚点未中，Muggle-born→麻瓜学生：译者意译（“在麻瓜身上发生了四起攻击事件”）；概念以“麻瓜”出现；内容无误。
  - EN："Bad business, Hagrid," said Fudge in rather clipped tones. "Very bad business. …
  - ZH：“真糟糕，海格，”福吉用一种清脆快速的语调说，“非常糟糕，我们不得不来。在麻瓜身上发生了四起攻击事件，…
- **blk 96**：跨块切分句的边界块（本章切分句号 [240]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：Ministry's got to act." "I never," said Hagrid, looking imploringly at Dumbledore. …
  - ZH：太过分了，魔法部必须采取行动。”“我没有，”海格恳求地望着邓布利多，“你知道我没有，邓布利多教授，先生……”…

## 5. 长句跨块切分

本章 4 句中文因长度/句序跨越英文块边界，在 ，/： 处切分：

- 句 32（三月里，几株曼德拉草在第三温室开了一个热热闹闹、吵吵嚷嚷的舞…）：分布于 blk [14, 15]，在 ，/： 处切为 3 段。
- 句 142（麦格教授没有理他，继续拿着麦克风喊话：“所有学生必须返回学院…）：分布于 blk [53, 54]，在 ，/： 处切为 5 段。
- 句 180（韦斯莱孪生兄弟的朋友李·乔丹扳着指头数道，“有没有哪位老师注…）：分布于 blk [69, 70]，在 ，/： 处切为 3 段。
- 句 240（在麻瓜身上发生了四起攻击事件，太过分了，魔法部必须采取行动。…）：分布于 blk [95, 96]，在 ，/： 处切为 3 段。

## 6. 逐块对照表

状态：✓ 自动通过（锚点全中）；✓* 人工核实（锚点未中，译者译法/意译/略译，内容无误）；◐ 仍不确定（见 §4）。EN 列取每块开头 8 词，ZH 列取开头 12 字。

| idx | EN 开头 | ZH 开头 | 状态 |
|---|---|---|---|
| 0 | Harry, Ron, and Hermione had always known that … | 哈利、罗恩和赫敏早就知道… | ✓ |
| 1 | And if, as a boy, Hagrid had heard … | 当年，还是一个少年的海格… | ✓ |
| 2 | He'd probably thought it was a shame that … | 海格很可能认为，把那怪物… | ✓ |
| 3 | But he was equally certain that Hagrid would … | 但是哈利也同样相信，海格… | ✓ |
| 4 | Again and again Ron and Hermione made him … | 罗恩和赫敏一遍遍地叫他讲… | ✓ |
| 5 | "Riddle might have got the wrong person," said … | “里德尔可能找错了人，”… | ✓ |
| 6 | "How many monsters d'you think this place can … | “你以为这个地方能关着几… | ✓ |
| 7 | Otherwise, Riddle wouldn't have got his award." Ron … | 不然的话，里德尔是不会获… | ✓ |
| 8 | "But the monster had killed someone, Ron," said … | “但是怪物杀人，罗恩。”… | ✓ |
| 9 | "I don't blame him for wanting to stay … | 罗恩咬着嘴唇，然后试探地… | ✓ |
| 10 | The three of them fell silent. After a … | 三个人都沉默了。经过长时… | ✓ |
| 11 | "That'd be a cheerful visit," said Ron. "'Hello, … | “那可是一次愉快的拜访。… | ✓ |
| 12 | In the end, they decided that they would … | 最后，他们决定什么也不对… | ✓ |
| 13 | hopeful that they would never need to talk … | 他们乐观起来，以为永远用… | ✓ |
| 14 | Peeves had finally got bored of his "Oh, … | 皮皮鬼终于唱腻了他那首“… | ◐ |
| 15 | This made Professor Sprout very happy. "The moment … | 这使斯普劳特教授非常高兴… | ◐ |
| 16 | "Then we'll be able to revive those poor … | 在复活节假日期间，二年级… | ✓ |
| 17 | The time had come to choose their subjects … | 他们应该选择三年级的课程… | ✓ |
| 18 | "I just want to give up Potions," said … | “我只想放弃魔药课。”哈… | ✓ |
| 19 | "But that's very important!" said Hermione, shocked. "Not … | “但那门课是很重要的！”… | ✓ |
| 20 | Neville Longbottom had been sent letters from all … | 纳威·隆巴顿家里的那些男… | ✓ |
| 21 | his tongue poking out, asking people whether they … | 他坐在那里看课程名单，舌… | ✓ |
| 22 | Hermione took nobody's advice but signed up for … | 赫敏没有听从任何人的建议… | ✓ |
| 23 | Not that he didn't get any guidance: Percy … | 他并不是没有得到任何指导… | ✓ |
| 24 | People say Muggle Studies is a soft option, … | 人们说选择麻瓜研究是愚蠢… | ✓ |
| 25 | My brother Charlie was always more of an … | 我哥哥查理一向喜欢在户外… | ✓ |
| 26 | But the only thing Harry felt he was … | 可是哈利觉得他惟一真正擅… | ✓ |
| 27 | Gryffindor's next Quidditch match would be against Hufflepuff. … | 格兰芬多队的下一场魁地奇… | ✓ |
| 28 | However, the training sessions were getting better, or … | 不过，训练越来越得心应手… | ✓ |
| 29 | But his cheerful mood didn't last long. At … | 但是他愉快的心情并没有持… | ✓ |
| 30 | "Harry - I don't know who did it … | “哈利——我不知道是谁干… | ✓ |
| 31 | His cloak lay ripped on the floor. The … | 他的衣服皱巴巴地躺在地板… | ✓* |
| 32 | Harry walked over to the bed, open-mouthed, treading … | 哈利张大嘴巴向床边走去，… | ✓ |
| 33 | "What happened, Harry?" "No idea," said Harry. But … | “不知道。”哈利说。罗恩… | ✓* |
| 34 | "Is there anything missing?" Harry started to pick … | “有人在找什么东西，”罗… | ✓ |
| 35 | "Riddle's diary's gone," he said in an undertone … | “里德尔的日记不见了。”… | ✓ |
| 36 | room, which was half-empty, and joined Hermione, who … | 赫敏独自坐着，在读一本名… | ✓ |
| 37 | "But - only a Gryffindor could have stolen … | “可是——只有格兰芬多的… | ✓ |
| 38 | "Perfect Quidditch conditions!" said Wood enthusiastically at the … | “是魁地奇比赛最理想的天… | ✓ |
| 39 | Harry had been staring down the packed Gryffindor … | “哈利，振作起来，你需要… | ✓ |
| 40 | He'd have to tell a teacher all about … | 他难道必须对老师讲清日记… | ✓ |
| 41 | As he left the Great Hall with Ron … | 哈利和罗恩、赫敏一起离开… | ✓* |
| 42 | He had just set foot on the marble … | 因为就在他刚刚踏上大理石… | ✓ |
| 43 | "The voice!" said Harry, -looking over his shoulder. … | “那个声音！”哈利说着，… | ✓ |
| 44 | "Harry - I think I've just understood something! … | “哈利——我突然明白了一… | ✓ |
| 45 | "Loads more than I do," said Ron, shaking … | “可是她为什么要去图书馆… | ✓ |
| 46 | "When in doubt, go to the library." Harry … | 哈利犹豫不决地站在那里，… | ✓ |
| 47 | "You'd better get moving," said Ron. "It's nearly … | “你最好赶紧行动，”罗恩… | ✓ |
| 48 | Harry raced up to Gryffindor Tower, collected his … | 哈利快步走向格兰芬多楼，… | ✓ |
| 49 | The teams walked onto the field to tumultuous … | 队员在震天动地的欢呼声中… | ✓ |
| 50 | The Hufflepuffs, who played in canary yellow, were … | 赫奇帕奇队的队员穿着淡黄… | ✓ |
| 51 | Harry's heart dropped like a stone. "This match … | 哈利的心像石头一样沉落下… | ✓ |
| 52 | There were boos and shouts. Oliver Wood, looking … | 人群里发出不满的嘘声和喊… | ✓ |
| 53 | "But, Professor!" he shouted. "We've got to play … | “可是教授！”他喊道，“… | ◐ |
| 54 | "All students are to make their way back … | “所有学生必须返回学院的… | ◐ |
| 55 | Then she lowered the megaphone and beckoned Harry … | 然后她放下麦克风，示意哈… | ✓ |
| 56 | To Harry's surprise, Professor McGonagall didn't object. "Yes, … | 使哈利感到吃惊的是，麦格… | ✓ |
| 57 | Harry and Ron followed Professor McGonagall back into … | 哈利和罗恩跟着麦格教授回… | ✓ |
| 58 | "This will be a bit of a shock," … | “你们会觉得有些震惊，”… | ✓ |
| 59 | Harry's insides did a horrible somersault. Professor McGonagall … | 哈利的内脏剧烈翻腾起来。… | ✓ |
| 60 | Harry recognized her as the Ravenclaw they'd accidentally … | 哈利认出她就是那天他们向… | ✓ |
| 61 | "Hermione!" Ron groaned. Hermione lay utterly still, her … | “赫敏！”罗恩惊呼道。赫… | ✓ |
| 62 | "Idon't suppose either of you can explain this? … | 这是她们身边地板上的……… | ✓ |
| 63 | Harry and Ron shook their heads, both staring … | 哈利和罗恩摇了摇头，他们… | ✓ |
| 64 | "All students will return to their House common … | “所有学生晚上六点钟以前… | ✓ |
| 65 | You will be escorted to each lesson by … | 每次上课都由一位老师护送… | ✓ |
| 66 | There will be no more evening activities." The … | 晚上不再开展任何活动。”… | ✓ |
| 67 | rolled up the parchment from which she had … | 她卷起她刚才念过的羊皮纸… | ✓ |
| 68 | It is likely that the school will be … | 学校很可能要关闭了，除非… | ✓ |
| 69 | She climbed somewhat awkwardly out of the portrait … | 她有些笨拙地爬过肖像洞口… | ◐ |
| 70 | "Haven't any of the teachers noticed that the … | “有没有哪位老师注意到，… | ◐ |
| 71 | Percy Weasley was sitting in a chair behind … | 珀西·韦斯莱坐在李·乔丹… | ✓ |
| 72 | "Percy's in shock," George told Harry quietly. "That … | “珀西吓坏了，”乔治悄悄… | ✓ |
| 73 | But Harry was only half-listening. He didn't seem … | 珀西以前大概以为那怪物是… | ✓ |
| 74 | And if the culprit wasn't caught soon, he … | 如果罪犯不能很快被抓住，… | ✓ |
| 75 | Harry now knew exactly how he had felt. … | 哈利现在完全明白了他的感… | ✓ |
| 76 | "We've got to go and talk to him," … | “我们必须去跟他谈谈，”… | ✓ |
| 77 | "I can't believe it's him this time, but … | 但是既然他上次把怪物放了… | ✓* |
| 78 | Harry had inherited) ust one thing from his … | 哈利只从父亲那里继承了一… | ✓ |
| 79 | They went to bed at the usual time, … | 晚上，哈利和罗恩像平常一… | ✓ |
| 80 | The journey through the dark and deserted castle … | 穿过阴森森的走廊，这一路… | ✓ |
| 81 | Teachers, prefects, and ghosts were marching the corridors … | 老师、监督生和幽灵成双成… | ✓ |
| 82 | Thankfully, Snape sneezed at almost exactly the moment … | 幸好，斯内普几乎就在罗恩… | ✓ |
| 83 | It was a clear, starry night. They hurried … | 这是一个星光灿烂的夜晚，… | ✓ |
| 84 | Seconds after they had knocked, Hagrid flung it … | 在他们敲门几秒钟后，海格… | ✓ |
| 85 | "Oh," he said, lowering the weapon and staring … | “哦，是你们，”他说，放… | ✓ |
| 86 | "Nothin' - nothin' - " Hagrid muttered. "I've … | “没什么……没什么，”海… | ✓ |
| 87 | He nearly extinguished the fire, spilling water from … | 他似乎有些心神不定，水壶… | ✓ |
| 88 | "Are you okay, Hagrid?" said Harry. "Did you … | “你没事儿吧，海格？”哈… | ✓ |
| 89 | He kept glancing nervously at the windows. He … | 海格说，声音有些哽咽。他… | ✓ |
| 90 | Hagrid dropped the fruitcake. Harry and Ron exchanged … | 海格扔掉了水果蛋糕，哈利… | ✓ |
| 91 | Hagrid checked that they were hidden, seized his … | 海格看到他们都藏好了，就… | ✓ |
| 92 | The stranger had rumpled gray hair and an … | 这个陌生人长得矮矮胖胖，… | ✓ |
| 93 | scarlet tie, a long black cloak, and pointed … | 他身上的衣服是个奇怪的大… | ✓ |
| 94 | Harry elbowed Ron hard to make him shut … | 哈利用胳膊肘使劲捣了捣罗… | ✓ |
| 95 | "Bad business, Hagrid," said Fudge in rather clipped … | “真糟糕，海格，”福吉用… | ◐ |
| 96 | Ministry's got to act." "I never," said Hagrid, … | 太过分了，魔法部必须采取… | ◐ |
| 97 | "I want it understood, Cornelius, that Hagrid has … | “我希望你明白，康奈利，… | ✓ |
| 98 | "Hagrid's record's against him. Ministry's got to do … | “可是你瞧，阿不思，”福… | ✓ |
| 99 | His blue eyes were full of a fire … | “不过康奈利，我还是要告… | ✓ |
| 100 | Got to be seen to be doing something. … | 要叫人看到我正在努力才成… | ✓ |
| 101 | "Take me?" said Hagrid, who was trembling. "Take … | “把我带走？”海格说，他… | ✓ |
| 102 | If someone else is caught, you'll be let … | 如果抓住了另外一个人，就… | ✓ |
| 103 | Dumbledore answered it. It was Harry's turn for … | 邓布利多过去开门。这次轮… | ✓ |
| 104 | Fang started to growl. "Already here, Fudge," he … | 牙牙开始狂吠起来。“你已… | ✓ |
| 105 | "My dear man, please believe me, I have … | “亲爱的朋友，请你相信我… | ✓ |
| 106 | "I simply called at the school and was … | “我只是到学校来看看，有… | ✓ |
| 107 | He spoke politely, but the fire was still … | 他话说得很礼貌，但那团怒… | ✓ |
| 108 | This is an Order of Suspension - you'll … | 这是停职令——你会看到十… | ✓ |
| 109 | Two more this afternoon, wasn't it? At this … | 今天下午就是两起，是吗？… | ✓* |
| 110 | "Oh, now, see here, Lucius," said Fudge, looking … | “哦，怎么，你说什么，卢… | ✓ |
| 111 | "And as Dumbledore has failed to stop these … | “可是，卢修斯，如果邓布… | ✓ |
| 112 | "That remains to be seen," said Mr. Malfoy … | “我们等着瞧吧，”马尔福… | ✓ |
| 113 | 'An' how many did yeh have ter threaten … | “你们对多少人进行了威胁… | ✓ |
| 114 | "I would advise you notto shout at the … | “天哪，天哪，你知道，你… | ✓ |
| 115 | "Take him away, an' the Muggle-borns won' stand … | “如果把他带走，麻瓜们就… | ✓* |
| 116 | "If the governors want my removal, Lucius, I … | “如果董事会希望我走，卢… | ✓ |
| 117 | Dumbledore had not taken his bright blue eyes … | 邓布利多炯炯有神的蓝眼睛… | ✓ |
| 118 | You will also find that help will always … | 你们还会发现，在霍格沃茨… | ✓ |
| 119 | "Admirable sentiments," said Malfoy, bowing. "We shall all … | “情感可嘉，”马尔福说着… | ✓ |
| 120 | Malfoy strode to the door and opened it … | 马尔福大步走向小屋的门，… | ✓ |
| 121 | That'd lead 'em right. That's all I'm sayin'." … | 我就说这么多。”福吉惊愕… | ✓ |
| 122 | But as he was about to follow Fudge … | 然而就在他要跟着福吉出门… | ✓ |
| 123 | The door banged shut and Ron pulled off … | 门砰地关上了，罗恩一把扯… | ✓ |
| 124 | There'll be an attack a day with him … | 他走了以后，天天都会有攻… | ✓ |

## 7. 备注

- **块数沿革 117→118→125**：第一阶段 117 块；总协调复核英文清洗修掉 126 处残留缺陷，其中 “o'clockin”→“o'clock in”（blk64）使切块器在 blk64 提前断块，变为 118 块；本次总协调按原著补回第 14 章结尾（邓布利多讲话后半至牙牙狂吠，约 240 词），变为 125 块。本报告及 aligned/patch 均以最终 125 块为准。
- **旧版英文截断已修复**：旧版英文 ch14 在邓布利多讲话中途截断（源 PDF 抽取丢约 1 页），当时中文尾段（第 302 句余部 + 第 303–318 句）无英文对应，只能并入末块；本次结尾补回后，末尾 blk 117–124 均有英文对应，孤儿尾段处理作废。抽查 blk 117–124 中英文逐一对应无误。
- 脚注：无；源文本错字：ch14 无“哈和/洛哈持/风凰”三类错字。

---

产出文件：`aligned/ch14-aligned.json`、`patches/ch14-zh-patch.json`、本报告。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 1 处，未改 3 项。改后本章中文总字数 7870（修正前 EPUB 字数 7870，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk31 | 拄 → 柱 | The bedclothes had been pulled off his four-poster and the drawer had been pulled out of his bedside cabinet. |

### 未改清单
- blk49 “奥利弗伍德（缺人名间点“·”）”：全书人名间点“·”本就不统一：奥利弗伍德 3 处 vs 奥利弗·伍德 1 处；同类还有康奈利福吉 2:0、佩内洛克里瓦特 2:0、西莫斐尼甘 7:0、科林克里维 9:0，无点是本书多数/通行写法，无法判定为错字，不改。若要全书统一标点，需另立项处理，不属本组错字修正范围。
- blk72 “佩内洛克里瓦特（缺人名间点“·”）”：同上：全书“佩内洛克里瓦特”2处、“佩内洛·克里瓦特”0处，无点是本书通行写法，无法判定为错字，不改。
- blk93 “康奈利福吉（缺人名间点“·”）”：同上：全书“康奈利福吉”2处、“康奈利·福吉”0处，无点是本书通行写法，无法判定为错字，不改。
