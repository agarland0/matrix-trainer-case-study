# Decisions and version history

Detail behind the case study in README.md.

## Four versions in two days

| Version | Design | What went wrong |
|---|---|---|
| v1 | Options balanced so the answer is never the most typical | Looked hard on the loose metric; the strict metric showed 2.1 rules needed |
| v2 | A mix of near-misses, copies of grid figures and blends | I tried it: the options still gave the answer away. Three untested shortcuts scored 27% to 73% |
| v3 | Options searched so no shortcut beats chance | Shortcuts at chance, but easy rules still ruled out wrong options, so the hardest rule could be skipped |
| v4 | Pick the three hardest rules, give each one wrong value, and use six corners of the resulting 2x2x2 box as options | Shipped. Every shortcut at chance, and the easy rules eliminate nothing |

Each time, I found the problem by playing before the checker found it.

## The contest (Nov 6 2026)

v3 kept every shortcut at chance, but the easy rules still ruled out wrong options, so a solver could often skip the hardest rule. I ran a contest to fix it: two agents each built a fix, a third judged them, and the winner shipped the same evening.

- **Entry A** was built by the main build agent. It tuned the existing option search, trading rules needed against shortcut margin.
- **Entry B** was built by a separate agent in its own workspace. It redesigned the options: pick the three hardest rules, give each one wrong value, and use six corners of the resulting 2x2x2 box as options.
- **The judge** was a third agent that saw neither build. It knew the entries only as A and B.

**Rules.** The official score was solving effort at levels 9 and 10, on 300 puzzles per level, with rules in random order as the tiebreak. Eight known shortcuts had to stay at or under 25%. The judge could also re-check how rules were rated, write new shortcuts that neither entry had been tested against, and review screenshots for fairness.

| Levels 9 and 10 | v3 | Entry A | Entry B |
|---|---|---|---|
| Solving effort, official score | 4.92 | 6.13 | 6.04 |
| Solving effort, inner shape and shading rated medium | not measured | 5.23 | 5.73 |
| Rules in random order (tiebreak) | 3.17 | 3.30 | 3.58 |
| Worst known shortcut | 21% | 22% | 22% |
| Worst new shortcut from the judge | not measured | 38% | under 25% |

**B won.** A led on the official score, but both entries had inherited a "hard" rating for inner shape and shading that inflated it. With those rated medium, B led 5.73 to 5.23. A also leaked on two shortcuts the judge invented (38% and 36%). B was the only entry that kept every shortcut under the limit. The main build agent lost to its rival.

B shipped that night as v4, with two fixes: inner shape and shading rated medium, and puzzles regenerated instead of falling back to the older option builder. A third experiment made levels 7 and 8 worse and was reverted. On the corrected scorer, v4 needs 6.60 solving effort against 4.71 for v3 (+40%), and the biggest answer leak is 19%. (v3 reads 4.92 in the contest run and 4.71 in that later measurement.)

The contest code ran in a temporary workspace and wasn't kept. The numbers come from the contest record.

**What I took from it:** the official score picked the wrong winner. A judge that hadn't built anything, holding shortcuts neither entry had seen, caught both a scoring flaw and a leak. I'd use the same setup for any AI eval: score blind, and hold some attacks back.

**What I'd change next time:** run it more than once, since two entries on one evening is a small sample. Use a judge from a different model, or add a human check, so the judge doesn't share the entries' blind spots. And keep the code, so the result can be rerun.

## Decisions I made

- **Fidelity over maximum difficulty.** Hard in the wrong way trains the wrong skill.
- **Accept the six-option ceiling.** It's a property of six options. Forcing more rules recreates the "closest to all others" tell.
- **Regenerate instead of falling back.** When no clean option set exists, the generator starts over. A silent fallback had brought easier options back.
- **Weak spots count only the rule you got wrong.** Counting every rule in a missed puzzle blamed rules you'd solved.
- **No outside score.** No one has been measured on it, so any number would be invented.
- **New rule types need a human play-test.** A script can't tell whether a person can read new shapes by eye in two minutes. Rings and cutouts are being checked with anonymous player data after launch instead of a pre-launch play-test.
