# 第 4 章对齐报告：At Flourish and Blotts / 在丽痕书店
- 英文块数：180；英文总词数：5861；中文总字数：10536（= hp-book2-zh.json 该章字数 ✓）；中文元素 469 个，每块 1–6 个
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓ / meta ✓ / patch 一致 ✓
- 自查脚本：`python3 work/verify_ch04.py`（另有总协调脚本 `python3 work/verify_align.py 4`）
  ```
  ch04 PASS: blocks=180 zh_chars=10536/10536
  ALL PASS
  ```

## 本次修正说明
- 原因：总协调英文清洗 fix #2 / fix #3 后重新切块，本章块文件由 179 块变为 180 块；旧对齐（179 块，中文内容本身正确）按新块边界重分，中文句子清单不变，总字数仍 10536，逐字拼接仍等于中文第 4 章原文。
- fix #2 的 ",5 s" 删除与 blk117–119 重组：旧 blk117 开头的垃圾段落 ",5 s" 被删（无中文对应，删后不影响中文）；新 blk118 = 旧 blk117 去掉 ",5 s" 后的内容 + 旧 blk118 开头的 "Molly, look!\""，新 blk119 = 旧 blk118 余下部分；中文随之重分：新 blk118 得旧 blk117 的 4 句 + 旧 blk118 首句"莫丽，你瞧！”"（共 5 句，恰好收束旧 blk117 中文第 2 句打开的引号），新 blk119 得旧 blk118 后 3 句。
- **简报未提及的一处边界变化（实测发现）**：旧 blk42 在重新切块时一分为二——新 blk42 只含首句 "He took a pinch … threw the powder into the flames."，新 blk43 为后半 "With a roar … and vanished."；中文按句切分：新 blk42 得旧 blk42 首句"他从花盆里捏起一撮亮晶晶的粉末，走到火炉前，把粉末丢进火焰里。"，新 blk43 得后 3 句。**块数 179→180 的 +1 正来自这次拆分**，",5 s" 删除本身是 2 块→2 块、块数不变。
- idx 整体 +1 的起点：因 blk42 拆分，从新 blk43 起新 idx = 旧 idx +1（至新 blk179 = 旧 blk178）；简报所说"从新 idx120 起 +1"在此范围内成立，但 +1 实际从新 blk43 即已开始。
- fix #2 / fix #3 的块内英文修正（不改边界，中文复用），共 15 处：
  - fix #2：blk42 "upto"→"up to"、blk93（旧 blk92）"todo"→"to do"
  - fix #3：blk1 "thefirst"→"the first"、blk7 "underthe"→"under the"、blk22 "allright"→"all right"、blk28 "buthe"→"but he"、blk29 "sofar"→"so far"、blk46（旧 blk45）"toF loo"→"to Floo"、blk47（旧 blk46）"itwas"→"it was"、blk55（旧 blk54）"hewas"→"he was"、blk99（旧 blk98）"DiagonAl ley"→"Diagon Alley"、blk129（旧 blk128）"Chu dl ey"→"Chudley"、blk150（旧 blk149）"morethan"→"more than"、blk158（旧 blk157）"forall"→"for all"、blk173（旧 blk172）"thestreet"→"the street"
- 英文总词数 5853→5861（+8）：脱胶拆词 +12（thefirst、underthe、allright、buthe、sofar、upto、itwas、hewas、todo、morethan、forall、thestreet 各 +1），"Chu dl ey"→"Chudley" −2，",5 s" 删除 −2。
- 其余 176 块中文照旧复用（仅 idx 平移）；全部 180 块的 en 换成新块文本。

## 专名锚点
- 承接原报告：抽查 435 处，原不匹配 13 处（均有明确原因，非错位），编号随 idx+1 平移后不变：
  - blk11 Gilderoy / Lockhart：中文原文未译书单（仅"二年级学生要读："一句），见备注
  - blk12 Gilderoy / Lockhart：同上，"二年级学生要读："在 blk12，书名在中文中无对应内容
  - blk17 Hogwarts：英文 "Hogwarts prefect badge" 译作"监督生的徽章"
  - blk38 Ron：英文 "said Ron suddenly" 在 blk39 句首"罗恩突然说"中（跨块）
  - blk60 Draco：英文 "Draco's father" 的"德拉科"在 blk59 句中（"其中一个是哈利此刻最不想遇到的人：德拉科·马尔福"）
  - blk65 Potter：英文 "wonderful Potter" 在 blk66 "了不起的哈利·波特"中（跨块）
  - blk81 Borgin：英文 "said Mr. Borgin" 在 blk80 切分句前半中（跨块）
  - blk89 Harry：英文 "Harry stared around" 译作"他把破眼镜摁在眼睛上，往四下里张望"，代词
  - blk96 Hogwarts：英文 "Hogwarts gamekeeper" 译作"狩猎场看守"
  - blk117 Lucius：英文 "Lucius Malfoy" 译作"马尔福"
  - blk128 Harry：切分句前半在 blk127（"哈利兜里"）
  - blk159 Ginny：英文 "as red as Ginny" 译作"涨红了脸"，比较略去
  - blk164 Malfoy：英文 "Mr. Malfoy said" 的叙述略去，"马尔福"在 blk165
- 本次改动块核对（全部通过）：
  - blk42：glittering powder→"亮晶晶的粉末" ✓；flowerpot→"花盆" ✓；flames→"火焰" ✓
  - blk43：Diagon Alley→"对角巷" ✓；Fred→"弗雷德" ✓
  - blk118：Muggles→"麻瓜" ✓；Mr. Weasley→"韦斯莱先生" ✓；Muggle money→"麻瓜货币" ✓；Molly→"莫丽" ✓
  - blk119：ten pound notes→"十英镑的钞票" ✓；Mr. Granger→"格兰杰先生" ✓；Ron→"罗恩" ✓；Hermione→"赫敏" ✓；Gringotts goblin→"古灵阁小妖" ✓
- 上轮改动块（blk23/24）核对不变：blk23 Diagon Alley→"对角巷"、London→"伦敦"、Hermione→"赫敏" ✓；blk24 Mrs. Weasley→"韦斯莱夫人" ✓。
- 本次消除 2 处（随英文脱胶修复）：反向核对中原 blk23 "对角巷"（英文曾作 "Diago n Alley"）、blk46 "飞路粉"（英文曾作 "F loo powder"）现已与英文一致。
- 反向核对余 3 处不变：blk15 吉德罗（"Lockhart's books" 译作全名"吉德罗·洛哈特的书"）；blk56、blk130 "斑斑"分别为"血迹斑斑"/"药渍斑斑"的子串，非人名。
- 需注明的一处：blk23 中文句"尽快把你们的情况告诉我，好友，赫敏。"同时含 blk23 英文 "Let me know what's happening…" 的内容与 blk24 英文署名 "Love from Hermione" 的"赫敏"；中文句不可拆分，整句归开头块 blk23（见长句跨块）。

## 长句跨块：14 处
- 切分 12 处（编号随 idx+1 平移，内容不变）：blk14/15、29/30、30/31、58/59、63/64、67/68、78/79、80/81、100/101、116/117、127/128、177/178，均为逗号切分，前半以逗号收尾
- 跨块整句 2 处：
  - blk23/24（上轮新增）："尽快把你们的情况告诉我，好友，赫敏。"整句归 blk23，句尾"赫敏"对应 blk24 英文署名 "Love from Hermione"；中文句不可拆分
  - blk65/66（原有）："所有的人都觉得他那么优秀"句整句归 blk66，句首 "“……" 对应 blk65 的引文开头
- 本次新增 blk42/43、blk118/119 均为整句切分，不新增跨块长句：blk42/43 在英文句号处切分，中文第 1 句与后 3 句界限清晰；blk118/119 在 "Molly, look!\"" 后切分，中文句"莫丽，你瞧！”"恰好收束 blk118 内打开的引号。

## 仍不确定的块
- blk30/31/32：O.W.L.s 链——三次切分/移动（"他最近很反常"、"O.W.Ls代表普通巫师等级考试"、"看到哈利不解的表情，乔治解释说"），本章边界最复杂的一处，建议复核。
- blk58：切分后仅剩逗号片段 24 字（"鼻子还火辣辣地痛，哈利迅速轻手轻脚地向门口走去，"），英文块较长；备选是整句归 blk59，则 blk58 为空（不可行）。
- blk11/12：书单缺失不是对齐不确定，是中文原文缺失（见备注）。
- 本次改动的 blk23/24 不列入不确定：署名句整句归开头块已有明确处理（见上），锚点核对通过。
- 本次改动的 blk42/43、blk118/119 不列入不确定：均为整句切分，专名锚点逐项核对通过（见上）。

## 备注
- 方法：同第 1 章；本次仅 blk42、blk118/119 重分，其余复用原对齐（原人工调整 21 处块边界不变），全部中文句子按原顺序逐句消费、无一增删改。
- 重要——书单未译（不变）：中文原文第 6 段仅"二年级学生要读："，7 本洛哈特著作书名（《标准咒语》《与女鬼决裂》等）未译出；故 blk11 得"信里还列出了他这一年要用的新书的书单。"，blk12 得"二年级学生要读："，两块英文书名无中文对应。中文无删改，此为原文状况。
- 英文脱胶空格已修：本次新块已修正上轮的 "Diago n Alley"（blk23）、"F loo powder"（blk46）及本轮 fix #2/#3 的 15 处（见本次修正说明）；原报告"英文原文脱胶空格未改"一条作废。
- 中文原文 "愉决地"（blk127，疑为"愉快地"之误）按原文保留，未改。
- 脚注：本章无。

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 2 处，未改 4 项。改后本章中文总字数 10536（修正前 EPUB 字数 10536，变化 +0）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk36 | 成 → 咸 | After a quick half a dozen bacon sandwiches each, they pulled on their coats and Mrs. Weasley took a flowerpot off the k |
| blk127 | 决 → 快 | The bag of gold, silver, and bronze jangling cheerfully in Harry's pocket, clamoring to be spent. |

### 未改清单
- blk11 “ch04 blk11/12：洛哈特 7 本著作书单未译（中文仅“二年级学生要读：”一句）”：内容缺失，不是错字；超出“只改错字”范围。ch04 报告备注已注明为原文状况。
- blk40 “ch04 blk40：“有电梯子吗？””：英文为韦斯莱先生误读的 “escapat ors”（escalators 的讹读）；“电梯子”是译者对该讹读的口语化处理，属译法/风格选择，无法凭英文确认为错字。
- blk109 “ch04 blk109："罗恩问。（半角直引号）”：EPUB 源文本即为半角直引号（全书 ch4–6 仅此 1 处，其余均为全角弯引号），属标点/排版问题，英文原文无法佐证其为错字，且超出“只改错字”范围；建议排版层统一处理，不在此处改。
- blk134 “ch04 blk134：“今日下午12：30－4：30””：与英文 “12:30 p.m. to 4:30 p.m.” 一致；全角冒号与连接号为本书排版体例，非错字。
