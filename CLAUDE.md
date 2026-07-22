# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a data-reference folder, not a software project — there is no code to build, lint, or test. It holds culture-specific name-generation templates for the game WorldBox: `English Glyphs.md`, `German Glyphs.md`, `Italian Glyphs.md`, each written in WorldBox's own in-game **onomastics** glyph format so the strings can be pasted directly into the game's naming editor (Culture → Onomastics Glyphs tab → category → **Load template from clipboard**).

Each `*.md` file is self-contained and written for public sharing — it explains what its own templates do and why the words were chosen, with no dev-process narrative. This file is the opposite: it's where the mechanical reference, the iteration history, and the unconfirmed-glyph caveats live, none of which belong in something meant to be published.

## File format (WorldBox onomastics system)

Each category's template serializes to one string:

```
<pattern><|><digit>:<word list>;<digit>:<word list>;...
```

- `0`–`9` — bucket index (the slot referenced; the UI shows these as Roman numerals I–X, 10 max, each just a word/syllable list).
- `|` separates the pattern from the bucket definitions; `;` separates one bucket definition from the next; `<digit>:<words>` defines that bucket's space-separated word bank.
- A bucket doesn't have to be referenced by the pattern to be defined — unused buckets are valid; the game's own default templates use this to store swappable alternates.
- One or more single-letter modifiers can follow a bucket digit, e.g. `9FV` = bucket 9 with two stacked modifiers. The *same* modifier can also stack on itself (e.g. `0Mfff` = bucket 0, male-gated, `f`/Coin repeated three times) — presumably to compound the odds down, but whether the game actually multiplies independent gates like that or just treats the repeat as redundant is unconfirmed.
- Word banks are plain space-separated tokens — a bucket entry can never contain an internal space (e.g. Italian surnames like "De Luca" have to be dropped, not included, since the parser would split them into two words).

### Special-glyph reference

The full 23-symbol special-glyph alphabet, in the order the in-game glyph picker shows the icons, is `lfworub,-_m#/cvdDeEVCMF`. All 23 effects below are confirmed (per the game's own glyph tooltips):

| Symbol | Icon name | Subname | Effect |
|---|---|---|---|
| `l` | stamp | Word Duplicator | Repeats the previous word |
| `f` | **coin** | Chance Decider | 50% chance to activate the glyph on the left. Explains why lowercase `f` shows up on optional connector buckets across every one of the game's real default templates |
| `w` | wild six | Random Building Glyph | Randomly adds a building glyph from 1 to 6 |
| `o` | domino | Ordered Chaos | Adds the building glyphs I–VI in order |
| `r` | parrot | Double Repeater | Repeats the glyph on the left twice |
| `u` | ufo | Capitalizer | Capitalizes all letters in the name |
| `b` | eraser | Letter Remover | Removes the last letter of the last word |
| `,` | ghost | Invisible Divider | Creates an invisible word boundary that affects special glyphs |
| `-` | bridge | Name Connector | Adds a hyphen `-`. Unit/Family Names use it between a base name and a Coin-gated repeat of the same bucket (e.g. `0M1F-0Mfff1Ffff`) to produce double-barrelled results. Untested: what happens if the thing after it doesn't get generated (the triple-Coin gate fails) |
| `_` | **space** | Word Separator | Adds a space, for two-word results (Kingdom Names `0_1` → "Grand Duchy" style output) |
| `m` | mirror | Word Reverser | Reverses and repeats the previous word |
| `#` | calculator | Digit Generator | Adds a random digit from 0–9 |
| `/` | fence | Template Divider | After adding, separates the left part and the right part into two templates |
| `c` | saw | Consonant Separator | Adds the glyph on the left between two random consonants of the last letter |
| `v` | scissors | Vowel Separator | Adds the glyph on the left between two random vowels of the last letter |
| `d` | pink bell | Vowel Repeater | Repeats a random vowel of the last word |
| `D` | blue drum | Consonant Repeater | Repeats a random consonant of the last word |
| `e` | brush | Vowel Replacer | Replaces a random vowel of the last word with the glyph on the left |
| `E` | wrench | Consonant Replacer | Replaces a random consonant of the last word with the glyph on the left |
| `V` | candle | Vowel Requirer | Activates the glyph on the left only when the last letter of the last word is a vowel |
| `C` | **hammer** | Consonant Requirer | Activates the glyph on the left only when the last letter of the last word is a consonant |
| `M` | **cactus** | Male Filter | Activates the glyph on the left for male units only |
| `F` | **flower** | Female Filter | Activates the glyph on the left for female units only |

Every template in this repo sticks to `f` (Coin), `_` (Space), `M` (Cactus), and `F` (Flower) for anything load-bearing, since those were the first four confirmed and are the simplest to reason about — not because the others are in doubt anymore.

When adding a new template, keep the `pattern|bucket:words;bucket:words` shape rather than inventing a new notation.

## Design principles

These carried across all three language files and should carry into any new one:

1. **Every word is attested, not invented.** Real given names, real surnames, real place-name elements, real historical polity terms for the target language/culture — never generic fantasy vocabulary standing in for it.
2. **Whole-word lists beat stem composition for personal names.** An early version of Unit Names and Family Names built given names/surnames from real dithematic stems (e.g. English ead+weard→Edward) with the second stem Coin-gated for variety. This was reverted after testing surfaced too many broken-looking results (bare stems like "God" or "Os" standing alone, since Coin can't skip a suffix *conditionally per-stem*). The lesson: stem composition works well for place names (Village/Clan Names) where any combination reads as a plausible toponym, but personal names are a closed, non-compositional lexicon in real usage — so Unit/Family Names across all three files are plain gendered/ungendered whole-word lists instead. Where a stem experiment produced a good real compound before being reverted, that compound was kept as a whole entry rather than lost (e.g. English `godwin`, `hereward`, `wigstan`).
3. **Check adjacent buckets for exact-word overlap *and* letter-doubling before shipping.** If two buckets that can end up directly concatenated (no gate between them, or the gate between them is Coin and can be skipped) both contain the same word, you get glued nonsense like "fieldfield" or "fordford" when they happen to roll the same entry. Cross-check every prefix/suffix, adjective/noun, and infix/suffix pair for shared words and remove the duplicate from one side — don't rely on the odds being low, since a Coin-gated infix is skipped roughly half the time, making the two flanking buckets adjacent that often. Separately, a *first-letter-of-suffix = last-letter-of-preceding-word* match produces a doubled-letter seam ("hillling", "clifffolc") even with no word repeated — when adding a new unconditional suffix bucket, list every distinct last letter across the whole preceding word bank and only pick suffixes whose first letter isn't in that set (see Clan Names' `carl`/`cote`/`by`/`set`/`caster`, chosen specifically to avoid every noun ending in the bucket they follow).
4. **The bridge trick** (`-` between a base bucket and a Coin-gated, tripled-odds repeat of the same bucket) gives Unit Names and Family Names a rare hyphenated double-name/double-surname, matched in each file to a real convention in that language (English John-Paul/Smith-Johnson; German Hans-Peter/Müller-Schmidt; Italian Giancarlo/compound surnames).
5. **Villages tolerate compositional variety that personal names don't.** Each language's Village Names generator is prefix+suffix (plus whatever real linking device that language actually uses — English's `-ing-` infix, gated by both Coin *and* the Consonant Requirer glyph (`1Cf`) so it only fires after a consonant-ending prefix, avoiding awkward vowel-on-vowel seams like "Ivying-"; German's Coin-gated linking sound `s`/`en`/`er` mirroring real *Fugenelemente*; Italian's direct concatenation since its words already end in vowels and don't need a linker), plus a Coin-gated qualifier+Space in front (English North/South/Saint; German Sankt/Bad/Neu; Italian San/Santa) matching how each culture actually front-loads real village names. The Consonant Requirer gate is a phonetic-naturalness refinement, not a claim about real Old English morphology — historically `-ing-` wasn't restricted to consonant-ending stems (e.g. Notta→Nottingham).
6. **Kingdom Names stay two words** via the confirmed Space glyph, matching how large real polities in every one of these languages are conventionally named (Grand Duchy, Granducato di Toscana, Freistaat Bayern) rather than fused into one word — and every polity term used is real to that language's constitutional/historical vocabulary, never a generic or foreign-flavored placeholder (e.g. avoid Middle-Eastern polity terms in an English-themed file).

For the specific word choices and the historical/linguistic reasoning behind each category in a given language, see that language's own `*.md` file — it's written to stand alone.
