# 《哈利·波特与密室》第 17 章中文对齐报告

**The Heir of Slytherin 斯莱特林的继承人** ｜ 对齐日期 2026-12-08 ｜ 方法：句级 DP（锚点 + 长度先验 + 局部修复，见 hp-ch1 对齐报告方法）

## 本次修正说明

本章旧对齐（176 块）是按 fix #3 之前的旧块文件做的，中文内容本身无误（总字数 11605，逐字拼接正确），但 fix #3 的英文清洗改变了贪心切块的分组，本次按最新块文件（177 块）重新对齐，只改块边界归属，中文一字未动。

经逐块比对核实，实际映射关系如下（与任务简报有一处出入，见注）：

- **blk 0–5：同位复用。**新旧英文逐字相同，仅 blk 5 有两处文字修正（"Itwas ancient and monkey ish" → "It was ancient and monkeyish"），分组不变，中文直接复用旧 blk 0–5。
- **blk 6–12：重分组区（唯一真正重分处）。**fix #3 使第 5 块变长 2 个字符，贪心切块器从第 6 块起重新分组：新 7 块（blk 6–12）对应旧 6 块（blk 6–11）的英文内容，中文句 12–37（26 句，51 片）按内容重新分配。本区用原 DP 方法（Aligner，锚点 + 长度先验 + repair）重对，另有 1 处人工覆盖（见 §5）。
- **blk 13–176：整体 +1 平移复用。**新 blk N 的英文 = 旧 blk N−1 的英文（13–176 全部逐一核对：其中 13 处仅为单空格拆词修正，如 "ofher"→"of her"、"infront"→"in front"，内容与分组均不变），中文直接取旧 blk N−1。

> 注：简报称"new[162] 是多出来的一块"，经核实不确切——new[162] 的英文与 old[161] 仅差一个插入空格（"toRon"→"to Ron" 一类拆词修正的同类），并非新增；多出的一块实际出现在 blk 6–12 重分组区（7 块对 6 块）。+1 平移自 blk 13 起即已开始（new[13] = old[12]），并一直延续到章末（new[163] = old[162]，new[176] = old[175]），总数 177 = 176 + 1 吻合。

## 1. 对齐结果总览

- 英文块数：177 块
- 英文词数：5541 词（旧版 5530 词，+11 词均为拆词修正所致，如 "Itwas"→"It was" 计为两词）
- 中文总字数：11605 字（源文本 zh_characters = 11605）
- 中段 DP 总分：19.1（仅 blk 6–12 七块，句 12–37）；跨块切分句：2 句（本章内句号 [292, 420]）；锚点不匹配块：8 块
- patch 文件：177 条，与 aligned 的 blocks 一一对应：✓

## 2. 核验红线

| 检查项 | 结果 |
|---|---|
| 中文总字数 = zh_characters（11605） | ✓ 11605 |
| 按块拼接与该章中文逐字相等 | ✓ |
| 无空块 | ✓ |
| en 与 blocks 文件逐字一致 | ✓ |
| idx 连续（0–176） | ✓ |
| patch 与 aligned 一一对应 | ✓ |
| 专名锚点抽查 | 8 块未中，逐块见 §3（均已人工核实，见原因） |

自查脚本 `work/verify_ch17.py` 输出：

```
ch17 PASS: blocks=177 zh_chars=11605/11605
ALL PASS
```

总协调独立核验脚本 `work/verify_align.py 17` 输出相同：`ch17 PASS: blocks=177 zh_chars=11605/11605`。

## 3. 专名锚点抽查（未中块逐个列出）

锚点检查方法：对每个英文块抽取专名/关键词概念（人名、地名、咒语、物品等），检查中文块内是否出现其译名变体。未中块全部人工核对过英文与中文原文，原因如下（✓* = 人工核实内容无误；◐ = 仍不确定，见 §4）。重分组区 blk 6–12 锚点全部通过。

- **blk 0**（✓*）chamber（en: chamber）：chamber→房间：英文 "a very long, dimly lit chamber"，译者作"房间"（非特指"密室"）；内容无误。
  - EN：He was standing at the end of a very long, dimly lit …
  - ZH：他也站在一间长长的、光线昏暗的房间的一侧。许多刻着盘绕纠缠的…
- **blk 4**（✓*）chamber（en: chamber）：chamber→房间：同上。
  - EN：More than once, with a jolt of the stomach, he thought he …
  - ZH：不止一次，他仿佛看见了什么动静，紧张得肚子都痉挛起来。当他走…
- **blk 5**（✓*）chamber（en: chamber）：chamber→房间：同上（"房间光滑的地板"）。
  - EN：Harry had to crane his neck to look up into the giant …
  - ZH：哈利必须高高地仰起脖子，才能看见上面那副巨大的面孔——那是一…
- **blk 98**（✓*）match（en: match）：match（动词）→比试：英文 "Let's match the powers…"，译者作"让我们比试比试力量吧"；内容无误。
  - EN："Now, Harry, I'm going to teach you a little lesson. Let's match …
  - ZH：“行了，哈利，我准备给你一点点儿教训。让我们比试比试力量吧，…
- **blk 103**（◐）chamber（en: chamber）：chamber→（省译）：英文 "…hit the stone floor of the Chamber"，译者作"摔落在石头地面上"，略去 of the Chamber；内容无误。
  - EN：Harry wanted to shout, "Don't leave me!" but what chance did a …
  - ZH：哈利真想大喊：“别离开我！”但是一只凤凰怎么可能敌得过蛇王呢…
- **blk 106**（✓*）Voldemort（en: voldemort）：Voldemort→里德尔：对话中译者以"里德尔"指代伏地魔（本书译法，里德尔即伏地魔本名）；内容无误。
  - EN：Eyes still tightly shut, Harry began to run blindly sideways, his hands …
  - ZH：哈利一边仍然紧闭着双眼，一边开始盲目地向旁边逃窜，双手伸在前…
- **blk 108**（✓*）sink（en: sink）：sink（动词）→扎进：英文 "waiting for the fangs to sink into me"，译者作"等着毒牙扎进自己的身体"；内容无误。
  - EN：There was a loud, explosive spitting sound right above him, and then …
  - ZH：突然，他头顶上方传来一声爆炸般的裂响，什么东西狠狠地击中哈利…
- **blk 133**（✓*）Mudblood（en: mudblood）：Mudblood→麻瓜母亲：译者软化处理（"跟你亲爱的麻瓜母亲会面"）；内容无误，原文照录。
  - EN：You'll be back with your dear Mudblood mother soon, Harry... She bought …
  - ZH：哈利，你很快就要跟你亲爱的麻瓜母亲会面了……她以自己的生命为…

**重分组区人工覆盖（blk 7 / blk 8，✓*）：**DP 原将句 20"那么，她一定是……"分给 blk 7，人工移至 blk 8——其英文 "But then she must be" 是新 blk 8 的开头 clause（新 blk 7 的英文止于 "…so she wasn't Petrified."），按内容归属应属 blk 8。移动后 blk 7 = 句 15–19，blk 8 = 句 20–23，中英文逐句对应（见 §5）。

## 4. 仍不确定的块（逐个列出）

◐ = 块内中英文对应关系不唯一或无英文对应，内容总量无损，但该块的归属需人工留意。

- **blk 103**：跨块切分句的边界块（本章切分句号 [292]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。 另：锚点未中，chamber→（省译）：英文 "…hit the stone floor of the Chamber"，译者作"摔落在石头地面上"，略去 of the Chamber；内容无误。
  - EN：Harry wanted to shout, "Don't leave me!" but what chance did a …
  - ZH：哈利真想大喊：“别离开我！”但是一只凤凰怎么可能敌得过蛇王呢…
- **blk 104**：跨块切分句的边界块（本章切分句号 [292]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：Harry felt it shudder - he knew what was happening, he could …
  - ZH：哈利感到密室被震得颤抖起来。他知道是怎么回事，他可以感觉到，…
- **blk 149**：跨块切分句的边界块（本章切分句号 [420]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：Look! Him and the basilisk. C'mon, Ginny, let's get out of here …
  - ZH：他和蛇怪都完蛋了。走吧，金妮，我们赶紧离开这里——”“我会被…
- **blk 150**：跨块切分句的边界块（本章切分句号 [420]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN："I've looked forward to coming to Hogwarts ever since B-Bill came and …
  - ZH：“自从比——比尔来了以后，我就一直盼着到霍格沃茨来念书，现在…

## 5. 长句跨块切分

本章 2 句中文因长度/句序跨越英文块边界，在 ，/： 处切分（与旧版相同，块号整体 +1）：

- 句 292（一个庞然大物猛地摔落在石头地面上，哈利感到密室被震得颤抖起来…）：分布于 blk [103, 104]，在 ，/： 处切为 2 段。
- 句 420（当哈利搀扶着她晃晃悠悠地站起来时，金妮哭泣着说，"自从比——…）：分布于 blk [149, 150]，在 ，/： 处切为 6 段。

人工覆盖切分点（DP 后修正，见方法说明）：

- blk 7 之后：句 20"那么，她一定是……"（"But then she must be" 的译文）从 DP 的 blk 7 移至 blk 8——其英文位于新 blk 8 开头。
- blk 103 之后：下一块从句 292 第 1 段起。
- blk 149 之后：下一块从句 420 第 2 段起。

## 6. 逐块对照表

状态：✓ 自动通过（锚点全中）；✓* 人工核实（锚点未中，译者译法/意译/略译，内容无误；blk 7、8 为人工覆盖切分点）；◐ 仍不确定（见 §4）。EN 列取每块开头 8 词，ZH 列取开头 12 字。

| idx | EN 开头 | ZH 开头 | 状态 |
|---|---|---|---|
| 0 | He was standing at the end of a … | 他也站在一间长长的、光线… | ✓* |
| 1 | His heart beating very fast, Harry stood listening … | 哈利的心怦怦狂跳着，他站… | ✓ |
| 2 | And where was Ginny? He pulled out his … | 他拔出自己的魔杖，在巨蛇… | ✓ |
| 3 | He kept his eyes narrowed, ready to clamp … | 他一直眯着眼睛，准备一有… | ✓ |
| 4 | More than once, with a jolt of the … | 不止一次，他仿佛看见了什… | ✓* |
| 5 | Harry had to crane his neck to look … | 哈利必须高高地仰起脖子，… | ✓* |
| 6 | And between the feet, facedown, lay a small, … | 在那两只脚之间，脸朝下躺… | ✓ |
| 7 | Ginny - don't be dead - please don't … | “金妮！你不要死！求求你… | ✓* |
| 8 | But then she must be "Ginny, please wake … | 那么，她一定是……“金妮… | ✓* |
| 9 | "She won't wake," said a soft voice. Harry … | “她不会醒了。”一个声音… | ✓ |
| 10 | He was strangely blurred around the edges, as … | 那男孩的轮廓模糊不清，十… | ✓ |
| 11 | "Tom - Tom Riddle?" Riddle nodded, not taking … | “汤姆——汤姆·里德尔？… | ✓ |
| 12 | "She's still alive," said Riddle. "But only just." … | “她还活着，”里德尔说，… | ✓ |
| 13 | "Are you a ghost?" Harry said uncertainly. "A … | “你是鬼魂吗？”哈利不敢… | ✓ |
| 14 | Lying open there was the little black diary … | 那里躺着哈利在哭泣的桃金… | ✓ |
| 15 | "You've got to help me, Tom," Harry said, … | “你必须帮助我，汤姆。”… | ✓ |
| 16 | Please, help me -1) Riddle didn't move. Harry, … | 里德尔没有动弹。哈利满头… | ✓ |
| 17 | But his wand had gone. "Did you see … | 可是魔杖不见了。“你有没… | ✓ |
| 18 | "Thanks," said Harry, stretching out his hand for … | “谢谢。”哈利说，伸手去… | ✓ |
| 19 | "Listen," said Harry urgently, his knees sagging with … | “你听我说，”哈利焦急地… | ✓ |
| 20 | Harry lowered Ginny back onto the floor, unable … | 哈利把金妮重新放回到地板… | ✓ |
| 21 | Riddle's smile broadened. "You won't be needing it," … | “你不会需要它了。”他说… | ✓ |
| 22 | "For the chance to see you. To speak … | “哎呀，”哈利渐渐失去了… | ✓ |
| 23 | We can talk later -" "We're going to … | “必须现在就谈。”里德尔… | ✓ |
| 24 | "How did Ginny get like this?" he asked … | “金妮怎么会变成这样的？… | ✓ |
| 25 | "What are you talking about?" said Harry. "The … | “你在说些什么呀？”哈利… | ✓ |
| 26 | Little Ginny's been writing in it for months … | 好几个月来，小金妮一直在… | ✓ |
| 27 | All the time he spoke, Riddle's eyes never … | 里德尔说话的时候，目光始… | ✓ |
| 28 | "But I was patient. I wrote back. I … | 金妮简直爱上我了。哦，汤… | ✓ |
| 29 | confide in .... It's like having a friend … | 就像是拥有一个可以放在口… | ✓ |
| 30 | "If I say it myself, Harry, I've always … | “不是我自己吹嘘，哈利，… | ✓ |
| 31 | I grew stronger and stronger on a diet … | 我吞食着她最隐秘的恐惧，… | ✓ |
| 32 | Powerful enough to start feeding Miss Weasley a … | 强大得足以向韦斯莱小姐透… | ✓ |
| 33 | "What d'you mean?" said Harry, whose mouth had … | “你说什么？”哈利问，觉… | ✓ |
| 34 | She strangled the school roosters and daubed threatening … | 是她掐死了学校里的公鸡，… | ✓ |
| 35 | "No," Harry whispered. "Yes," said Riddle, calmly. "Of … | “不可能。”哈利喃喃地说… | ✓ |
| 36 | Dear Tom," he recited, watching Harry's horrified face, … | 亲爱的汤姆，”他注视着哈… | ✓ |
| 37 | Dear Tom, l can't remember what did on … | 亲爱的汤姆，我不记得万圣… | ✓ |
| 38 | I think he suspects me... There was another … | 我觉得他可能怀疑我了……… | ✓ |
| 39 | Harry's fists were clenched, the nails digging deep … | 我觉得我就是那个袭击所有… | ✓ |
| 40 | "But she finally became suspicious and tried to … | 里德尔说，“她终于起了疑… | ✓ |
| 41 | Of all the people who could have picked … | 没想到在这么多人里面，居… | ✓ |
| 42 | Anger was coursing through him, and it was … | “噢，是这样的，哈利，金… | ✓ |
| 43 | "Your whole fascinating history. " His eyes roved … | 他的目光掠过哈利前额上那… | ✓ |
| 44 | So I decided to show you my famous … | 所以我决定让你亲眼目睹我… | ✓ |
| 45 | "And you framed him, didn't you? I thought … | “海格是我的朋友，”哈利… | ✓ |
| 46 | Well, you can imagine how it looked to … | 你可以想象一下，摆在阿曼… | ✓ |
| 47 | On the one hand, Tom Riddle, poor but … | 一面是我，汤姆·里德尔，… | ✓ |
| 48 | admit, even I was surprised how well the … | 不过我得承认，就连我自己… | ✓ |
| 49 | It had taken me five whole years to … | 我花了整整五年时间，才想… | ✓ |
| 50 | "Only the Transfiguration teacher, Dumbledore, seemed to think … | “似乎只有变形课老师邓布… | ✓ |
| 51 | Yes, I think Dumbledore might have guessed .... … | 是的，我认为邓布利多大概… | ✓ |
| 52 | "I bet Dumbledore saw right through you," said … | “我敢说邓布利多早把你看… | ✓ |
| 53 | "I knew it wouldn't be safe to open … | 但是我不想把这么多年寻找… | ✓ |
| 54 | I decided to leave behind a diary, preserving … | 我决定留下一本日记，在那… | ✓ |
| 55 | "Well, you haven't finished it," said Harry triumphantly. … | “可是，你并没有完成，”… | ✓ |
| 56 | "Haven't I already told you," said Riddle quietly, … | “我刚才不是对你说过了吗… | ✓ |
| 57 | Harry stared at him. "Imagine how angry I … | 哈利惊愕地瞪着他。“当我… | ✓ |
| 58 | "What if you found out how to work … | 万一你发现了日记的使用方… | ✓ |
| 59 | So the foolish little brat waited until your … | 所以，这个蠢头蠢脑的小家… | ✓ |
| 60 | From everything Ginny had told me about you, … | 从金妮向我透露的你的情况… | ✓ |
| 61 | And Ginny had told me the whole school … | 金妮曾经告诉过我，大家纷… | ✓ |
| 62 | She struggled and cried and became very boring. … | 她拼命挣扎，大哭大闹，真… | ✓ |
| 63 | I have been waiting for you to appear … | 自从我和金妮到了这里以后… | ✓ |
| 64 | "Like what?" Harry spat, fists still clenched. "Well," … | “什么问题？”哈利厉声问… | ✓ |
| 65 | How did you escape with nothing but a … | 你怎么能够安然无恙地逃脱… | ✓ |
| 66 | "Why do you care how I escaped?" said … | “你为什么关心我是怎么逃… | ✓ |
| 67 | He pulled Harry's wand from his pocket and … | 他从口袋里抽出哈和的魔杖… | ✓ |
| 68 | Then he waved the wand once, and the … | 然后他把魔杖挥了一下，那… | ✓ |
| 69 | You think I was going to use my … | 难道你认为，我要一辈子使… | ✓ |
| 70 | I, keep the name of a foul, common … | 难道我还会保留那个令人恶… | ✓ |
| 71 | Harry's brain seemed to have jammed. He stared … | 他木木地望着里德尔，就是… | ✓ |
| 72 | At last he forced himself to -, peak. … | 最后，哈利终于强迫自己开… | ✓ |
| 73 | "Not the greatest sorcerer in the world," said … | “你不是世界上最伟大的魔… | ✓ |
| 74 | Everyone says so. Even when you were strong, … | 每个人都这么说。即使在你… | ✓ |
| 75 | The smile had gone from Riddle's face, to … | 里德尔脸上的笑容消失了，… | ✓ |
| 76 | "He's not as gone as you might think!" … | “你想得倒美，他并没有走… | ✓ |
| 77 | Riddle opened his mouth, but froze. Music was … | 里德尔张开嘴巴，刚要说话… | ✓ |
| 78 | It was eerie, spine-tingling, unearthly; it lifted the … | 音乐声越来越响了。这声音… | ✓ |
| 79 | Then, as the music reached such a pitch … | 音乐声越来越高，最后哈利… | ✓ |
| 80 | A crimson bird the size of a swan … | 一只深红色的鸟突然从天而… | ✓ |
| 81 | A second later, the bird was flying straight … | 一秒钟后，那只大鸟径直朝… | ✓ |
| 82 | As it folded its great wings, Harry looked … | 当它收拢两扇巨大的翅膀时… | ✓ |
| 83 | "That's a phoenix said Riddle, staring shrewdly back … | “是一只凤凰……”里德尔… | ✓ |
| 84 | "And that -" said Riddle, now eyeing the … | “那玩艺儿——”里德尔又… | ✓ |
| 85 | Riddle began to laugh again. He laughed so … | 里德尔又狂笑起来。他笑得… | ✓ |
| 86 | "This is what Dumbledore sends his defender! A … | “那就是邓布利多送给他的… | ✓ |
| 87 | Harry didn't answer. He might not see what … | 你觉得安全了吗？”哈利没… | ✓ |
| 88 | "To business, Harry," said Riddle, still smiling broadly. … | “言归正传，哈利，”里德… | ✓ |
| 89 | How did you survive? Tell me everything. The … | 你是怎么死里逃生的？把一… | ✓ |
| 90 | Riddle had the wand. He, Harry, had Fawkes … | 里德尔拿着魔杖。他，哈利… | ✓ |
| 91 | If it had to be a fight between … | “你对我下手的时候为什么… | ✓ |
| 92 | "I don't know myself But I know why … | 正是那普普通通的麻瓜出身… | ✓ |
| 93 | "She stopped you killing me. And I've seen … | 你只剩下了一堆破烂，只能… | ✓ |
| 94 | You're in hiding. You're ugly, you're foul -" … | 里德尔的脸扭曲了，然后他… | ✓ |
| 95 | Yes, that's a powerful counter charm. Ican see … | 我现在明白了——说到底，… | ✓ |
| 96 | Even you must have noticed. Both half-bloods, orphans, … | 你自己肯定也注意到了。我… | ✓ |
| 97 | That's all I wanted to know." Harry stood, … | 我想了解的就是这些。”哈… | ✓ |
| 98 | "Now, Harry, I'm going to teach you a … | “行了，哈利，我准备给你… | ✓* |
| 99 | He cast an amused eye over Fawkes and … | 他朝福克斯和分院帽扫了一… | ✓ |
| 100 | Riddle opened his mouth wide and hissed - … | 里德尔张开嘴巴，发出嘶嘶… | ✓ |
| 101 | Slytherin's gigantic stone face was moving. Horror struck, … | 斯莱特林那张巨大的石雕面… | ✓ |
| 102 | And something was stirring inside the statue's mouth. … | 什么东西在雕像的嘴里活动… | ✓ |
| 103 | Harry wanted to shout, "Don't leave me!" but … | 哈利真想大喊：“别离开我… | ◐ |
| 104 | Harry felt it shudder - he knew what … | 哈利感到密室被震得颤抖起… | ◐ |
| 105 | Then he heard Riddle's hissing voice: "Kill him. … | 然后，他听见了里德尔那嘶… | ✓ |
| 106 | Eyes still tightly shut, Harry began to run … | 哈利一边仍然紧闭着双眼，… | ✓* |
| 107 | Harry tripped. He fell hard onto the stone … | 哈利绊倒了，重重地摔在石… | ✓ |
| 108 | There was a loud, explosive spitting sound right … | 突然，他头顶上方传来一声… | ✓* |
| 109 | He couldn't help it - he opened his … | 他再也忍不住了，把眼睛睁… | ✓ |
| 110 | As Harry trembled, ready to close his eyes … | 正当哈利颤抖着，做好准备… | ✓ |
| 111 | Fawkes dived. His long golden beak sank out … | 福克斯猛地俯冲下来，它长… | ✓ |
| 112 | its eyes, both its great, bulbous yellow eyes, … | 哈利正面看见了它的脸，看… | ✓ |
| 113 | "NO!" Harry heard Riddle screaming. "LEAVE THE BIRD! … | “不要！”哈利听见里德尔… | ✓ |
| 114 | The blinded serpent swayed, confused, still deadly. Fawkes … | 福克斯围着它的脑袋飞舞，… | ✓ |
| 115 | "Help me, help me," Harry muttered wildly, "someone … | “救救我，救救我，”哈利… | ✓ |
| 116 | The basilisk had swept the Sorting Hat into … | 哈利赶紧一低头，一个柔软… | ✓ |
| 117 | Help me - help me - Harry thought, … | “救救我——救救我——”… | ✓ |
| 118 | Something very hard and heavy thudded onto the … | 啷！一个很硬很重的东西落… | ✓ |
| 119 | A gleaming silver sword had appeared inside the … | 一把闪闪发亮的银剑出现在… | ✓ |
| 120 | SNIFF -- SMELL HIM." Harry was on his … | 哈利已经站起来，做好准备… | ✓ |
| 121 | He could see the vast, bloody eye sockets, … | 哈利可以看见它那两个巨大… | ✓ |
| 122 | It lunged blindly -- Harry dodged and it … | 它盲目地冲了过来。哈利慌… | ✓ |
| 123 | The basilisk lunged again, and this time its … | 蛇怪又一次扑了过来。这次… | ✓ |
| 124 | But as warm blood drenched Harry's arms, he … | 然而，就在热乎乎的蛇血淋… | ✓ |
| 125 | Harry slid down the wall. He gripped the … | 哈利顺着墙壁滑到地上。他… | ✓ |
| 126 | White-hot pain was spreading slowly and steadily from … | 剧烈的疼痛正缓慢而持续地… | ✓ |
| 127 | The Chamber was dissolving in a whirl of … | 密室逐渐消融在一团飞速旋… | ✓ |
| 128 | "Fawkes," said Harry thickly. "You were fantastic, Fawkes … | “福克斯，”哈利含混不清… | ✓ |
| 129 | He could hear echoing footsteps and then a … | 他听见了伴随着回音的脚步… | ✓ |
| 130 | Even Dumbledore's bird knows it. Do you see … | 就连邓布利多的鸟也知道这… | ✓ |
| 131 | "I'm going to sit here and watch you … | “我要坐在这里，亲眼看着… | ✓ |
| 132 | "So ends the famous Harry Potter," said Riddle's … | “大名鼎鼎的哈利·波特就… | ✓ |
| 133 | You'll be back with your dear Mudblood mother … | 哈利，你很快就要跟你亲爱… | ✓* |
| 134 | If this is dying, thought Harry, it's not … | 哈利心想，如果他正在死去… | ✓ |
| 135 | Harry gave his head a little shake and … | 哈利轻轻摇了摇头，他看见… | ✓ |
| 136 | "Get away, bird," said Riddle's voice suddenly. "Get … | “滚开，你这只破鸟，”里… | ✓ |
| 137 | Fawkes; there was a bang like a gun, … | 嘭的一声巨响，像打枪一样… | ✓ |
| 138 | "Ofcourse ... healing powers ... I forgot. . … | 有疗伤的作用……我忘记了… | ✓ |
| 139 | He raised the wand Then, in a rush … | 他举起魔杖。就在这时，福… | ✓ |
| 140 | For a split second, both Harry and Riddle, … | 在那生死关头的一刹那，哈… | ✓ |
| 141 | There was a long, dreadful, piercing scream. Ink … | 随着一声可怕的、持久的、… | ✓ |
| 142 | He had gone. Harry's wand fell to the … | 他消失了。啪嗒一声，哈利… | ✓ |
| 143 | The basilisk venom had burned a sizzling hole … | 蛇怪的毒液把日记本灼穿了… | ✓ |
| 144 | Slowly, he gathered together his wand and the … | 慢慢地，他拾起他的魔杖和… | ✓ |
| 145 | Then came a faint moan from the end … | 这时，一声轻轻的呻吟从密… | ✓ |
| 146 | eyes traveled from the huge form of the … | 她茫然的目光先落到蛇怪庞… | ✓ |
| 147 | "Harry -- oh, Harry -- I tried to … | “哈利——哦，哈利——吃… | ✓ |
| 148 | W-where's Riddle? The last thing I r-remember is … | 里德尔在——在哪里？我—… | ✓ |
| 149 | Look! Him and the basilisk. C'mon, Ginny, let's … | 他和蛇怪都完蛋了。走吧，… | ◐ |
| 150 | "I've looked forward to coming to Hogwarts ever … | “自从比——比尔来了以后… | ◐ |
| 151 | Fawkes was waiting for them, hovering in the … | 福克斯在密室的入口处盘旋… | ✓ |
| 152 | Harry heard the stone doors close behind them … | 哈利听见，两扇石门在他们… | ✓ |
| 153 | "Ron!" Harry yelled, speeding up. "Ginny's okay! I've … | “罗恩！”哈利喊道，脚底… | ✓ |
| 154 | "Ginny!" Ron thrust an arm through the gap … | “金妮！”罗恩把手从豁口… | ✓ |
| 155 | Fawkes had swooped through the gap after Ginny. … | “你没事了，金妮，”罗恩… | ✓ |
| 156 | "I'll explain when we get out of here," … | “你怎么会有一把宝剑的？… | ✓ |
| 157 | "Later," Harry said shortly. He didn't think it … | “可是——”“以后再说。… | ✓ |
| 158 | "Where's Lockhart?" "Back there," said Ron, still looking … | “洛哈特呢？”“在那儿呢… | ✓ |
| 159 | Led by Fawkes, whose wide scarlet wings emitted … | 福克斯宽阔的鲜红色翅膀，… | ✓ |
| 160 | to himself. "His memory's gone," said Ron. "The … | “他的记忆消失了，”罗恩… | ✓ |
| 161 | I told him to come and wait here. … | 我叫他上这儿来等着。他在… | ✓ |
| 162 | Do you live here?" "No," said Ron, raising … | “不是。”罗恩说，一边朝… | ✓ |
| 163 | Ron shook his head, but Fawkes the phoenix … | 罗恩摇了摇头。风凰福克斯… | ✓ |
| 164 | He was waving his long golden tail feathers. … | 哈利迟疑地望着它。“它好… | ✓ |
| 165 | "But you're much too heavy for a bird … | “福克斯可不是一只普通的… | ✓ |
| 166 | Ginny, grab Ron's hand. Professor Lockhart --" "He … | “他说的是你——”罗恩很… | ✓ |
| 167 | Harry tucked the sword and the Sorting Hat … | 哈利把宝剑和分院帽塞进腰… | ✓ |
| 168 | An extraordinary lightness seemed to spread through his … | 一种奇特的轻松感迅速掠过… | ✓ |
| 169 | Harry could hear Lockhart dangling below him, saying, … | 哈利可以听见洛哈特悬挂在… | ✓ |
| 170 | The chill air was whipping through Harry's hair, … | 简直像魔法一样！”寒冷的… | ✓ |
| 171 | Myrtle goggled at them. "You're alive," she said … | 桃金娘瞪大眼睛望着他们。… | ✓ |
| 172 | "Oh, well ... I'd just been thinking ... … | “噢，是这样……我一直在… | ✓ |
| 173 | "Urgh!" said Ron as they left the bathroom … | “哈哈！”他们离开盥洗室… | ✓ |
| 174 | But tears were still flooding silently down Ginny's … | 可是，眼泪仍然像断了线的… | ✓ |
| 175 | Fawkes was leading the way, glowing gold along … | 福克斯在前面领路，顺着走… | ✓ |
| 176 | Harry knocked and pushed the door open. | 哈利敲了敲门，然后把门推… | ✓ |

## 7. 备注

- **en 已全部同步最新块文件**：本次修正后 aligned 的 en 与 `work/blocks/ch17-blocks.json` 逐块一致（自查脚本与总协调脚本均 PASS）。fix #3 的清洗差异共 15 处：blk 5 两处（"Itwas"→"It was"、"monkey ish"→"monkeyish"）及 blk 16、30、31、55、66、69、73、90、125、129、140、153、162 各一处单空格拆词（如 "ofher"→"of her"、"infront"→"in front"、"toRon"→"to Ron"）；另有 blk 6 一处 "tinny!"→"Ginny!"（重分组区内已同步）。
- 脚注 1 条（未入正文）：汤姆·马沃罗·里德尔的英文是"Tom Marvolo Riddle"，"我是伏地魔"的英文是"I Am Lord Voldemort"。字母一样，只是排列不同。
- 源文本错字（原文照录，未改）：ch17 有 "哈和"（应为哈利）1 处（blk 67）、"洛哈持"（应为洛哈特）1 处（blk 161）、"风凰"（应为凤凰）1 处（blk 163）；请上游修正 hp-book2-zh.json。
- Mrs. Norris：本章无具名出现（哑炮的猫在 blk 33 译作"那个哑炮的瘦猫"），本书中文一律"洛丽丝夫人"的约定不受影响。

---

产出文件：`aligned/ch17-aligned.json`、`patches/ch17-zh-patch.json`、本报告；自查脚本 `work/verify_ch17.py`。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 4 处，未改 2 项。改后本章中文总字数 11605（修正前 EPUB 字数 11605，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk67 | 和 → 利 | He pulled Harry's wand from his pocket and began to trace it through the air, writing three shimmering words: TOM MAR VO |
| blk146 | 嗉 → 嗦 | eyes traveled from the huge form of the dead basilisk, over Harry, in his blood-soaked robes, then to the diary in his h |
| blk161 | 持 → 特 | I told him to come and wait here. He's a danger to himself" Lockhart peered good-naturedly up at them all. "Hello," he s |
| blk163 | 风 → 凤 | Ron shook his head, but Fawkes the phoenix had swooped past Harry and was now fluttering in front of him, his beady eyes |

### 未改清单
- blk107 “一般咸咸的血腥味（英文 tasted blood）”：'一般'可解为'有点儿/大体上'的口语化表达，句意可通；英文 'tasted blood' 无法区分'一般'与'一股'，拿不准，按规则不改。
- blk133 “麻瓜母亲（英文 Mudblood mother）”：译者有意的软化处理（对齐报告已注明'原文照录'），非错字；改回'泥巴种'属于改译法/改译者选择，不在'只改错字'范围；不改。
