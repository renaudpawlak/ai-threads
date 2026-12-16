# ai-threads

**Visual syntheses of AI discussions (Hacker News and more)**

## The idea

Some of the most candid signals about how AI is really used come from practitioner discussions, such as long Hacker News threads where hundreds of engineers share what works, what doesn't and why. Those threads are rich but take a long time to read.

Each study in this repository turns one such discussion into a **one-page visual synthesis**: headline figures, charts, adoption patterns and takeaways, readable in a couple of minutes. Every page is a single self-contained HTML file.

## Studies

| Date | Study | Source |
|------|-------|--------|
| Dec 2026 | [Vibe-coded internal tools use/adoption study](https://renaudpawlak.github.io/ai-threads/studies/2026-12-vibe-coded-tools/) | [Ask HN: Are you using your co-workers vibecoded tools?](https://news.ycombinator.com/item?id=50908326) |

## Method

- The full thread is read and each top-level answer is coded by hand (stance, reasons, tool types, roles).
- Counts are approximate and reflect what commenters say. They are not measured data.
- Commenters are not named: the studies report roles and tool types, not authors.
- Pages are vibe-coded with [Claude Code](https://claude.com/claude-code).

## About me

I'm [Renaud Pawlak](https://www.linkedin.com/in/renaud-pawlak/), a researcher at [LIST](https://www.list.lu/) (Luxembourg Institute of Science and Technology), working on **frugal AI**: getting the value of AI at a fraction of the compute, energy and cost.

I'm **looking for industrial and research partnerships**. If this work resonates with you, [let's connect on LinkedIn](https://www.linkedin.com/in/renaud-pawlak/).

## Repository layout

```
studies/<yyyy-mm-topic>/index.html    one self-contained page per study
```

Study links point to GitHub Pages, so the pages open rendered rather than as source code.
