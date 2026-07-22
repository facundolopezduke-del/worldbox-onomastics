# Russian Onomastics Templates for WorldBox

Ready-to-paste name generators for a Russian-flavoured culture, in the same format as `English Glyphs.md`, `German Glyphs.md`, and `Italian Glyphs.md`. Every word bank is drawn from real Russian naming and place-name history rather than generic fantasy syllables. Names are given in plain Latin transliteration (no Cyrillic), matching the ASCII-safe approach the German file already takes for its own special characters.

**How to use:** in-game, go to a culture's **Onomastics Glyphs** tab, pick a category (Units / Families / Clans / Villages / Kingdoms), and use **Load template from clipboard** with the matching string below copied to your clipboard.

**Quick glyph key**, for anyone who wants to tweak a pattern:
- `M` / `F` — only used for male / female units
- `f` — roughly a 50% chance the preceding item appears at all
- `_` — a literal space, for two-word names
- `-` — joins two segments with a hyphen

## Unit Names

```
0M1F-0Mfff1Ffff|0:aleksandr aleksei anatoly andrei anton arkady artem boris denis dmitri fyodor gennady georgy grigory igor ilya ivan kirill konstantin leonid maksim mikhail nikita nikolai oleg pavel pyotr roman ruslan semyon sergei stanislav stepan timofei valentin valery vasily viktor vitaly vladimir vladislav vyacheslav yakov yaroslav yegor yevgeny yuri zakhar;1:aleksandra alina alla anastasia anfisa anna antonina daria ekaterina elena elizaveta galina inna irina karina kira ksenia larisa lidia lyubov lyudmila maria marina nadezhda natalia nina oksana olesya olga polina raisa svetlana tamara tatiana valentina valeria vera veronika viktoria yulia zinaida zoya
```

**Examples:** Aleksandr, Dmitri, Ivan-Sergei · Ekaterina, Svetlana, Anna-Maria

## Family Names

```
0-0fff|0:alekseev andreev baranov belov belyaev bogdanov borisov danilov ershov fedorov frolov gerasimov golubev grigoriev gusev ilyin ivanov kiselyov komarov korolev kovalev kozlov kudryavtsev kulikov kuzmin kuznetsov lazarev lebedev makarov medvedev mikhailov morozov nikitin nikolaev novikov orlov pavlov petrov polyakov ponomarev popov romanov ryabov semyonov sergeyev smirnov sobolev sokolov solovyov sorokin stepanov tarasov titov tsvetkov vasiliev vinogradov volkov vorobyov yakovlev zaitsev zakharov zhukov zuyev
```

**Examples:** Ivanov, Smirnov, Ivanov-Petrov

## Clan Names

```
0f_13ff2|0:blagoslovennyi bozhestvennyi groznyi velikiy zloy;1:dub dyavol grom kamen krov lev luna mech medved more ogon pauk pepel pesok reka serebro solntse tigr topor tucha voina volk yastreb zhelanie zoloto zver zvezda;2:druzhina kara klan lyudi orda ottsy plemya pochitateli posledovateli rod rodnya tverdynya voisko voiny vozhdi zmey;3:plach slava smushchenie strakh syn uzhas;4:blagoslovennyi bozhestvennyi groznyi istinnyi merzkiy moguchiy mudryi neostanovimyi pobedonosnyi prokliatyi slavnyi velikiy zlobnyi zloy
```

**Examples:** Volkklan, Groznyi Medvedrod, Tigrsynvoiny

## Village Names

```
3f02|0:bel berez bol chist chorn dub gor kamen krasiv krasn krug les lip mal mor nov olkh ozer pol rek sol sosn star svet tikh zolot;2:evo gorod gorsk grad ino ovo polye sk;3:belo krasno nizhne novo staro svyato verkhne veliko
```

**Examples:** Belovo, Starodubovo, Novolesgrad, Svyatogorsk

## Kingdom Names

```
0_1|0:drevniy imperskiy moguchiy nizhniy novyi poteryannyi serebryanyi severnyi stary svobodnyi svyashchennyi tsarskiy vechnyi velikiy verkhniy yediny yuzhnyi zabytyi zolotoy;1:gosudarstvo imperiya khanstvo knyazhestvo korolevstvo oblast respublika soyuz tsarstvo vladenie volost votchina zemlya
```

**Examples:** Velikiy Tsarstvo, Drevniy Knyazhestvo, Svyashchennyi Imperiya
