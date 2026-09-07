# EURO 2024 Final — Spain vs England

Event-level analysis of the EURO 2024 final, built on StatsBomb open data in Python. The focus is on **how Spain moved the ball into the final third and who held their passing structure together**, with tournament-wide shot quality as context.


## The question

Spain beat England 2–1 in Berlin having spent most of the match attacking through wide areas. Rather than describing what happened, this analysis asks three things:

1. Who actually progressed the ball into the final third, and did they pass it there or carry it?
2. Which players held the passing network together, as opposed to simply touching the ball most?
3. Across the tournament, who generated the best shots rather than the most?

## Data

- **Source:** [StatsBomb Open Data](https://github.com/statsbomb/open-data), free for public use under StatsBomb's open data licence.
- **Scope:** the final in detail, plus all EURO 2024 events for the tournament-wide sections.
- **Access:** loaded directly in Python via `statsbombpy`, no local data download needed.

## Method

- **Final-third progression** counts any completed pass or any carry that starts outside the final third and ends inside it (`x > 90` on StatsBomb's 120×80 pitch). Passes and carries are counted separately, then combined — restricting progression to passes alone would badly understate ball-carriers, which turns out to matter here.
- **Touch maps** bin every on-ball event for a player into a 6×4 grid and normalise, so the two wingers can be compared on the same colour scale.
- **Pass networks** are built as a directed graph of completed passes between teammates, weighted by volume. Degree centrality measures involvement in circulation; betweenness measures how often a player sits on the shortest path between others **the connector role**.
- **Shot quality** uses StatsBomb xG with penalties excluded throughout.

---

## Findings

**Nico Williams progressed the ball into the final third more than any other Spain player, and did it by carrying.**
Williams recorded 37 progressions (12 passes, 25 carries), well clear of Carvajal and Yamal on 23 each. His 25 carries are nearly double the next-highest figure, Yamal's 14. Spain's main route forward wasn't a passing combination; it was one player carrying the ball into the final third 25 times from the left.

**The two flanks progressed the ball in different ways.**
Yamal split his 23 progressions fairly evenly (9 passes, 14 carries), while Carvajal's 23 leaned toward passing (13 passes, 10 carries) : the highest final-third pass count of any Spain player. The right side built through combination between full-back and winger; the left side was Williams carrying. Two near-identical totals produced by two different mechanisms, which a combined progression count on its own would hide.

**The player who held Spain's passing structure together came on at half-time.**
Zubimendi recorded the highest betweenness centrality in Spain's network (0.27) despite playing only the second half after replacing Rodri. Olmo was second on 0.21 and also had the highest degree centrality (1.62), making him both heavily involved and structurally important. Carvajal shows the opposite profile: high degree centrality (1.46) but near-zero betweenness (0.03) — constantly on the ball, rarely the link between others. Involvement and structural importance are not the same thing.

**Tournament-wide, the highest xG total came from the most efficient shooter, not the busiest.**
Kane led all players with 2.27 non-penalty xG from 17 shots, around 0.13 xG per shot. Mbappé took more shots than anyone (23) for 1.72 xG, roughly 0.07 per shot, and scored none. Ronaldo's 22 shots returned 2.19 xG and no non-penalty goals. The difference is shot selection: getting into good positions less often is a different problem from getting into poor positions constantly.

---

## What's in the notebook

**The final**

- Final-third passes, carries and combined progressions by player, with a stacked bar chart
- Progression map for an individual player, passes and carries plotted on the pitch
- Normalised touch-map comparison: Nico Williams vs Lamine Yamal
- Cumulative xG race across the 90 minutes, with goals marked
- Passes per minute for both teams as a tempo trace
- Pass network graph for Spain, plotted on average player positions
- Degree centrality and betweenness centrality table

**The tournament**

- Non-penalty shots, goals and xG by player across EURO 2024
- Shot map for the tournament's highest-xG player

## Running it

```bash
pip install statsbombpy mplsoccer highlight_text networkx
```

Open `2024 Euro Finals Analysis.ipynb` and run all cells top to bottom.

## Limitations

- Event data covers on-ball actions only. Off-ball movement, defensive shape and pressing aren't visible here, so "how Spain progressed" means how the ball moved, not how the space was created.
- One match is a small sample; the tournament-wide sections partly offset that.
- Network metrics aren't minutes-adjusted, so Zubimendi's betweenness reflects half a match against a full one for the starters. The finding holds, but the number isn't directly comparable.
- Degree centrality is computed on a directed graph, so in- and out-degree both contribute and values can exceed 1. Treat it as relative rather than absolute.
- xG models vary between providers; these values are comparable within StatsBomb data only.

## Author

Suryansh Somvanshi — Data Analyst, Liverpool.
MSc Sports and Business Management, University of Liverpool.
