# Queen of Tactics

A league of Championship Manager 01/02 tactics. Every tactic plays Serie A with a big club (Milan), a mid-table club (Perugia) and a small one (Modena), up to 100 seasons, and nobody touches it during the match. The AI clubs play the game's original tactics. The engine is 3.9.68 with three small patches. One of them switches off the extra boost for high Positioning and Marking. Another one is about the central attacking midfielder: at these three clubs he pays only for his Attacking Midfielder rating, not for Attacker as well. The AI clubs still play by the original rule.

**The league page: https://kj838383.github.io/queen-of-tactics/**

## The first results

The first round has only just started: more than 300 tactics, 25 seasons each. The 4-2-3-1s went first, and the rest of the results will come out from the bottom up. [The table is on the page](https://kj838383.github.io/queen-of-tactics/).

| | Tactic | Creator | Points | Seasons | Big | Mid | Small |
|---:|---|---|---:|---:|---:|---:|---:|
| 1 | [4231_Tapani Iodine](tactics/4231_Tapani%20Iodine/4231_Tapani%20Iodine.tct) | onur8181 | 71.3 (±1.3) | 25 | 82.9 | 69.4 | 61.7 |
| 2 | [4231_att](tactics/4231_att/4231_att.tct) | onur8181 | 71.2 (±1.2) | 24 | 82.5 | 68.6 | 62.5 |
| 3 | [4-2-3-1_tsc](tactics/4-2-3-1_tsc/4-2-3-1_tsc.tct) | onur8181 | 70.7 (±1.2) | 25 | 83.2 | 69.8 | 59.2 |
| 4 | [4-2-3-1 kgp](tactics/4-2-3-1%20kgp/4-2-3-1%20kgp.tct) | alex91 | 70.4 (±1.2) | 25 | 84.8 | 68.6 | 57.7 |
| 5 | [4-2-3-1_false 9](tactics/4-2-3-1_false%209/4-2-3-1_false%209.tct) | onur8181 | 70.2 (±1.2) | 25 | 81.2 | 71.8 | 57.5 |
| 6 | [4-2-3-1_Classic](tactics/4-2-3-1_Classic/4-2-3-1_Classic.tct) | onur8181 | 69.7 (±1.1) | 24 | 81.6 | 69.1 | 58.3 |
| 7 | [Rabuja 4-2-3-1](tactics/Rabuja%204-2-3-1/Rabuja%204-2-3-1.tct) | RABUJA | 69.6 (±1.6) | 24 | 83.5 | 68.8 | 56.4 |
| 8 | [4-2-3-1 EA](tactics/4-2-3-1%20EA/4-2-3-1%20EA.tct) | scemoka | 68.1 (±1.3) | 25 | 80.6 | 68.2 | 55.4 |
| 9 | [4-2-3-1_basic](tactics/4-2-3-1_basic/4-2-3-1_basic.tct) | onur8181 | 68.1 (±1.4) | 23 | 81.6 | 66.8 | 55.8 |

Points are the average of the three clubs from 30 matches a season against AI clubs, so 90 is the maximum. The number in brackets is the margin of error. Updated 29 December 2026, 9 of more than 300 tactics.

## Test your own tactic

1. Download the tuning kit for [the original database](kit/QueenOfTactics_kit.zip) or [the October 2026 update](kit/QueenOfTactics_kit_October2026.zip) and unzip it into a folder of its own.
2. Put your `.tct` files into the `tactics` folder.
3. Run `START.bat`, and `RESULTS.bat` to see the points.

You'll need Windows and any installation of CM 01/02. The kit makes its own copies of the game, so your game and your saves stay as they are. There's more in the `README.txt` inside.

The game file in the kit also skips the `match_eng..cpp 612` error box (and its twin, 652). The game shows it when a club can't find eleven players for a match, usually a reserve game, and after you click OK the match is played anyway. The kit simply doesn't wait for the click, so a long run won't stop while you're away. Results stay the same.

## What's here

| Folder | What's in it |
|---|---|
| `tactics` | one folder for each tactic, with the `.tct` file, a summary, a CSV file with every season it has played and a zip with every match, just as the game saved it |
| `data` | `league.csv`, the whole table in one file |
| `kit` | the tuning kit |

## Thanks

Most of the tactics come from [Spectral's archive](https://github.com/nakrek/cm0102-tactic-benchmark), and all of them belong to their creators. The game file in the kit is the official 3.9.68 with patches by Nick+Co, Tapani, Saturn and agevak, plus the changes this league needs. The idea of a tactic league comes from Cam F, faz44, Tapani and Spectral.

KJ838383, [champman0102.co.uk](https://champman0102.co.uk/)
