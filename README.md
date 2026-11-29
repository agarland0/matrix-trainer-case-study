# Measuring difficulty: evals for a puzzle generator

Matrix reasoning puzzles show a 3x3 grid of shapes with one cell missing. You work out the rules behind the grid and pick the missing piece from six options. I built a trainer that generates these puzzles, then found you could often pick the right answer from the options alone, without solving the grid. This write-up covers how I measured that problem, fixed it, and kept it fixed.

<p align="center"><img src="docs/example-puzzle.png" alt="Example puzzle: a 3x3 grid with one cell missing and six answer options" width="300"></p>

**Live trainer:** link on my CV.

## Why I built it

I wanted to understand how these puzzles actually work. The rule types are public, from research on these puzzles. To understand how each one works, I built a generator and a Learn tab, then played every rule type until I could spot it by eye.

Then I wanted puzzles hard enough to be a real challenge, and that turned it into an eval problem: to make puzzles harder, I first had to measure difficulty.

## The problem

Within days I was scoring 20 out of 20 at the top level, and the reason was the options. The wrong answers leaked the right one, so the score stopped measuring reasoning.

## What I did

- **Defined difficulty as a metric:** the smallest set of rules a solver must work out to rule out every wrong option, weighted by rule difficulty. An early, looser measure made the puzzles look twice as hard as they were, so I switched to the strict one.
- **Found the ceiling:** with six options, only about three rules can be forced. So the goal became forcing the hardest three, with no shortcut beating a blind guess.
- **Ran a contest:** two AI agents each built a competing version. One shared judge scored both, using shortcuts neither had seen. The winner shipped.
- **Kept it honest:** a checker now runs on every change and fails the build if any answer leak scores above 25% (chance is 17%). The judge is frozen and never re-tuned to pass.

## Results

At the top two levels, puzzles take 40% more solving effort, and the biggest answer leak (picking from the six options alone) scores 19%, against 17% for a blind guess. Puzzles don't have more rules. The rule you could skip before is now the one you have to solve.

One finding: a "least common value" strategy solved 40% to 62% of puzzles at levels 8 to 10. When I blinded it to the features the rules use, it fell to chance: it is a legitimate way to reason. That stopped me from fixing something that wasn't broken.

## What's still open

The levels are designed, not measured against real players yet. That comes next, from anonymous usage data.

## Why this matters beyond puzzles

The same steps apply to any AI eval: define "good" with a strict metric, attack it with strategies that should fail, keep the judge fixed, and trust real use. Playing found every problem before the checker did.

Version history and product decisions: [DECISIONS.md](DECISIONS.md)

Full per-level measurements come with the trainer (link on my CV).

## How it was built

I defined the metrics, designed the contest and made the product calls. The code was written by directing AI coding agents, and I reviewed and tested every change.
