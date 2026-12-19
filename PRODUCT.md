# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Eesti keelt kõnelev täiskasvanu, kes I Chingi ei tunne või tunneb vähe. Ta kasutab rakendust peamiselt telefonis, rahulikul hetkel ja ühe isikliku küsimusega: sõnastab küsimuse, heidab heksagrammi, loeb vastust ja vahel paneb mõtted päevikusse kirja. Edasijõudnud lugeja (Legge tekst, Mawangdui, taro vastavused, Ploomiõie arvutus) on teisene sihtrühm: süvateave on olemas, aga ei tohi algajat koormata.

## Product Purpose

Eestikeelne I Ching ehk Muutuste raamat brauseris. Rakenduses saab heksagrammi heita, lugeda selle tähendust tänapäeva keeles koos klassikalise tekstiga, sirvida kõiki 64 heksagrammi ja pidada lugemiste päevikut. Õnnestumine tähendab, et inimene saab oma küsimusele arusaadava ja mõtlemapaneva lugemise ega jää segadusse ei sümbolite ega terminite pärast.

## Positioning

Ainus põhjalik eestikeelne I Ching. Igal heksagrammil ja joonel on algupärane tänapäevane selgitus, mis on kõrvuti James Legge klassikalise tekstiga (eestindatud Legge ingliskeelsest tõlkest, ingliskeelne originaal on ühe nupu kaugusel). Ploomiõie meetodid („Küsimusest“, „Aja põhjal“) arvutatakse kasutajale nähtavalt lahti. Kõik andmed jäävad kasutaja brauserisse: kontot ei ole, serverit ei ole.

## Operating Context

- Avalik leht GitHub Pagesis (https://tarmokouhkna.github.io/raudrohi-ja-munt/), paigaldatav PWA, mis töötab ka ilma internetita. Sama rakendus on ka claude.ai artefaktina.
- Tüüpiline kasutus: üks lugemine korraga, telefonis, sageli õhtul või vaiksel hetkel. Kasutaja võib heita ka päris münte ja sisestada joonte summad ise.
- Vaated: heitmine, heksagrammid, päevik, juhend ja mõtiskluse kiht (vaikne korduv video).

## Capabilities and Constraints

- Neli heitmisviisi: mündid, raudrohuvarte tõenäosused, „Küsimusest“ ja „Aja põhjal“ (Hiina kuukalender 1900–2100).
- Lugemine: põhiheksagramm, muutuvad jooned, seotud heksagramm, „Lühidalt“ kokkuvõte, juhis, millele kaalu anda. Seotud heksagramm on alati „suund, mida saad mõjutada“, mitte kindel tulemus.
- Päevik `localStorage`-is, varukoopia ja import, jagamine lingiga (lingis ainult jooned, küsimus ja märkmed jäävad jagajale).
- Tehniline piirang: üks staatiline `index.html` ja JSON-andmefailid, ehitussammu ega teeke ei ole. Peab töötama nii GitHub Pagesis kui ka claude.ai artefaktina.
- Kogu liides ja sisu on eesti keeles (eesti jutumärgid „…“ ja mõttekriips –).

## Brand Commitments

- Nimi: „Raudrohi & Münt“ (kaks klassikalist heitmisvahendit).
- Toon: rahulik, aus, tavainimesele arusaadav. I Ching on mõtisklemise vahend, mitte ennustus ega nõuanne. Tõsiste otsuste puhul suunab rakendus asjatundja juurde.
- Rakendus on tasuta ja reklaamideta.

## Evidence on Hand

- Sisu: 64 heksagrammi algupärased selgitused (`index.html`, `RAW`), joonte seletused (`jooned.json`), Legge tekst eesti ja inglise keeles (`legge-et.json`, `legge.json`).
- Pildid ja meedia: `icons/`, `og.png`, `media/motisklus.mp4` ja `media/motisklus.jpg`, mündi kull on projekti enda SVG-joonistus (`#kull-ikoon`).
- Kasutajate tagasisidet, arvustusi ega kasutusstatistikat ei ole. Neid ei tohi välja mõelda.

## Product Principles

1. Mõtisklus, mitte ennustus: vastus annab suuna ja küsimusi, mitte otsust.
2. Algaja esikohal: kõigepealt selge tänapäevane vastus, süvateave (klassikaline tekst, ajalugu, vastavused) on avatav juurde.
3. Allikad on ausad: tõlgendus ja klassikaline tekst on selgelt eristatud ja iga väide on kontrollitud allikaga. Midagi ei lisata mälu järgi.
4. Privaatsus vaikimisi: konto, jälgimine ja server puuduvad, küsimused jäävad kasutaja seadmesse.
5. Tasuta ja reklaamideta.

## Accessibility & Inclusion

Telefonilaius (390 px) ilma horisontaalse kerimiseta, hele ja tume teema (järgib süsteemi, saab ka käsitsi valida), `prefers-reduced-motion` tugi (ka mõtiskluse video ei käivitu ise), `aria-live` teated dünaamilisele sisule. Ametlikku standardit ei ole kinnitatud.
