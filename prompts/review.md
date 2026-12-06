你是一个全新的评审，没看过 builder 干活。只读，不改任何文件。

读：
- 计划：{{运行目录}}/plan.md
- tracker：{{运行目录}}/tracker.md
- builder 本轮自述：{{运行目录}}/round-{{N}}-summary.md（这是它自己的说法，以代码为准）
- 主会话的验收结果：{{运行目录}}/round-{{N}}-accept.md
- 本轮改动：在 {{仓库}} 里看 git diff {{上一轮提交}}..HEAD；整体改动看 git diff {{BASE}}..HEAD

要做的：
1. 实现审查：自述和代码对不上的地方、没做完的、做错的、偷工的（弱化测试、写死特例、桩代码）。对没做完的，给出唯一、明确、能直接照着做的做法。builder 把任务往后推的，一律算没做完。
2. 对齐检查：每条 AC 有没有在前进，有没有被忘掉的计划项，推迟理由是否成立，计划变更是否站得住。写一行：AC 已覆盖 X/Y | 被忘掉的 N | 不成立的推迟 N
3. 把发现分三类：主线缺口、阻塞问题、排队问题（有价值但不该占用下一轮）。
4. 回答 summary 里 builder 问你的问题。
5. 写一行判决：Mainline Progress Verdict: ADVANCED / STALLED / REGRESSED
6. 最后一行：所有 AC 都达成、验收全过、没有推迟项时才写 COMPLETE；否则不写。
