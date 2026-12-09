# 第 13 章对齐报告：The Very Secret Diary / 绝密日记
- 英文块数：173；英文总词数：5557；中文总字数：10944（= hp-book2-zh.json 该章字数 ✓）
- 中文元素（zh 数组元素）：422 个，每块 1–5 句
- 核验：中文总字数 ✓ / 逐字拼接 ✓ / 无空块 ✓ / en 一致 ✓ / idx 连续 ✓ / meta ✓ / patch 一致 ✓
  （自查：`python3 work/verify_align.py 13`；另跑 `work/verify_anchors_ch10_13.py` 做专名核对）
- 专名锚点：逐块核对全部专名锚点；本块缺失 1 处，有明确原因：
  - 9 块“格兰芬多”：英文 “toward Gryffindor Tower” 译作“开始上楼到城堡去”，译者意译，块内无“格兰芬多”三字，但内容已对上（罗恩问洛哈特是不是最会溜须拍马的人），无错位
  - 其余简称/意译均已核对无误：Mrs. Norris → “洛丽丝夫人”（中文原文如此）；Muggle-born → “麻瓜血统”（37 块）、“麻瓜生的”（138 块）；O.W.L.s → “普通巫师考试”（42 块，省“等级”）；Slytherin → “斯菜特林”（46 块，原文错字）；T. M. Riddle → “汤里德尔”（46、54 块，原文如此）；Skele-Gro → “烈性酒”（74 块，意译）；hospital wing → “出院”（38 块，赫敏出院）
- 长句跨块：切分 0 处
  - 整句归属 ◐（中文整句跨两块英文，放在内容较多的一块）：54 块（里德尔朋友句，“就仿佛里德尔是他小时候的一个朋友”对应英文 55 块开头）
- 人工修正：DP 初对齐后逐块复核，修正 8 处（句移动）：13–15 块（费尔奇脚步声/洛丽丝夫人遇袭地）、92–93 块（古灵阁金子句）、103–109 块（日记墨水链）
- 仍不确定的块（逐个列出）：
  - 9 块：见上，格兰芬多塔楼意译为“城堡”，锚点无法验证；内容归属无疑问
  - 54 块：里德尔朋友句整句在 54 块；备选是在“就仿佛里德尔是他小时候的一个朋友”前切分
- 备注：
  - 译注：本章 footnote1“T M代表两个名字，T是汤姆，M是马沃罗。”对应 31 块 “T M.里德尔”，按简报不进入正文块
  - 中文原文错字/写法照录，未改：如 “哈和”（31 块，哈利）、“汤里德尔”、“斯菜特林”、“哈利水向”（19 块，走向）、“癜蛤蟆”（105 块）与“癞蛤蟆”（92 块）前后写法不一致
  - 英文原文粘连/缺字未动：如 “sma rmiest”、“kno wT. M. Riddle”、“glug ged”、“Itwas”
  - 方法：与第 10 章同（按句切分 → DP 分区 → 人工逐块复核）；两种权重下的 DP 结果在本章 14–30、100–111 块有分歧，已逐块人工核对定稿

## 中文错字修正记录（2026-12-08，总协调）
Logan 授权：对照英文原文确认的错字改过来，只改错字，不改译法。本章改了 7 处，未改 5 项。改后本章中文总字数 10942（修正前 EPUB 字数 10944，变化 -2）。英文一个字未动。
### 已修正
| 块 | 原文 → 改后 | 英文依据 |
|---|---|---|
| blk2 | 体息 →  | "If I'd sprouted whiskers, I'd take a break from work," said Ron. |
| blk19 | 水 → 走 | Harry waded across to her stall and said, "Why would I throw something at you?" |
| blk31 | 和 → 利 | He opened it eagerly. On the first page he could just make out the name "T. M. Riddle" in smudged ink. |
| blk46 | 菜 → 莱 | Well, what if Riddle got his special award for catching the Heir of Slytherin? |
| blk105 | 癜 → 癞 | he didn't think he could stand Fred and George singing, "His eyes are as green as a fresh pickled toad" one more time |
| blk157 | 昕 → 听 | Harry tiptoeing behind him, forgetting that he couldn't be heard. |
| blk158 | 活 → 话 | Harry heard a door creak open, and then someone speaking in a hoarse whisper. |

### 未改清单
- blk23 “我看不见得”：英文为 “What a lovely game, I don't think!”；“我看不见得”可解析为“我看，未必（是可爱的游戏）”，语义可通，疑似译者口语化反讽，英文无法锁定原定措辞，不改。
- blk39 “汤里德尔”：英文此处为缩写 T. M. Riddle。全书凡英文拼出 Tom Riddle 处中文一律作“汤姆·里德尔”（8处），但缩写处译者处理本就不统一：blk31 保留拉丁字母“T M.里德尔”，blk32 只写“里德尔”，blk39/46/54 三处作“汤里德尔”——三处与英文缩写完全对应，无法排除是译者对缩写名的省写（汤=T首字）；缺字说（脱落“姆·”）与省写说各有依据，且本书脚注已说明“T是汤姆，M是马沃罗”，读者不会误认。存疑不改。
- blk46 “汤里德尔”：同 blk39：英文为缩写 T. M. Riddle，译者缩写处理不统一，省写与缺字两种解释都成立，存疑不改。本块另一处“斯菜特林”已确认是错字并列入修正。
- blk54 “汤里德尔”：同 blk39：英文为缩写 T. M. Riddle，译者缩写处理不统一，省写与缺字两种解释都成立，存疑不改。
- blk92 “乌黑潇洒”：英文为 “His hair is as dark as a blackboard. I wish he was mine, he's really divine”；句中“帅气”已译 divine，“潇洒”形容头发虽别扭，但无法从英文确定原定措辞（或为译者自由发挥），不改。
