# 《哈利·波特与密室》第 15 章中文对齐报告

**Aragog 阿拉戈克** ｜ 对齐日期 2026-12-08 ｜ 方法：句级 DP（锚点 + 长度先验 + 局部修复，见 hp-ch1 对齐报告方法）

> 本次修正说明（总协调 2026-12-08 13:57）：ch15/ch16 分章边界纠正——第一阶段定界用了错误的锚点句（衣柜场景是第 16 章中段，不是开头），把中文 ch16 开头的三个场景（桃金娘/盥洗室、考试通知、金妮被抓）错划进了第 15 章。正确边界：第 16 章开头是 “All those times we were in that bathroom, and she was just three toilets away,” said Ron bitterly at breakfast next day…（中文第 16 章第 1 段）。已重切：ch15 现 148 块（以 “You don't think - not Moaning Myrtle?” 结尾），ch16 现 184 块。本章按最新 148 块全部重对，中文源不变，总字数仍 9016。

## 1. 对齐结果总览

- 英文块数：148 块
- 英文词数：4699 词
- 中文总字数：9016 字（源文本 zh_characters = 9016）
- DP 总分：941.6；跨块切分句：2 句（本章内句号 [56, 93]）；锚点不匹配块：7 块
- patch 文件：148 条，与 aligned 的 blocks 一一对应：✓

## 2. 核验红线

| 检查项 | 结果 |
|---|---|
| 中文总字数 = zh_characters（9016） | ✓ 9016 |
| 按块拼接与该章中文逐字相等 | ✓ |
| 无空块 | ✓ |
| en 与 blocks 文件逐字一致 | ✓ |
| idx 连续（0–147） | ✓ |
| patch 与 aligned 一一对应 | ✓ |
| 专名锚点抽查 | 7 块未中，逐块见 §3（均已人工核实，见原因） |

协调员独立核验脚本 `work/verify_align.py` 输出：

```
ch15 PASS: blocks=148 zh_chars=9016/9016
```

## 3. 专名锚点抽查（未中块逐个列出）

锚点检查方法：对每个英文块抽取专名/关键词概念（人名、地名、咒语、物品等），检查中文块内是否出现其译名变体。未中块全部人工核对过英文与中文原文，原因如下（✓* = 人工核实内容无误；◐ = 仍不确定，见 §4）。

- **blk 9**（✓*）student（en: student）：student→同学：译者以“同学”译 students（本书通行译法）。
  - EN：Most of their fellow students seemed glad that they were being shepherded …
  - ZH：那些同学似乎很高兴有老师护送他们从一个教室到另一个教室，但哈利觉得非常厌烦。然而，有一个人似乎特别喜欢这种惊恐和疑惧的气…
- **blk 17**（✓*）cauldron（en: cauldron）：cauldron→锅：译者以“锅”译 cauldron（“朝自己的锅里呕吐”）。
  - EN：Snape smirked as he swept off around the dungeon, fortunately not spotting …
  - ZH：斯内普昂首阔步地在地下教室里走来走去，脸上得意地笑着，西莫斐尼甘假装朝自己的锅里呕吐，还好他没有看见。…
- **blk 29**（◐）spider（en: spider）：◐ spider：覆盖点修正的代价。英文含 “Several large spiders were scuttling…”，其中文句因句序约束随 hit/pointed 句一并归入 blk 30（见 §5）；blk 30 现完整正确，blk 29 缺一处“蜘蛛”提及；内容总量无损。
  - EN："No," said Harry, so firmly that Ernie and Hannah stared. A second …
  - ZH：“不。”哈利说，口气非常坚定，厄尼和汉娜都吃惊地瞪着他。紧接着，哈利突然看见了一样东西，…
- **blk 33**（✓*）Sprout（en: sprout）：Sprout→斯内普：译本误译。英文 “Professor Sprout escorted the class…”，中文作“斯内普教授护送同学们去上黑魔法防御术课”。中文原文照录，未改；请上游在 hp-book2-zh.json 中修正（应为“斯普劳特教授”）。
  - EN："Looks like they're heading for the Forbidden Forest . . . ." …
  - ZH：“看样子它们是往禁林方向去的……”罗恩听了这话，显得更不高兴了。下课后，斯内普教授护送同学们去上黑魔法防御术课。…
- **blk 68**（✓*）robe（en: robe）：robe→衣服：译者以“衣服”译 robe。
  - EN：They walked for what seemed like at least half an hour, their …
  - ZH：看样子，他们已经走了至少半个小时，他们的衣服经常被低矮的树枝和刺藤挂住。过了一会儿，他们注意到地面似乎在往下倾斜，尽管树…
- **blk 83**（✓*）forest（en: forest）：forest→地面：英文 “ten feet above the forest floor”，译者作“离地面十英尺高”，略去 forest；内容无误。
  - EN："We've lost the trail," he said. "C'mon, let's go and find them." …
  - ZH：“我们失去踪迹了。”他说，“来，我们去找蜘蛛……”罗恩没有说活，也没有动弹。他眼睛死死盯着哈利身后，离地面十英尺高的地方…
- **blk 142**（✓*）tower（en: tower）：tower→城堡的窗户：英文 “the moon glinting through the tower windows”，译者作“月光透过城堡的窗户”；内容无误。
  - EN：Harry swung his legs up onto his bed and leaned back against …
  - ZH：哈利把腿一摆，上了床，靠在枕头上，看着月光透过城堡的窗户向他闪烁。他想不出他们还有什么办法。…

## 4. 仍不确定的块（逐个列出）

◐ = 块内中英文对应关系不唯一或无英文对应，内容总量无损，但该块的归属需人工留意。

- **blk 29**：◐ spider：覆盖点修正的代价。英文含 “Several large spiders were scuttling…”，其中文句因句序约束随 hit/pointed 句一并归入 blk 30（见 §5）；blk 30 现完整正确，blk 29 缺一处“蜘蛛”提及；内容总量无损。
  - EN："No," said Harry, so firmly that Ernie and Hannah stared. A second …
  - ZH：“不。”哈利说，口气非常坚定，厄尼和汉娜都吃惊地瞪着他。紧接着，哈利突然看见了一样东西，…
- **blk 30**：跨块切分句的边界块（本章切分句号 [56]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：Harry hit Ron over the hand with his pruning shears. "Ouch! What're …
  - ZH：赶忙用整枝的剪刀敲了一下罗恩的手背。“哎哟！你干吗——”哈利指着地上几步以外的地方。几只大蜘蛛匆匆爬过地面。…
- **blk 44**：跨块切分句的边界块（本章切分句号 [93]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN："We weren't there, remember?" Harry muttered. But Lockhart's disgusting cheeriness, his hints …
  - ZH：“我们当时没在场，你忘了？”哈利小声说。可是，洛哈特那令人厌恶的喜悦，他那暗示自己早就认为海格不是好人的表白，以及他说的…
- **blk 45**：跨块切分句的边界块（本章切分句号 [93]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：throw Gadding with Ghouls right in Lockhart's stupid face. Instead he contented …
  - ZH：他恨不得把那本《与食尸鬼同游》的书对准洛哈特愚蠢的脸上扔去。但他只好给罗恩写了一张潦草的纸条：“我们今晚行动。”…

## 5. 长句跨块切分

本章 2 句中文因长度/句序跨越英文块边界，在 ，/： 处切分：

- 句 56（紧接着，哈利突然看见了一样东西，赶忙用整枝的剪刀敲了一下罗恩…）：分布于 blk [29, 30]，在 ，/： 处切为 3 段。
- 句 93（可是，洛哈特那令人厌恶的喜悦，他那暗示自己早就认为海格不是好…）：分布于 blk [44, 45]，在 ，/： 处切为 6 段。

人工覆盖切分点（DP 后修正，见方法说明）：

- blk 29 之后：下一块从句 56 第 2 段起。
- blk 30 之后：下一块从句 61 第 0 段起。

## 6. 逐块对照表

状态：✓ 自动通过（锚点全中）；✓* 人工核实（锚点未中，译者译法/意译/略译，内容无误）；◐ 仍不确定（见 §4）。EN 列取每块开头 8 词，ZH 列取开头 12 字。

| idx | EN 开头 | ZH 开头 | 状态 |
|---|---|---|---|
| 0 | Summer was creeping over the grounds around the … | 夏天悄悄来到城堡周围的场… | ✓ |
| 1 | But with no Hagrid visible from the castle … | 可是，从城堡的窗门看不见… | ✓ |
| 2 | Harry and Ron had tried to visit Hermione, … | 哈利和罗恩曾经想去看望赫… | ✓ |
| 3 | "No, I'm sorry, there's every chance the attacker … | 邓布利多走了，恐惧以前所… | ✓ |
| 4 | There was barely a face to be seen … | 学校里的每一张面孔都显得… | ✓ |
| 5 | Harry constantly repeated Dumbledore's final words to himself … | 哈利不断地对自己重复邓布… | ✓ |
| 6 | But what good were these words? Who exactly … | 可是这些话有什么用呢？当… | ✓ |
| 7 | Hagrid's hint about the spiders was far easier … | 海格关于蜘蛛的暗示倒是很… | ✓ |
| 8 | Harry looked everywhere he went, helped (rather reluctantly) … | 哈利走到哪里找到哪里，罗… | ✓ |
| 9 | Most of their fellow students seemed glad that … | 那些同学似乎很高兴有老师… | ✓* |
| 10 | One person, however, seemed to be thoroughly enjoying … | 德拉科·马尔福神气活现地… | ✓ |
| 11 | Harry didn't realize what he was so pleased … | 最后，在邓布利多和海格走… | ✓ |
| 12 | "I always thought Father might be the one … | “我早就知道父亲会赶走邓… | ✓ |
| 13 | had. Maybe we'll get a decent headmaster now. … | 现在我们大概会有一个像样… | ✓ |
| 14 | Snape swept past Harry, making no comment about … | 斯内普快步从哈利身边走过… | ✓ |
| 15 | "Now, now, Malfoy," said Snape, though he couldn't … | “哎呀，马尔福，”斯内普… | ✓ |
| 16 | I daresay he'll be back with us soon … | “是啊，没错，”马尔福傻… | ✓ |
| 17 | Snape smirked as he swept off around the … | 斯内普昂首阔步地在地下教… | ✓* |
| 18 | "I'm quite surprised the Mudbloods haven't all packed … | “泥巴种们居然还没有收拾… | ✓ |
| 19 | The bell rang at that moment, which was … | 幸好，就在这时铃声响了。… | ✓ |
| 20 | "Let me at him," Ron growled as Harry … | “让我揍他，”哈利和迪安… | ✓ |
| 21 | "Hurry up, I've got to take you all … | “快点儿，我要带你们大家… | ✓ |
| 22 | It was only safe to let go of … | 当斯内普把大家送出了城堡… | ✓ |
| 23 | The Herbology class was very subdued; there were … | 草药课气氛非常压抑，班上… | ✓ |
| 24 | Harry went to tip an armful of withered … | 哈利抱着一些枯枝放在堆肥… | ✓ |
| 25 | I know you'd never attack Hermione Granger, and … | 我知道你决不会攻击赫敏·… | ✓ |
| 26 | He held out a pudgy hand, and Harry … | 现在我们面临着同样的危险… | ✓ |
| 27 | "That Draco Malfoy character," said Ernie, breaking off … | “那个名叫德拉科·马尔福… | ✓ |
| 28 | "That's clever of you," said Ron, who didn't … | “你倒是够机灵的。”罗恩… | ✓ |
| 29 | "No," said Harry, so firmly that Ernie and … | “不。”哈利说，口气非常… | ◐ |
| 30 | Harry hit Ron over the hand with his … | 赶忙用整枝的剪刀敲了一下… | ◐ |
| 31 | "Oh, yeah," said Ron, trying, and failing, to … | “哦，好啊，”罗恩想显出… | ✓ |
| 32 | Harry's eyes narrowed as he focused on the … | 哈利眼看着蜘蛛逃走了。 | ✓ |
| 33 | "Looks like they're heading for the Forbidden Forest … | “看样子它们是往禁林方向… | ✓* |
| 34 | Harry and Ron lagged behind the others so … | 哈利和罗恩落在其他同学后… | ✓ |
| 35 | He's used to going into the forest with … | 它经常跟着海格到林子里去… | ✓ |
| 36 | Er - aren't there - aren't there supposed … | 当他们在洛哈特班上自己惯… | ✓ |
| 37 | Preferring not to answer that question, Harry said, … | 哈利觉得不便回答这个问题… | ✓ |
| 38 | Ron had never been into the Forbidden Forest … | 罗恩以前从未进过禁林。哈… | ✓ |
| 39 | Every other teacher in the place was looking … | 学校里的其他每一位老师都… | ✓ |
| 40 | "Why all these long faces?" People swapped exasperated … | “好了，好了，”他喜洋洋… | ✓ |
| 41 | The culprit has been taken away -" "Says … | 罪犯已经被带走了。”“谁… | ✓ |
| 42 | "Oh, yes he would," said Ron, even more … | “哦，那不一定。”罗恩说… | ✓ |
| 43 | Ron started to say that he didn't think … | 罗恩刚要说他并不这么认为… | ✓ |
| 44 | "We weren't there, remember?" Harry muttered. But Lockhart's … | “我们当时没在场，你忘了… | ◐ |
| 45 | throw Gadding with Ghouls right in Lockhart's stupid … | 他恨不得把那本《与食尸鬼… | ◐ |
| 46 | Ron read the message, swallowed hard, and looked … | 罗恩看了纸条，使劲咽了口… | ✓ |
| 47 | The Gryffindor common room was always very crowded … | 最近这些日子，格兰芬多的… | ✓ |
| 48 | Harry went to get the Invisibility Cloak out … | 吃过晚饭后，哈利从箱子里… | ✓ |
| 49 | Fred and George challenged Harry and Ron to … | 弗雷德和乔治向哈利和罗恩… | ✓ |
| 50 | Harry and Ron kept losing on purpose, trying … | 哈利和罗恩不停地故意输掉… | ✓ |
| 51 | Harry and Ron waited for the distant sounds … | 哈利和罗恩等着远处传来两… | ✓ |
| 52 | It was another difficult journey through the castle, … | 穿过城堡的路也很艰难，要… | ✓ |
| 53 | "'Course," said Ron abruptly as they strode across … | “当然了，”当他们大步穿… | ✓ |
| 54 | I know it looked like they were moving … | 我知道，它们当时似乎是朝… | ✓ |
| 55 | When Harry pushed the door open, Fang went … | 哈利把门推开，牙牙一看见… | ✓ |
| 56 | Harry left the Invisibility Cloak on Hagrid's table. … | 哈利把隐形斗篷放在海格的… | ✓ |
| 57 | Harry took out his wand, murmured, "Lumos!" and … | 哈利拿出魔杖，喃喃地说：… | ✓ |
| 58 | "Good thinking," said Ron. "I'd light mine, too, … | “好主意，”罗恩说，“我… | ✓ |
| 59 | Two solitary spiders were hurrying away from the … | 两只孤独的蜘蛛正匆匆逃离… | ✓ |
| 60 | Let's go." So, with Fang scampering around them, … | 我们走吧。”于是，他们进… | ✓ |
| 61 | They walked behind them for about twenty minutes, … | 走了大约有二十分钟，谁也… | ✓ |
| 62 | Then, when the trees had become thicker than … | 然后，树木越发茂密了，头… | ✓ |
| 63 | Harry paused, trying to see where the spiders … | 哈利停住脚步，想看清楚蜘… | ✓ |
| 64 | He could vividly remember Hagrid advising him not … | 他清晰地回忆起他上次进入… | ✓ |
| 65 | Something wet touched Harry's hand and he jumped … | 什么东西碰到了哈利的手，… | ✓ |
| 66 | "We've come this far," said Ron. So they … | “我们已经走了这么远了。… | ✓ |
| 67 | Harry could feel Fang's hot breath on his … | 哈利可以感觉到牙牙热乎乎… | ✓ |
| 68 | They walked for what seemed like at least … | 看样子，他们已经走了至少… | ✓* |
| 69 | though the trees were as thick as ever. … | 这时，牙牙突然发出一声响… | ✓ |
| 70 | "What?" said Ron loudly, looking around into the … | “什么？”罗恩大声说，朝… | ✓ |
| 71 | "Listen ... sounds like something big ...... They … | “那里有什么东西在动，”… | ✓ |
| 72 | "Oh, no," said Ron. "Oh, no, oh, no, … | “哦，不，”罗恩说，“哦… | ✓ |
| 73 | "It's already heard Fang!" The darkness seemed to … | “听见我？”罗恩用一种很… | ✓ |
| 74 | "What d'you think it's doing?" said Harry. "Probably … | “你认为它在做什么？”哈… | ✓ |
| 75 | "D'you think it's gone?" Harry whispered. "Dunno -" … | “你认为它走了吗？”哈利… | ✓ |
| 76 | Fang yelped and tried to run, but got … | 牙牙咆哮着想逃走，却被一… | ✓ |
| 77 | "What?" "Come on!" Harry blundered after Ron toward … | “来吧！”哈利跟在罗恩后… | ✓ |
| 78 | Mr. Weasley's car was standing, empty, in the … | 韦斯莱先生的汽车停在一圈… | ✓ |
| 79 | "It's been here all the time!" said Ron … | “原来它一直在这里！”罗… | ✓ |
| 80 | The sides of the car were scratched and … | 汽车的两翼被刮破了，上面… | ✓ |
| 81 | His breathing slowing down again, Harry stuffed his … | 哈利的呼吸又慢慢平静下来… | ✓ |
| 82 | "I wondered where it had gone!" Harry squinted … | “我一直不知道它到哪儿去… | ✓ |
| 83 | "We've lost the trail," he said. "C'mon, let's … | “我们失去踪迹了。”他说… | ✓* |
| 84 | His face was livid with terror. Harry didn't … | 他的脸色铁青，活生生地写… | ✓ |
| 85 | Struggling, terrified, he heard more clicking, and saw … | 他挣扎着，极度惊恐，这时… | ✓ |
| 86 | Head hanging, Harry saw that what had hold … | 哈利的脑袋倒悬着，看见那… | ✓ |
| 87 | Behind him, he could hear another of the … | 在他的身后，他可以听见还… | ✓ |
| 88 | Harry could hear Fang fighting to free himself … | 哈利听见牙牙呜呜地叫着，… | ✓ |
| 89 | He never knew how long he was in … | 他不知道他在那只怪物的利… | ✓ |
| 90 | Craning his neck sideways, he realized that they … | 他把脖子扭过去，发现他们… | ✓ |
| 91 | Spiders. Not tiny spiders like those surging over … | 蜘蛛——不像那些在下面的… | ✓ |
| 92 | The massive specimen that was carrying Harry made … | 那个抱着哈利的巨型蜘蛛沿… | ✓ |
| 93 | Harry fell to the ground on all fours … | 蜘蛛松开爪子，哈利扑倒在… | ✓ |
| 94 | Ron looked exactly like Harry felt. His mouth … | 罗恩看上去的感觉与哈利一… | ✓ |
| 95 | It had been hard to tell, because he … | 不容易听出来，因为它每说… | ✓ |
| 96 | There was gray in the black ofhis body … | 它的身体和腿黑中带灰，那… | ✓ |
| 97 | "What is it?" he said, clicking his pincers … | “人。”刚才抓住哈利的那… | ✓ |
| 98 | "Strangers," clicked the spider who had brought Ron. … | “是陌生人。”把罗恩带来… | ✓ |
| 99 | His heart seemed to have left his chest … | 他的心似乎要离开胸腔，从… | ✓ |
| 100 | Aragog paused. "Hagrid has never sent men into … | 阿拉戈克迟疑了。“海格以… | ✓ |
| 101 | "In trouble?" said the aged spider, and Harry … | “麻烦？”那只年迈的蜘蛛… | ✓ |
| 102 | Harry thought of getting to his feet but … | 哈利本来想站起来，但后来… | ✓ |
| 103 | "They think,, up at the school, that Hagrid's … | “在学校里，他们认为海格… | ✓ |
| 104 | "But that was years ago," said Aragog fretfully. … | “但那是很多年以前的事了… | ✓ |
| 105 | They thought that Hagrid had opened the Chamber … | 他们以为是海格打开了密室… | ✓ |
| 106 | "I!" said Aragog, clicking angrily. "I was not … | “我！”阿拉戈克说，大螯… | ✓ |
| 107 | Hagrid was only a boy, but he cared … | 当时海格还只是一个小孩子… | ✓ |
| 108 | is my good friend, and a good man. … | 海格是我的好朋友，他是一… | ✓ |
| 109 | He even found mea wife, Mo sag, and … | 他甚至还给我找了个妻子—… | ✓ |
| 110 | "So you never - never attacked anyone?" "Never," … | “那么你从来没有——从来… | ✓ |
| 111 | The body of the girl who was killed … | 那个被害姑娘的尸体是在一… | ✓ |
| 112 | "But then ... Do you know what did … | “可是当时……你知道是什… | ✓ |
| 113 | His words were drowned by a loud outbreak … | 他的声音淹没在猛然爆发的… | ✓ |
| 114 | "The thing that lives in the castle," said … | “那个住在城堡里的家伙，… | ✓ |
| 115 | "What is it?" said Harry urgently. More loud … | “它是什么？”哈利迫切地… | ✓ |
| 116 | "We do not name it! I never even … | 我甚至没有把那个可怕生物… | ✓ |
| 117 | pressing closer on all sides. Aragog seemed to … | 阿拉戈克似乎不想说话了，… | ✓ |
| 118 | "We'll just go, then," Harry called desperately to … | “那我们走了。”哈利不顾… | ✓ |
| 119 | "But - but -" "My sons and daughters … | “可是——可是——”“我… | ✓ |
| 120 | Good-bye, friend of Hagrid." Harry spun around. Feet … | 哈利转过身，在几步之外，… | ✓ |
| 121 | Even as he reached for his wand, Harry … | 哈利虽然在掏他的魔杖，但… | ✓ |
| 122 | Mr. Weasley's car was thundering down the slope, … | 韦斯莱先生的汽车轰隆隆地… | ✓ |
| 123 | The car screeched toa halt in front of … | 随着一阵刺耳的声音，汽车… | ✓ |
| 124 | Harry yelled, diving into the front seat; Ron … | “带上牙牙！”哈利喊道，… | ✓ |
| 125 | They sped up the slope, out of the … | 他们飞快地驰上斜坡，离开… | ✓ |
| 126 | Harry looked sideways at Ron. His mouth was … | 哈利扭头看了看罗恩，只见… | ✓ |
| 127 | Ron stared straight ahead, unable to speak. They … | 罗恩直瞪瞪地看着前方，说… | ✓ |
| 128 | After ten noisy, rocky minutes, the trees thinned, … | 经过十分钟吵闹而颠簸的疾… | ✓ |
| 129 | They had reached the edge of the forest. … | 他们已经来到了树林边缘。… | ✓ |
| 130 | Harry got out too, and after a minute … | 哈利也下了车，过了大约一… | ✓ |
| 131 | Harry went back into Hagrid's cabin to get … | 哈利回海格的小屋去拿隐形… | ✓ |
| 132 | "Follow the spiders," said Ron weakly, wiping his … | “跟着蜘蛛，”罗恩虚弱地… | ✓ |
| 133 | "I bet he thought Aragog wouldn't hurt friends … | “我敢说他以为阿拉戈克不… | ✓ |
| 134 | "He always thinks monsters aren't as bad as … | 罗恩说，重重地敲打着小屋… | ✓ |
| 135 | "What was the point of sending us in … | “把我们打发到那里面去有… | ✓ |
| 136 | "He was innocent." Ron gave a loud snort. … | “他是无辜的。”罗恩很响… | ✓ |
| 137 | They walked carefully back across the entrance hall … | 他们小心地走过门厅，走上… | ✓ |
| 138 | At last they reached the safety of the … | 终于，他们平安回到了格兰… | ✓ |
| 139 | Ron fell onto his bed without bothering to … | 罗恩连衣服都懒得脱，就一… | ✓ |
| 140 | The creature that was lurking somewhere in the … | 他想，那个潜伏在城堡什么… | ✓ |
| 141 | But he and Ron were no closer to … | 但是那活物是什么，又是怎… | ✓ |
| 142 | Harry swung his legs up onto his bed … | 哈利把腿一摆，上了床，靠… | ✓* |
| 143 | He couldn't see what else they could do. … | 他们处处碰壁，陷入了僵局… | ✓ |
| 144 | There was nobody else to ask. Harry lay … | 哈利躺下了，脑子里仍然想… | ✓ |
| 145 | "Ron," he hissed through the dark, "Ron -" … | “罗恩，”他在黑暗中小声… | ✓ |
| 146 | "What if she never left the bathroom? What … | 如果她还在那儿呢？”罗恩… | ✓ |
| 147 | "You don't think - not Moaning Myrtle?" | “难道你认为是——是哭泣… | ✓ |

## 7. 备注

- **分章边界纠正史**：第一阶段定界用了错误的锚点句（衣柜场景是第 16 章中段，不是开头），把中文 ch16 开头的三个场景错划进 ch15，导致按章核验必然失败，当时只能 ch15+ch16 合并对齐（ch15 文件含 5221 字中文 ch16 内容）；本次总协调按中文第 16 章第 1 段重切，ch15 现 148 块、ch16 现 184 块，两章按章核验全部通过，合并对齐方案作废。
- ch15 脚注：无。ch16 脚注：无。
- ch15 blk 33 译本误译（Sprout→斯内普），见 §3；请上游修正 hp-book2-zh.json。
- ch15 blk 29/30 覆盖点修正（见 §5）：蜘蛛句归属按句序约束调整，blk 29 记 ◐，内容总量无损。

---

产出文件：`aligned/ch15-aligned.json`、`patches/ch15-zh-patch.json`、本报告。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 7 处，未改 1 项。改后本章中文总字数 9017（修正前 EPUB 字数 9016，变化 +1）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk1 | 门 → 户 | But with no Hagrid visible from the castle windows, striding the grounds with Fang at his heels. |
| blk2 | 坡 → 被 | Harry and Ron had tried to visit Hermione, but visitors were now barred from the hospital wing. |
| blk33 | 内普 → 普劳特 | At the end of the lesson Professor Sprout escorted the class to their Defense Against the Dark Arts lesson. |
| blk83 | 活 → 话 | "We've lost the trail," he said. "C'mon, let's go and find them." Ron didn't speak. He didn't move. |
| blk86 | 螫 → 螯 | what had hold of him was marching on six immensely long, hairy legs, the front two clutching him tightly below a pair of |
| blk118 | 馒 → 慢 | "Go?" said Aragog slowly. "I think not ..." |
| blk123 | 和 → 利 | The car screeched to a halt in front of Harry and Ron and the doors flew open. |

### 未改清单
- blk17 “西莫斐尼甘（缺人名间点“·”）”：同上：全书“西莫斐尼甘”7处、“西莫·斐尼甘”0处，无点是本书通行写法，无法判定为错字，不改。
