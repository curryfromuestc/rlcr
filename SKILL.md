---
name: rlcr
description: 按计划一步步推进的长任务：一个 builder（herdr 里交互式的 codex 或 agy，yolo 模式，同一个会话一直做下去）照 plan.md 干活，每轮干完 herdr 通知主会话，主会话跑验收、自己审一遍，再起一个全新的 codex 做评审，把意见交回 builder，直到验收标准全部达成。连着没进展就逼它重新定主线，再不行就停下来问人。触发于："用 rlcr"、"按计划推进"、"照这个 plan 做完"、"builder 加 reviewer"。
---

# rlcr：一个 builder 一直做，每轮换新 reviewer 审

和 relay 的区别：relay 是每轮换一个新人做开放问题；rlcr 是计划已经定了，一个 builder 记着全部上下文一路做到底，每轮由一个新的 reviewer 对照计划挑毛病、判断有没有进展。

```
plan.md（人和主会话定稿，开跑后不改）
   │
builder（herdr 新标签页里的 codex/agy，yolo，同一个会话）
   │  每轮：干到它认为整份计划都做完 → 提交 → 写 summary → 停下
   │  herdr agent wait 结束 → 主会话收到通知
   ▼
主会话：验收（构建、测试、测量）+ 自己读 diff
   +  全新 codex（codex exec，只读）对照 plan 评审，给判决 ADVANCED / STALLED / REGRESSED
   │
   ▼  合成一份意见交回 builder，下一轮
停：评审判 COMPLETE 且验收全过 → 整体代码评审 → 收尾简化 → 报告人
    连着 2 轮 STALLED/REGRESSED → 下一轮是漂移修复；连着 3 轮 → 停下问人
```

## 1. 启动前问人（一次问清，用 AskUserQuestion）

1. builder 用谁：`codex`（模型，如 gpt-6.2-sol）或 `agy`（模型，如 gemini-4-neon-high）。
2. 评审用的 codex 模型（默认和 builder 不同家或不同模型）。
3. 验收：命令、在本机还是机器池哪个槽位（机器池先按 curryflow 和人定好）、通过的判据、要记录的数字和噪声门槛。
4. builder 能不能自己构建、跑测试：按项目 AGENTS.md 来，没写就问。验收无论如何都由主会话再跑一遍。
5. 分支和目录：默认新建分支 `rlcr/<名字>`。同一个工作区里还有别的会话在写，就换一个单独的 worktree。
6. 最多几轮（默认 20）、几轮做一次全面对齐（默认 5）、每轮最长多久没停就去看一眼（默认 90 分钟）。

## 2. 写计划（开跑前，人确认后才动）

运行目录放在仓库外：`~/rlcr/<项目>/<名字>/`。从 [templates/plan.md](templates/plan.md) 写出 `plan.md`：目标、3 到 7 条可测的验收标准（AC）、约束、不做什么、里程碑草图。草图只是参考，builder 可以换路，但要记进 tracker 的计划变更记录。
写完可以先用一个全新 codex 挑一轮刺（`codex exec -s read-only` 读 plan.md 和仓库，指出不可测的 AC、漏掉的风险），改完给人确认。
定稿后：复制一份 `plan.orig.md`，从 [templates/tracker.md](templates/tracker.md) 建 `tracker.md`，记下起点提交 BASE。

## 3. 起 builder（只开新标签页，绝不切分人当前的窗口）

```sh
herdr tab create --workspace "$HERDR_WORKSPACE_ID" --cwd <仓库> --label rlcr-<名字> --no-focus
herdr agent start rlcr-<名字> --kind codex --pane <root_pane> -- --dangerously-bypass-approvals-and-sandbox -m <模型>
herdr agent start rlcr-<名字> --kind agy   --pane <root_pane> -- --dangerously-skip-permissions --model <模型>
```

刚建的 pane 可能还没到 shell 提示符，`agent_pane_busy` 就等几秒再试。启动返回 blocked（例如 agy 问是否信任目录、codex 问升级）：用 `herdr agent read` 看清楚是什么，问人，不替人点。
开跑后不要 move 这个 pane，会打断正在等的 `agent wait`。

## 4. 每一轮

1. 主会话按模板写本轮提示词到 `round-N-prompt.md`：第 0 轮用 [prompts/round0.md](prompts/round0.md)，之后用 [prompts/next.md](prompts/next.md)，漂移修复用 [prompts/drift.md](prompts/drift.md)。把 `{{...}}` 换成实际路径和内容。
2. 发给 builder，只发一句指向文件的话（长文本直接粘进 TUI 不可靠）：
   ```sh
   herdr agent prompt rlcr-<名字> "读 <运行目录>/round-N-prompt.md，照做。" --wait --until working --timeout 60000
   ```
3. 后台等它停下：`herdr agent wait rlcr-<名字> --until idle --until done --until blocked`，用很短的超时让它转到后台（REPL 里 `.timeout(2000)`）。它结束时主会话会收到通知，期间可以做别的或结束本回合。超过每轮时限还没通知，就 `herdr agent read` 看一眼，卡住就问人。
4. 收到通知后：
   - `herdr agent get` 看状态。blocked 就读屏幕、问人。
   - 检查 `round-N-summary.md` 写了没有、builder 提交了没有、`plan.md` 和 `plan.orig.md` 是否一致（被改了就要求它改回，计划变化只能写进 tracker）。
   - 主会话跑验收，结果写进 `round-N-accept.md`（命令、通过与否、数字）。
   - 同时起评审：用 [prompts/review.md](prompts/review.md)（每到全面对齐的轮次用 [prompts/full-review.md](prompts/full-review.md)）生成 `round-N-review-prompt.md`，
     `codex exec -s read-only -m <评审模型> -C <仓库> -o <运行目录>/round-N-review.md - < round-N-review-prompt.md`，也放后台。
   - 主会话自己读本轮 diff（`git diff <上一轮提交>..HEAD`）和 codex 的评审，合成 `round-N-feedback.md`：主线缺口、阻塞问题、排队问题（只记录，不许占用下一轮）、验收数字、最终判决。codex 说的不直接照搬，以代码和验收为准；两边判决不一致时，主会话判，并写明理由。
5. 判决与停止：
   - ADVANCED：清零停滞计数，下一轮用 next.md。
   - STALLED / REGRESSED：计数加一。到 2，下一轮用 drift.md；到 3，停下来把情况报给人。
   - 评审最后一行写 STOP（全面对齐时发现在兜圈子）：停下报人。
   - COMPLETE 只在所有 AC 都满足、验收全过、没有推迟项时成立，进入第 5 节。
   - 轮数用完：停下报人。

## 5. 收尾

1. 整体代码评审：用 [prompts/code-review.md](prompts/code-review.md) 起一个全新 codex，评审 BASE..HEAD 的整体改动，问题用 [P0] 到 [P9] 标。
2. 有 [P0]–[P9]：把需要修的交给 builder 做修复轮（只修问题，不加功能），修完再验收、再评审，直到没有该修的。
3. 干净以后发 [prompts/finalize.md](prompts/finalize.md)：builder 只做不改行为的简化，主会话再跑一次验收。
4. 一次性报告给人：做了什么、AC 逐条状态、验收数字、分支和提交、剩下的排队问题。不合并、不推送，等人决定。builder 的标签页留着，告诉人名字，人说关再关。

## 规矩

- 主会话不写任务代码，只发提示词、验收、评审、记账。
- 每轮的提示词、summary、验收、评审、意见都留在运行目录里，文件名带轮次，不删。
- 碰到确认框、权限、要不要信任目录这类问题，问人，不替人点。
