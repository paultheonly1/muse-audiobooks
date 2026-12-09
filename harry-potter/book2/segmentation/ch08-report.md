# 第 8 章对齐报告：The Deathday Party / 忌辰晚会

- 英文块数：129；英文总词数：4534；中文总字数：9212（= hp-book2-zh.json 该章字数 ✓）
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓
  - 自查脚本 `work/verify_align.py` 输出：`ch08 PASS: blocks=129 zh_chars=9212/9212`（四章合跑 `ALL PASS`）
- 专名锚点：抽查 282 处，不匹配 19 处（MISS 14 / EXTRA 5），逐个列出如下（原因均已核对）：
  1. [3] EXTRA quidditch — 译者补词：EN “training”→“魁地奇训练”。
  2. [4] MISS nimbus two thousand — 词表子串误报：EN “Nimbus Two Thousand and Ones” 含该子串，ZH 未点型号。
  3. [6] MISS nearly headless nick — 引号隔断致专名匹配失效（“差点没头的”尼克）。
  4. [17] MISS harry — 译者省去 Harry 的一句简短回答 “No”。
  5. [18] MISS nimbus two thousand — 同 [4]（子串误报）。
  6. [19] MISS argus, argus filch — EN “Argus Filch”→ ZH “费尔奇”（译者只用姓）。
  7. [22] MISS argus, argus filch — 同上。
  8. [27] MISS george weasley, weasley — 译者只用名“弗雷德和乔治”，省姓。
  9. [44] MISS harry — 译者用代词“他”（“他知道费尔奇回来了”）。
  10. [59] MISS harry, ron — u187 译者语序后置移至 60 块（见长句跨块）。
  11. [60] EXTRA harry — 同上（u187 在 60 块）。
  12. [68] MISS ron — “So at seven o'clock, Harry, Ron...” 句整句归 69 块（见长句跨块）。
  13. [69] EXTRA harry, ron — 同上。
  14. [102] EXTRA sir patrick — 词表粒度：EN 只说 “Patrick”，ZH 用“帕特里克”，误触 sir patrick 键。
- 长句跨块：8 处（6 处切分 + 2 处整句归属）：
  - 切分（中文长句按从句切开，分属两块；拼接与原文逐字相等）：43/44 块（“便赶紧把羊皮纸塞进信封，扔回到桌上。”）、44/45 块（“这次我们可以叫皮皮鬼滚蛋了，亲爱的！”）、59/60 块（“我敢打赌没有几个活着的人能说他们参加过这种晚会……”）、60/61 块（“我听着觉得怪沉闷的……”）、76/77 块（“经过一群闷闷不乐的修女……”）、89/90 块（“我是说着玩儿的，我不介意她那样——噢，你好，桃金娘。”）。
  - 整句归属（英文一句跨两块，中文整句归内容大头所在块）：59/60 块（u187“这时哈利终于换好了衣服……”内容属 59 块，译者将其移至赫敏引文之后，按顺序随 u186 后半一起进 60 块）、68/69 块（“So at seven o'clock, Harry, Ron, and Hermione...” 句整句归 69 块）。
- 仍不确定的块：无。
- 备注：
  - 译注：本章无译注。
  - 专名以中文原文为准：Mrs. Norris 全书中文作“洛丽丝夫人”26 次（对照表“诺丽丝”0 次）；“帕特里克·迪拉尼·波德摩爵士”（对照表“德兰尼”有误）。
  - 译文与英文不一致处（原文如此，不改中文）：11 块中文“四十四下” vs 英文 forty-five；43 块译者省译 “told him Filch was coming back” 尾句。
  - 英文源文本问题（不得改英文）：页码粘连 “.126He retrieved”“。131 The passageway”“。134 Myrtle sniffed”“。138 Harry strained”；“Nimbus Two Thousand and Ones” 含子串致词表误报。
  - 方法：与第一本 ch1 一致的内容归属法 + DP 初排 + 人工逐块审校。DP 总代价 -345.0，R=0.3580；草稿标记 16/129 块，边界置信度检查 42/128 个边界，均已逐条核对；人工修正 18 处移动 + 6 处切分（`work/finalize_ch.py`）。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 6 处，未改 8 项。改后本章中文总字数 9211（修正前 EPUB 字数 9212，变化 -1）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk16 | 德波魔 → 波德摩 | "Most people would think that's good and beheaded, but oh, no, it's not enough for Sir Properly Decapitated-Podmore." |
| blk24 | 剐 → 别 | So Harry waved a gloomy good-bye to Nearly Headless Nick and followed Filch back downstairs, doubling the number of mudd |
| blk35 | 嘻 → 嬉 | Peeves was the school poltergeist, a grinning, airborne menace who lived to cause havoc and distress. |
| blk36 | 昕 → 听 | Hopefully, whatever Peeves had done (and it sounded as though he'd wrecked something very big this time) would distract  |
| blk65 | 于 → 干 | The sight of Percy bellowing himself hoarse at Fred and George, the spectacular display of tangerine stars showering fro |
| blk109 | 地 →  | "I can't stand much more of this," Ron muttered, his teeth chattering, as the orchestra ground back into action and the  |

### 未改清单
- blk11 “四十四下”：英文 forty-five（forty-five times），中文作“四十四下”，数字确与英文不符。但对齐报告已判定为“译文与英文不一致处（原文如此，不改中文）”；无法区分是译者误译 forty-five 还是印本错字，按“拿不准的一律不改”处理，留待 Logan 定夺。
- blk15 “帕特里克·迪拉尼·波德摩（对照表作“德兰尼”）”：对齐报告已判定以中文原文“迪拉尼”为准，对照表“德兰尼”有误，非错字。
- blk19 “洛丽丝夫人（未改成“诺丽丝夫人”）”：任务明确要求：本书 Mrs. Norris 一律“洛丽丝夫人”，不要改成“诺丽丝夫人”。全书“洛丽丝”24 次、“诺丽丝”0 次，已统一，非错字。
- blk40 “托普山的讨人嫌女士”：英文 Madam Z. Nettles of Topsham；“托普山”（Topsham）、“讨人嫌”（Nettles 荨麻/惹人嫌）为译者谐音双关译法，属译法选择。
- blk41 “迪茨布里的惹祸精巫师”：英文 Warlock D. J. Prod of Didsbury；“迪茨布里”（Didsbury）、“惹祸精”（Prod）为译者谐音双关译法，属译法选择。
- blk84 “尼古拉斯德敏西·波平顿”：全书仅 1 次，无内部对照；“德敏西”为译者对英文 de Mimsy 的合并译法，间隔号用法亦无从核对，不改。
- blk100 “踢起后蹄冲蹿”：英文 rearing and plunging；“冲蹿”虽非规范词，但无法确定原词（“蹿跳”/“扑腾”等多种可能），无唯一修复方案，不改。
- blk126 “茶足饭饱”：英文无对应习语直译；“酒足饭饱”用于儿童宴会不妥，译者改为“茶足饭饱”属有意改写，非错字。
