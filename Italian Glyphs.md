# Italian Onomastics Templates for WorldBox

Ready-to-paste name generators for an Italian-flavoured culture, in the same format as `English Glyphs.md` and `German Glyphs.md`. Every word bank is drawn from real Italian naming and place-name history rather than generic fantasy syllables.

**How to use:** in-game, go to a culture's **Onomastics Glyphs** tab, pick a category (Units / Families / Clans / Villages / Kingdoms), and use **Load template from clipboard** with the matching string below copied to your clipboard.

**Quick glyph key**, for anyone who wants to tweak a pattern:
- `M` / `F` — only used for male / female units
- `f` — roughly a 50% chance the preceding item appears at all
- `_` — a literal space, for two-word names
- `-` — joins two segments with a hyphen

## Unit Names

```
0M1F-0Mfff1Ffff|0:alberto alessandro aldo alfredo amedeo andrea angelo antonio armando arturo aurelio bartolomeo benedetto bernardo bruno carlo cesare claudio cosimo dante dario davide domenico donato edoardo emilio enrico enzo ettore eugenio fabio fabrizio federico ferdinando filippo francesco franco gabriele gaetano gennaro giacomo gianni gino giorgio giovanni giulio giuseppe guglielmo guido ignazio lorenzo luca luciano luigi marcello marco mario martino massimiliano massimo matteo mauro michele nicola orlando ottavio paolo pasquale piero pietro renato riccardo roberto rocco rodolfo romano romeo rosario ruggero salvatore sandro sergio silvio simone stefano tommaso ubaldo umberto valentino valerio vincenzo vittorio;1:adriana agnese alessandra alessia alice amalia angela angelica anna antonella arianna beatrice bianca bruna camilla carla carlotta caterina cecilia chiara clara claudia concetta cristina daniela debora diana donatella elena eleonora elisa elisabetta emilia fabiola federica filomena fiorella flavia francesca gabriella gemma gianna gina giovanna giulia giuliana giuseppina graziella ida ilaria immacolata irene isabella laura letizia lidia livia loredana lucia luciana luisa manuela margherita maria marianna marina marisa marta martina matilde michela monica natalia nicoletta nunzia ornella paola patrizia piera raffaella renata rita rosa rosanna rosaria sara serena silvana silvia simona sofia stefania teresa tiziana valentina valeria vanessa vittoria
```

Traditional Italian given names, split by gender. Occasionally a unit gets a second, hyphenated given name — real compound first names (Giancarlo, Pierluigi, Annamaria) are a well-known Italian convention, traditionally written as one fused word but also seen hyphenated (Anna-Maria) on official records.

## Family Names

```
0-0fff|0:amato barbieri barone basile bassi benedetti bernardi bianchi bianchini bianco bruno caruso cattaneo colombo conte conti coppola costa costantini damico donati esposito fabbri farina ferrari ferraro ferretti ferri ferro fiore fontana galli gallo genovese gentile giordano grassi grasso greco guerra guerrieri guidi leone lombardi lombardo longo mancini marchesi marchetti mariani marini marino martinelli martini mazza messina milani monti moretti morelli negri neri orlando pagano palmieri palumbo parisi pellegrini piras rinaldi riva rizzi rizzo rocco romano rossetti rossi rota russo sala sanna santoro sartori serra silvestri testa valentini villa vitale vitali
```

Common real Italian surnames — Rossi, Ferrari, Russo, Colombo, Greco, and the rest are consistently the most frequent family names across Italy. As with Unit Names, a rare hyphenated double surname can appear, echoing how some Italian families do carry compound surnames.

## Clan Names

```
012fff|0:antico ardente audace bianco dorato feroce fiero forte grande invitto nero oscuro rosso sacro santo selvaggio tempestoso verde;1:aquila corvo drago falco fiamma fulmine fuoco lancia leone lupo montagna orso pietra scudo serpente spada stella tempesta torre;2:etto ino one
```

Adjective + noun compounds drawn from real Italian heraldic and condottieri imagery — lions, eagles, wolves, and towers were exactly the emblems Italian noble houses and mercenary companies fought under. Occasionally a real Italian augmentative or diminutive suffix (`-one` "big", `-etto`/`-ino` "little") gets tacked on for a distinctive variant, the same suffixes behind everyday words like *lupone* ("big wolf") or *lupetto* ("wolf cub").

## Village Names

```
3f_01|0:badia borgo bosco campo castel colle costa fonte lago monte piano pieve ponte porto riva rocca torre valle villa;1:alto basso bianco chiaro dorato fiorito franca grande lungo nero nuovo piccolo reale rosso santo vecchio verde;3:san santa
```

Built the way real Italian place-names actually formed: a place-type word (`monte` mountain, `borgo` town, `castel` castle, `ponte` bridge, `porto` port) plus a descriptive second word (`nuovo` new, `alto` high, `rosso` red, `franca` free) — the same pattern behind real towns like Montenuovo, Castelnuovo, Villafranca ("free town", a real medieval charter designation), and Pontevecchio. A Coin-gated `San`/`Santa` qualifier occasionally precedes the whole name, echoing the enormous number of real Italian towns named for a patron saint (San Gimignano, Santa Margherita, San Remo).

## Kingdom Names

```
0_1|0:alto antico eterno glorioso grande invitto libero nobile nuovo potente sacro santo sereno splendido supremo unito;1:baronia comune contea dominio ducato granducato impero marchesato principato regno repubblica signoria stato
```

Kept as two separate words, matching real historical Italian polity names — Granducato di Toscana, Repubblica Serenissima (Venice's own famous title, "the Most Serene Republic"), Signoria di Firenze. `comune` nods to the distinctly Italian medieval city-state tradition, and `signoria` to the lordships that often replaced them.

---

Same living-template caveat as the other sets: if a rare combination reads oddly, simplify the Pattern field — e.g. drop the trailing `-0Mfff1Ffff` from Unit Names to remove the double-name flourish.
