# dual-rail-cipher

Dual-rail cipher is a zero-dependency word-cipher playground in one card. A forward pass swaps matching words in place and recolors them, while a second rail floats iMessage-style bubbles above the words they belong to. The dictionary is editable live, and a backward scan reverses each word before matching so a form like `na` can surface `an` → `na` (not available → North America).

## Run

Open `index.html` directly, or serve the folder with one command:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. There is no build step, so the same file works on GitHub Pages.

## Default rules

Longest match wins on the forward pass, so `dragon` becomes `devil` instead of being sliced by `ra` → `evil`, and `Elon` becomes `Enon` instead of being sliced by `on` → `ol`. `EL` is a case-sensitive pair: `E-L` maps to `T-O`, two letters, not `TOO`. `TOOOOOOO` is a `T` followed by exactly seven O's (eight characters) and does not fire inside a longer run of O's.

| From | To | Mode | Direction | Notes |
| --- | --- | --- | --- | --- |
| `lo` | `no` | color-swap | forward | Swap the letters and recolor the word |
| `ra` | `evil` | bubble | forward | iMessage-style bubble, lowercase `evil` |
| `on` | `ol` | color-swap | forward | Yields to longer matches such as `Elon` and `dragon` |
| `dragon` | `devil` | bubble | forward | Bubble rail, same family as `ra` → `evil` |
| `Elon` | `Enon` | color-swap | forward | Longest match beats `on` → `ol` |
| `Anthony` | `Ant-holy` | bubble | forward | Signature-style bubble |
| `an` | `na` | color-swap | backward | Backward scan. `na` / not available → North America |
| `EL` | `TO` | color-swap | forward | Red `#ff4d4f`. `E-L` maps to `T-O`, two letters, not `TOO` |
| `GAM` | `TOO` | color-swap | forward | Red letters |
| `TOOOOOOO` | `gam ken` | bubble | forward | Rare-case demonstration: `T` plus exactly seven O's fire a bubble spelled `gam ken` (G-A-M space K-E-N) |
| `OR` | `light` | color-swap | forward | Case-sensitive uppercase swap. |
| `ED` | `testimony` | color-swap | forward | Sometimes also maps to witness. |

The preloaded sample fires every row except the case-sensitive `OR` and `ED` pairs, which are not in that sentence:

`Anthony warned Elon on a lo ra night that dragon EL and GAM would answer na when TOOOOOOO appeared.`

Load sample 2 preloads `Chef EL served slow ramen in crisp sleet, then yelled TOOOOOOO!`, firing `EL` → `TO`, `lo` → `no` (`slow` → `snow`), an `evil` bubble over `ra` in `ramen`, and `TOOOOOOO` → `gam ken`.

## Carousel

Five 4:5 share cards tell one pass through the prompt box, for X and Instagram. Each file is an image-generation prompt (Grok Imagine or Midjourney) with YAML frontmatter. The rendered sentence is the sample above.

01. **Blank box.** The dark dual-rail prompt box is empty, caret blinking, waiting. [`carousel/01-blank-box.md`](carousel/01-blank-box.md)

   ![A dark dual-rail prompt card with an empty input line, a blinking caret, and the label Dual rail, waiting for a sentence.](images/01-blank-box.png)

02. **Typing.** The verbatim sample is being typed in, still plain, with no rules fired. [`carousel/02-typing.md`](carousel/02-typing.md)

   ![A dark prompt box showing the full sample sentence being typed in plain white text, with a caret at the end and no cipher colors or bubbles yet.](images/02-typing.png)

03. **Swaps firing.** Inline swaps light up: red `EL` → `TO`, red `GAM` → `TOO`, `lo` → `no`, `on` → `ol`, `Elon` → `Enon`, and the backward `an` → `na` mark. [`carousel/03-swaps-firing.md`](carousel/03-swaps-firing.md)

   ![The dark prompt box with inline color swaps lit: red TO, red TOO, mint no, ol, and Enon, plus a backward na mark. Bubble words are still plain.](images/03-swaps-firing.png)

04. **Bubble rail.** iMessage bubbles rise above their anchors: lowercase `evil` over `ra`, `devil` over `dragon`, and signature `Ant-holy` over `Anthony`. [`carousel/04-bubble-rail.md`](carousel/04-bubble-rail.md)

   ![Dark dual-rail card with iMessage bubbles reading evil, devil, and signature Ant-holy floating directly above ra, dragon, and Anthony.](images/04-bubble-rail.png)

05. **gam ken reveal.** The finished dual rail, with the `T` plus seven O's trigger opening a `gam ken` bubble and a small griffin emblem. [`carousel/05-gam-ken-reveal.md`](carousel/05-gam-ken-reveal.md)

   ![Finished dark dual-rail card with every swap and bubble lit, including a gam ken bubble above a T followed by seven O's and a small gold griffin emblem.](images/05-gam-ken-reveal.png)

