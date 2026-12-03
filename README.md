# Next Stream Picker

*MIST 4600 · Fall 2026 · GitHub Project*

## Problem

A Twitch or YouTube streamer has to pick a new game to play on stream, and a bad pick means an empty chat. Streamers want a game that **a lot of people are playing right now**, that is **recent enough to still be news**, and that is **fun to watch**.

**My app helps a streamer decide which game to play next on stream by finding recent games with big crowds and asking Gemini whether each one is exciting to watch.**

## What it does

The app uses `steam_games.csv` (the 1,000 Steam games with the most reviews) and answers three sub-questions:

| # | Sub-question | What the app tells the streamer |
|---|---|---|
| 1 | **Crowds:** which games have many players online at once? | How many games have 10,000+ players online at once, and the 5 biggest crowds. (`find_crowds`) |
| 2 | **Freshness:** which of those crowded games are recent? | How many were released in 2022 or later, and whether recent games or older games draw bigger crowds. (`find_fresh`) |
| 3 | **Watchability** *(my own idea)*: is each top game exciting, relaxing, or story-driven to watch? | A shortlist of the 5 recent games with the biggest crowds, each labeled by Gemini. (`make_shortlist`) |

The app uses a class, `StreamPick`, for each shortlisted game. The streamer picks the vibe they want (`WANTED`), and the app lists the shortlisted games that match.

**Outside tool:** the Gemini LLM API reads each game's store description and labels its vibe, which answers sub-question 3.

## How to run it

1. Put `Next_Stream_Picker.ipynb` and `steam_games.csv` in the **same folder** in your Google Drive.
2. Open the notebook in Google Colab.
3. Add your Gemini key to **Colab Secrets** (key icon on the left) with the name `GOOGLE_API_KEY`, and turn on **Notebook access**. Get a free key at [aistudio.google.com](https://aistudio.google.com). The key is never typed into the code.
4. Click **Runtime → Run all**. The first cell asks to connect to Google Drive; click Allow. The Gemini cell makes 5 calls with a 4-second pause between them, so the whole run takes about 30 seconds.
5. To change what kind of stream you want, set `WANTED` in the last code cell to `"exciting"`, `"relaxing"`, or `"story"` and run that cell again.

## Example output

**Sub-question 1 (Crowds)**

```
Games with 10,000+ players online at once: 108 of 1000
                     name  peak_ccu
0        Counter-Strike 2   1212356
181  Monster Hunter Wilds    703236
1     PUBG: BATTLEGROUNDS    616738
2                  Dota 2    555977
911         Split Fiction    201694
```

**Sub-question 2 (Freshness)**

```
Recent (2022 or later): 33 games, median peak 24326.0
Older (before 2022): 75 games, median peak 19240.0
```

New releases draw bigger crowds: the median recent game peaks at 24,326 players online, compared with 19,240 for older games.

**Sub-question 3 (Watchability) and the recommendation**

```
vibe
exciting    3
story       2
Name: count, dtype: int64
Monster Hunter Wilds (2025): 703,236 peak players, vibe: story
Split Fiction (2025): 201,694 peak players, vibe: exciting
Grand Theft Auto V Enhanced (2025): 127,949 peak players, vibe: exciting
R.E.P.O. (2025): 127,336 peak players, vibe: exciting
Kingdom Come: Deliverance II (2025): 77,751 peak players, vibe: story

Games for your stream (vibe wanted: exciting):
- Split Fiction (2025): 201,694 peak players, vibe: exciting
- Grand Theft Auto V Enhanced (2025): 127,949 peak players, vibe: exciting
- R.E.P.O. (2025): 127,336 peak players, vibe: exciting
```

## AI Use Disclosure

> **Edit this section so every line is true for you.** Replace the [brackets] with your own details.

- **Tools I used:** Claude (Anthropic).
- **What I asked:** I gave Claude the project kickoff, the guidelines and rubric, the sample project, and the data file, and asked it to build a simple project that meets the requirements and that I could explain on the final exam.
- **What AI wrote:** the project idea, the notebook code, the text cells, and a draft of this README. The setup cell that finds the data in Drive follows the course's sample project.
- **What I changed:** [list what you changed, for example: ran the notebook, tested it, changed the thresholds, edited the text].
- **What I wrote myself:** [list anything you wrote yourself].
- **Do I understand every line?** [Only write "Yes" after you have gone through every line of the code and can explain it without AI.]
