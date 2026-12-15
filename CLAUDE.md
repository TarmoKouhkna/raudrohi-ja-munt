# CLAUDE.md – Raudrohi & Münt

Eestikeelne I Chingi rakendus: üks staatiline leht (`index.html`) ja kolm JSON-andmefaili. Ehitussamme, teeke ega pakettide haldurit ei ole. Avalik leht asub aadressil https://tarmokouhkna.github.io/raudrohi-ja-munt/ (GitHub Pages, haru `main`, kaust `/`); iga push harusse `main` avaldab muudatuse umbes minutiga.

## Struktuur

- `index.html` – kogu rakendus: CSS (värvid tokenitena `:root`-is, hele ja tume teema), HTML ja üks `<script>`, kus on:
  - `TRI` – 8 trigrammi (nimi, sümbol, kirjeldus `attr`).
  - `RAW` – 64 heksagrammi King Wen'i järjekorras: `[hanzi, pinyin, eestikeelne nimi, ülemine trigramm, alumine trigramm, 'märksõna · märksõna · märksõna', mida see tähendab, mida teha, millest hoiduda]`.
  - `POS` – kuue joone koha tähendused, `VNAME` – joone väärtuste (6/7/8/9) nimed, `guidance()` – lugemisreeglid muutuvate joonte arvu järgi.
- `legge-et.json` – klassikaline tekst eesti keeles: 64 × `{ "j": otsus, "l": [joon1…joon6, (kõik muutuvad)], "x": pilt }`. 7. element on ainult heksagrammidel 1 ja 2. Pilt (大象) on Legge lisast II („Treatise on the Symbolism of the Hexagrams“), võetud kahe skaneeringu võrdlusel.
- `legge.json` – sama struktuur, James Legge ingliskeelne originaal (1882, avalik omand).
- `jooned.json` – joonte tänapäevased seletused: 64 × `[joon1…joon6, (kõik muutuvad)]`.
- `manifest.webmanifest`, `sw.js`, `icons/`, `og.png` – PWA ja jagamise eelvaade. **Ainult GitHubi versioonis**: neid ei avaldata artefakti ja nende päisesildid on ainult repo `index.html` `<head>`-is. `sw.js` kasutab oma failide puhul võrk-enne-vahemälu strateegiat (välja arvatud `media/` ja Range-päringud, mida ei salvestata); kui lisad uue andmefaili, lisa see ka `CORE` loendisse ja suurenda `CACHE` versiooni.
- `tools/check.py` – andmete kontroll (käivitub ka GitHub Actionsis, `.github/workflows/check.yml`). `tools/make_artifact.py` – teeb artefakti versiooni.

Vaated (aadressi `#`): `#cast` (heitmine), `#library`, `#journal`, `#juhend`. `#motisklus` avab mõtiskluse kihi (`#calm`, `openCalm()`/`closeCalm()`): täisekraanil vaikselt ja lõputult korduv video `media/motisklus.mp4` (poster `media/motisklus.jpg`); link ainult jaluses, „Tagasi“/Esc viib eelmisse vaatesse (`calmPrev`). Video laaditakse alles esimesel avamisel, vähendatud liikumise korral ei käivitu ise. Video on tehtud katkematuks tsükliks (viimane 1,5 s sulandub algusesse), helita, umbes 7 MB. `#lugemine-XXXXXX` (6 numbrit 6–9) avab jagatud lugemise; lingis ei ole küsimust ega märkmeid. Päeviku kirje: `{id, q, date, method, lines, notes?, at?}` (`method`: `coins`, `yarrow`, `meihua` või `time`; `at` – „Aja põhjal“ lugemisel hetk, mille järgi arvutati, ISO-aeg) võtme `yc-journal` all `localStorage`-is. Muud võtmed: `yc-classic` (klassikalise teksti keel), `yc-intro` (esmakülastaja riba suletud), `yc-theme` (`light`/`dark`, päise režiiminupu valik; puudumisel järgitakse süsteemi). Teema rakendatakse `<body>` alguse väikese skriptiga enne lehe joonistamist ja see seab `data-theme` atribuudi, mida CSS juba toetab. Esmakülastaja riba (`#intro`) näidatakse ainult siis, kui päevik on tühi ja riba pole suletud.

Juhendi sisukord (`#guideToc`) tehakse `buildGuideToc()`-iga jaotiste `<h3>`-dest (rühmad `TOC_GROUPS`); jaotised saavad id `jaotis-N` ja lingid kerivad `data-sec` järgi, aadressi `#` ei muudeta (vaated käivad selle järgi). Uus jaotis ilmub sisukorda ise. Heksagrammide vaade on alati King Wen'i järjekorras. Juhendi jaotis „Heksagrammide järjekorrad“ näitab kolme järjekorda 8 × 8 joonistena (`orderGridSVG()`): King Wen (`h.n`, paarid taustaga), Mawangdui (read ülemise trigrammi järgi `MWD_UP`, reas `mwdPos()` järjekorras) ja Fu Xi ehk Leibnizi kahendjärjekord (read alumise, veerud ülemise trigrammi järgi `FX_TRI`; jin = 0, jang = 1; Maa 0 … Taevas 63). Iga heksagrammi kaardil näitab `oldNameHTML()` nime ja kohta Mawangdui käsikirjas: `MWD_NAME` sisaldab ainult 32 erinevat nime (allikas Shaughnessy tõlge; järjekord `mwdPos()` on kontrollitud S. J. Marshalli tabeliga) – ära lisa nimesid mälu järgi. Crowley Thothi taro vastavused (`CROWLEY`, „The Book of Thoth“ 1944): 16 õukonnakaarti arvutatakse reeglist (tase = ülemine trigramm, mast = alumine; tuli ☳, vesi ☱, õhk ☴, maa ☶ – kontrollitud Crowley tekstiga) ja 5 Päikese dekaani kaarti on `C_SUN`-is; kaardil näitab neid `crowleyHTML()` (avatav tähendus `C_MEANING` – algupärased kokkuvõtted Crowley kirjelduse põhjal, mitte tõlge, sest „Book of Thoth“ autoriõigus on USA-s vaidlustatud; lisaks link ingliskeelsele Wikipedia artiklile Rider–Waite'i vastava kaardi kohta: Crowley rüütel = King, kuninganna = Queen, prints = Knight, printsess = Page, kettad = Coins – Wikipedia pealkirjad on kontrollitud), juhendis `crowleyGuideHTML()`. Teistele heksagrammidele Crowley kaarti ei anna – ära lisa vastavusi teistest süsteemidest. Viis elementi (`WUXING`: Taevas, Järv = metall; Tuli = tuli; Äike, Tuul = puu; Vesi = vesi; Mägi, Maa = maa) ja „keha ja kasutus“ (體用, `tiYong()`/`tiYongHTML()`): ainult „Küsimusest“ ja „Aja põhjal“ lugemistel, keha = trigramm ilma muutuva jooneta; viis suhet `TIYONG`, kontrollitud „Meihua Yishu“ tekstiga. „Shuogua“ pereliige/kehaosa/loom (`SHUOGUA`) on Legge lisast V, peatükid 8–10. 12 kuu heksagrammi (`XIAOXI`, 十二消息卦): kaardil `xiaoxiHTML()`, juhendis ringjoonis `xiaoxiRingSVG()`. Lugemise alguses on kokkuvõte „Lühidalt“ (`summaryHTML()`): praegu (põhiheksagrammi `meaning` esimene lause), võtmekoht (`guidance().key` joonte tänapäevane seletus) ja suund (seotud heksagramm – alati „suund, mida saad mõjutada, mitte kindel lõpptulemus“). Jah/ei-küsimus (`isYesNo()`, algab sõnaga „Kas“) annab vihje küsimuse all (`#qHint`) ja märkuse kokkuvõttes. „Keha ja kasutus“ näitab vastuse tooni (sujuv, toetav, jõukohane, kulutav, ettevaatust), mitte otsust. Lugemise juures näitab `slipHTML()` jooni arvudena (六七八九) bambusliistakul, ülevalt alla joon 6 … joon 1.

CSS-klassid: päise logo on `.seal`, raudrohuvarte pitser `.y-seal`, ploomiõie pitser `.m-seal` – ära kasuta neid nimesid muuks.

Heitmisviis „Küsimusest“ (`meihua()`): Ploomiõie numeroloogia kohandus – sõnad jagatakse kaheks pooleks (paaritu arvu korral ülemine pool ühe sõna vähem), kummagi poole tähtede arv `% 8` annab trigrammi varasema taeva järjekorras (`XIANTIAN`, 0 = Maa), muutuv joon = (A + B + Hiina kahetunnine aeg 1–12) `% 6` (0 = 6). Arvutus kuvatakse kasutajale lahti; juhendis on öeldud, et tähtede lugemine on kohandus, mitte klassikaline meetod.

Heitmisviis „Aja põhjal“ (`timeCast()`): Ploomiõie klassikaline ajavariant. Aasta = kuukalendri aasta maise haru number (`(aasta − 4) % 12 + 1`, rott 1 … siga 12), kuu ja päev kuukalendri järgi (lisakuu saab sama numbri), tund = kahetunnine aeg; ülemine = (A + K + P) `% 8`, alumine = (A + K + P + T) `% 8`, muutuv joon = (A + K + P + T) `% 6` (0 = 6). Kell 23 algab 子 aeg ja ühtlasi järgmine päev. Kuukalender on konstandis `LUNAR` (aastad 1900–2100, 5 kuueteistkümnendnumbrit aasta kohta: bitid 15…4 kuude pikkused, 3…0 lisakuu number, 16 lisakuu pikkus; algus 31.01.1900), dekodeerib `lunarDate()`. Tabel on tehtud teegiga lunar-javascript ja kontrollitud teegiga lunardate – ära muuda seda käsitsi. Ajavälja (`#tInput`, `datetime-local`) kaudu saab arvutada ka muu hetke järgi (`state.at`; `null` = praegu, nupp „Praegu“); see on nähtav ainult klassiga `method-time`. Mõlemad arvutavad meetodid kasutavad sama paneeli (klass `method-meihua`, abifunktsioon `computed()`).

Andmefailid laaditakse `fetch()`-iga, seega testi lehte serveri kaudu, mitte `file://` kaudu.

## Keel ja sisu

- Kogu liides ja sisu on **eesti keeles**. Kasuta eesti jutumärke „…“ ja mõttekriipsu –.
- Heksagrammide nimed on loomulikud eesti **nimisõnad** (nt „Loov jõud“, „Ühtehoidmine“, „Kitsikus“), mitte omadussõnad ega otsetõlked. Märksõnad ei tohi korrata heksagrammi nime.
- Selgitused ja joonte seletused on kirjutatud tavainimesele arusaadavas tänapäeva keeles, igapäevaelu näidetega. Need on **algupärased tõlgendused**, mitte tõlge – ära esita neid klassikalise tekstina.
- `legge-et.json` on tõlgitud Legge **ingliskeelsest** tekstist, mitte hiina keelest. Legge sulgudes olevad lisandused on säilitatud. Legge „its subject“ on eesti keeles **„inimene“** („näitab inimest ootamas…“), mitte „selle kandja“; viide teisele joonele on „esimese joone inimene“.
- Iga joone tekst algab tema kohaga („Esimene joon, katkematu, …“). „Katkematu“ = jang (1), „katkendlik“ = jin (0) – see peab vastama heksagrammi tegelikule joonele.

## Kontrollid enne commiti

1. Andmed: käivita `python3 tools/check.py` (64 heksagrammi, joonte arv, unikaalsed nimed ja trigrammipaarid, märksõnad ei korda nime, „katkematu/katkendlik“ vastab joonele).
2. Leht kohalikult: `python3 -m http.server 8000`, seejärel ava http://localhost:8000. Kontrolli Playwrightiga (Chromium on keskkonnas olemas), et konsoolis vigu pole, andmed laadivad (`.classic.wait` ja `.plain.wait` puuduvad) ja `document.documentElement.scrollWidth` on telefonilaiusel (390 px) 390.

## claude.ai artefakt

Rakendusest on olemas ka claude.ai artefakt: https://claude.ai/artifact/QALdoaKSqjmpNyfs9xB3Ee (failid `index.html`, `legge.json`, `legge-et.json`, `jooned.json`, `media/motisklus.mp4`, `media/motisklus.jpg`). Hoia see GitHubi versiooniga samas seisus: kui muudad repot, uuenda ka artefakti.

Artefakti `index.html` on repo `index.html` **ilma** raamistikuta: claude.ai lisab ise `<!doctype>`, `<html>`, `<head>`, `<body>` ja põhistiilid. Tee see käsuga `python3 tools/make_artifact.py VÄLJUND.html` – skript eemaldab raamistiku ja ainult GitHubile mõeldud päisesildid ning lisab `<meta name="claude:viewport-fit-sides" content="cover">`. Avalda väljund artefakti `index.html`-ina; andmefailid avalda ainult siis, kui need muutusid.

Kood töötab mõlemas keskkonnas: allalaadimise nupp, lingi kopeerimine ja service worker lülituvad sisse ainult GitHub Pagesis ja `localhost`-is (`canCopyUrl`). Artefaktis paneb „Jaga lugemist“ lingi aadressiribale.

## Litsents

MIT (`LICENSE`). Legge 1882. aasta tekst on avalikus omandis.
