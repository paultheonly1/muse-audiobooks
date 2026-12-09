# LOTR〈魔戒同盟〉歌集 MANIFEST

生成日期：2026-12-09。只做准备：数据 + 音频，未改读书空间，未上传。
旁白：Seasoned Walnut（`Narrator=avocado_v2:qvd_02331`），speed 100。
共 **42 首**，**736 行**，音频总时长 **32:25**（1945.9 秒），42 个 MP3 全部通过 ffprobe + volumedetect 核实（非空、有时长、真实有声，mean volume −19.0 ~ −24.1 dB）。

## 数据来源与核对

- 英文逐字来源：`workspace/lotr-fellowship/{prologue,ch1..ch22}_reading_data.json` 的块 + `chN_paragraphs.txt`（每行原文占一个 `[n]` 编号）；`text_en` 按段落号逐行拼接，行间换行符分隔。
- 中文逐字来源：同一批阅读数据块的 `zh` 字段，逐字拼接（每项一行）。
- 逐字核对：全部 42 首的 `text_en` 与英文 EPUB（`2813717F-E50F-403E-8751-6097EC32C026-The Fellowship of the Ring.epub`）逐行比对，**42/42 逐字一致且连续出现**（含标点、重音符号、省略号）。
- 分组规则：连续的诗歌块合并成一首；散文隔开即分首；散文对话里的谜语不收。
- 无歌曲章节：序章、第 1 章、第 17 章、第 21 章、第 22 章（逐块排查后确认无正文诗歌）。

## 特殊处理（混合块：只取其中诗行，散文部分排除）

- song-20（第 8 章，块 37）：只取段落 51（`Come, Tom Bombadil, for our need is near us!`），段落 52 散文排除；中文只取该块 zh 第 1 项。
- song-21（第 8 章，块 39）：只取段落 55–56，段落 57 散文排除；中文只取该块 zh 第 1 项。
- song-24（第 8 章，块 59）：只取段落 81（`Hey! now! Come hoy now! Whither do you wander?`），段落 80 散文排除；中文只取该块 zh 第 2 项。
- song-31（第 13 章，块 191）：只取段落 288–291（辛达林语 4 行），段落 292 散文排除；中文取该块 zh 中脚注 `[14]` 之前的辛达林原文部分（原文未译，保持原样，含源数据空格粘连原貌）。
- song-34（第 14 章，块 117）：只取段落 135（黑语魔戒铭文），段落 136 散文排除；中文取该块 zh 中脚注 `[3]` 之前的黑语原文部分（保持原样，含源数据空格粘连原貌）。EPUB 中该铭文为单个缩进段落，故 `text_en` 为一行。
- song-17 / song-18（第 7 章）：书中为汤姆同一首歌，中间隔了散文块 26（`He opened his eyes and looked at them…`），按“散文隔开即分首”规则记为两首，此处注明。
- song-01 / song-02（第 2 章）：甘道夫先引戒指上的两行火字（块 73），再由散文引出并全文背诵魔戒之诗（块 75–79），按规则记为两首。
- song-26（第 10 章）与 song-33（第 14 章）为同一首《斯特莱德之谜》，两次出现分别收录。
- song-16（第 7 章）与 song-21（第 8 章）均为汤姆叠句 `Old Tom Bombadil is a merry fellow`，两次出现分别收录。

## 被拒 / 绕过记录

- **最终成功的一轮中，没有任何一首被语言检测拒绝。**辛达林语（song-31《A Elbereth Gilthoniel》）、黑语（song-34 魔戒铭文）、昆雅语（song-42《Namárië》）均按原文一次合成通过，未用去重音拼写。
- 第一轮批量合成中，song-17~42 曾连续失败（日志记为“原文与去重音均被拒”）。事后查明为**运行环境重启期间的临时故障**，与语言检测无关：重启后单首重测 song-17 立即通过；随后整批重跑 26 首全部一次通过。该轮的失败记录已作废，未记入 songs.json（`tts_notes` 全空）。
- 备用绕法（本次未启用，留档备用）：去重音拼写（如 Lúthien → Luthien，保持发音）；或整首合成后按静默处切分。
- TTS 全程一次只跑一个（另一路也在用 TTS），未并行。

## 曲目一览

| # | 标题 | 章节 | 块号 | 行数 | 时长 | 音频 | 结果 |
|---|---|---|---|---|---|---|------|
| song-01 | One Ring to rule them all, One Ring to find them, | 第 2 章 | 73 | 2 | 0:07 | `song-01.mp3` | ok |
| song-02 | The Ring Verse | 第 2 章 | 75–79 | 8 | 0:25 | `song-02.mp3` | ok |
| song-03 | The Road Goes Ever On | 第 3 章 | 65–67 | 8 | 0:18 | `song-03.mp3` | ok |
| song-04 | A Walking Song | 第 3 章 | 97–107 | 30 | 1:12 | `song-04.mp3` | ok |
| song-05 | Hymn to Elbereth | 第 3 章 | 119–126 | 16 | 0:42 | `song-05.mp3` | ok |
| song-06 | Ho! Ho! Ho! to the bottle I go | 第 4 章 | 42–43 | 6 | 0:16 | `song-06.mp3` | ok |
| song-07 | The Bath Song | 第 5 章 | 22–25 | 16 | 0:43 | `song-07.mp3` | ok |
| song-08 | Farewell we call to hearth and hall! | 第 5 章 | 63–67 | 13 | 0:32 | `song-08.mp3` | ok |
| song-09 | O! Wanderers in the shadowed land | 第 6 章 | 22–24 | 7 | 0:17 | `song-09.mp3` | ok |
| song-10 | Hey dol! merry dol! ring a dong dillo! | 第 6 章 | 65–66 | 3 | 0:09 | `song-10.mp3` | ok |
| song-11 | Hey! Come merry dol! derry dol! My darling! | 第 6 章 | 68–74 | 14 | 0:46 | `song-11.mp3` | ok |
| song-12 | Tom’s going on ahead candles for to kindle. | 第 6 章 | 86–91 | 7 | 0:24 | `song-12.mp3` | ok |
| song-13 | Hey! Come derry dol! Hop along, my hearties! | 第 6 章 | 97–99 | 3 | 0:10 | `song-13.mp3` | ok |
| song-14 | Now let the song begin! | 第 6 章 | 101–102 | 6 | 0:21 | `song-14.mp3` | ok |
| song-15 | O reed by the living pool! | 第 7 章 | 4–5 | 3 | 0:11 | `song-15.mp3` | ok |
| song-16 | Old Tom Bombadil is a merry fellow | 第 7 章 | 8 | 2 | 0:07 | `song-16.mp3` | ok |
| song-17 | I had an errand there: gathering water-lilies, | 第 7 章 | 23–25 | 10 | 0:36 | `song-17.mp3` | ok |
| song-18 | And that proved well for you – for now I shall no longer | 第 7 章 | 27–28 | 6 | 0:19 | `song-18.mp3` | ok |
| song-19 | Cold be hand and heart and bone, | 第 8 章 | 28–29 | 8 | 0:19 | `song-19.mp3` | ok |
| song-20 | Ho! Tom Bombadil, Tom Bombadillo! | 第 8 章 | 34–37 | 4 | 0:14 | `song-20.mp3` | ok |
| song-21 | Old Tom Bombadil is a merry fellow | 第 8 章 | 38–39 | 4 | 0:14 | `song-21.mp3` | ok |
| song-22 | Get out, you old Wight! | 第 8 章 | 41–44 | 6 | 0:21 | `song-22.mp3` | ok |
| song-23 | Wake now my merry lads! | 第 8 章 | 49–52 | 4 | 0:14 | `song-23.mp3` | ok |
| song-24 | Hey! now! Come hoy now! | 第 8 章 | 59–61 | 4 | 0:15 | `song-24.mp3` | ok |
| song-25 | The Man in the Moon | 第 9 章 | 64–80 | 65 | 2:35 | `song-25.mp3` | ok |
| song-26 | The Riddle of Strider | 第 10 章 | 72–75 | 8 | 0:21 | `song-26.mp3` | ok |
| song-27 | The Fall of Gil-galad | 第 11 章 | 78–82 | 12 | 0:30 | `song-27.mp3` | ok |
| song-28 | The Lay of Beren and Lúthien | 第 11 章 | 134–153 | 72 | 3:02 | `song-28.mp3` | ok |
| song-29 | Troll sat alone on his seat of stone, | 第 12 章 | 68–98 | 56 | 2:28 | `song-29.mp3` | ok |
| song-30 | The Song of Eärendil | 第 13 章 | 140–172 | 124 | 5:07 | `song-30.mp3` | ok |
| song-31 | A Elbereth Gilthoniel | 第 13 章 | 190–191 | 7 | 0:14 | `song-31.mp3` | ok |
| song-32 | Seek for the Sword that was broken | 第 14 章 | 50–53 | 8 | 0:17 | `song-32.mp3` | ok |
| song-33 | The Riddle of Strider | 第 14 章 | 67–70 | 8 | 0:21 | `song-33.mp3` | ok |
| song-34 | Ash nazg durbatulûk | 第 14 章 | 117 | 1 | 0:07 | `song-34.mp3` | ok |
| song-35 | When winter first begins to bite | 第 15 章 | 13 | 4 | 0:10 | `song-35.mp3` | ok |
| song-36 | I sit beside the fire and think | 第 15 章 | 62–67 | 24 | 0:45 | `song-36.mp3` | ok |
| song-37 | The Song of Durin | 第 16 章 | 180–189 | 46 | 2:02 | `song-37.mp3` | ok |
| song-38 | The Song of Nimrodel | 第 18 章 | 60–72 | 52 | 1:58 | `song-38.mp3` | ok |
| song-39 | Lament for Gandalf | 第 19 章 | 52–60 | 24 | 1:00 | `song-39.mp3` | ok |
| song-40 | The finest rockets ever seen | 第 19 章 | 64 | 4 | 0:09 | `song-40.mp3` | ok |
| song-41 | Galadriel’s Song | 第 20 章 | 43–50 | 14 | 1:02 | `song-41.mp3` | ok |
| song-42 | Namárië | 第 20 章 | 84–90 | 17 | 0:45 | `song-42.mp3` | ok |

## 复现

- 生成脚本：`gen_songs_audio.py`（本目录）。`python3 gen_songs_audio.py` 只重建 `songs.json`；加 `--verify-epub` 做 EPUB 逐字核对；加 `--tts` 顺序合成全部音频（已存在且非空的跳过并补核验）。
- TTS 脚本临时文件在 `/tmp/lotr-songbook/tts/`，每次合成时由脚本自动生成（`Narrator: <全文>`，行间保留换行）。

