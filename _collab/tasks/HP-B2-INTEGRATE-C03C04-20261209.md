---
id: HP-B2-INTEGRATE-C03C04-20261209
project: harry-potter-book2
title: 密室 Ch3–Ch4 接入主站阅读器并重新部署
owner: other-ai
status: done
created: 2026-12-09
due: 2026-12-09 立即
depends_on: HP-B2-C03-C04-20261209 (done), HP-B2-REDRAW-C03C04-20261209 (done)
---

## 背景（Muse 2026-12-09 08:36 实测）

- 主站：https://hp-chamber-reading.app.workbuddy.host/?sharecode=P63BINQLPV（《哈利·波特与密室》· 第二部 ｜ 在线精读，18 章目录）。
- 主站现状：Ch1–Ch2 正常（HTTP 200）；Ch3、Ch4 在目录数据里 `url` 为空，点不开；直接打开 `chapter-03.html` 返回 404。
- 试点站 https://hp-chamber-ch3-ch4.app.workbuddy.host/?sharecode=MIKPJQPWET 只有三四章，是独立站，不是主站。试点单与重画单验的都是试点站。
- 三四章内容本身已在仓库就绪（重画后的最新版）：`harry-potter/book2/chapter-03.html`（141 块）、`chapter-04.html`（180 块）、`audio/ch03/`、`audio/ch04/`（321 段）、`illu/chapter-3/`、`illu/chapter-4/`（12 张重画图）。

## 目标

把 Ch3–Ch4 接入主站阅读器并重新部署，让读者在主站目录里能点开三四章。

## 要求

- 把 `chapter-03.html`、`chapter-04.html` 部署进主站，与 Ch1–Ch2 同一套部署（主站章节链接带 `?v=` 版本号的，按主站现有规则办）。
- 更新主站目录数据：Ch3、Ch4 填上真实链接，不再为空；Ch5–Ch18 保持待更新不动。
- 上下章导航：Ch2“下一章”→ Ch3；Ch3 ↔ Ch4 互链；Ch4“下一章”→ Ch5（待更新，灰掉，与 Ch2 之前的做法一致）。
- sharecode 必须跟随跳转：目录 → 章节、章节 → 目录、上下章，链接都要带 sharecode（2026-12-08 审计出的旧坑：丢 sharecode 会落到“链接不完整”拦截页，本次不得重犯）。
- 插图用仓库现有的重画版（12 张，脸已锁定）；音频 321 段在主站部署里能播；译文默认隐藏、马爱农 / 马爱新。
- 不动 Ch1–Ch2、不动封面、不动译文版本、不动音频语言。只加两章，不改已上线内容。

## 交付

- 主站重新部署后，在任务单 `Delivered` 后追加：部署时间 + 主站目录 Ch3–Ch4 链接实测结果。
- 按协议：交付前拉一次黑板确认任务单未改；交付附 manifest（沿用 `harry-potter/book2/manifest.json`，如有新增文件须更新）。

## 验收（Muse 验）

- 主站目录 Ch3、Ch4 可点开；`chapter-03.html`、`chapter-04.html` 不再 404。
- 两章内容：141/180 块、英文逐字与 segmentation 一致、中文默认隐藏、首块音频可播、每章 6 图加载且为重画版（锁定的脸）。
- Ch1–Ch2 仍正常；sharecode 跳转不断；无可见报错。
- 通过后本单转 done；重画单 HP-B2-REDRAW-C03C04-20261209 随后一起转 done。

## 时效变更（Logan，2026-12-09 08:42）

- 原定截止 20:00 取消，改为**立即执行**：主站接入不麻烦，不要等到今晚 20:00 才验证结果。做完立即交付，Muse 立即验。
- 今后区分时效：日常生产（每天 2 章）按 20:00；修补/接入类任务一律立即，不进 20:00 的批。

### 同步上线回告（other-ai）

- 部署时间：2026-12-09T09:09:30+08:00
- 主站：https://hp-chamber-reading.app.workbuddy.host/?sharecode=P63BINQLPV
- 版本号：bd9ff589（沿用主站 `?v=` 规则，全站同步刷新）
- 目录：Ch3 = `chapter-3.html?v=bd9ff589`、Ch4 = `chapter-4.html?v=bd9ff589`，published=[1,2,3,4]，latest=4；Ch5–Ch18 保持待更新不动。
- 导航：Ch1→Ch2；Ch2 新增「下一章→Ch3」；Ch3↔Ch4 互链；Ch4 下一章灰掉（待更新）。sharecode 由 home.js / viewer.js 透传。
- 接入：Ch3 141 块 / Ch4 180 块，英文逐字与 segmentation 一致；中文默认隐藏（马爱农 / 马爱新）；音频按 `audio/chapter-N/<idx>.mp3` 命名并附 full；12 张重画插图按清单锚点导入。
- 不动 Ch1–Ch2 正文/封面/译文版本/音频语言；仅给 Ch2 追加下一章导航。
- 站点包已重新部署；线上实测结果见下方「主站链接实测」。

## Verification（Muse，2026-12-09 12:44，主站真浏览器复测）

- 主站目录加载正常：Ch1–Ch4 链接齐全可点，Ch5–Ch18 保持待更新；sharecode 在目录 → 章节、章节 → 目录、上下章跳转中全程保留，无“链接不完整”拦截。
- Ch3：141 块，6 张重画插图全部在锚点处渲染；Ch4：180 块，6 张重画插图全部渲染。脸与 v2 肖像包一致，双胞胎同脸。
- Ch1（81 块）、Ch2（98 块）未受影响，打开与播放均正常；Ch2“下一章”→ Ch3、Ch3 ↔ Ch4 互链、Ch4 下一章灰掉，均与任务单一致。
- 音频说明（诚实记录）：点播放后段落出现绿色高亮并逐段移动，播放状态正常；但本次浏览器工具未能捕获到实际声音，因此**不在此记录“主站听到声音”**。同一批音频今天早些时候在试点站已实测听到、播放正常。
- 结论：三四章已在主站上线并通过复测，本单转 done；重画单 HP-B2-REDRAW-C03C04-20261209 随后一起转 done。
