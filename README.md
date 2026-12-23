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

Main settings (at the top of the file)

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

Main settings (at the top of the file)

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

主な設定（ファイルの先頭にあります）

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

主な設定（ファイルの先頭にあります）

| 設定 | 初期値 | 内容 |
|---|---|---|
| `STRENGTH` | 1.0 | クオンタイズの強さ（0.0〜1.0） |
| `STRETCH` | true | 新しい長さに合わせてタイムストレッチするか |
| `JOIN_GAP` | 0.03 | この秒数以下の隙間は、つながった音とみなして閉じる |
| `SHOW_SETTINGS_UI` | false | 実行時に強さを入力するダイアログを出すか |

### 共通の注意

- グリッドのスウィング設定は反映されません
- どちらも Undo 1回で元に戻せます
