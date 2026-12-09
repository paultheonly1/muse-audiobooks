# 第 9 章对齐报告：The Writing on the Wall / 墙上的字

- 英文块数：167；英文总词数：5244；中文总字数：10551（= hp-book2-zh.json 该章字数 ✓）
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓
  - 自查脚本 `work/verify_align.py` 输出：`ch09 PASS: blocks=167 zh_chars=10551/10551`（四章合跑 `ALL PASS`）
- 专名锚点：抽查 392 处，不匹配 38 处（MISS 19 / EXTRA 19），逐个列出如下（原因均已核对）：
  1. [0] MISS argus, argus filch — EN “Argus Filch”→ ZH “费尔奇”（译者只用姓；全书 Argus 均作费尔奇）。
  2. [2] MISS argus; EXTRA filch — EN “Argus!”→ ZH “费尔奇！”（F1 已把该句移至 3 块）。
  3. [3] MISS argus — EN “Come with me, Argus”→ ZH “跟我来吧，费尔奇”。
  4. [15] MISS argus; EXTRA filch — EN “Argus”→ ZH “费尔奇”（“She's not dead, Argus”）。
  5. [22] EXTRA snape — 译者补名：EN “he said”→“斯内普说道”。
  6. [30] MISS quidditch — “playing Quidditch”→“打球”，省译。
  7. [33] MISS argus; EXTRA filch — EN “Argus”→ ZH “费尔奇”（“We will be able to cure her, Argus”）。
  8. [54] EXTRA finch-fletchley, justin finch-fletchley — 英文断字 “Finch-Fletch ley”，ZH 有“贾斯廷芬列里”。
  9. [60] EXTRA finch-fletchley, justin finch-fletchley — 同上。
  10. [72] MISS dean thomas, longbottom, neville longbottom, thomas — 译者只用名“迪安/纳威”，省姓。
  11. [75] EXTRA granger — 译者纠正英文笔误：EN “Miss Grant?”→ ZH “格兰杰小姐？”（应为 Granger）。
  12. [79] EXTRA binns — 译者补名：EN “He looked dimly”→ ZH 点出宾斯教授。
  13. [82] EXTRA binns — 同上（EN “He paused”→ ZH “宾斯教授停顿下来”）。
  14. [87] MISS slytherin — “The story goes that Slytherin...” 句在 88 块；另 r=0.54（EN87 长，ZH 简）。
  15. [96] MISS hogwarts — 译者省译：“a long succession of Hogwarts headmasters”→“这么多的历届男女校长”，略去霍格沃茨。
  16. [97] MISS binns — 译者省去 “snapped Professor Binns” 标签。
  17. [103] MISS sorting hat — 分院帽句跨 103/104，F10 切分后主体在 104 块（见长句跨块）。
  18. [104] EXTRA sorting hat — 同上（u268b 在 104 块）。
  19. [106] EXTRA colin creevey, creevey — 英文笔误 “Colin Creevy”（应为 Creevey），ZH 有“科林克里维”。
  20. [108] EXTRA finch-fletchley, justin finch-fletchley — 英文断字 “Finch-Fletch ley”，ZH 有“贾斯廷芬列里”。
  21. [110] EXTRA mrs. norris, norris — F18 切分后 u293a 在 110 块（含“洛丽丝夫人”），EN110 未及写出 Mrs. Norris（名字在 EN111 开头）。
  22. [111] MISS mrs. norris, norris — u293b 用代词“它”指洛丽丝夫人。
  23. [153] MISS ron — 译者省去 “said Ron” 标签（名字在 154 块首句）。
  24. [154] EXTRA ron — “罗恩说道”附于 154 块首句。
  25. [162] MISS slytherin — “What if we were stuck looking like three of the Slytherins...” 句整句归 161 块（见长句跨块）。
- 长句跨块：13 处（10 处切分 + 3 处整句归属）：
  - 切分（中文长句按从句切开，分属两块；拼接与原文逐字相等）：22/23 块（“但我们确实遇到了一系列的疑点。”）、34/35 块（“我可以一边做梦一边配制曼德拉草复活药剂——”）、44/45 块（“他嫉妒啊。”）、57/58 块（“赫敏写了四英尺七英寸，而且她的字写得很小很小。”）、86/87 块（“但是，这些纯粹的事实却被关于密室的古怪传说掩盖了。”）、90/91 块（“宾斯教授显得微微有些恼火。”）、101/102 块（“但我不知道是他想出了这套纯血统的鬼话。”）、103/104 块（“当初分院帽曾非常认真地考虑要把他放在斯莱特林。”）、110/111 块（“这使我想到，攻击它的那个家伙恐怕不是——哦——不是人类。”）、162/163 块（“可是很难弄到配方。”）。
  - 整句归属（英文一句跨两块，中文整句归内容大头所在块）：101/102 块（走廊句“这时已经下课了……”内容属 101，译者把 “as they fought their way through the teeming corridors...” 从句移到了段末，连续性所迫留 102）、136/137 块（溅水句“把水花溅到他们身上，然后就不见了”归 136；137 块只剩“从她沉闷的抽泣声听来……”）、161/162 块（斯莱特林句“如果我们变成了三个斯莱特林，永远变不回来了怎么办？”归 161）。
- 仍不确定的块：无。
- 备注：
  - 译注：本章无译注。
  - EPUB 错字：“罗愚”（应为罗恩；全书仅 1 次）。
  - 专名以中文原文为准：“帕尔提”1 次（对照表“帕瓦蒂”0 次）；“纯种”4 次与“纯血统”1 次并用。
  - 英文源文本问题（不得改英文）：“Miss Grant?” 应为 Granger、“Colin Creevy” 应为 Creevey、“Mo ste Pot ente Potions” 断字。
  - 方法：与第一本 ch1 一致的内容归属法 + DP 初排 + 人工逐块审校。DP 总代价 -535.8，R=0.3564；草稿标记 37/167 块，边界置信度检查 39/166 个边界，均已逐条核对；人工修正 14 处移动 + 10 处切分（`work/finalize_ch.py`）。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 5 处，未改 5 项。改后本章中文总字数 10551（修正前 EPUB 字数 10551，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk48 | 嘻 → 嬉 | When Filch wasn't guarding the scene of the crime, he was skulking red-eyed through the corridors, lunging out at unsusp |
| blk60 | 愚 → 恩 | Harry told Ron about Justin Finch-Fletchley running away from him. "Dunno why you care. I thought he was a bit of an idi |
| blk72 | 放 → 滑 | Dean Thomas, who had been sitting with his mouth hanging open, gazing out of the window, jerked out of his trance; Laven |
| blk94 | 两 → 西 | "I tell you, the thing does not exist," said Professor Binns, shuffling his notes. "There is no Chamber and no monster." |
| blk98 | 佯 → 样 | "I repeat, if the likes of Dumbledore —" |

### 未改清单
- blk3 “急煎煎”：英文 stepped forward eagerly；“急煎煎”为旧白话表焦急的叠音词，属译者文言用词；与“急匆匆”既不同音也不同形，无法证为错字。
- blk42 “玩艺儿”：“玩艺儿”为“玩意儿”的合法口语变体，非错字。
- blk54 “贾斯廷·芬列里（与 blk60、blk108“贾斯廷芬列里”不一致）”：全书带间隔号 3 次、不带 5 次，多数形式为不带；无法确认哪一处是错字；英文无法确认标点形式，不改。
- blk97 “帕尔提佩蒂尔（对照表作“帕瓦蒂”）”：对齐报告已判定以中文原文“帕尔提”为准，非错字。
- blk97 “彭妮费瑟小姐”：英文 Miss Pennyfeather，译名正确，非错字。
