# 精灵语卡片 · 生成清单（MANIFEST）

- 书目：《指环王·魔戒同盟》（The Fellowship of the Ring），23 个阅读单元（0=序章，1–22）
- 生成时间：2026-12-09
- 声音：Seasoned Walnut（`avocado_v2:qvd_02331`），speed 100，单路顺序合成
- 数据文件：`phrases.json`（20 张卡，含短句、释义、章节/块号、音频文件名、时长）
- 音频：`audio/phrase-01.mp3` … `audio/phrase-20.mp3`，共 20 个，总时长 89.68 秒
- 生成脚本：`generate_elvish_cards.py`（卡片数据 + phrases.json 构建）、`tts_all.sh`（TTS 批量驱动，一次一个）
- 核实：全部音频经 ffprobe（非空、有时长）+ ffmpeg volumedetect 抽查（max_volume −2.0 ~ −7.2 dB，均真实有声，非静音）；详见 `verification.json`

## 逐字核对

- 全部短句与 `workspace/lotr-fellowship/{prologue,ch1..ch22}_reading_data.json` 逐字一致，并用 `chN_paragraphs.txt` 与英文 EPUB（`workspace/user/files/2813717F-E50F-403E-8751-6097EC32C026-The Fellowship of the Ring.epub`）复核过拼写与重音符号。
- 释义以本书中文译文和上下文为准；译文未译或只照录精灵语的，如实注明，未从外部资料编意思。
- 同一短句多处出现只收一张卡，出处为首次出现；其余出现处记在 `also_at`。

## 卡片一览

| id | 短句 | 出处 | 时长 | 生成结果 |
|----|------|------|------|----------|
| phrase-01 | O Elbereth! Gilthoniel! | 第3章 三人为伴，块 125 | 2.96s | ✅ 直连一次通过 |
| phrase-02 | Elen síla lúmenn’ omentielvo | 第3章 三人为伴，块 139 | 2.88s | ✅ 直连一次通过 |
| phrase-03 | Ai na vedui Dúnadan! | 第12章 逃亡渡口，块 110 | 2.88s | ✅ 直连一次通过 |
| phrase-04 | Mae govannen! | 第12章 逃亡渡口，块 110 | 1.60s | ✅ 直连一次通过 |
| phrase-05 | dúnadan | 第12章 逃亡渡口，块 110（释义见第13章块 133） | 1.12s | ✅ 直连一次通过 |
| phrase-06 | A Elbereth Gilthoniel, / silivren penna míriel / o menel aglar elenath! | 第13章 际会众人，块 190 | 6.28s | ✅ 直连一次通过 |
| phrase-07 | Na-chaered palan-díriel / o galadhremmin ennorath, / Fanuilos, le linnathon / nef aear, sí nef aearon! | 第13章 际会众人，块 191 | 7.64s | ✅ 直连一次通过 |
| phrase-08 | Naur an edraith ammen! | 第15章 魔戒南去，块 173 | 2.56s | ✅ 直连一次通过 |
| phrase-09 | Naur dan i ngaurhoth! | 第16章 黑暗中的旅程，块 46 | 2.92s | ✅ 直连一次通过 |
| phrase-10 | Annon edhellen, edro hi ammen! | 第16章 黑暗中的旅程，块 111 | 3.08s | ✅ 直连一次通过 |
| phrase-11 | Fennas nogothrim, lasto beth lammen! | 第16章 黑暗中的旅程，块 112 | 3.12s | ✅ 直连一次通过 |
| phrase-12 | Mellon! | 第16章 黑暗中的旅程，块 123 | 0.92s | ✅ 直连一次通过 |
| phrase-13 | Arwen vanimelda, namárië! | 第18章 洛丝罗瑞恩，块 165 | 2.88s | ✅ 直连一次通过 |
| phrase-14 | Ai! laurië lantar lassi súrinen, / yéni únótimë ve rámar aldaron! | 第20章 告别罗瑞恩，块 84 | 6.52s | ✅ 直连一次通过 |
| phrase-15 | Yéni ve lintë yuldar avánier / mi oromardi lisse-miruvóreva / Andúnë pella, Vardo tellumar / nu luini yassen tintilar i eleni / ómaryo airetári-lírinen. | 第20章 告别罗瑞恩，块 85 | 12.76s | ✅ 直连一次通过 |
| phrase-16 | Sí man i yulma nin enquantuva? | 第20章 告别罗瑞恩，块 86 | 3.04s | ✅ 直连一次通过 |
| phrase-17 | An sí Tintallë Varda Oiolossëo / ve fanyar máryat Elentári ortanë, / ar ilyë tier undulávë lumbulë; / ar sindanóriello caita mornië / i falmalinnar imbë met, ar hísië / untúpa Calaciryo míri oialë. | 第20章 告别罗瑞恩，块 87 | 16.52s | ✅ 直连一次通过 |
| phrase-18 | Sí vanwa ná, Rómello vanwa, Valimar! | 第20章 告别罗瑞恩，块 88 | 3.40s | ✅ 直连一次通过 |
| phrase-19 | Namárië! Nai hiruvalyë Valimar. | 第20章 告别罗瑞恩，块 89 | 3.32s | ✅ 直连一次通过 |
| phrase-20 | Nai elyë hiruva. Namárië! | 第20章 告别罗瑞恩，块 90 | 3.28s | ✅ 直连一次通过 |

## 被拒 / 绕过记录

**无。20 张卡全部直连一次通过，零被拒，零绕过。** 含重音符号的原文（síla、lúmenn’、Namárië、dúnadan 等）和最长 6 行的告别歌第三节（phrase-17，16.52s）均未触发语言检测拒绝，因此未使用去重音拼写或整句嵌入+静默切分等绕法。`tts_all.sh` 日志见 `/tmp/elvish-tts/run1.log`（临时日志，不随包交付）。

## 特别说明（拼写细节）

- phrase-01：首次以此词序出现是第3章块 125；块 121 同词反序（Gilthoniel! O Elbereth!）；第11章块 169、第21章块 54 亦有此句。
- phrase-02：lúmenn 后的符号为 ’（U+2019），阅读数据与 EPUB 一致。
- phrase-08：第15章块 173 原文行内小写（naur an edraith ammen!）；卡片用第16章块 46 引文中的大写形式。
- phrase-13：EPUB 与阅读数据均为小写 namárië；这是 namárië 一词全书首次出现（早于第20章告别歌）。

## 未收录（查过，确认正文无出处）

- “Auta i lómë”——未在《魔戒同盟》正文出现（属后卷），不收。
- “Lasto Beth Lammen”单独成句——未出现；它只作为 phrase-11 第二半句出现。
- 都林之门铭文的精灵语原文（Ennyn Durin Aran Moria: pedo mellon a minno 等）——正文只给了甘道夫的英文转述（第16章块 96），未出现精灵语原文，不收。
- 黑语 “Ash nazg durbatulûk…”（第14章）——非精灵语，不收。
- “May Elbereth protect you!”（第3章块 174）——英文句，不收。
- Elendil、Dúnedain、Númenor、Lórien 等专名——人名/地名，非精灵语句，不收。
