<div align="center">

# lol-match-predictor

**Fifteen minutes into a League of Legends match, who is going to win?**

[![Model XGBoost](https://img.shields.io/badge/Model-XGBoost-4e6184?style=flat-square&labelColor=1f2328)](https://xgboost.ai/)
[![Data Riot API](https://img.shields.io/badge/Data-Riot_API-4e6184?style=flat-square&labelColor=1f2328)](https://developer.riotgames.com/)
[![Python 3](https://img.shields.io/badge/Python-3-4e6184?style=flat-square&labelColor=1f2328)](https://www.python.org/)
[![Report PDF](https://img.shields.io/badge/Report-PDF-4e6184?style=flat-square&labelColor=1f2328)](docs/lolai.pdf)

[How it works](#how-it-works) · [Results](#results) · [What it learned](#what-it-learned) · [Limits](#limits) · [Quick start](#quick-start)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-dark.webp">
  <img src="docs/media/hero-light.webp" width="100%" alt="A map of the predicted chance of winning over gold lead and experience lead. The line between winning and losing moves as blue takes or loses dragons">
</picture>

<div align="center">

*What the trained model believes. The line of an even game moves when a team takes dragons.*

</div>

We collected **22,175 ranked matches**, froze each one at minute 15, and trained a model on what the scoreboard says at that moment.
It is right about **three times out of four**.

---

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/system-dark.svg">
  <img src="docs/media/system-light.svg" width="100%" alt="Block diagram. The Riot API gives the timeline of each match. The state at minute 15 is split into the totals of the blue and the red team, which are subtracted. The leads, together with rank, queue and champion classes, go into XGBoost, which returns the probability that blue wins.">
</picture>

Nearly every number is a **difference between the teams**, so the model learns what a lead is worth and not how a typical score looks.

---

## Results

|  | Blue predicted | Red predicted |
|---|---|---|
| **Blue won** | **1,337** | 489 |
| **Red won** | 453 | **1,418** |

Accuracy 74.5%, ROC AUC 0.83 on 3,697 matches. The mistakes are balanced: it does not simply favour one side.

### Is it easier for good players or bad ones?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/tiers-dark.svg">
  <img src="docs/media/tiers-light.svg" width="100%" alt="Accuracy by tier. Solo queue only: all 75.1, low 74.9, mid 78.3, high 77.5, elite 75.0. Solo and flex: all 74.5, low 77.2, mid 74.1, high 75.5, elite 74.5.">
</picture>

**Solo queue in the middle tiers is the most predictable**, at 78.3%. Adding flex queue makes most tiers harder, but helps in the lowest one.

---

## What it learned

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/importance-dark.svg">
  <img src="docs/media/importance-light.svg" width="100%" alt="Feature importance, average gain per split: early impact score 131, gold lead 37, dragon lead 19, experience lead 12, grub lead 10, creep score lead 9, red assassins 8, blue assassins 7, tower lead 7.">
</picture>

- **Gold and experience decide most of it.** The “early impact score” on top is almost exactly 0.7 × gold + 0.4 × experience.
- **One dragon is worth about 700–900 gold.** That is how far one dragon moves the 50/50 line, and two move it by about 1,700–2,000.
- **Dragons can turn a losing game.** A team that is 1,000 gold and 800 experience behind wins a little under 40% of the time. With two dragons more than the enemy, it becomes the favourite: 54%.

These are the model's beliefs, taken from the trained trees. They describe what goes together, not what causes a win.

<details>
<summary><b>A look at the data</b></summary>
<br>

<table>
<tr>
<td width="50%"><img src="charts/gold_lead_vs_outcome.png" width="100%" alt="Gold lead at 15 minutes for won and lost matches"></td>
<td width="50%"><img src="charts/rank_distribution.png" width="100%" alt="Number of matches per rank"></td>
</tr>
<tr>
<td><img src="charts/champion_winrates_top.png" width="100%" alt="Champions with the highest win rate"></td>
<td><img src="charts/class_distribution.png" width="100%" alt="How often each champion class is played"></td>
</tr>
</table>

More in [`charts/`](charts).

</details>

---

## Limits

- **The test matches also chose when to stop training**, so the accuracy is slightly optimistic. Cross-validation on the training part gives an AUC of 0.84.
- **One server (EUNE), 374 players.** Other regions may play differently.
- **One support class is missing.** “Enchanter” is spelled in two ways in the code, so its count never reaches the model.
- **Only the state at minute 15.** Who the players are, and how they usually play, is not known.

---

## Quick start

```bash
pip install -r requirements.txt
```

The ten trained models are in `models/`. The matches are **not** included, because Riot does not allow player data to be shared;
`match_data.csv` holds a few examples of the format. To collect your own:

1. Get a key at [developer.riotgames.com](https://developer.riotgames.com/) and put it in `.env` as `RIOT_API_KEY=…`
2. List players in `players.py`
3. Run:

```bash
python3 data.py
```

```bash
python3 multi_preprocessing.py
```

```bash
python3 multi_models.py
```

<details>
<summary><b>What is where</b></summary>
<br>

| | |
|---|---|
| `data.py`, `players.py` | collect matches from the Riot API |
| `champion_data.py` | class of every champion |
| `preprocessing.py`, `multi_preprocessing.py` | features, for one model or for all ten |
| `model.py`, `multi_models.py` | training and evaluation |
| `visualize_data.py`, `visualize_models.py` | the charts |
| `app.py` | collect, prepare and train in one go |
| `docs/lolai.pdf` | the project report |

</details>

---

## Credits

Made by Bartłomiej Hryniewski and Kamila Kiełb. Not endorsed by Riot Games.

---

<div align="center">

**More of my work**<br>
[drone-control](https://github.com/taliyuh/drone-control) · [precise-manipulation](https://github.com/taliyuh/precise-manipulation) · [semantic-grasp-sort](https://github.com/taliyuh/semantic-grasp-sort) · [moveit-servo-pose-tracking](https://github.com/taliyuh/moveit-servo-pose-tracking) · [tiago-collision-prediction](https://github.com/taliyuh/tiago-collision-prediction) · [swarm-herding-drone](https://github.com/taliyuh/swarm-herding-drone) · [ecg-signal-analyser](https://github.com/taliyuh/ecg-signal-analyser)

</div>
