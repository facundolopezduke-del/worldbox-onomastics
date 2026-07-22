# German Onomastics Templates for WorldBox

Ready-to-paste name generators for a German-flavoured culture, in the same format as `English Glyphs.md`. Every word bank is drawn from real German naming and place-name history rather than generic fantasy syllables.

**How to use:** in-game, go to a culture's **Onomastics Glyphs** tab, pick a category (Units / Families / Clans / Villages / Kingdoms), and use **Load template from clipboard** with the matching string below copied to your clipboard.

**Quick glyph key**, for anyone who wants to tweak a pattern:
- `M` / `F` — only used for male / female units
- `f` — roughly a 50% chance the preceding item appears at all
- `_` — a literal space, for two-word names
- `-` — joins two segments with a hyphen

## Unit Names

```
0M1F-0Mfff1Ffff|0:adalbert albrecht anton arnold august baldur balthasar bernhard berthold bruno christoph detlef dieter dietrich eberhard eckhardt egon erhard erich ernst erwin ferdinand franz friedrich fritz georg gerhard gero gottfried gunther gustav hagen hans harald hartmut heiko heinrich heinz helmut hermann horst ingo jakob joachim jochen johann joerg juergen karl karsten klaus konrad kurt lorenz ludwig lutz malte manfred matthias max meinhard niklas nikolaus norbert olaf otmar otto paul peter philipp rainer ralf reinhard reinhold roland rudolf siegbert siegfried stefan sven theodor thomas tilo tobias udo ulrich uwe viktor volker volkmar walter wendel werner wieland wilhelm wolfgang xaver;1:adelheid agathe alma amalie anna anneliese antonie barbara bertha brigitte caroline charlotte christa christel clara dagmar dorothea edeltraud edith elfriede elisabeth elke else elsbeth emma erika erna ernestine franziska frida frieda friederike gerda gertrud gisela greta gudrun hanna hannelore hedwig heidi helga henriette hertha hilde ida ilse inge ingrid irene irmgard johanna josephine judith jutta karin karla katharina klara klothilde kunigunde liesel lina lore lotte luise magda margarete margit maria marianne marlene marlies martha mathilde meta monika ottilie paula petra regina renate resi rosa rosemarie roswitha sabine sigrid sophie susanne therese traude trudi ursula ute vera walburga waltraud wanda wilhelmine wilma
```

Traditional German given names, split by gender — many of them (Friedrich "peace-rule", Wilhelm "will-protection") are themselves ancient Germanic compounds, the same naming system behind English names like Godwin or Oswald. Occasionally a unit gets a second, hyphenated given name — real double first names (Hans-Peter, Anna-Maria, Karl-Heinz) are a very common German convention.

## Family Names

```
0-0fff|0:albrecht arnold barth bauer baumann beck becker berger bergmann boehm brandt braun busch dietrich ebert engel fischer frank franke fuchs graf grimm gross guenther haas hahn hartmann heinrich herrmann hoffmann hofmann horn huber jaeger jung kaiser keller klein koch koehler koenig kraemer kraus krause krueger kuhn lang lange lehmann lorenz ludwig martin mayer meier meyer moeller mueller neumann otto peters pfeiffer pohl richter roth sauer schaefer schmid schmidt schmitt schmitz schneider scholz schreiber schroeder schulte schultz schulze schumacher schuster schwarz seidel simon sommer stein thomas voigt vogel vogt wagner walter weber weiss werner winkler winter wolf wolff ziegler zimmermann
```

The 100 most common real German surnames — occupational (Müller "miller", Schmidt "smith", Schneider "tailor", Fischer "fisherman"), patronymic and descriptive names alike. As with Unit Names, a rare hyphenated double surname (Müller-Schmidt) can appear, echoing a real — if less common — German convention, especially after marriage.

## Clan Names

```
012fff|0:alt dunkel eisern eisig ewig finster frei golden grau grausam grimm gross gruen heilig hoch kalt kuehn maechtig nord ost rasch rau roh rot scharf schwarz stark still stolz streng sued tapfer tief ur weiss west wild wuest wuetend zornig;1:adler asche axt baer berg blitz donner dorn drache eiche eis festung fels fluss gipfel grab grat heide horn huegel klinge moor moos nacht pfad quelle rabe schild schlucht schwert speer stein sturm tal turm wald warte wolf;2:burg heim hort ingen
```

Adjective + noun compounds from genuine German and Germanic vocabulary (`sturm` storm, `drache` dragon, `fels` cliff, `wald` forest) instead of generic fantasy words. Occasionally an extra ending is tacked on for a grander name — including `-ingen`, the authentic German cousin of English `-ing`, from the very same Germanic "descendants of" formation, still visible in real town names like Tübingen and Göppingen.

## Village Names

```
3f_01f2|0:adler birken blau breit buchen eichen felsen frei fuchs grau gross gruen heilig hirsch hoch kalt klein kurz lang lauter mittel mond nieder rot sand schoen schwan schwarz sonnen tannen warm wasser weiss wiesen wolf;1:en er s;2:au bach berg brunn bruecke burg dorf feld furt hausen heim hof holz ingen kirchen moos muehle ried see stadt tal wald wangen weiler;3:alt bad neu ober sankt unter
```

Built the way real German place-names actually formed: a descriptive first part plus a habitative ending such as `-burg`, `-heim`, `-dorf`, `-hausen`, `-stadt`, `-berg`, `-tal`, or `-feld` — each with a genuine historical meaning (fortress, home, village, town, mountain, valley, field...). An optional linking sound (`s`, `en`, or `er`) sometimes joins the two, mirroring real German compounding (the same mechanism behind words like *Kindergarten*). The whole name occasionally gets a qualifier in front, too — Sankt Goar, Bad Homburg, Neu Isenburg are all real examples of exactly this pattern.

## Kingdom Names

```
0_1|0:alt eisern erhaben ewig fern frei gesegnet golden gross groesser heilig hoch kaiserlich klein koeniglich maechtig mittel neu nieder nord ober ost silbern sonnen sued uralt vereint vergessen verloren west;1:bistum bund buendnis freistaat fuerstentum gau grafschaft herrschaft herzogtum kaiserreich koenigreich land liga mark markgrafschaft reich reichsland vogtei
```

Kept as two separate words, matching how German polities have always been named — Königreich Preußen, Freistaat Bayern, Heiliges Römisches Reich. Built from real German constitutional and historical terms, including `Gau`, an old Germanic territorial term that predates the modern state entirely.

---

Same living-template caveat as the English set: if a rare combination reads oddly, simplify the Pattern field — e.g. drop the trailing `-0Mfff1Ffff` from Unit Names to remove the double-name flourish.
