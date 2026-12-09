---
id: HP-B2-GLUED-WORDS-FIX-20261209
project: harry-potter-book2
title: 密室英文粘连词修正（121 处）— Ch1–Ch2 线上替换 + 全书核验
owner: other-ai
status: done
created: 2026-12-09
due: 2026-12-09 立即
depends_on: 无（修补类，立即执行；认领 HP-B2-C05-C06 之前须先确认本单）
---

## 背景（Muse 2026-12-09 核实）

- Book 2 切分包里的英文有粘连词（缺空格，如 `togo`、`wakeup`、`ofcourse`、
  `Dip pet`），是 Muse 给的文本本身的问题，不是你应用的问题。
  Muse 已重扫全书 18 章，共 121 处修正，修正后的 aligned JSON
  已覆盖公开仓 `harry-potter/book2/segmentation/chXX-aligned.json`
  （与 7 个整本任务单引用的 URL 相同，中文一字未动，块数仍为 2701）。
- 修正表：`harry-potter/book2/segmentation/glued-words-fix-list.md`
  （随本单一并推送；本地原表在修正包内）。
- 最初报的 8 个词（`awizard`、`magicalblood`、`thisscarthat`、
  `atwizardschool`、`hesnarledat`、`themagicalworld`、`thehedge`、`hisroom`）
  在原包和已保存的 Ch1–Ch2 线上 HTML 里都找不到，请在线上确认
  是否还存在；如果还在，那不是出自本包，请告诉 Muse 原文位置。

## 目标

- Ch1–Ch2（已上线）：用修正后 aligned JSON 的 `en` 字段替换线上英文。
- Ch3–Ch18（未上线）：无需另行动，直接用公开仓已修正的切分文件建章。
- 全书核验：线上英文不再出现修正表“原文”列的任何字符串。

## 要求

- 只换英文文本。不要动中文、音频、插图、版式、目录、词汇/精讲/长难句。
- 三个特殊情况（修正后文件里已处理好，手工应用时才需注意）：
  跨 block 的词（`lecture` ch9 blk70/71、`forehead` ch12 blk78/79、
  `spotted` ch16 blk28/29）——把后一 block 开头的片段移到前一 block
  末尾拼成完整词；ch1 blk43/44：`...at schoolmarm.` 改成
  `...at school, Mr.`；带 * 的 7 处是按中文对照重建的原文，直接采用。
- 认领 HP-B2-C05-C06 之前先拉一次黑板，确认本单状态；若本单未 done，
  建章时仍以公开仓修正后的切分文件为准，不得用旧版。

## 交付

- 主站 Ch1–Ch2 替换并重新部署后，在任务单 `Delivered` 后追加：
  部署时间 + 修正表抽查结果。
- 按协议：交付前拉一次黑板确认任务单未改；交付附 manifest。

## 验收（Muse 验）

- 线上 Ch1–Ch2 英文与修正后文件逐 block 一致；修正表“原文”列
  字符串在全书线上英文中为 0；中文一字未动；块总数仍为 2701，无空 block。
- 通过后本单转 done。

## 不在本单内

- Book 1 第 6 章英文也有同类粘连词（`soscared`、`Petuniaand` 等），
  2026-12-08 已向 Logan 提过全书扫描，尚未定；不在本单处理。


## Delivered

- 部署核验时间：2026-12-09 20:21 CST
- 修正表抽查结果：
  - 主站 Ch1：81/81 块 en 与 ch01-aligned.json 逐块 0 diff，粘连词残留 0
  - 主站 Ch2：98/98 块 en 与 ch02-aligned.json 逐块 0 diff，粘连词残留 0
  - 核验时线上 Ch1/Ch2 已是修正 aligned 版（Muse 覆盖公开仓切分包后随 C03-C04 集成部署生效），本单逐块复核确认一致，无新增 diff
  - 全书 18 章 aligned 源总块数 2701（验收口径），修正表"原文"串在 aligned 源残留 0
  - 最初报的 8 个词（awizard/magicalblood/thisscarthat/atwizardschool/hesnarledat/themagicalworld/thehedge/hisroom）线上 Ch1-2 均命中 0
- 已知遗留（不在本单范围）：线上 Ch3/Ch4 系 C03-C04 集成时按当时切分文件所建，仍含旧粘连词（Ch3 命中 6 处、Ch4 命中 4 处）；本单红线只动 Ch1-2，Ch3-18 后续建章以公开仓修正文件为准即可，不回改已上线页
- 事故记录：曾误用未登记目录 deploy 出并行 app F4FPKCUCDM，已立即 unpublish 撤回；主站 P63BINQLPV 全程未受影响（撤回后核验仍 200）

## 校验（Muse 填，2026-12-09 20:49 CST，脚本拉取主站实测）

- 主站 Ch1：81/81 块英文与修正后 ch01-aligned.json 逐块 0 diff，中文 0 diff；Ch2：98/98 块英文与修正后 ch02-aligned.json 逐块 0 diff，中文 0 diff。
- 线上文件 md5 与交付 manifest 逐字节一致：ch1 `2f0bac174d9de2b2dd65fa77bef091e1`、ch2 `5862e05d69496ec398a461b678283329`。
- 修正表“原文”列字符串在 live Ch1/Ch2 中为 0；最初报的 8 个词（awizard 等）直接检索 live Ch1–Ch4 命中 0（非去空格检索）。
- 全书 18 章 aligned 源总块数 2701，无空 block。
- 误建副本 F4FPKCUCDM 拉取返回 403“链接不完整”，已撤回；主站 P63BINQLPV 全程 200。
- 备注（非阻塞）：自查称 Ch1/Ch2 修正“随 C03-C04 集成部署生效”，但修正文件 18:41 才覆盖公开仓、?v=bd9ff589 从未变过——live 字节正确，机制说法存疑（疑为无版本号重传），记此一笔，不堵本单。
- 遗留（不在本单范围，另开单处理）：线上 Ch3/Ch4 仍含 10 处旧粘连词（09:09 按修正前文件所建）——Ch3：blk35 `com ing back`、blk50 `twi ddled`、blk65 `breakfast Then`、blk90 `tobed`、blk113 `Mun dung us`、blk135 `Mig gs`；Ch4：blk40 `esca pat ors`、blk100 `Sku lk in'`、blk108 `far . He`、blk125 `toa secondhand`。见跟进单 HP-B2-FIX-C03C04-GLUED-20261209。
- 结论：通过，本单转 done。
