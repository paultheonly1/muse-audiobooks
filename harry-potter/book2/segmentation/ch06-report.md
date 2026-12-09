# 第 6 章对齐报告：Gilderoy Lockhart / 吉德罗·洛哈特

- 英文块数：142；英文总词数：4629；中文总字数：8225（= hp-book2-zh.json 该章字数 ✓）
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓
  - 自查脚本 `work/verify_align.py` 输出：`ch06 PASS: blocks=142 zh_chars=8225/8225`（四章合跑 `ALL PASS`）
- 专名锚点：抽查 290 处，不匹配 18 处（MISS 11 / EXTRA 7），逐个列出如下（原因均已核对）：
  1. [10] MISS neville — “Open it, Neville urged” 的中文整句归 11 块（见长句跨块）。
  2. [11] EXTRA harry — u33 跨 11/12 块，整句归 11 块（见长句跨块）。
  3. [12] MISS harry — 同上；u33 后半（哈利反应）内容属 12 块英文。
  4. [29] EXTRA lockhart — 译者补名：EN “he called”→“洛哈特……喊道”。
  5. [39] MISS harry — “哈利呀，哈利呀，哈利”句整句归 40 块（见长句跨块）。
  6. [40] EXTRA harry — 同上。
  7. [48] MISS sprout — u116 跨 47/48 块整句归 47 块；48 块只剩“非常好，给格兰芬多加十分。”一句，标签省去。
  8. [49] EXTRA sprout — 斯普劳特标签移至 49 块（“斯普劳特教授说”附于曼德拉草句）。
  9. [58] MISS sprout — 译者用代词“她”。
  10. [63] EXTRA finch-fletchley, justin finch-fletchley — 英文断字 “Finch-Fletch ley”，ZH 有“贾斯廷芬列里”。
  11. [74] MISS ron — 译者用代词“他”。
  12. [82] MISS sorting hat — 译者意译：Sorting Hat→“分院仪式”。
  13. [85] MISS colin creevey, creevey — 译者只用名“科林”。
  14. [100] MISS colin — 第二次出现略去（“beaming at Colin”并入“招呼克里维”）。
  15. [108] EXTRA creevey — 英文断字 “Cree vey”，ZH 有“克里维”。
  16. [119] MISS lockhart — 译者用代词“他”。
- 长句跨块：13 处（9 处切分 + 4 处整句归属）：
  - 切分（中文长句按从句切开，分属两块；拼接与原文逐字相等）：25/26 块（“身边跟着吉德罗·洛哈特。”）、91/92 块（“闭嘴，马尔福。”）、96/97 块（“这比他家的房子还值钱呢。”）、100/101 块（“双人照，再合算不过了……”）、107/108 块（“你最好祈祷别让克里维遇见金妮……”）、110/111 块（“我不是靠微笑驱除万伦的女鬼的！”）、119/120 块（“可赫敏却全神贯注地聆听着……”）、121/122 块（“非常好！”）、135/136 块（“佩斯奇皮克西佩斯特诺米！”）。
  - 整句归属（英文一句跨两块，中文整句归内容大头所在块）：10/11 块（“Open it, Neville urged” 归 11 块）、11/12 块（纳威堵耳句归 11 块）、39/40 块（“哈利呀，哈利呀，哈利”归 40 块）、47/48 块（曼德拉草定义句归 47 块）。
- 仍不确定的块：93 块（EN 开头 “I don't want a foul scar right across my head, thanks.”；ZH 末句“我不信！”在英文中无对应译句，疑译者加语气；中文照原文保留在 93 块）。
- 备注：
  - 译注：本章译注 2 条（万伦、康沃尔郡），不进入正文。
  - 英文源文本问题（不得改英文）：63 块 “Finch-Fletch ley” 断字、108 块 “Cree vey” 断字、29 块 “doc tora” 断字、47 块含 “s1” 杂字符。
  - 方法：与第一本 ch1 一致的内容归属法 + DP 初排 + 人工逐块审校。DP 总代价 -412.0，R=0.3166；草稿标记 17/142 块，边界置信度检查 33/141 个边界，均已逐条核对；人工修正 12 处移动 + 9 处切分（`work/finalize_ch.py`）。
  - 词表：`align_ch.py` 加中文别名匹配（只影响评分与诊断，不改中文文本）；对照表错误以中文原文为准（如 Mrs. Norris 作“洛丽丝夫人”而非“诺丽丝”）。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 3 处，未改 5 项。改后本章中文总字数 8225（修正前 EPUB 字数 8225，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk40 | 持 → 特 | "Harry, Harry, Harry," said Lockhart, reaching out and grasping his shoulder. (blk39 英文句尾；该句横跨 blk39/40，中文整句归 blk40，见 ch |
| blk101 |  → 快 | Colin fumbled for his camera and took the picture as the bell rang behind them, signaling the start of afternoon classes |
| blk125 | 一 →  | Lockhart placed a hand on the cover. Dean and Seamus had stopped laughing now. Neville was cowering in his front row sea |

### 未改清单
- blk63 “ch06 blk63/65：“贾斯廷芬列里”（无间隔号）；同理 blk83“科林克里维”、blk119/127/155“西莫斐尼甘””：全书体例不统一但各有成例：“科林克里维”全书 9 次、从无带点写法，“西莫斐尼甘”7 次、从无带点写法；“贾斯廷芬列里”5 次、“贾斯廷·芬列里”3 次。英文只能确认人名本身，无法确认哪种写法是错字；按“译名统一用本书译法”不改。
- blk79 “ch06 blk79：“哈利连忙转换语题””：英文 “changing the subject”；“语题”非常用词，疑为“话题”之误，但“语/话”既不同音也不同形，无法确证为错字，且属译者措辞范畴，拿不准不改。
- blk82 “ch06 blk82：Sorting Hat 译作“分院仪式””：译者意译（ch06 报告已注明），非错字；不按其他版本改译法。
- blk93 “ch06 blk93：“我不信！””：英文中无对应句，疑为译者加语气（ch06 报告“仍不确定的块”已注明）；属译者增文，不是错字，删除增文不在“只改错字”授权内，不改。
- blk116 “ch06 blk114–116：测验题号 1、2、3 后直接跳到 54”：英文原文即为 1、2、3……54，是原著的笑点（洛哈特的测验只有 54 题却从第 3 题跳到第 54 题），与英文一致，非错字。
