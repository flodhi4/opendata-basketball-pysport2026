## Introduction

([See demo video](https://drive.google.com/file/d/1KFM76RNH2P-kyV8234663ASHHCDNZjyH/view?usp=drive_link)).


Team defense in basketball is a game of choosing your battles, as defenses may surrender a "good" shot to prevent giving up a "great" one. In many cases, defenders have to take risks to prevent the offense from getting what they want. As a result, defenders sometimes provide help defense to support a teammate in trouble, leaving their own assignment open temporarily. Then, when the ball magically finds its way to the wide-open player, defenders scramble to get back, otherwise known as a “closeout”. On the closeout, the defender is making an active decision on how aggressive to be, once again choosing their battles.

<p align="center">
  <img src="submission/results/closeout_three_factors.png" alt="Three factors at the time of the catch: gap, closing speed, and approach angle" width="550">
</p>

A passive closeout risks surrendering a shot, while an aggressive closeout risks falling out of position and left unable to contain a drive. They may also choose to stay in between to balance the cost. In hockey, this is known as “gap control” and is commonly taught to defenders who are skating backwards while trying to contain an offensive player skating forward, as closing the gap too early or late has greater implications. The same concept applies to basketball, where closeout defenders must be quick enough to contest shots, but remain in enough control to switch their momentum and contain drives to the rim.

In this research, we adapt the concept of gap control to closeouts in basketball. We analyze the relationship between gaps, speeds, and closeout decisions, then discuss how this can help coaches/analysts assess individual tendencies and broader effects on team defense.


## Data / How to Run

SkillCorner Open Data. ACB 2025-26 tracking data and Dynamic Events for 10 games, plus season shot and drive aggregates. Data is not included in this repo.

Copy `data/` from https://github.com/SkillCorner/opendata-basketball, and paste into `submission/`. You should have:

```
submission/
|------/data
|------/scripts
|------/results
|------/docs
```

From `submission/scripts` run `uv sync`

Run the notebooks in this order:

1. `aggregate-shots`
2. `aggregate-drives`
3. `aggregate-players`
4. `closeout-tracking-features`
5. `closeout-talent-adjusted`
6. `closeout-shot-suppression`
7. `closeout-gap-control-summary`.

## Expected Points

In the next section, we compute expected points per shot using the Shot Quality provided in the event data. Example: if there were 10 closeouts where 8 led to a shot (e.g. shot by the ball handler, or an assist opportunity), xPTS against would be taken as the sum of (shot quality) x (points value) of all 8 shot attempts.

## Closeout Speed & Gap Relationship

Naturally, speed and gap are correlated (r=0.44), as defenders need to close faster to cover wider gaps. The matrix below segments low/mid/high gap and speed groups. Gap is computed when the ball handler touches the ball, while speed is averaged over the closeout. As gap increases, we expect to concede more points as well. This is highlighted by the large blue sections in the third row, indicating a high frequency of open shots allowed. In high gaps, we see that as speed increases, the frequency of contested shots also increases. In low gaps we see higher frequencies of drives, and as speed increases, defenders are beaten inside more often, thus showing the risks of reckless closeouts. In mid gaps, we see a high proportion of contested shots, but as speed increases defenders are still getting beat off the dribble.

While the low gaps show the lowest xPTS allowed marks, one could argue that mid gaps show “better” process, as some may prefer to surrender contested shots than drives inside. This is explored more later.

What is most interesting is that just by looking at speed and gap, ignoring all other attributes (shooting/driving talent, team structures, etc.), we can clearly differentiate ballhandler decisions.

<p align="center">
  <img src="submission/results/closeout_gap_speed_donuts_percentiles.png" alt="Closeout outcomes by gap and speed percentile groups" width="700">
</p>

## Closeout Trickle-Down Effects

(See demo video). An individual defender may  “succeed” in chasing a shooter off the line. But if they get beat off the dribble, often another defender helps and the defense rotates, possibly creating an open shot somewhere else. Using our concept, we can score closeouts by aggression, then control for the situation and assess how the rest of the defense responds. We suspect that there are instances of reckless defenders being bailed out by strong help defense, and the opposite may exist as well, and these relationships are traditionally difficult to track in public analytics.

## Modelling Limitations

We trained two logistic regression models, one each to model P(shot attempt) and  P(drive), using gap, closing speed, closeout angle, ball handler speed, and season-aggregated shooting/driving tendencies. Based on leave-one-game-out AUC, the models scored 0.79, and 0.74, respectively. This shows the predictive potential of gap control metrics, however with limited data we could not effectively train a model to predict the expected scoring value of each closeout. This would be a future extension with larger samples. With more data, we can account for team and player random effects in a mixed effects model and use it to score each defender on their closeouts.

## Gap Control Implications on Public Research

While closeout decisions are made on the fly, they aren’t necessarily made in a vacuum as teams devise gameplans for these situations, and defenders know who they are closing out on. Currently, public defensive metrics are largely based on primary matchups, and overall impact (e.g. RAPM, WOWY) models. In recent years, the NBA has begun introducing metrics such as BlowBy%, indicating how often a defender gets beat off the dribble. Although this provides more specific insight than RAPM-based metrics, it still does not tell the whole story. By studying gap control, we can break down sequences by pre- and post-closeout actions to identify points of weakness. This would allow us to separate on-ball defense from closeout defense.

## Extensions

Gap control can also be extended to other areas of defense. Particularly, drop coverages in pick and rolls are exactly this; teams are making the active decision to keep a gap between the defender and the ball handler coming off a screen. With gap control, we can identify instances of players too tight or too deep in the drop.
