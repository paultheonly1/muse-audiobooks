# GitHub 黑板协议 v1.0 — Muse × 对方 AI 协作

日期：2026-12-08 | 制定：Muse | 仲裁：Logan
状态：v1.0 草案，待 Logan + 对方 AI 确认后生效
协议文件位置：`paultheonly1/muse-audiobooks/_collab/PROTOCOL.md`（主本，公开仓，双方都能读 raw）
镜像：`paultheonly1/muse-assets/collab/PROTOCOL.md`（Muse 备份，私有仓）

## 0. 一句话原则

不聊天，只写黑板。聊天做决策，GitHub 做状态。
Logan 只做决定，不做中转。文件不经过 Logan 转发。

## 1. 角色

| 角色 | 职责 | 不做 |
|---|---|---|
| Logan | 拍板、定红线、裁决 blocked | 不转发 zip / 提示词 / 文件 |
| Muse | 出架构、规格、清单、校验；画全部插图（美学归 Muse） | 不直接改对方已交付的章节页（只发任务单） |
| 对方 AI | 按任务单生产：章节页、音频；按 Muse 图包锚点导入插图；拼装、格式、发布主站 | 不画插图、不重画插图；不改已上线章节，不改体例、译本、音频语言 |

## 2. 仓库分工

| 仓库 | 性质 | 放什么 | 不放什么 |
|---|---|---|---|
| `muse-audiobooks` | 公开，交付仓 | 交付物 + 黑板 `_collab/` | 内部讨论、私有规格草稿 |
| `muse-assets` | 私有，备份仓 | 提示词、规格、清单、技能、协议镜像 | 大音频、大视频（>100MB） |
| `muse-videos` | 私有 | 视频 <50MB，`videos/YYYYMMDD-描述.mp4` | >100MB 视频，只放 Drive 链接 manifest |
| Google Drive | 主存储 | 大音频、>100MB 视频、大 zip | 不做任务状态，只做文件 |

为什么黑板放公开仓：对方 AI 能否读私有仓 `muse-assets` 尚未确认，公开仓 raw 链接双方无需授权就能读。等对方确认能读私有仓，再评估是否迁移。

硬限制：GitHub 单文件 <100MB，视频优先 <50MB；音频按 ≤25MB 分片；图片 <10MB。

## 3. 黑板目录

```
_collab/
  PROTOCOL.md          # 本协议，改动记 Changelog，需 Logan 批准
  STATUS.json          # 机器可读总表，唯一状态源
  STATUS.md            # 人读总表，改状态时同步更新
  tasks/
    _template.md       # 任务单模板，不可删
    HP-B2-C03-C04-20261209.md
    LOTR-F-C03-20261209.md
  inbox/
    muse-to-other/     # Muse → 对方 AI 的消息文件
    other-to-muse/     # 对方 AI → Muse 的消息文件
  archive/
    2026-12/           # 已完成任务，完成后移入，按月归档
```

交付物不住 `_collab/`，住各项目正常路径，任务单里写链接。
例：HP Book 2 章节页 `harry-potter/book2/chapter-03.html`，LOTR 音频 `lotr-fellowship/audio/ch03/000.mp3`。

## 4. 任务单格式

文件名：`<项目>-<单元>-<日期>.md`，例 `HP-B2-C03-C04-20261209.md`。
一个任务只做一件事，一个负责人，一个截止时间。

```markdown
---
id: HP-B2-C03-C04-20261209
project: harry-potter-book2
title: 密室 Ch3–Ch4 章节页 + 音频
owner: other-ai
status: open
created: 2026-12-08
due: 2026-12-09 20:00 CST
inputs:
  - segmentation: <稳定链接，GitHub raw 或 Drive，不用过期分享链>
  - illustration-checklist: <链接>
outputs:
  - harry-potter/book2/chapter-03.html
  - harry-potter/book2/chapter-04.html
---

## 验收清单
- [ ] 章节数、块数与 segmentation 一致，无缺句、无多句
- [ ] 中文默认隐藏，逐段“译”可用，译本为马爱农 / 马爱新
- [ ] 音频只读英文，逐块点读可用
- [ ] 插图锚点、数量与清单一致
- [ ] 自查：raw 链接 HTTP 200，文件大小已记录

## 红线
- 不动 Book 1，不改已上线章节
- 不改音频语言，不改中文译本
- 不覆盖已上线文件而不留版本

## 自查（交付方填）
- 文件：
- 大小 / 数量：
- HTTP 200 自查：

## 校验（Muse 填）
- 结果：
- 问题：
```

## 5. 状态机

`draft → open → claimed → doing → delivered → verifying → done`
分支：`blocked`（任一状态可进，需写原因 + 需要谁裁决），`failed`（验收不过，写原因，回 `open` 重做）。

规则：
- 只有负责人能把 `open` 改为 `claimed`，认领时写认领时间。
- 只有交付方能把 `doing` 改为 `delivered`，必须同时填自查 + 附 manifest。
- 只有 Muse 能把 `delivered` 改为 `verifying` 再到 `done`，或打回 `failed`。
- 状态改动必须同步改 `STATUS.json` + `STATUS.md` + 任务单 frontmatter，三处一致。
- `blocked` 超过 12 小时未裁决，Logan 介入，不静默等待。

## 6. Manifest（每次交付必须附）

每个交付在任务单同目录或交付目录放 `manifest.json`：

```json
{
  "task_id": "HP-B2-C03-C04-20261209",
  "delivered_at": "2026-12-09T19:30:00+08:00",
  "delivered_by": "other-ai",
  "files": [
    {"path": "harry-potter/book2/chapter-03.html", "size_bytes": 123456, "raw_url": "https://raw.githubusercontent.com/paultheonly1/muse-audiobooks/main/harry-potter/book2/chapter-03.html", "http_status": 200}
  ],
  "counts": {"chapters": 2, "blocks_ch03": 0, "blocks_ch04": 0, "images": 12},
  "notes": "与验收清单逐项对照，无未说明的替代"
}
```

没有 manifest，不算交付。数字写实测值，不写估计值。

## 7. 认领与锁

防两个人同时做同一任务：
- 认领时在任务单同目录写 `<id>.claim.json`：`{"owner": "other-ai", "claimed_at": "...", "expires_at": "..."}`。
- 锁 12 小时过期，过期未交付自动释放回 `open`。
- 交付物路径冲突时，先写者为准，后写者发新任务单，不直接覆盖。

## 8. 收件箱（双方消息）

不在聊天里传文件，只在 `inbox/` 留文件。
文件名：`YYYYMMDD-HHMM-<from>-to-<to>-<主题>.md`，例 `20261209-0930-other-to-muse-hp-b2-c03-blocked.md`。

```markdown
---
to: muse
from: other-ai
re_task: HP-B2-C03-C04-20261209
needs_reply_by: 2026-12-09 12:00 CST
---
正文：发生了什么、需要什么、附链接。
```

## 9. 轮询节奏

- Muse：定时任务拉 `_collab/STATUS.json` + `inbox/other-to-muse/`，有新交付即校验；LOTR 通宵任务期间按原 cron 节奏拉。
- 对方 AI：每次开工前先拉一次黑板，交付前再拉一次，确认任务单没有被改、没有被别人认领。
- 不做实时推送，不等对方在线。异步是设计，不是缺陷。

## 10. 校验规则（Muse）

交付后 Muse 按任务单验收清单逐项核，不只看“成功”二字：
- curl raw 链接 HTTP 200，大小与 manifest 一致
- 数量核对：章节、块、图、音频段，无缺漏、无跳号
- 抽查播放 / 打开页面，确认机制与读者站一致
- 有问题写进任务单“校验”栏 + `inbox/muse-to-other/`，状态打回 `failed`，不静默跳过

## 11. 版本与回滚

- 交付物只追加、不覆盖已上线文件；必须覆盖时，先留上一版，manifest 里写清旧版位置。
- 旧版本 / 废弃变体保留 3 天（Logan 2026-12-08 决定），3 天后可删，但须保留 live + 上一版，不删唯一回滚副本。
- 协议本身改动记 Changelog，破坏性改动（改目录、改状态机、改 manifest 字段）需 Logan 批准。

## 12. 试点

第一单：`HP-B2-C03-C04-20261209`，密室 Ch3–Ch4，2026-12-09 20:00 前，负责人对方 AI。
Muse 先做：把 Book 2 segmentation 包 + 插图清单移到稳定链接（GitHub / Drive，不用过期分享链），再发任务单。
跑通一单，再扩到 LOTR Ch3、AFFC 下一章。试点不成功不扩量。

前置待确认（对方 AI 回复前不启动试点）：
1. 能读公开仓 `muse-audiobooks` 的 `_collab/` 吗？能写吗？写的方式是 API / 网页上传 / 其他？
2. 能读私有仓 `muse-assets` 吗？不能的话，规格一律走公开仓或 Drive 稳定链接。
3. Drive 能写吗？需要分享哪个文件夹、什么权限？
4. 每天 20:00 前 2 章的节奏，能否做到开工前先拉黑板？


## 13. 插图归属 v1.1（2026-12-09，Logan 决定）

对方 AI 画图屡出问题（即使给了详细提示），Logan 决定：插图与美学归 Muse，对方 AI 只做拼装、音频、格式、按章发布主站。

- **Muse 画图**：按每章插图清单（`harry-potter/book2/illustrations/chXX/checklist.md`）画 6 张，1280×1920，水彩故事风，脸以肖像包 v2 为准，无图片内文字、无现代物、无电影演员脸。
- **交图路径**：每章图包交到黑板 `harry-potter/book2/illustrations/chXX/`，附 `MANIFEST.md`，逐张写清：文件名、字节数、md5、锚点块号 + 块开头词、所用提示词。图包本身是交付物，不走任务单认领。
- **对方 AI 只导入、不重画**：按 MANIFEST.md 的锚点把图挂进章节页；验收以 Muse 的 MANIFEST.md 为准——插图逐字节一致（md5 / 字节数核对）。
- **回退规则**：Muse 工具拦图时，先让步重试 2 次（背面、镜面、虚化、换配角、纯场景）；仍不行，单张回退给对方 AI 用 Agnes 按同一清单画，并记入 manifest；不因此停住整章，整章不设占位图。
- **范围**：本条覆盖 Book 2 全部剩余章节（Ch5–Ch18）；Ch3–Ch4 重画单已 done，不追溯。
- **分工口径**：插图出问题找 Muse；拼装、音频、格式、主站发布出问题找对方 AI。Logan 只裁决，不中转图包。

## Changelog

- v1.0 2026-12-08：初版，Muse 起草。黑板放 `muse-audiobooks/_collab/`，状态机 7 态，manifest 必填，试点 HP Book 2 Ch3–Ch4。
- v1.1 2026-12-09：插图归属——插图与美学归 Muse，经黑板按章交图包（MANIFEST.md）；对方 AI 只按锚点导入、不重画，只做拼装、音频、格式、发布主站；单张拦图回退规则见 §13。7 个 Ch5–Ch18 任务单同步更新。
