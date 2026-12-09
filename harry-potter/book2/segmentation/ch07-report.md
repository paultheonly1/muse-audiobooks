# 第 7 章对齐报告：Mudbloods and Murmurs / 泥巴种和细语

- 英文块数：148；英文总词数：4598；中文总字数：8294（= hp-book2-zh.json 该章字数 ✓）
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓
  - 自查脚本 `work/verify_align.py` 输出：`ch07 PASS: blocks=148 zh_chars=8294/8294`（四章合跑 `ALL PASS`）
- 专名锚点：抽查 393 处，不匹配 23 处（MISS 16 / EXTRA 7），逐个列出如下（原因均已核对）：
  1. [9] MISS quidditch — “Quidditch robes”→“队服”，省译。
  2. [14] MISS harry — “As Harry watched” 分句省译。
  3. [27] MISS quidditch — “Quidditch field”→“球场”，省译。
  4. [28] EXTRA alicia spinnet, spinnet — 英文断字 “Alicia Spin net”，ZH 有“艾丽娅斯平内特”。
  5. [29] MISS wood — “said Wood” 标签省译。
  6. [30] EXTRA wood — 译者补名：EN 无名，ZH “伍德……说道”。
  7. [32] MISS wood — EPUB 错字“五德”（应为伍德；全书仅 1 次）。
  8. [56] MISS flint — “said Flint” 标签省译。
  9. [57] MISS nimbus two thousand, nimbus two thousand and one — EPUB 错字“光轮200l”（小写 L，应为 2001），词表按“光轮2001”匹配不到。
  10. [58] EXTRA nimbus two thousand — EN58 只说 “Two Thousand series”（无 Nimbus），ZH 译作“光轮2000系列”。
  11. [62] EXTRA ron — 译者补名：EN “He was looking”→“罗恩吃惊地看着”。
  12. [67] EXTRA draco — 译者用名不用姓：EN “Malfoy”→“德拉科”。
  13. [87] MISS hagrid — F16 切分后标签在 86 块（“海格愤愤地说”）；另 r=0.43（EN87 长，ZH 简）。
  14. [90] MISS fudge — 词表误报：EN “treacle fudge” 是糖（乳脂软糖），非人名福吉。
  15. [102] MISS fudge — 同上（treacle fudge 糖）。
  16. [107] MISS fudge — 同上。
  17. [109] MISS hagrid — “Hagrid's house”→“小屋”，省名。
  18. [118] MISS fudge — 同上（treacle fudge 糖）。
  19. [122] MISS argus, argus filch — EN “Argus Filch”→ ZH “费尔奇”（译者只用姓；全书 Argus 均作费尔奇，“阿格斯” 0 次）。
  20. [146] EXTRA ron — 译者补名：EN “him”→“罗恩”。
- 长句跨块：12 处（均为切分；中文长句按从句切开，分属两块；拼接与原文逐字相等）：
  - 20/21 块（“它们叫游走球。”）、36/37 块（“不幸的是，由于一些我们无法控制的情况……”）、41/42 块（“伍德给我们讲了新战术。”）、56/57 块（“那就请你看看他慷慨送给斯莱特林队的礼物吧。”）、61/62 块（“你们怎么不打球？”）、62/63 块（“刚才大家在欣赏我爸爸给我们队买的扫帚。”）、84/85 块（“即使在最好的条件下，那也是一个很难施的魔咒……”）、86/87 块（“好像我不知道似的。”）、93/94 块（“罗恩忙又俯下身，新的一批鼻涕虫冲了出来。”）、95/96 块（“泥巴种是对麻瓜出身的人……”）、113/114 块（“神秘地装聋作哑，直到话题转移。”）、121/122 块（“不许用魔法，韦斯莱——全用手擦。”）。
- 仍不确定的块：无。
- 备注：
  - 译注：本章无译注。
  - EPUB 错字：“五德”（32 块，应为伍德）、“光轮200l”（小写 L，应为 2001）。
  - 专名以中文原文为准：“安吉利娜”3 次（对照表“安吉丽娜”0 次）；“金色飞贼”12 次与“飞贼”14 次并用；“鬼飞球”2 次。
  - 英文源文本问题（不得改英文）：断字 “Spin net”“aS meth ley's street”“Y plate” 等；另草稿 EN 与 blocks 文件在 67、83 块有 “infront/in front” 一字之差，定稿以 blocks 文件为准。
  - 方法：与第一本 ch1 一致的内容归属法 + DP 初排 + 人工逐块审校。DP 总代价 -453.1，R=0.3167；草稿标记 26/148 块，边界置信度检查 36/147 个边界，均已逐条核对；人工修正 8 处移动 + 12 处切分（`work/finalize_ch.py`）。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 5 处，未改 6 项。改后本章中文总字数 8294（修正前 EPUB 字数 8294，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk9 | 嗉 → 嗦 | Yawning and shivering slightly, Harry climbed out of bed and tried to find his Quidditch robes. |
| blk11 | 昕 → 听 | He had just reached the portrait hole when there was a clatter behind him and Colin Creevey came dashing down the spiral |
| blk22 | 于 → 干 | "And what are the other balls for?" Colin asked, tripping down a couple of steps because he was gazing open-mouthed at H |
| blk32 | 五 → 伍 | As Wood launched into a speech about his new tactics, Fred Weasley's head drooped right onto Alicia Spinnet's shoulder a |
| blk57 | l → 1 | "Let me show you the generous gift he's made to the Slytherin team." ... seven sets of fine gold lettering spelling the  |

### 未改清单
- blk4 “奥利弗伍德（缺间隔号）”：同名在 ch8 blk3 作“奥利弗·伍德”。全书统计“奥利弗伍德”3 次、“奥利弗·伍德”1 次，多数形式为无间隔号；英文无法确认标点形式；译者对双名译名的间隔号用法本就不统一，属风格问题，不改。
- blk29 “安吉利娜（对照表作“安吉丽娜”）”：对齐报告已判定以中文原文“安吉利娜”为准（本书 3 次），非错字。
- blk51 “马库斯弗林特（缺间隔号）”：全书仅 2 次，另一次（ch10）只用名“马库斯”，无内部对照；本书“凯蒂贝尔、艾丽娅斯平内特、科林克里维、西莫斐尼甘”等均无间隔号，无法确认是脱字，不改。
- blk54 “西·斯内普教授”：英文为 Professor S. Snape，译者将首字母 S. 音译为“西”，属译法选择，非错字。
- blk88 “其中要有一句是真的”：英文 If one word of it was true…；“其中要有一句是真的”可解为口语条件句（“要是其中有一句是真的”），虽别扭但非确证错字，不改。
- blk133 “维罗妮卡斯美斯丽（缺间隔号）”：同名在 blk136 作“维罗妮卡·斯美斯丽”，全书各 1 次，无多数形式可依；英文无法确认标点形式；译者间隔号用法不统一，不改。
