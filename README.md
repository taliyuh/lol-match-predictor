<div align="center">

# lol-match-predictor

**Fifteen minutes into a League of Legends match, who is going to win?**

[![Model](https://img.shields.io/badge/Model-XGBoost-1F6FEB)](https://xgboost.ai/)
[![Data](https://img.shields.io/badge/Data-Riot_API-D32936)](https://developer.riotgames.com/)
[![Language](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Report](https://img.shields.io/badge/Report-PDF-D9772B)](docs/lolai.pdf)

<img src="docs/media/hero.webp" width="100%" alt="A map of the predicted win probability over gold lead and experience lead. The boundary between winning and losing shifts as one team takes dragons">

*What the trained model believes: gold lead against experience lead. The border moves when a team takes dragons.*

</div>

We collected **22 175 ranked matches**, froze each one at minute 15, and trained a model on what the scoreboard says at that moment.
It is right about **three times out of four**.

<img src="docs/media/numbers.svg" width="100%" alt="22 175 matches collected through the Riot API; 74.5 % accuracy on 3 697 matches the model was not fitted on; 0.83 ROC AUC, from the first 15 minutes only; ≈ 800 gold is what one dragon is worth to the model">

<div align="center">

[How it works](#how-it-works) · [Does it work?](#does-it-work) · [What it learned](#what-it-learned) · [Limits](#limits) · [Quick start](#quick-start)

</div>

---

## How it works

<img src="docs/media/how-it-works.svg" width="100%" alt="Riot API, first 15 minutes of each match, 22 features, XGBoost with randomised search, win probability">

Nearly every number is a **difference between the teams**, so the model learns what a lead is worth and not how a typical score looks.

---

## Does it work?

|  | Blue predicted | Red predicted |
|---|---|---|
| **Blue won** | **1 337** | 489 |
| **Red won** | 453 | **1 418** |

Accuracy 74.5 %, ROC AUC 0.83 on 3 697 matches. The mistakes are balanced: it does not simply favour one side.

### Is it easier for good players or bad ones?

<img src="docs/media/tiers.svg" width="100%" alt="Accuracy by skill tier. Solo queue only: low 74.9, mid 78.3, high 77.5, elite 75.0, all 75.1. Both queues: low 77.2, mid 74.1, high 75.5, elite 74.5, all 74.5.">

**Solo queue in the middle tiers is the most predictable**: 78.3 %. Mixing in flex queue makes most tiers harder, but helps in the lowest one.

---

## What it learned

<img src="docs/media/importance.svg" width="100%" alt="Feature importance by gain: early impact score 131, gold 37, dragons 19, experience 12, grubs 10, cs 9, towers 7">

- **Gold and experience decide most of it.** The “early impact score” on top is almost exactly 0.7 × gold + 0.4 × experience.
- **One dragon is worth about 700–900 gold.** That is how far one dragon moves the 50/50 line, and two move it by about 1 700–2 000.
- **Dragons can turn a losing game.** A team that is 1 000 gold and 800 experience behind wins a little under 40 % of the time. With two dragons more than the enemy, it becomes the favourite: 54 %.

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
[drone-control](https://github.com/taliyuh/drone-control) · [semantic-grasp-sort](https://github.com/taliyuh/semantic-grasp-sort) · [moveit-servo-pose-tracking](https://github.com/taliyuh/moveit-servo-pose-tracking) · [tiago-collision-prediction](https://github.com/taliyuh/tiago-collision-prediction) · [swarm-herding-drone](https://github.com/taliyuh/swarm-herding-drone) · [ecg-signal-analyser](https://github.com/taliyuh/ecg-signal-analyser)

</div>
