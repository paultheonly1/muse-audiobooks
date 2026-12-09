# 《哈利·波特与密室》第 16 章中文对齐报告

**The Chamber of Secrets 密室** ｜ 对齐日期 2026-12-08 ｜ 方法：句级 DP（锚点 + 长度先验 + 局部修复，见 hp-ch1 对齐报告方法）

> 本次修正说明（总协调 2026-12-08 13:57）：同 ch15——分章边界纠正后，ch16 现 184 块，开头为 “All those times we were in that bathroom, and she was just three toilets away,” said Ron bitterly at breakfast next day…（中文第 16 章第 1 段），结尾为英文 ch16 原结尾。本章按最新 184 块全部重对，中文源不变，总字数仍 11564。

## 1. 对齐结果总览

- 英文块数：184 块
- 英文词数：5782 词
- 中文总字数：11564 字（源文本 zh_characters = 11564）
- DP 总分：1207.6；跨块切分句：1 句（本章内句号 [460]）；锚点不匹配块：6 块
- patch 文件：184 条，与 aligned 的 blocks 一一对应：✓

## 2. 核验红线

| 检查项 | 结果 |
|---|---|
| 中文总字数 = zh_characters（11564） | ✓ 11564 |
| 按块拼接与该章中文逐字相等 | ✓ |
| 无空块 | ✓ |
| en 与 blocks 文件逐字一致 | ✓ |
| idx 连续（0–183） | ✓ |
| patch 与 aligned 一一对应 | ✓ |
| 专名锚点抽查 | 6 块未中，逐块见 §3（均已人工核实，见原因） |

协调员独立核验脚本 `work/verify_align.py` 输出：

```
ch16 PASS: blocks=184 zh_chars=11564/11564
```

## 3. 专名锚点抽查（未中块逐个列出）

锚点检查方法：对每个英文块抽取专名/关键词概念（人名、地名、咒语、物品等），检查中文块内是否出现其译名变体。未中块全部人工核对过英文与中文原文，原因如下（✓* = 人工核实内容无误；◐ = 仍不确定，见 §4）。

- **blk 62**（✓*）prefect（en: prefect）：prefect→女生：英文 “that Ravenclaw prefect”，译者作“那个拉文克劳女生”，略去级长头衔；内容无误。
  - EN：Nick got the full blast of it, but he couldn't die again …
  - ZH：尼克倒是被蛇怪的目光盯住了，但是他不可能再死第二回……赫敏和那个拉文克劳女生被人发现时，旁边还有一面镜子。…
- **blk 76**（✓*）student（en: student）：student→同学：译者以“同学”译 students（本书通行译法）。
  - EN：All students to return to their House dormitories at once. All teachers …
  - ZH：“所有同学立即回到各自学院的宿舍。所有老师回到教工休息室。请立即行动。”…
- **blk 100**（✓*）tower（en: tower）：tower→格兰芬多楼：英文 Gryffindor Tower，译者作“格兰芬多楼”；内容无误。
  - EN：Percy wasn't there. He had gone to send an owl to Mr. …
  - ZH：珀西不在，他派了一只猫头鹰给韦斯莱夫人送信，然后就把自己关在了宿舍里。从来没有哪一个下午过得像今天这样缓慢，格兰芬多楼也…
- **blk 105**（◐）Ron Weasley（en: ron）：◐ Ron：跨块句。英文 ““D'you know what?” said Ron. “I think we should go and see…” 对应中文句 ““你说呢？”罗恩说，“我认为我们应该去找找洛哈特……” 整句归入 blk 106（主体内容在 blk 106），blk 105 仅余 ““你说呢？””；按内容主体归属，blk 106 正确，blk 105 记 ◐。
  - EN：Harry didn't know what to say. He couldn't see how Ginny could …
  - ZH：哈利不知道该说什么，他想不出金妮怎么可能还活着。“你说呢？”…
- **blk 117**（✓*）robe（en: robe）：robe→衣服：译者以“衣服”译 robes。
  - EN："Well - I must say - when I took the job -" …
  - ZH：“这个，这个，怎么说呢……当初我接受这份职务时……”洛哈特含糊不清地嘟囔着，一边把袜子堆在箱子里的衣服上面，“工作条例里…
- **blk 170**（✓*）spell（en: spell）：spell：英文源文本残留拆词 “Spell ota ped”（Spellotaped 被拆散），中文正确作“失灵的魔杖”，无“咒语”一词；英文缺陷，非对齐错误。
  - EN：He raised Ron's Spell ota ped wand high over his head and …
  - ZH：他把罗恩那根失灵的魔杖高高举过头顶，大喊一声：“一忘皆空！”嘭！魔杖突然爆炸了，其威力不亚于一枚小炸弹。哈利用胳膊护住脑…

## 4. 仍不确定的块（逐个列出）

◐ = 块内中英文对应关系不唯一或无英文对应，内容总量无损，但该块的归属需人工留意。

- **blk 105**：◐ Ron：跨块句。英文 ““D'you know what?” said Ron. “I think we should go and see…” 对应中文句 ““你说呢？”罗恩说，“我认为我们应该去找找洛哈特……” 整句归入 blk 106（主体内容在 blk 106），blk 105 仅余 ““你说呢？””；按内容主体归属，blk 106 正确，blk 105 记 ◐。
  - EN：Harry didn't know what to say. He couldn't see how Ginny could …
  - ZH：哈利不知道该说什么，他想不出金妮怎么可能还活着。“你说呢？”…
- **blk 106**：◐ 跨块句的中文归属块：英文 ““D'you know what?” said Ron. “I think we should go and see…” 对应中文句 ““你说呢？”罗恩说，“我认为我们应该去找找洛哈特……” 整句归入本块（主体内容在本块），而 blk 105 的英文含该句前半；按内容主体归属，本块正确，blk 105 记 ◐。
  - EN：Lockhart. Tell him what we know. He's going to try and get …
  - ZH：罗恩说，“我认为我们应该去找找洛哈特。把我们知道的情况告诉他。他不是准备进入密室吗！我们可以对他说我们认为密室在哪里，并…
- **blk 155**：跨块切分句的边界块（本章切分句号 [460]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：Behind him he could hear Ron, thudding slightly at the curves. And …
  - ZH：他可以听见罗恩跟在他后面，在拐弯处发出轻微的碰撞声。接着，就在他开始为接下来的事情感到担心时，他突然落到了地上。水管变成…
- **blk 156**：跨块切分句的边界块（本章切分句号 [460]，见 §5）：一句中文被切在两块之间，归属按内容主体判定，边界处 ± 一句存在歧义。
  - EN：feet a little ways away, covered in slime and white as a …
  - ZH：浑身黏泥，脸色苍白得像一个幽灵。哈利站到一边，罗恩也呼地从管子里冒了出来。…

## 5. 长句跨块切分

本章 1 句中文因长度/句序跨越英文块边界，在 ，/： 处切分：

- 句 460（在离他很近的地方，洛哈特正从地上爬起来，浑身黏泥，脸色苍白得…）：分布于 blk [155, 156]，在 ，/： 处切为 4 段。

## 6. 逐块对照表

状态：✓ 自动通过（锚点全中）；✓* 人工核实（锚点未中，译者译法/意译/略译，内容无误）；◐ 仍不确定（见 §4）。EN 列取每块开头 8 词，ZH 列取开头 12 字。

| idx | EN 开头 | ZH 开头 | 状态 |
|---|---|---|---|
| 0 | All those times we were in that bathroom, … | “当时我们就在那个盥洗室… | ✓ |
| 1 | It had been hard enough trying to look … | 这些日子，寻找蜘蛛就已经… | ✓ |
| 2 | But something happened in their first lesson, Transfiguration, … | 然而，就在上午第一节的变… | ✓ |
| 3 | Ten minutes into the class, Professor McGonagall told … | 麦格教授走进教室刚刚十分… | ✓ |
| 4 | 'Exams?" howled Seamus Finnigan. "We're still getting exams?" … | 西莫斐尼甘惨叫道，“我们… | ✓ |
| 5 | Profess orr McGonagall restored it with a wave … | 麦格教授用她自己的魔杖一… | ✓ |
| 6 | "The exams will therefore take place as usual, … | 她严厉地说，“因此，考试… | ✓ |
| 7 | There was a great deal of mutinous muttering … | 班上的同学们七嘴八舌地议… | ✓ |
| 8 | "And that, I need hardly point out, means … | 她说，“这就意味着，要考… | ✓ |
| 9 | What had he learned so far this year? … | 他今年到现在为止，究竟学… | ✓ |
| 10 | "Can you imagine me taking exams with this?" … | “你能想象我用这个破玩艺… | ✓ |
| 11 | Three days before their first exam, Professor McGonagall … | 离他们第一门考试只有三天… | ✓ |
| 12 | "Dumbledore's coming back!" several people yelled joyfully. "You've … | “邓布利多要回来了！”有… | ✓ |
| 13 | "Quidditch matches are back on!" roared Wood excitedly. … | “魁地奇比赛恢复了！”伍… | ✓ |
| 14 | Tonight, we will be able to revive those … | 今晚，我们就能使那几个被… | ✓ |
| 15 | I am hopeful that this dreadful year will … | 我衷心地希望，这可怕的一… | ✓ |
| 16 | "It won't matter that we never asked Myrtle, … | “那么，我们去不去问桃金… | ✓ |
| 17 | She hasn't studied. It might be kinder to … | 她还没来得及复习啊！也许… | ✓ |
| 18 | She looked tense and nervous, and Harry noticed … | 她显得非常紧张，惶恐不安… | ✓ |
| 19 | Ginny didn't say anything, but glanced up and … | 金妮什么也没说，目光在格… | ✓ |
| 20 | "Spit it out," said Ron, watching her. Harry … | “有话快说。”罗恩望着她… | ✓ |
| 21 | "I've got to tell you something," Ginny mumbled, … | “我有件事情要告诉你们。… | ✓ |
| 22 | "What?" said Ron. Ginny opened her mouth, but … | “怎么啦？”罗恩问。金妮… | ✓ |
| 23 | "Is it something about the Chamber of Secrets? … | “是关于密室的事吗？你看… | ✓ |
| 24 | "If you've finished eating, I'll take that seat, … | “金妮，如果你吃完了，就… | ✓ |
| 25 | Percy sat down and grabbed a mug from … | 珀西一屁股坐下，从桌子中… | ✓ |
| 26 | Halfway through a gulp of tea, Percy choked. … | 珀西一口茶刚咽到一半，呛… | ✓ |
| 27 | "Oh - that - that's nothing to do … | “噢——那件事——那件事… | ✓ |
| 28 | "Well, er, if you must know, Ginny, er, … | “是这样，嗯，如果你们一… | ✓ |
| 29 | ted me doing something and I, um, I … | 我说，我还以为她会说到做… | ✓ |
| 30 | Harry had never seen Percy look so uncomfortable. … | 哈利以前从没看见珀西显得… | ✓ |
| 31 | Percy didn't smile back. "Pass me those rolls, … | “别瞒着了，快告诉我们吧… | ✓ |
| 32 | to pass up a chance to speak to … | 哈利知道，即使没有他们的… | ✓ |
| 33 | Lockhart, who had so often assured them that … | 洛哈特曾经多次向他们保证… | ✓ |
| 34 | His hair wasn't as sleek as usual; it … | 他的头发不像平常那样光滑… | ✓ |
| 35 | "The first words out of those poor Petrified … | “记住我的话吧，”他招呼… | ✓ |
| 36 | (ti agree, sir," said Harry, making Ron drop … | “我同意，先生。”哈利说… | ✓ |
| 37 | "I mean, we teachers have quite enough to … | “我的意思是，我们老师要… | ✓ |
| 38 | "That's right," said Ron, catching on. "Why don't … | “说的是啊，”罗恩立刻心… | ✓ |
| 39 | "I really should go and prepare my next … | “什么准备课，”罗恩对着… | ✓ |
| 40 | They let the rest of the Gryffindors draw … | 他们让其他的格兰芬多同学… | ✓ |
| 41 | "Potter! Weasley! What are you doing?" It was … | “波特！韦斯莱！你们在做… | ✓ |
| 42 | "We were going to - to go and … | “我们——我们想——”罗… | ✓ |
| 43 | "We haven't seen her for ages, Professor," Harry … | “我们已经好长时间没有看… | ✓ |
| 44 | Professor McGonagall was still staring at him, and … | 麦格教授仍然盯着他，一时… | ✓ |
| 45 | "Of course," she said, and Harry, amazed, saw … | “当然，”她说道，哈利吃… | ✓ |
| 46 | I quite understand. Yes, Potter, of course you … | 我非常理解。是的，波特，… | ✓ |
| 47 | Harry and Ron walked away, hardly daring to … | 哈利和罗恩走开了，他们简… | ✓ |
| 48 | "That," said Ron fervently, "was the best story … | “太棒了，”罗恩激动地说… | ✓ |
| 49 | Madam Pomfrey let them in, but reluctantly. "There's … | 庞弗雷夫人让他们进去了，… | ✓ |
| 50 | It was plain that Hermione didn't have the … | 显然，赫敏一点儿也不知道… | ✓ |
| 51 | "Wonder if she did see the attacker, though?" … | “不知道她有没有看见那个… | ✓ |
| 52 | But Harry wasn't looking at Hermione's face. He … | 然而，哈利并没有望着赫敏… | ✓ |
| 53 | Making sure that Madam Pomfrey was nowhere near, … | 哈利确信庞弗雷夫人不在旁… | ✓ |
| 54 | It was no easy task. Hermione's hand was … | 哈利费了好大的工夫。赫敏… | ✓ |
| 55 | It was a page torn from a very … | 这是从一本很旧的图书馆的… | ✓ |
| 56 | This snake, which may reach gigantic size and … | 这种蛇的个头可以十分巨大… | ✓ |
| 57 | Spiders flee before the Basilisk, for it is … | 蜘蛛看到蛇怪就会逃跑，因… | ✓ |
| 58 | And beneath this, a single word had been … | 在这段话的下面，还写着两… | ✓ |
| 59 | "Ron," he breathed. "This is it. This is … | “罗恩，”他激动得几乎喘… | ✓ |
| 60 | It's becaus eI understand Parseltongue . . . … | 因为我能听得懂蛇佬腔……… | ✓ |
| 61 | Colin saw it through his camera. The basilisk … | 科林是通过照相机看见它的… | ✓ |
| 62 | Nick got the full blast of it, but … | 尼克倒是被蛇怪的目光盯住… | ✓* |
| 63 | Hermione had just realized the monster was a … | 赫敏刚刚意识到那个怪物是… | ✓ |
| 64 | And that girl pulled out her mirror - … | 那个姑娘刚掏出镜子——就… | ✓ |
| 65 | "The water. . ." he said slowly. "The … | “水……”他慢慢地说，“… | ✓ |
| 66 | He scanned the page in his hand eagerly. … | 他又迫切地看了看手里的那… | ✓ |
| 67 | "Hagrid's roosters were killed! The Heir of Slytherin … | 一旦密室被打开，斯莱特林… | ✓ |
| 68 | It all fits!" "But how's the basilisk been … | “可是蛇怪怎么可能到处爬… | ✓ |
| 69 | Harry, however, pointed at the word Hermione had … | 哈利却指着赫敏在那张纸下… | ✓ |
| 70 | I've been hearing that voice inside the walls … | 我总是听见那个声音在墙的… | ✓ |
| 71 | What if it's a bathroom? What if it's … | 说不定就在——”“——哭… | ✓ |
| 72 | This means," said Harry, "I can't be the … | “这就意味着，”哈利说，… | ✓ |
| 73 | Should we go straight to McGonagall?"" Let's go … | “我们到教工休息室去，”… | ✓ |
| 74 | They ran downstairs. Not wanting to be discovered … | 他们不希望麦格教授又发现… | ✓ |
| 75 | Harry and Ron paced around it, too excited … | 哈利和罗恩在里面踱来踱去… | ✓ |
| 76 | All students to return to their House dormitories … | “所有同学立即回到各自学… | ✓* |
| 77 | Harry wheeled around to stare at Ron." Not … | 哈利猛地转过身来，瞪着罗… | ✓ |
| 78 | There was an ugly sort of wardrobe to … | 哈利说着，目光在四下里搜… | ✓ |
| 79 | They hid themselves inside it, listening to the … | 他们躲进了衣柜，听着好几… | ✓ |
| 80 | Some of them were looking puzzled, others downright … | 随后，麦格教授赶到了。 | ✓ |
| 81 | "A student has been taken by the monster. … | “又出事了，”她对着房间… | ✓ |
| 82 | Snape gripped the back of a chair very … | 斯内普紧紧地抓住一把椅子… | ✓ |
| 83 | Right underneath the first one. 'Her skeleton will … | 就在上次那段文字的下面，… | ✓ |
| 84 | "Which student?" "Ginny Weasley," said Professor McGonagall. Harry … | “金妮·韦斯莱。”麦格教… | ✓ |
| 85 | "We shall have to send all the students … | “我们必须明天就把所有的… | ✓ |
| 86 | The staffroom door banged open again. For one … | 教工休息室的门又一次被重… | ✓ |
| 87 | "So sorry - dozed off - what have … | “对不起——打了个盹儿—… | ✓ |
| 88 | Snape stepped forward. "Just the man," he said. … | 斯内普向前跨了一步。“解… | ✓ |
| 89 | Your moment has come at last." Lockhart blanched. … | 你展示辉煌的时候终于到了… | ✓ |
| 90 | "I - well, I -"sputtered Lockhart. "Yes, didn't … | “我——这个，这个，我—… | ✓ |
| 91 | "D-did I? I don't recall -" "I certainly … | “我——我说过吗？我不记… | ✓ |
| 92 | "Didn't you say that the whole affair had … | 洛哈特目瞪口呆地望着那些… | ✓ |
| 93 | Lockhart stared around at his stony-faced colleagues. "I … | “那么，吉德罗，我们就让… | ✓ |
| 94 | Tonight will be an excellent time to do … | 你可以独自一个人去对付那… | ✓ |
| 95 | A free rein at last." Lockhart gazed desperately … | 洛哈特绝望地左右张望，但… | ✓ |
| 96 | "V very well," he said. "I'll - I'll … | “那——那好吧，”他说道… | ✓ |
| 97 | "that's got him out from under our feet. … | “行了，”麦格教授说，她… | ✓ |
| 98 | Will therest of you please make sure no … | 其他老师要确保不让一个学… | ✓ |
| 99 | It was probably the worst day of Harry's … | 这大概是哈利一生中最难熬… | ✓ |
| 100 | Percy wasn't there. He had gone to send … | 珀西不在，他派了一只猫头… | ✓* |
| 101 | Near sunset, Fred and George went up to … | 太阳快要落山的时候，弗雷… | ✓ |
| 102 | "That's why she was taken. It wasn't some … | “她准是知道点什么，哈利… | ✓ |
| 103 | "I mean, she was a pure-blood. There can't … | 肯定是这样，所以她才会—… | ✓ |
| 104 | If only there was something they could do. … | 哪怕他们能够做点什么也好… | ✓ |
| 105 | Harry didn't know what to say. He couldn't … | 哈利不知道该说什么，他想… | ◐ |
| 106 | Lockhart. Tell him what we know. He's going … | 罗恩说，“我认为我们应该… | ◐ |
| 107 | Because Harry couldn't think of anything else to … | 哈利想不出别的办法，而他… | ✓ |
| 108 | Darkness was falling as they walked down to … | 他们下楼走向洛哈特的办公… | ✓ |
| 109 | Harry knocked and there was a sudden silence … | 哈利敲了敲门，里面突然安… | ✓ |
| 110 | "Oh - Mr. Potter - Mr. Weasley -" … | “哦……波特先生……韦斯… | ✓ |
| 111 | "Professor, we've got some information for you," said … | “教授，我们有一些情况要… | ✓ |
| 112 | "I mean - well all right -" He … | “我的意思是——唉——好… | ✓ |
| 113 | Robes, jade-green, lilac, midnight blue, had been hastily … | 各种颜色的衣服，翠绿色的… | ✓ |
| 114 | "Are you going somewhere?" said Harry. "Er, well, … | “你要到什么地方去吗？”… | ✓ |
| 115 | "Urgent call -unavoidable - got to go -" … | “那么我妹妹怎么办呢？”… | ✓ |
| 116 | "No one regrets more than I -" "You're … | “你是黑魔法防御术课的老… | ✓ |
| 117 | "Well - I must say - when I … | “这个，这个，怎么说呢…… | ✓* |
| 118 | "You mean you're running away?" said Harry disbelievingly. … | “你是说你要逃跑？”哈利… | ✓ |
| 119 | "You wrote them!" Harry shouted. "My dear boy," … | “是你写的！”哈利喊道。… | ✓ |
| 120 | No one wants to read about some ugly … | 读者不会愿意去读一个丑陋… | ✓ |
| 121 | No dress sense at all. And the witch … | 还有那个驱逐万伦女鬼的巫… | ✓ |
| 122 | "Harry, Harry," said Lockhart, shaking his head impatiently, … | “哈利呀，哈利，”洛哈特… | ✓ |
| 123 | to track these people down. Ask them exactly … | 我要跟踪查找这些人，问他… | ✓ |
| 124 | If there's one thing I pride myself on, … | 如果说我有什么值得骄傲的… | ✓ |
| 125 | You want fame, youhave to be prepared for … | 你想出名，就必须准备长时… | ✓ |
| 126 | Yes. Only one thing left." He pulled out … | 他抽出魔杖，转向哈利和罗… | ✓ |
| 127 | I'd never sell another book -" Harry reached … | 哈利及时地拔出自己的魔杖… | ✓ |
| 128 | Lockhart was blasted backward, falling over his trunk; … | 洛哈特被击得倒退几步，摔… | ✓ |
| 129 | "Shouldn't have let Professor Snape teach us that … | “你不应该让斯内普教授教… | ✓ |
| 130 | Harry was still pointing his wand at him. … | 洛啥特抬头看着他，那模样… | ✓ |
| 131 | "You're in luck," said Harry, forcing Lockhart to … | “算你运气好，”哈利说，… | ✓ |
| 132 | They marched Lockhart out of his office and … | 走吧。”他们押着洛哈特走… | ✓ |
| 133 | They sent Lockhart in first. Harry was pleased … | 他们派洛哈特走在最前面。… | ✓ |
| 134 | "Oh, it's you," she said when she saw … | “噢，是你，”她看见哈利… | ✓ |
| 135 | She looked as though she had never been … | 看样子，从来没有人问过她… | ✓ |
| 136 | I died in this very stall. I remember … | 我就死在这间厕所里。我记… | ✓ |
| 137 | A different language, I think it must have … | 不过最让我感到恼火的是，… | ✓ |
| 138 | "I died." "How?" said Harry. "No idea," said … | “怎么死的？”哈利问。“… | ✓ |
| 139 | She looked dreamily at Harry. "And then I … | 她神情恍惚地看着哈利。“… | ✓ |
| 140 | "Where exactly did you see the eyes?" said … | “你到底是在哪儿看见那双… | ✓ |
| 141 | Harry and Ron hurried over to it. Lockhart … | 哈利和罗恩赶紧走过去。洛… | ✓ |
| 142 | And then Harry saw it: Scratched on the … | 接着，哈利看见了——在一… | ✓ |
| 143 | "Harry," said Ron. "Say something. Something in Parseltongue." … | “哈利，”罗恩说，“你说… | ✓ |
| 144 | He stared hard at the tiny engraving, trying … | 他死死地盯着那条刻出来的… | ✓ |
| 145 | "English," he said. Harry looked back at the … | “不行，你说的是人话。”… | ✓ |
| 146 | "Open up," he said. Except that the words … | “打开。”他说。然而，听… | ✓ |
| 147 | Next second, the sink began to move; the … | 接着，水池也动了起来。他… | ✓ |
| 148 | Harry heard Ron gasp and looked up again. … | 哈利听见罗恩倒抽了一口冷… | ✓ |
| 149 | He couldn't not go, not now they had … | 他不能不去，既然他们已经… | ✓ |
| 150 | "Me too," said Ron. There was a pause. … | “我也去。”罗恩说。片刻… | ✓ |
| 151 | He put his hand on the door knob, … | 他伸手抓住门把手，可是罗… | ✓ |
| 152 | "Boys," he said, his voice feeble. "Boys, what … | “孩子们，”他说，声音可… | ✓ |
| 153 | "I really don't think -" he started to … | “我真的认为这样不——”… | ✓ |
| 154 | It was like rushing down an endless, slimy, … | 那感觉就像飞快地冲下一个… | ✓ |
| 155 | Behind him he could hear Ron, thudding slightly … | 他可以听见罗恩跟在他后面… | ◐ |
| 156 | feet a little ways away, covered in slime … | 浑身黏泥，脸色苍白得像一… | ◐ |
| 157 | "We must be miles under the school," said … | “我们肯定到了学校下面好… | ✓ |
| 158 | All three of them turned to stare into … | 然后，他们三个人都转眼盯… | ✓ |
| 159 | The tunnel was so dark that they could … | 隧道里太黑了，他们只能看… | ✓ |
| 160 | "Remember," Harry said quietly as they walked cautiously … | “记住，”当他们小心地往… | ✓ |
| 161 | But the tunnel was quiet as the grave, … | 可是隧道里像坟墓一样寂然… | ✓ |
| 162 | Harry lowered his wand to look at the … | 哈利把魔杖放低，查看地面… | ✓ |
| 163 | "Harry - there's something up there -" said … | “哈利，那儿有个什么东西… | ✓ |
| 164 | It wasn't moving. "Maybe it's asleep," he breathed, … | “也许它睡着了。”他喘着… | ✓ |
| 165 | Very slowly, his eyes as narrow as he … | 哈利尽可能地把眼睛眯得很… | ✓ |
| 166 | The creature that had shed it must have … | 显然，那个刚褪下这层皮的… | ✓ |
| 167 | "Get up," said Ron sharply, pointing his wand … | “起来。”罗恩严厉地说，… | ✓ |
| 168 | Harry jumped forward, but too late - Lockhart … | 哈利冲上前去，可是已经来… | ✓ |
| 169 | "The adventure ends here, boys!" he said. "I … | “孩子们，你们的冒险到此… | ✓ |
| 170 | He raised Ron's Spell ota ped wand high … | 他把罗恩那根失灵的魔杖高… | ✓* |
| 171 | Next moment, he was standing alone, gazing at … | 然后，他站起来，独自面对… | ✓ |
| 172 | "I'm okay - this git's not, though - … | “我没事。不过这个笨蛋可… | ✓ |
| 173 | "What now?" Ron's voice said, sounding desperate. "We … | “现在怎么办呢？”罗恩说… | ✓ |
| 174 | He had never tried to break apart anything … | 他从来没有试过用魔法分开… | ✓ |
| 175 | There was another thud and another "ow!" from … | 岩石那边又传来一声撞击和… | ✓ |
| 176 | Harry knew there was only one thing to … | 哈利知道，眼下只有一个办… | ✓ |
| 177 | There was a very pregnant pause, "I'll try … | 接着是片刻意味深长的停顿… | ✓ |
| 178 | And, Harry -" "See you in a bit," … | 还有，哈利——”“待会儿… | ✓ |
| 179 | Soon the distant noise of Ron straining to … | 很快，罗恩吭哧吭哧搬石头… | ✓ |
| 180 | He wanted the tunnel to end, yet dreaded … | 他希望快点走到隧道的尽头… | ✓ |
| 181 | Harry approached, his throat very dry. There was … | 哈利一步步地走近，感到喉… | ✓ |
| 182 | He could guess what he had to do. … | 哈利猜到他必须怎么做了。… | ✓ |
| 183 | The serpents parted as the wall cracked open, … | 两条蛇分开了，石墙从中间… | ✓ |

## 7. 备注

- **分章边界纠正史**：第一阶段定界用了错误的锚点句（衣柜场景是第 16 章中段，不是开头），把中文 ch16 开头的三个场景错划进 ch15，导致按章核验必然失败，当时只能 ch15+ch16 合并对齐（ch15 文件含 5221 字中文 ch16 内容）；本次总协调按中文第 16 章第 1 段重切，ch15 现 148 块、ch16 现 184 块，两章按章核验全部通过，合并对齐方案作废。
- ch15 脚注：无。ch16 脚注：无。
- ch16 blk 170 英文 “Spell ota ped” 为 Spellotaped 拆词残留，见 §3。

---

产出文件：`aligned/ch16-aligned.json`、`patches/ch16-zh-patch.json`、本报告。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 3 处，未改 3 项。改后本章中文总字数 11564（修正前 EPUB 字数 11564，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk90 | 持 → 特 | "I - well, I -"sputtered Lockhart. "Yes, didn't you tell me you were sure you knew what was inside it?" piped up Profess |
| blk130 | 啥 → 哈 | Harry was still pointing his wand at him. "What d'you want me to do?" said Lockhart weakly. "I don't know where the Cham |
| blk137 | 活 → 话 | A different language, I think it must have been. Anyway, what really got me was that it was a boy speaking. |

### 未改清单
- blk34 “五楼（英文 fourth floor）”：英式楼层换算：英国 ground floor 为中文一楼，fourth floor 即中文五楼，译者按中文习惯换算，非错字；不改。
- blk58 “两个字（英文 a single word）”：译者按汉字计数：'管子'为两个汉字，故称'两个字'；英文 a single word 指一个词，word/字的计数差异，非错字；不改。
- blk121 “万伦女鬼（英文 Bandon Banshee）”：Bandon 音译'万伦'为本书/通行译法（Bandon Banshee 即'万伦女鬼'），译名选择，非错字；不改。
