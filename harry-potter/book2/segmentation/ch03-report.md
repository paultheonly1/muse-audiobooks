# 第 3 章对齐报告：The Burrow / 陋居
- 英文块数：141；英文总词数：4575；中文总字数：7900（= hp-book2-zh.json 该章字数 ✓）；中文元素 362 个，每块 1–6 个
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓ / meta ✓ / patch 一致 ✓
- 自查脚本：`work/verify_align_ch.py`
  ```
  ch3: blocks=141 en_words=4575 zh=7900/7900 elements=362 per-block 1-6 | total=PASS concat=PASS noempty=PASS en=PASS idx=PASS meta=PASS patch=PASS => ALL PASS
  ```
- 专名锚点：抽查 267 处，不匹配 8 处（逐个列出，全部有明确原因，非错位）
  - blk2 George：英文 "asked George" 被译者并入 "罗恩说"（"怎么样，哈利？怎么回事？"罗恩说），George 之名略去
  - blk6 Hogwarts：英文 "tell them at Hogwarts" 译作"跟学校说"
  - blk13 Hogwarts：英文 "my Hogwarts stuff" 译作"可我上学的东西"
  - blk28 Harry：英文 "He rolled down the window…" 所在句译作"他摇下车窗"，代词
  - blk40 Dursley：英文 "Dudley Dursley" 译作"达力"，省去姓氏
  - blk91 Weasley：英文 "said Mrs. Weasley" 在 blk92 句首"韦斯莱夫人说"中（跨块）
  - blk93 Weasley：英文 "Mrs. Weasley's book" 译作"那本书"
  - blk126 Harry：英文 "to Harry's house" 译作"哈列家"（中文原文如此，疑为"哈利"之误，未改）
  - 反向核对 1 处误报：blk63 "斑斑"为"锈迹斑斑"的子串，非人名 Scabbers。
- 长句跨块：5 处
  - 切分 4 处：blk18/19、blk80/81（"亚瑟和我也为你担心"句）、blk107/108（地精句）、blk138/139（"比不上你在麻瓜家的那间"句），均为逗号切分，前半以逗号收尾
  - 跨块整句 1 处：blk27/28（"他摇下车窗"句整句归 blk28，句首对应 blk27 尾的 "He rolled down the window"）
- 仍不确定的块：
  - blk108：地精句逗号切分，前半以逗号收尾，读感上 blk107 以逗号结束；备选是整句归 blk107，则 blk108 为空（不可行），故切分是唯一选择，复核切分点即可。
  - blk126："哈列"疑为中文原文错字，需与 EPUB 核对；本次按原文保留，未改。
- 备注：
  - 方法：同第 1 章；人工调整 14 处块边界。
  - 脚注 1 条（不进入正文）："“查德里火炮队”的英文是两个以C开头的单词。"，对应 blk128 "查德里火炮队"。
  - 另：blk140 "best house" 译作"最好的房间"（译者原文如此，未改）。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 3 处，未改 4 项。改后本章中文总字数 7900（修正前 EPUB 字数 7900，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk31 | 它 → 他 | "So - what's the story, Harry?" said Ron impatiently. "What's been happening?" Harry told them all about Dobby, the warn |
| blk65 | 搂 → 楼 | They got out of the car. "Now, we'll go upstairs really quietly," said Fred, "and wait for Mum to call us for breakfast  |
| blk126 | 列 → 利 | "Your sons flew that car to Harry's house and back last night." shouted Mrs. Weasley. "What have you got to say about th |

### 未改清单
- blk31 “（已核查）Mrs. Norris 相关：本组第1–3章无 Mrs. Norris 出场，无“洛丽丝/诺丽丝”出现”：本组三章中 Mrs. Norris 未出场，无需处理；任务提醒“本书一律‘洛丽丝夫人’”已记录，供后续章节组执行。
- blk78 “塞蒂娜沃贝克（缺间隔号）”：总协调复核后撤回第1组提案：全书人名间隔号本就不统一（奥利弗伍德3:1、贾斯廷芬列里5:3、西莫斐尼甘7:0、科林克里维9:0均无间隔号），英文无法判定标点形式，属风格问题；与其他组对同类情况的处理一致。
- blk99 “玩艺儿（“麻瓜以为是地精的那种玩艺儿”）”：全书 10 处均作“玩艺儿”，无一处作“玩意儿”，系译者一贯用法；口语中“玩艺儿”可指小物件，英文 those things 亦无法唯一确定应为“玩意儿”。不改。
- blk140 “最好的房间（英文 This is the best house I've ever been in）”：house 译作“房间”欠准（应为“房子”），但属于译法偏差，非错字；“房间”本身成词成义。按“只改错字，不改译法”，不改。第3章报告亦已注明“译者原文如此，未改”。
