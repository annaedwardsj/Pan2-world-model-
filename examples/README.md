# Example clips

Five 5-second clips generated with [`PAN2_Colab_Playground.ipynb`](../PAN2_Colab_Playground.ipynb) on a Colab A100 (80 GB). All use the same scene, a glass of water near the edge of a table with wind coming through a window, and change one thing at a time.

Each `.mp4` has a matching `.json` with:
- `idea`: the plain-English prompt I typed
- `caption`: the structured, time-stamped script that the prompt rewriter wrote and PAN 2 actually received
- `seconds` and `steps`: the generation settings

| Clip | Prompt (short) | Steps | What happened |
|---|---|---|---|
| [`pan2_030244.mp4`](pan2_030244.mp4) | Full glass near the table edge; a gust "rattles" it | 30 | The curtain billows in from the window and the water sloshes; the glass stays put. The model added the curtain on its own to explain the wind. |
| [`pan2_032237.mp4`](pan2_032237.mp4) | Almost empty cup near the edge; a gust "rattles" it | 30 | The glass shifts slightly. The background noticeably changes partway through the clip. |
| [`pan2_033504.mp4`](pan2_033504.mp4) | Half-empty cup leaning over the edge; a gust "rattles" it | 30 | The glass tilts at the table edge, and its shape appears to warp near the end. |
| [`pan2_034832.mp4`](pan2_034832.mp4) | Half-empty cup half off the table; a gust "rattles" it | 30 | **Physics failure:** the glass sits fully on the table, and water bursts out through its side while the glass stays intact. The script said the glass would wobble "on the brink of falling without toppling." |
| [`pan2_041025.mp4`](pan2_041025.mp4) | Half-full glass at the edge; the wind pushes it, it tips over and falls | 40 | The glass tips off the table, water streams out, and it splashes on the tile floor. The script said the glass shatters, but in the video it lands intact. |

## What these show

- **Wording decides the outcome.** With a vague verb ("rattles"), the prompt rewriter chose not to let the glass fall, even when it was placed half off the table. Saying plainly that the glass tips over and falls produced the fall.
- **The script and the video can disagree.** In the last clip, the script says the glass shatters, but the video model rendered it landing whole.

![Prompt wording comparison](prompt_wording_comparison.jpg)
