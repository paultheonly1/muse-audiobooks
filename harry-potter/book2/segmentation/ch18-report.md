# 《哈利·波特与密室》第 18 章中文对齐报告

**Dobby's Reward 多比的报偿** ｜ 对齐日期 2026-12-08 ｜ 方法：句级 DP（锚点 + 长度先验 + 局部修复，见 hp-ch1 对齐报告方法）

> 本次未动（总协调 2026-12-08 13:58）：本章已完成且中文无误，不重对；本报告沿用已确认版本。en 与新块有 1 处差异（blk 67 行首杂 token “*%$4*” 已清除），待总协调统一机械更新，见 §7。

## 1. 对齐结果总览

- 英文块数：126 块
- 英文词数：3815 词
- 中文总字数：8142 字（源文本 zh_characters = 8142）
- DP 总分：862.5；跨块切分句：3 句（本章内句号 [18, 284, 286]）；锚点不匹配块：2 块
- patch 文件：126 条，与 aligned 的 blocks 一一对应：✓

## 2. 核验红线

| 检查项 | 结果 |
|---|---|
| 中文总字数 = zh_characters（8142） | ✓ 8142 |
| 按块拼接与该章中文逐字相等 | ✓ |
| 无空块 | ✓ |
| en 与 blocks 文件逐字一致 | ✗ |
| idx 连续（0–125） | ✓ |
| patch 与 aligned 一一对应 | ✓ |
| 专名锚点抽查 | 2 块未中，逐块见 §3（均已人工核实，见原因） |

协调员独立核验脚本 `work/verify_align.py` 输出：

```
ch18 FAIL: blocks=126 zh_chars=8142/8142
    - en mismatch at block 67
```

> 注：上表 “en 与 blocks 文件逐字一致” 一项为 ✗，原因是本章按总协调指示未重对，aligned 文件中的 en 仍为上一版块文本，与最新块文件的 1 处英文清洗差异未同步（blk 67 行首杂 token “*%$4*” 已清除），待总协调统一机械更新 en。中文对齐本身全部通过，见上表其余各项。

## 3. 专名锚点抽查（未中块逐个列出）

锚点检查方法：对每个英文块抽取专名/关键词概念（人名、地名、咒语、物品等），检查中文块内是否出现其译名变体。未中块全部人工核对过英文与中文原文，原因如下（✓* = 人工核实内容无误；◐ = 仍不确定，见 §4）。

- **blk 49**（◐）Parseltongue（en: parseltongue）：◐ Parseltongue：跨块句。英文 “…can speak Parseltongue…” 所在句的中文（含“蛇佬腔”）归入 blk 48（句子的主体在 blk 48），blk 49 英文含 Parseltongue 一词而中文无对应；内容总量无损，属 ch1 同类 ◐。
  - EN：of Salazar Slytherin -- can speak Parseltongue. Unless I'm much mistaken, he …
  - ZH：他是萨拉查·斯莱特林的最后一个继承人。如果我没有弄错的话，他在给你留下伤疤的那天晚上，把他自己的一些法术也转移到了你的身…
- **blk 107**（✓*）Harry Potter（en: harry）：Harry→（重组）：英文 “Harry didn't know whether the best bit was Hermione running toward him…”，译者重组为“令人难忘的情景太多了：赫敏向他跑来……”，“哈利”未出现；内容无误。
  - EN：Harry didn't know whether the best bit was Hermione running toward him, …
  - ZH：令人难忘的情景太多了：赫敏向他跑来，尖叫着“你解出来了！…

## 4. 仍不确定的块（逐个列出）

◐ = 块内中英文对应关系不唯一或无英文对应，内容总量无损，但该块的归属需人工留意。

- **blk 7**：跨块切分句的边界块（本章切分句号 [18]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：For nearly a quarter of an hour he spoke into the rapt …
  - ZH：他讲了大约有一刻钟，大家听得十分专心，房间里鸦雀无声。他讲到，他总是听见那个没有形体的、游魂般的声音，赫敏费尽心思，终于…
- **blk 8**：跨块切分句的边界块（本章切分句号 [18]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：how he had guessed that Moaning Myrtle had been the victim, and …
  - ZH：于是他便猜到，哭泣的桃金娘就是那个受害者，而密室的入口很可能就在她的盥洗室里………
- **blk 48**：◐ 跨块句的中文归属块：英文 “…can speak Parseltongue…” 所在句的中文（含“蛇佬腔”）归入本块（句子的主体在本块），而 blk 49 的英文含 Parseltongue 一词；按内容主体归属，本块正确，blk 49 记 ◐。
  - EN：Everyone thought I was Slytherin's heir for a while ... because I …
  - ZH：有一段时间，大家都以为我是斯莱特林的继承人……因为我会说蛇佬腔——”“哈利，你会说蛇佬腔，”邓布利多平静地说道，“是因为…
- **blk 49**：◐ Parseltongue：跨块句。英文 “…can speak Parseltongue…” 所在句的中文（含“蛇佬腔”）归入 blk 48（句子的主体在 blk 48），blk 49 英文含 Parseltongue 一词而中文无对应；内容总量无损，属 ch1 同类 ◐。
  - EN：of Salazar Slytherin -- can speak Parseltongue. Unless I'm much mistaken, he …
  - ZH：他是萨拉查·斯莱特林的最后一个继承人。如果我没有弄错的话，他在给你留下伤疤的那天晚上，把他自己的一些法术也转移到了你的身…
- **blk 109**：跨块切分句的边界块（本章切分句号 [284]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：or his and Ron's four hundred points for Gryffindor securing the House …
  - ZH：他和罗恩获得的那四百分，使格兰芬多在学院杯中卫冕成功；麦格教授站起来告诉他们，…
- **blk 110**：跨块切分句的边界块（本章切分句号 [284, 286]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：tell them all that the exams had been canceled as a school …
  - ZH：学校为了款待大家，决定取消考试（“哦，糟糕！”赫敏说道）；邓布利多宣布道，很不幸，洛哈特教授下学期不能回来了，因为他需要…
- **blk 111**：跨块切分句的边界块（本章切分句号 [286]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：Quite a few of the teachers joined in the cheering that greeted …
  - ZH：有几位老师也在叫好。在这么多激动人心的事情中，哈利真不知道哪一件最精彩、最美妙。“真遗憾，”罗恩给自己拿了一块果酱炸面圈…

## 5. 长句跨块切分

本章 3 句中文因长度/句序跨越英文块边界，在 ，/： 处切分：

- 句 18（他还讲到，他和罗恩曾经跟随蜘蛛进入了禁林，阿拉戈克告诉他们蛇…）：分布于 blk [7, 8]，在 ，/： 处切为 6 段。
- 句 284（麦格教授站起来告诉他们，学校为了款待大家，决定取消考试（“哦…）：分布于 blk [109, 110]，在 ，/： 处切为 4 段。
- 句 286（邓布利多宣布道，很不幸，洛哈特教授下学期不能回来了，因为他需…）：分布于 blk [110, 111]，在 ，/： 处切为 7 段。

## 6. 逐块对照表

状态：✓ 自动通过（锚点全中）；✓* 人工核实（锚点未中，译者译法/意译/略译，内容无误）；◐ 仍不确定（见 §4）。EN 列取每块开头 8 词，ZH 列取开头 12 字。

| idx | EN 开头 | ZH 开头 | 状态 |
|---|---|---|---|
| 0 | For a moment there was silence as Harry, … | 哈利、罗恩、金妮和洛哈特… | ✓ |
| 1 | Then there was a scream. "Ginny!" It was … | 突然，一声尖叫——“金妮… | ✓ |
| 2 | Harry, however, was looking past them. Professor Dumbledore … | 邓布利多教授面带微笑，站… | ✓ |
| 3 | Fawkes went whooshing past Harry's ear and settled … | 福克斯呼地贴着哈利的耳边… | ✓ |
| 4 | "You saved her! You saved her! How did … | “你们救了她！你们救了她… | ✓ |
| 5 | Mrs. Weasley let go of Harry, who hesitated … | 韦斯莱夫人松开了哈利，哈… | ✓ |
| 6 | Then he started telling them everything. | 随后，他开始把事情原原本… | ✓ |
| 7 | For nearly a quarter of an hour he … | 他讲了大约有一刻钟，大家… | ◐ |
| 8 | how he had guessed that Moaning Myrtle had … | 于是他便猜到，哭泣的桃金… | ◐ |
| 9 | "Very well," Professor McGonagall prompted him as he … | “很好，”他停顿下来时，… | ✓ |
| 10 | So Harry, his voice now growing hoarse from … | 于是哈利继续往下说，他因… | ✓ |
| 11 | But then he faltered. He had so far … | 可是接着，他的声音变得迟… | ✓ |
| 12 | What if they expelled her? Harry thought in … | 如果他们把她开除了怎么办… | ✓ |
| 13 | Instinctively, Harry looked at Dumbledore, who smiled faintly, … | 哈利本能地把目光投向了邓… | ✓ |
| 14 | Relief -- warm, sweeping, glorious relief -- swept … | 哈利松了口气——大大地、… | ✓ |
| 15 | But Ginny's not ... Ginny hasn't been ... … | 迷惑了金妮？可是金妮不是… | ✓ |
| 16 | Dumbledore took the diary from Harry and peered … | 邓布利多从哈利手里接过日… | ✓ |
| 17 | "Of course, he was probably the most brilliant … | “真了不起，”他轻声地说… | ✓ |
| 18 | "Very few people know that Lord Voldemort was … | “很少有人知道伏地魔以前… | ✓ |
| 19 | He disappeared after leaving the school ... traveled … | 他离开学校后就失踪了……… | ✓ |
| 20 | Hardly anyone connected Lord Voldemort with the clever, … | 几乎没有一个人把伏地魔同… | ✓ |
| 21 | "His d-di aryl" Ginny sobbed. "I've b-been writing … | “他的日——日记本！”金… | ✓ |
| 22 | What have I always told you? Never trust … | 韦斯莱先生惊得目瞪口呆，… | ✓ |
| 23 | A suspicious object like that, it was clearly … | 像那样一个可疑的东西，显… | ✓ |
| 24 | I th-thought someone had just left it in … | 我——我以为有人把它夹在… | ✓ |
| 25 | "This has been a terrible ordeal for her. … | 学校不会对她有什么惩罚的… | ✓ |
| 26 | He strode over to the door and opened … | “卧床休息，或许，还应该… | ✓ |
| 27 | "You will find that Madam Pomfrey is still … | “你会发现庞弗雷夫人还没… | ✓ |
| 28 | "So Hermione's okay!" said Ron brightly. "There has … | “这么说，赫敏也没事了！… | ✓ |
| 29 | "You know, Minerva," Professor Dumbledore said thoughtfully to … | “你知道吗，米勒娃，”邓… | ✓ |
| 30 | "Right," said Professor McGonagall crisply, also moving to … | “好吧，”麦格教授干脆地… | ✓ |
| 31 | "Certainly," said Dumbledore. She left, and Harry and … | “当然。”邓布利多说。她… | ✓ |
| 32 | Surely -surely - they weren't about to be … | 处理他们？他们该不会一该… | ✓ |
| 33 | Ron opened his mouth in horror. "Which goes … | 罗恩惊恐地张大嘴巴。“这… | ✓ |
| 34 | Ron went as brig litly pink as Lockhart's … | 罗恩的脸顿时变成了鲜艳的… | ✓ |
| 35 | "Why so modest, Gilderoy?" Harry gave a start. … | 哈利惊得一跳。他把洛哈特… | ✓ |
| 36 | When Dumbledore addressed him, Lockhart looked over his … | 当邓布利多向他提问时，洛… | ✓ |
| 37 | Professor Lockhart --" "Am I a professor?" said … | “怎么，我是教授？”洛哈… | ✓ |
| 38 | "Dear me," said Dumbledore, shaking his head, his … | “我的天，”邓布利多说，… | ✓ |
| 39 | "Sword?" said Lockhart dimly. "Haven't got a sword. … | “剑？”洛哈特迷惑地说，… | ✓ |
| 40 | Dumbledore said to Ron. "I'd like a few … | 邓布利多对罗恩说，“我想… | ✓ |
| 41 | Dumbledore crossed to one of the chairs by … | 邓布利多走向火边的一把椅… | ✓ |
| 42 | "First of all, Harry, I want to thank … | “首先，哈利，我要谢谢你… | ✓ |
| 43 | Nothing but that could have called Fawkes to … | 只有这种忠诚，才能把福克… | ✓ |
| 44 | "And so you met Tom Riddle," said Dumbledore … | “这么说你遇见了汤姆·里… | ✓ |
| 45 | "Professor Dumbledore ... Riddle said I'm like him. … | “邓布利多教授……里德尔… | ✓ |
| 46 | "And what do you think, Harry?" "I don't … | “我才不像他呢！”哈利说… | ✓ |
| 47 | But he fell silent, a lurking doubt resurfacing … | 可是他沉默了，一丝疑虑又… | ✓ |
| 48 | Everyone thought I was Slytherin's heir for a … | 有一段时间，大家都以为我… | ◐ |
| 49 | of Salazar Slytherin -- can speak Parseltongue. Unless … | 他是萨拉查·斯莱特林的最… | ◐ |
| 50 | Not something he intended to do, I'm sure … | 他不是有意这么做的，我可… | ✓ |
| 51 | "So I should be in Slytherin," Harry said, … | “这么说我应该在斯莱特林… | ✓ |
| 52 | "Put you in Gryffindor," said Dumbledore calmly. "Listen … | “把你放在了格兰芬多。”… | ✓ |
| 53 | His own very rare gift, Parseltongue -resourcefulness - … | 他自已的一些罕见天赋，蛇… | ✓ |
| 54 | "Yet the Sorting Hat placed you in Gryffindor. … | 他说，银白色的胡须又在微… | ✓ |
| 55 | 'Exactly, "said Dumbledore, beaming once more. "Which makes … | “正是这样，”邓布利多说… | ✓ |
| 56 | Harry sat motionless in his chair, stunned. "If … | 哈利一动不动地坐在椅子里… | ✓ |
| 57 | Dumbledore reached across to Professor McGonagall's desk, picked … | 邓布利多探身从麦格教授的… | ✓ |
| 58 | And then he saw the name engraved just … | 接着，他看见了，就在靠近… | ✓ |
| 59 | For a minute, neither of them spoke. Then … | 一时间，两人谁也没有说话… | ✓ |
| 60 | What you need, Harry, is some food and … | 我建议你下去参加宴会，我… | ✓ |
| 61 | "We'll be needing a new Defense Against the … | 天哪，这门课的老师消耗得… | ✓ |
| 62 | He had just reached for the handle, however, … | 卢修斯·马尔福站在那里，… | ✓ |
| 63 | And cowering behind his legs, heavily wrapped in … | 那战战兢兢被他夹在他胳膊… | ✓ |
| 64 | Mr. Malfoy almost knocked Harry over as he … | 马尔福一头冲进房间，差点… | ✓ |
| 65 | The elf was carrying a stained rag with … | 卢修斯·马尔福冷冰冰的眼… | ✓ |
| 66 | Ignoring the elf bobbing apologetically around his ankles, … | “噢，是这样的，卢修斯，… | ✓ |
| 67 | *%$4* "Well, you see, Lucius," said Dumbledore, smiling … | 说句实话，当时猫头鹰接二… | ✓ |
| 68 | They'd heard that Arthur Weasleys daughter had been … | 他们听说亚瑟·韦斯莱的女… | ✓ |
| 69 | Very strange tales they told me, too .... … | 他们还告诉了我一些奇怪的… | ✓ |
| 70 | Mr. Malfoy went even paler than usual, but … | 马尔福先生的脸比平时更加… | ✓ |
| 71 | "We have," said Dumbledore, with a smile. "Well?" … | “我们抓住了。”邓布利多… | ✓ |
| 72 | "But this time, Lord Voldemort was acting through … | “还是上次的那个人，卢修… | ✓ |
| 73 | Harry, however, was watching Dobby. The elf was … | 而哈利却望着多比。那个家… | ✓ |
| 74 | "I see. . . " said Mr. Malfoy … | “原来是这样……”马尔福… | ✓ |
| 75 | "Because if Harry here" --Mr. Malfoy shot Harry … | “一个巧妙的计划，”邓布… | ✓ |
| 76 | the blame. No one would ever have been … | 谁也没有办法证明她不是按… | ✓ |
| 77 | "And imagine," Dumbledore went on, "what might have … | “想象一下吧，”邓布利多… | ✓ |
| 78 | Very fortunate the diary was discovered, and Riddle's … | 幸好这本日记被发现了，里… | ✓ |
| 79 | Mr. Malfoy forced himself to speak. "Very fortunate," … | 马尔福先生强迫自己开口说… | ✓ |
| 80 | And Harry suddenly understood. He nodded at Dobby, … | 哈利突然明白了。他朝多比… | ✓ |
| 81 | Lucius Malfoy rounded on him. "How should I … | 哈利说。卢修斯·马尔福朝… | ✓ |
| 82 | "In Flourish and Blotts. You picked up her … | “因为是你给她的，”哈利… | ✓ |
| 83 | "Prove it," he hissed. "Oh, no one will … | “有证据吗？”他嘶哑着声… | ✓ |
| 84 | On the other hand, I would advise you, … | 另外，卢修斯，我要给你一… | ✓ |
| 85 | Lucius Malfoy stood for a moment, and Harry … | 卢修斯·马尔福又呆立了片… | ✓ |
| 86 | "We're going, Dobby!" He wrenched open the door … | 他拧开了门，家养小精灵慌… | ✓ |
| 87 | Harry stood for a moment, thinking hard. Then … | 哈利站在那里，苦苦地思索… | ✓ |
| 88 | "Certainly, Harry," said Dumbledore calmly. "But hurry. The … | “当然可以，哈利，”邓布… | ✓ |
| 89 | Quickly, wondering if this plan could possibly work, … | 哈利一边心里怀疑这个计划… | ✓ |
| 90 | Then he ran down the dark corridor. He … | 然后，他沿着黑暗的走廊飞… | ✓ |
| 91 | And he forced the smelly sock into Lucius … | 他把那只臭烘烘的袜子硬塞… | ✓ |
| 92 | You'll meet the same sticky end as your … | “哈利·波特，总有一天，… | ✓ |
| 93 | He turned to go. "Come, Dobby. I said, … | 他转身要走。“快来，多比… | ✓ |
| 94 | "Master has given a sock," said the elf … | “主人给了多比一只袜子，… | ✓ |
| 95 | "Got a sock," said Dobby in disbelief. "Master … | “多比得到了一只袜子，”… | ✓ |
| 96 | "You've lost me my servant, boy!" But Dobby … | “你害得我失去了我的家仆… | ✓ |
| 97 | He crashed down the stairs, three at a … | 他跌跌撞撞、一步三级地冲… | ✓ |
| 98 | "You shall go now," he said fiercely, pointing … | “你可以走了，”他指着下… | ✓ |
| 99 | Lucius Malfoy had no choice. With a last, … | 你现在可以走了。”卢修斯… | ✓ |
| 100 | "Harry Potter freed Dobby!" said the elf shrilly, … | “哈利·波特解放了多比！… | ✓ |
| 101 | "Least I could do, Dobby," said Harry, grinning. … | “我没做什么，多比，”哈… | ✓ |
| 102 | "I've just got one question, Dobby," said Harry … | “我只有一个问题，多比，… | ✓ |
| 103 | Well --" "It was a clue, sir," said … | “这是一个暗示，先生，”… | ✓ |
| 104 | "Right," said Harry weakly. "Well, I'd better go. … | “明白了，”哈利勉强地说… | ✓ |
| 105 | "Harry Potter is greater by far than Dobby … | “哈利·波特比多比原先知… | ✓ |
| 106 | Harry had been to several Hogwarts feasts, but … | 哈利曾经参加过霍格沃茨的… | ✓ |
| 107 | Harry didn't know whether the best bit was … | 令人难忘的情景太多了：赫… | ✓* |
| 108 | You solved it!" or Justin hurrying over from … | 你解出来了！”；贾斯廷匆… | ✓ |
| 109 | or his and Ron's four hundred points for … | 他和罗恩获得的那四百分，… | ◐ |
| 110 | tell them all that the exams had been … | 学校为了款待大家，决定取… | ◐ |
| 111 | Quite a few of the teachers joined in … | 有几位老师也在叫好。在这… | ◐ |
| 112 | The rest of the final term passed in … | 夏季学期剩下来的那段日子… | ✓ |
| 113 | Draco was no longer strutting around the school … | 德拉科再也不在学校里趾高… | ✓ |
| 114 | Too soon, it was time for the journey … | 一转眼，他们就要乘坐霍格… | ✓ |
| 115 | They made the most of the last few … | 他们玩了“噼啪爆炸”，燃… | ✓ |
| 116 | Harry was getting very good at it. They … | 列车快要到达国王十字车站… | ✓ |
| 117 | "Oh, that," said Ginny, giggling. "Well - Percy's … | “噢，你问那个呀，”金妮… | ✓ |
| 118 | "It's that Ravenclaw prefect, Penelope Clearwater," said Ginny." … | “是拉文克劳的监督生，叫… | ✓ |
| 119 | I walked in on them kissing in an … | 一天，我撞见他们在一间空… | ✓ |
| 120 | "Wouldn't dream of it," said Fred, who was … | “做梦也不会这么想。”弗… | ✓ |
| 121 | The Hogwarts Express slowed and finally stopped. Harry … | 乔治回答，一边偷偷地笑着… | ✓ |
| 122 | "This is called a telephone number," he told … | “这是电话号码。”他对罗… | ✓ |
| 123 | Call me at the Dursleys', okay? I can't … | 整整两个月只跟达力说话，… | ✓ |
| 124 | "When they hear what you did this year?" … | “骄傲？”哈利说道，“难… | ✓ |
| 125 | And together they walked back through the gateway … | 然后，他们一起通过入口处… | ✓ |

## 7. 备注

- **en 待机械更新**：本章按总协调指示未重对，aligned 文件 en 与最新块文件有 1 处差异——blk 67 行首杂 token “*%$4*” 已清除，待总协调统一机械更新；中文对齐本身全部通过。
- 脚注：无。
- 专名说明：本书中文将 Mrs. Norris 译作“洛丽丝夫人”（全书 26 处），与专名表 “诺丽丝夫人” 不符，以中文原文为准，未改。

---

产出文件：`aligned/ch18-aligned.json`、`patches/ch18-zh-patch.json`、本报告。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 2 处，未改 1 项。改后本章中文总字数 8142（修正前 EPUB 字数 8142，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk35 | 暖 → 暧 | "Why so modest, Gilderoy?" Harry gave a start. He had completely forgotten about Lockhart. He turned and saw that Lockha |
| blk53 | 已 → 己 | His own very rare gift, Parseltongue -resourcefulness - determination -- a certain disregard for rules," he added, his m |

### 未改清单
- blk118 “佩内洛克里瓦特（缺人名间隔号'·'）”：译者人名间隔号使用本就不统一（同书'西莫斐尼甘''奥利夫洪贝'亦无'·'），属标点风格，非错字；英文无法确认缺号为误；不改。
