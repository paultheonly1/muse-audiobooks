# 第 11 章对齐报告：The Dueling Club / 决斗俱乐部
- 英文块数：187；英文总词数：6048；中文总字数：12031（= hp-book2-zh.json 该章字数 ✓）
- 中文元素（zh 数组元素）：427 个，每块 1–7 句
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓ / meta ✓ / patch 一致 ✓
  （自查：`python3 work/verify_align.py 11`；另跑 `work/verify_anchors_ch10_13.py` 做专名核对）
- 专名锚点：逐块核对全部专名锚点；本块缺失 2 处，均有明确原因：
  - 12 块“弗立维”：在 11 块句“我们已经知道了，今天早晨听麦格教授告诉弗立维的。”内，该句对应英文 11 块末尾 + 12 块开头，整句归 11 块（◐）
  - 16 块“卢修斯·马尔福”：在 15 块句“卢修斯·马尔福一定是在这里上学的时候就打开过秘室……”内，整句归 15 块（◐）
  - 其余简称/意译均已核对无误：Mrs. Norris → “洛丽丝夫人”（中文原文如此，非诺丽丝夫人）；pure-blood → “纯正血统”；Muggle-born → “麻瓜血统”（136 块）、“天生的麻瓜”（162 块）；Seamus Finnigan → “西莫斐尼甘”（无间隔号）；Millicent Bulstrode → “米里森”（省姓）；Colin Creevey → “科林克里维”（无间隔号）
- 长句跨块：切分 1 处
  - 24/25 块：纳威买护身符句在“这种做法很快就风靡学校，”后切开
  - 整句归属 ◐（中文整句跨两块英文，放在内容较多的一块）：11 块（弗立维句）、13 块（多比夜访句）、15 块（卢修斯句）
- 人工修正：DP 初对齐后逐块复核，修正 12 处（句移动+切分）：开场 7–11 块链（“是我”→“哈利，你把我们吓了一跳”→防水火→安全藏匿）、20–22 块（谣言句、金妮句）、69–71 块（斯内普杀气/示范结束）、72–73 块（斯内普冷笑句）、100–101 块（恐惧消失句）
- 仍不确定的块（逐个列出）：
  - 11 块：弗立维句整句在 11 块；备选是在“告诉弗立维的”前切分，但会留“告诉弗立维的。”作 12 块的碎片句
  - 15 块：卢修斯句整句在 15 块，句首是罗恩的“这下就清楚了”；备选是在“卢修斯·马尔福一定是……”前切分
  - 60 块：“哈利不明白洛哈特为什么还笑眯眯的；”以分号收尾（分号处切分），读感稍断，但与简报切分体例一致
- 备注：
  - 译注：本章无 footnotes
  - 中文原文错字照录，未改：如 “冬目”（0 块，冬日）、“他税”（5 块，他说）、“秘室”（15 块，密室）
  - 英文原文粘连未动：如 “Mo ste Pot ente Potions”、“bi corn”、“abi corn”、“ab oom slang”
  - 方法：与第 10 章同（按句切分 → DP 分区 → 人工逐块复核）；两种权重下的 DP 结果在本章 7–21 块有分歧，已逐块人工核对定稿

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 7 处，未改 3 项。改后本章中文总字数 12031（修正前 EPUB 字数 12031，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk0 | 目 → 日 | Harry woke up on Sunday morning to find the dormitory blazing with winter sunlight. |
| blk5 | 税 → 说 | "Excellent flying yesterday, really excellent. Gryffindor has just taken the lead for the House Cup — you earned fifty p |
| blk15 | 秘 → 密 | "The Chamber of Secrets has been opened before?" Hermione said. "This settles it," said Ron in a triumphant voice. |
| blk109 | 已 → 己 | "...that was before I knew I was a wizard." |
| blk109 | 徽 → 微 | "A boa constrictor told you it had never seen Brazil?" Ron repeated faintly. (question in blk109, attribution "Ron repea |
| blk109 | 啥 → 哈 | "So?" said Harry. "I bet loads of people here can do it." (blk110 EN; the Chinese sentence is placed whole in blk109) |
| blk123 | 持 → 特 | "Ah," said a nasty little voice in his brain, "but the Sorting Hat wanted to put you in Slytherin, don't you remember?" |

### 未改清单
- blk126 “洛丽丝夫人（Mrs. Norris）”：本书统一译法，明确不改。Mrs. Norris 在本书中文一律作“洛丽丝夫人”（本章 blk126；全书一致），不要改成“诺丽丝夫人”。这是译名统一问题而非错字。不改。
- blk152 “就差一点儿点儿”：译者的口语化叠用，不是错字。英文为 "It was a very near miss," said Ernie（blk151），“就差一点儿点儿”即“差一点儿就……”的口语说法，两个“点儿”连用表程度之轻，符合口语习惯；且该写法与全书口语风格一致。拿不准/非错字，按规则不改。
- blk166 “差点没头的尼克（Nearly Headless Nick）”：本书统一译法，不是错字。“差点没头的尼克”在 ch11 blk166/171/173/177/179/180、ch12 blk34/35 一致出现；“差点”为“差点儿”的口语省音形式，全书统一。不改。
