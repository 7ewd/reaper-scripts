# REAPER scripts

English | [日本語](docs/README.ja.md)

Lua scripts (ReaScripts) for REAPER that cut dialogue or vocals into single syllables and put them on the song's grid.
No SWS or other extensions are needed. Made with REAPER 7.81 on Windows.

| Script | What it does |
|---|---|
| [auto sentence mixing.lua](auto%20sentence%20mixing.lua) | Splits dialogue items into syllables automatically and lines them up on the grid |
| [quantize selected items.lua](quantize%20selected%20items.lua) | Moves the edges of items you have already split to the nearest grid lines |

The comments and messages inside the scripts are in Japanese.

## Samples

The players start muted. Click the speaker icon to turn the sound on.

**Before:** the original dialogue placed over the song ([before_audio.wav](docs/audio/before_audio.wav))

https://github.com/user-attachments/assets/61c4005c-2317-470e-b31c-521ee686a0d5

**After:** the result of running `auto sentence mixing.lua` once, with no manual edits ([after_audio_v2.wav](docs/audio/after_audio_v2.wav))

https://github.com/user-attachments/assets/b9d7ad63-827d-4876-9a3e-bddb39507765

## Installation

1. Download the `.lua` files and put them anywhere you like
2. In REAPER, open "Actions" → "Show action list"
3. Choose "New action" → "Load ReaScript..." and select the `.lua` file
4. Assign a shortcut key if you want one

## auto sentence mixing.lua

1. Place each dialogue item on the grid line where it should start
2. Select only the dialogue items and run the script (you can select several; do not select the song)

The script finds where each sound begins and splits there. Each syllable then gets a number of grid steps based on its length,
such as one for a short syllable and two for a long one, and is time-stretched to fill them without changing its pitch.
Long silences inside a sentence are shortened, and the last syllable keeps its natural length.

### How it works

The script looks only at the sound. It uses no AI or speech recognition, so it does not know which words are spoken.

![The three stages of splitting one line: finding the voice, finding where each sound begins, and stretching the pieces onto the grid](docs/images/how-it-works.en.svg)

1. **Read the sound.** The loudness of 32 frequency bands is measured every 5 ms.
2. **Find the voice.** A silence of 0.1 s or longer separates two stretches of voice. Very quiet stretches, such as breaths, are dropped.
3. **Find where sounds begin.** At each moment, the 40 ms before and the 40 ms after are compared, counting only the bands that got louder. Each peak is a possible split point. This also catches changes such as "ti" to "ni" in the figure, where the overall loudness barely moves.
4. **Choose the split points.** The script picks the combination that best balances two things: strong peaks, and pieces close to a typical syllable length (0.2 s). No piece is made shorter than 0.055 s, unless the whole stretch of voice is that short.
5. **Give each sound a number of grid steps.** This is based on how long the sound is heard: the average of the time until it drops 10 dB below its peak and the time until the next sound. If it fades out slowly, only the first of these counts.
   The number of steps is `1 + floor(heard length ÷ (step length × SPEED))`. With 0.1 s steps, sounds of 0.144 s or longer get two steps.
6. **Shorten the pauses.** Silences inside a line become about 1/3 as long, rounded to whole steps.
7. **Place the pieces.** The first piece goes on the grid line nearest to the start of the item, and the rest follow in order. Each piece is stretched with its pitch kept (élastique Soloist), at 0.5 to 2.2 times the original speed. Anything that still does not fit is cut from the end of the piece.

If the result would run into the next item on the track, the script squeezes it by giving sounds fewer steps. If it still does not fit, a message tells you so.

**What it gets wrong:** sounds that run into each other can stay in one piece. In the figure, "ryū" and "shi" were not separated. Split such places by hand, or undo, raise `DETAIL` a little, and run the script again. A higher `DETAIL` can also cut sounds you want whole: at 1.2, this line gets "shi" on its own, but "pā" is cut in two.

### Main settings (at the top of the file)

| Setting | Default | Meaning |
|---|---|---|
| `SPEED` | 1.44 | Higher values give each syllable fewer grid steps, so the speech gets faster |
| `DETAIL` | 1.0 | Higher values split into smaller pieces |
| `GRID_DIVIDE` | 0 | How many parts to divide each grid step into (0 = automatic) |
| `PAUSE_SHRINK` | 3 | Silences inside a sentence are shortened to 1/this value |

Detection was tuned on a few lines of Japanese dialogue and a song at 150 BPM.
Splitting may be less accurate for other languages, or for audio with background music or noise.

## quantize selected items.lua

Select all of the split items and run the script. The edge shared by two neighbouring items moves as one,
so no gaps or extra overlaps appear. Crossfades made when splitting keep their length.

### Main settings (at the top of the file)

| Setting | Default | Meaning |
|---|---|---|
| `STRENGTH` | 1.0 | Quantize strength (0.0 to 1.0) |
| `STRETCH` | true | Whether to time-stretch items to their new length |
| `JOIN_GAP` | 0.03 | Gaps of up to this many seconds are treated as connected and closed |
| `SHOW_SETTINGS_UI` | false | Whether to ask for the strength each time the script runs |

## Notes for both scripts

- The grid's swing setting is ignored
- A single undo restores the original items
