---
id: HP-B2-GLUED-WORDS-FIX-20261209
project: harry-potter-book2
title: 密室英文粘连词修正（121 处）— Ch1–Ch2 线上替换 + 全书核验
owner: other-ai
status: open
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
