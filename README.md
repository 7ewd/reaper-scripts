# REAPER scripts

[English](#english) | [日本語](#日本語)

## English

Lua scripts (ReaScripts) for REAPER that cut dialogue or vocals into single syllables and put them on the song's grid.
No SWS or other extensions are needed. Made with REAPER 7.81 on Windows.

| Script | What it does |
|---|---|
| [auto sentence mixing.lua](auto%20sentence%20mixing.lua) | Splits dialogue items into syllables automatically and lines them up on the grid |
| [Quantize selected items to grid.lua](Quantize%20selected%20items%20to%20grid.lua) | Moves the edges of items you have already split to the nearest grid lines |

The comments and messages inside the scripts are in Japanese.

### Samples

| File | Contents |
|---|---|
| [before_audio.wav](before_audio.wav) | The original dialogue placed over the song |
| [after_audio_v2.wav](after_audio_v2.wav) | The result of running `auto sentence mixing.lua` once, with no manual edits |

### Installation

1. Download the `.lua` files and put them anywhere you like
2. In REAPER, open "Actions" → "Show action list"
3. Choose "New action" → "Load ReaScript..." and select the `.lua` file
4. Assign a shortcut key if you want one

### auto sentence mixing.lua

1. Place each dialogue item on the grid line where it should start
2. Select only the dialogue items and run the script (you can select several; do not select the song)

The script finds where each sound begins and splits there. Each syllable then gets a number of grid steps based on its length,
such as one for a short syllable and two for a long one, and is time-stretched to fill them without changing its pitch.
Long silences inside a sentence are shortened, and the last syllable keeps its natural length.

#### How it works

The script looks only at the sound. It uses no AI or speech recognition, so it does not know which words are spoken.

![The three stages of splitting one line: finding the voice, finding where each sound begins, and stretching the pieces onto the grid](docs/how-it-works.en.svg)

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

#### Main settings (at the top of the file)

| Setting | Default | Meaning |
|---|---|---|
| `SPEED` | 1.44 | Higher values give each syllable fewer grid steps, so the speech gets faster |
| `DETAIL` | 1.0 | Higher values split into smaller pieces |
| `GRID_DIVIDE` | 0 | How many parts to divide each grid step into (0 = automatic) |
| `PAUSE_SHRINK` | 3 | Silences inside a sentence are shortened to 1/this value |

Detection was tuned on a few lines of Japanese dialogue and a song at 150 BPM.
Splitting may be less accurate for other languages, or for audio with background music or noise.

### Quantize selected items to grid.lua

Select all of the split items and run the script. The edge shared by two neighbouring items moves as one,
so no gaps or extra overlaps appear. Crossfades made when splitting keep their length.

#### Main settings (at the top of the file)

| Setting | Default | Meaning |
|---|---|---|
| `STRENGTH` | 1.0 | Quantize strength (0.0 to 1.0) |
| `STRETCH` | true | Whether to time-stretch items to their new length |
| `JOIN_GAP` | 0.03 | Gaps of up to this many seconds are treated as connected and closed |
| `SHOW_SETTINGS_UI` | false | Whether to ask for the strength each time the script runs |

### Notes for both scripts

- The grid's swing setting is ignored
- A single undo restores the original items

## 日本語

台詞やボーカルを一音ずつ切って、曲のグリッドに乗せるための REAPER 用 Lua スクリプト（ReaScript）です。
SWS 拡張などの追加インストールは不要です。REAPER 7.81（Windows）で作成しました。

| スクリプト | できること |
|---|---|
| [auto sentence mixing.lua](auto%20sentence%20mixing.lua) | 台詞のアイテムを一音ずつ自動で分割し、グリッドに乗せて並べる |
| [Quantize selected items to grid.lua](Quantize%20selected%20items%20to%20grid.lua) | すでに一音ずつ分割してあるアイテムの境界を、一番近いグリッド線に合わせる |

### サンプル音声

| ファイル | 内容 |
|---|---|
| [before_audio.wav](before_audio.wav) | 元の台詞を、そのまま曲に重ねたもの |
| [after_audio_v2.wav](after_audio_v2.wav) | `auto sentence mixing.lua` を1回実行しただけの結果（手直しなし） |

### インストール

1. `.lua` ファイルをダウンロードして、好きな場所に置く
2. REAPER の「Actions」→「Show action list」を開く
3. 「New action」→「Load ReaScript...」で `.lua` ファイルを選ぶ
4. 必要ならショートカットキーを割り当てる

### auto sentence mixing.lua

1. 台詞のアイテムを、開始したいグリッド線に置く
2. 台詞のアイテムだけを選択して実行する（複数選択可。曲のアイテムは選択しない）

音の立ち上がりを検出して分割し、短い音は1マス、伸ばす音は2マスというように長さに応じたマス数を割り当て、
音程を保ったままタイムストレッチして隙間なく並べます。文の途中の長い無音は詰め、語尾は自然な長さで残します。

#### 仕組み

音の変化だけを見て分割しています。AI や音声認識は使っていないので、何と言っているかは判断していません。

![1つの台詞が分割される3段階。声のある部分を探し、音の始まりを探し、グリッドに合わせて伸縮する](docs/how-it-works.ja.svg)

1. **音を読み取る** … 5ミリ秒ごとに、32 の周波数帯の音量を測ります。
2. **声のある部分を探す** … 0.1秒以上の無音で区切ります。息のようにとても小さい音だけの部分は除きます。
3. **音の始まりを探す** … 各時点の直前と直後の 40ミリ秒ずつを比べ、強くなった周波数帯だけを合計します。その山が分割点の候補です。図の「ティ」から「に」のように、全体の音量があまり変わらない境目も見つけられます。
4. **分割点を選ぶ** … 「山が高いこと」と「1音の長さが標準（0.2秒）に近いこと」の両方が、一番良くなる組み合わせを選びます。声の区間そのものが短い場合を除き、0.055秒より短くは切りません。
5. **マス数を決める** … 音が聞こえている長さで決めます。「一番大きいところから 10dB 下がるまで」と「次の音まで」の平均です。ゆっくり消えていく音は、前者だけを使います。
   マス数は `1 + (聞こえる長さ ÷ (1マスの長さ × SPEED)) の整数部分` です。1マスが 0.1秒なら、0.144秒以上の音が 2マスになります。
6. **無音を詰める** … 台詞の途中の無音は約 1/3 にして、マス単位に丸めます。
7. **並べる** … 最初の音をアイテムの開始位置に一番近いグリッド線に置き、残りを順番に並べます。音程を保ったまま（élastique Soloist）、元の 0.5〜2.2倍の速さで伸縮します。それでも収まらない分は、音の後ろを切ります。

同じトラックの次のアイテムにぶつかる場合は、マス数を減らして詰めます。それでも収まらないときは、メッセージでお知らせします。

**苦手なこと:** つながって聞こえる音は、1つのまま残ることがあります。図の例では「りゅう」と「し」が分かれていません。そういう場所は手で分割するか、Undo してから `DETAIL` を少し上げて実行し直してください。ただし、上げると切りたくない音まで分かれることがあります。この台詞では、1.2 にすると「し」は分かれますが、「パー」も2つに切れます。

#### 主な設定（ファイルの先頭にあります）

| 設定 | 初期値 | 内容 |
|---|---|---|
| `SPEED` | 1.44 | 大きいほど1音のマス数が減って早口になる |
| `DETAIL` | 1.0 | 大きいほど細かく分割する |
| `GRID_DIVIDE` | 0 | グリッド1マスを何等分して使うか（0 = 自動） |
| `PAUSE_SHRINK` | 3 | 文の途中の無音を何分の1に詰めるか |

検出の設定は、少数の日本語の台詞と BPM 150 の曲で調整しています。
BGM やノイズの入った音声では、分割の精度が下がることがあります。

### Quantize selected items to grid.lua

分割済みのアイテムをまとめて選択して実行します。隣り合うアイテムの境界を1つの境界として動かすので、
隙間や余計な重なりができません。分割時のクロスフェードは長さを保ちます。

#### 主な設定（ファイルの先頭にあります）

| 設定 | 初期値 | 内容 |
|---|---|---|
| `STRENGTH` | 1.0 | クオンタイズの強さ（0.0〜1.0） |
| `STRETCH` | true | 新しい長さに合わせてタイムストレッチするか |
| `JOIN_GAP` | 0.03 | この秒数以下の隙間は、つながった音とみなして閉じる |
| `SHOW_SETTINGS_UI` | false | 実行時に強さを入力するダイアログを出すか |

### 共通の注意

- グリッドのスウィング設定は反映されません
- どちらも Undo 1回で元に戻せます
