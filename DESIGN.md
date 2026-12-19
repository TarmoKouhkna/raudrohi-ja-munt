---
name: Raudrohi & Münt
description: Eestikeelne I Ching – rahulik kirjutuslaud, mille taga küsimust kaalutakse.
colors:
  riisipaber: "#ECEFE9"
  pind: "#F7F8F4"
  suvend: "#E2E6DF"
  tint: "#1B2130"
  hall-tint: "#586170"
  joon: "#C9D0C7"
  pronks: "#7A5418"
  pronks-hele: "#E9DCC0"
  pronksi-hall: "#54462E"
  jade: "#356656"
  jade-hele: "#D5E4DC"
  pitserpunane: "#A8342A"
  pitseri-paber: "#FFF7EE"
  raudrohi: "#9C7A3C"
  mundi-kuld: "#B88A3E"
  mundi-hobe: "#AEB5BC"
  mundi-serv: "#6E4E17"
  oo-riisipaber: "#10141B"
  oo-pind: "#171C25"
  oo-suvend: "#0C1016"
  oo-tint: "#E3E6DE"
  oo-hall-tint: "#9AA2AD"
  oo-joon: "#2B323D"
  oo-pronks: "#D3A75C"
  oo-jade: "#86BBA7"
  oo-pitserpunane: "#B8453A"
typography:
  display:
    fontFamily: "Cormorant Garamond, Iowan Old Style, Georgia, serif"
    fontSize: "36px"
    fontWeight: 600
    lineHeight: 1.15
  headline:
    fontFamily: "Cormorant Garamond, Iowan Old Style, Georgia, serif"
    fontSize: "30px"
    fontWeight: 600
    lineHeight: 1.15
  title:
    fontFamily: "Cormorant Garamond, Iowan Old Style, Georgia, serif"
    fontSize: "22px"
    fontWeight: 600
    lineHeight: 1.15
  classic:
    fontFamily: "Cormorant Garamond, Iowan Old Style, Georgia, serif"
    fontSize: "19px"
    fontWeight: 500
    lineHeight: 1.4
  body:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.55
  reading:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    letterSpacing: "0.1em"
  numeral:
    fontFamily: "IBM Plex Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "13px"
    fontWeight: 400
  han:
    fontFamily: "Noto Serif TC, Songti TC, PMingLiU, serif"
    fontSize: "44px"
    fontWeight: 700
    lineHeight: 1
rounded:
  seal: "5px"
  sm: "8px"
  md: "10px"
  lg: "12px"
  xl: "14px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "10px"
  md: "14px"
  lg: "18px"
  xl: "22px"
  xxl: "28px"
components:
  button:
    backgroundColor: "{colors.pind}"
    textColor: "{colors.tint}"
    rounded: "{rounded.md}"
    padding: "10px 18px"
  button-primary:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.riisipaber}"
    rounded: "{rounded.md}"
    padding: "10px 18px"
  segment-active:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.riisipaber}"
    rounded: "{rounded.pill}"
    padding: "6px 14px"
  card:
    backgroundColor: "{colors.pind}"
    textColor: "{colors.tint}"
    rounded: "{rounded.xl}"
    padding: "22px"
  callout:
    backgroundColor: "{colors.suvend}"
    textColor: "{colors.tint}"
    rounded: "{rounded.md}"
    padding: "10px 14px"
  guidance:
    backgroundColor: "{colors.pronks-hele}"
    textColor: "{colors.tint}"
    rounded: "{rounded.lg}"
    padding: "14px 18px"
  seal:
    backgroundColor: "{colors.pitserpunane}"
    textColor: "{colors.pitseri-paber}"
    rounded: "{rounded.seal}"
    size: "40px"
  keyword-chip:
    backgroundColor: "{colors.suvend}"
    textColor: "{colors.hall-tint}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
---

# Design System: Raudrohi & Münt

## Overview

**Creative North Star: „Õpetlase kirjutuslaud“**

Rakendus on vaikne töölaud, mille taga inimene oma küsimust kaalub. Laual on riisipaber, tint, pronksmündid, raudrohuvarred ja üks punane pitser. Kõik, mis ekraanile tuleb, peaks tunduma kui laual olev ese või paberile kirjutatud rida, mitte kui äpi vidin. Värv on haruldane ja tähendusega: pronks märgib muutust, jade juhatab edasi ja pitserpunane on ainult märk ja allkiri.

Tüpograafia kannab kahte häält. Tänapäevane selgitus on rahulik sans (IBM Plex Sans) ja klassikaline tekst kursiivne antiikva (Cormorant Garamond), nii et lugeja kuuleb kohe, kumb räägib. Hiina märgid (Noto Serif TC) ja arvud (IBM Plex Mono) on nagu tempel ja arvutus paberi serval.

Selgelt tagasi lükatud: esoteeriline kitš (tähistaevas, lillad gradiendid, kristallid, mõistatuslikud sümbolid), neoon- ja „äpilik“ kujundus ning paksud varjud.

**Key Characteristics:**
- Paber ja tint, lame pind, õrnad joonjooned ja toonikihid.
- Kaks häält: sans tänapäevale, kursiivne antiikva klassikale.
- Pronks = muutus, jade = juhatus, pitserpunane = märk.
- Füüsilised esemed (mündid, varred, bambusliistak, ploomiõis) on ainsad kohad, kus on reljeef ja vari.
- Hele ja tume teema on võrdväärsed, tume on „öine tindipott“, mitte lihtsalt pööratud värvid.

## Colors

Vaoshoitud paberi- ja tindipalett, kus kolm aktsenti kannavad igaüks oma tähendust.

### Primary
- **Pitserpunane** (#A8342A, tume #B8453A): ainult logo pitser (`.seal`), meetodite pitserid (`.y-seal`, `.m-seal`), ploomiõie kroonlehed ja raudrohuvarte side. Teksti ega nuppude värv see ei ole.
- **Pronks** (#7A5418, tume #D3A75C): muutuvad jooned ja nende märgid, võtmekoha silt, „Lühidalt“ raam, „Millest hoiduda“. Pronksi helgil on teisene tekst **Pronksi hall** (#54462E, tume #C4B08A), mitte tavaline hall. Pehme taust **Pronksi helk** (#E9DCC0) on juhise ja võtmerea taust.

### Secondary
- **Jade** (#356656, tume #86BBA7): lingid, fookusrõngas, „Mida teha“, keelelüliti, juhendi sisukord. Pehme taust **Jadehelk** (#D5E4DC) on näidislugemise sildil.

### Neutral
- **Riisipaber** (#ECEFE9, tume #10141B): lehe taust.
- **Pind** (#F7F8F4, tume #171C25): kaardid, paneelid, nupud.
- **Süvend** (#E2E6DF, tume #0C1016): sisselõiked, näiteks vahelehtede riba, märksõnad, nõuandekastid.
- **Tint** (#1B2130, tume #E3E6DE): tekst, jooned heksagrammis, põhinupp.
- **Hall tint** (#586170, tume #9AA2AD): teisene tekst ja sildid.
- **Joon** (#C9D0C7, tume #2B323D): 1 px piirjooned ja eraldajad.
- Esemete värvid: **Raudrohi** (#9C7A3C) vartele, **Mündi kuld** (#B88A3E), **Mündi hõbe** (#AEB5BC) ja **Mündi serv** (#6E4E17) müntidele.

### Named Rules
**The One Seal Rule.** Pitserpunane on märk, mitte värv: üks pitser vaate kohta, mitte kunagi nupu, lingi ega hoiatuse taust.
**The Bronze Means Change Rule.** Pronks tähendab alati muutust või võtmekohta. Kui midagi on pronksist, peab see olema seotud muutuva joone või lugemise kaaluga.

## Typography

**Display Font:** Cormorant Garamond (Iowan Old Style, Georgia) – pealkirjad, heksagrammi nimed ja klassikaline tekst kursiivis.
**Body Font:** IBM Plex Sans (system-ui) – kogu tänapäevane tekst ja liides.
**Label/Mono Font:** IBM Plex Mono – joonte numbrid, arvutused, kuupäevad. **Han:** Noto Serif TC – hiina märgid ja pitserid.

### Hierarchy
- **Display** (600, 36px, 1.15): esmakülastaja riba pealkiri, juhendi pealkiri (34px).
- **Headline** (600, 30px, 1.15): lugemise ja raamatukogu pealkiri; heksagrammi nimi kaardil 28px.
- **Title** (600, 19–24px, 1.15): kaardi- ja jaotisepealkirjad, „Lühidalt“, juhis.
- **Classic** (500 kursiiv, 19px, 1.4, kuni 60ch): Legge tekst. Joonte juures 15–16px halli tindiga.
- **Reading** (400, 16px, 1.6, kuni 62ch): heksagrammi selgitus ja joonte seletus.
- **Body** (400, 15px, 1.55): liides.
- **Label** (600, 11–12px, suurtähed, 0.08–0.1em): väikesed sildid („MIDA TEHA“, „PRAEGU“).
- **Numeral** (400–500, 12–13px mono): joone kohad, 6/7/8/9, arvutused.
- **Han** (700, 44px kaardil, 22px pitseris ja ruudustikus).

## Layout

- Üks keskel olev veerg, max 1120px; külgvahe vähemalt 16px või turvaala.
- Heitmise vaade: kaks veergu (1.1fr / 0.9fr, vahe 20px) – vasakul heitmise paneel, paremal ehitatav heksagramm. Kitsal ekraanil üks veerg.
- Vaated on vertikaalsed virnad vahega 28px; kaartide sisemine vahe 12–18px, sisu polsterdus 22px.
- Lugemise tekst on piiratud 60–75ch peale.
- Murdekohad: 820px (esmakülastaja riba üheveeruliseks), 640px (päis ja sisukord ümber), 560px, 480px (siltide ja väärtuste read üksteise alla).
- Telefonilaiusel (390px) ei tohi olla horisontaalset kerimist.

## Elevation & Depth

Lame süsteem toonikihtidega: paber → pind (kaart) → süvend (sisselõige). Sügavust annavad 1px joonjooned ja taustatoonid, mitte varjud.

**Shadow Vocabulary:**
- Aktiivne vaheleht (`0 1px 2px rgba(0,0,0,.08)`): ainus liidese vari, napp tõstmine süvendist.
- Pitser (`inset 0 0 0 2px rgba(255,255,255,.22)`): trükitud serva mulje.
- Mündid ja bambusliistak: sisemine reljeef ja maandumisvari – need on esemed, mitte liides.

**The Flat Desk Rule.** Liidese elemendid ei heida varju. Vari ja reljeef on lubatud ainult füüsilistel esemetel (mündid, liistak).

## Shapes

- Kaardid ja paneelid 14px, väiksemad kastid 12px, sisestusväljad ja nupud 10px, väikesed nupud 8px.
- Valikunupud, vahelehed, märksõnad ja sildid on pillikujulised (999px).
- Pitserid on ruudud 5px nurgaga, kergelt pööratud (−4°), nagu käsitsi vajutatud tempel.
- Heksagrammi jooned on 2px nurgaga ribad; jin-joon on üks riba, mille keskel on vahe (42–58%).

## Components

**Nupud** – rahulikud ja selged. Tavaline: pind, 1px joon, 10px nurk, 10px 18px; hover tumendab äärejoont. Põhinupp: tint taustal paberivärvi tekst; hover vähendab läbipaistvust. Keelatud olek 45% läbipaistvusega.

**Valikunupud (`.seg`) ja filtrid** – pilliriba, aktiivne valik on tindiga täidetud (`aria-pressed="true"`).

**Kaart (`.card`)** – heksagrammi kaart: number ja trigrammid ülal, hiina märk + pinyin + nimi, märksõnad, selgitus, „Mida teha / Millest hoiduda“ kastid, klassikaline tekst eraldusjoone all.

**Lühidalt (`.summary`)** – lugemise kokkuvõte: pind, 1px pronksist raam (mitte ühepoolne serv), read „Praegu / Võtmekoht / Suund“.

**Juhis (`.guide`)** – pronksi helgi taustal kast, mis ütleb, millele lugemisel kaalu anda.

**Heksagramm (`.hex`, `.ln`)** – jooned alt üles; muutuv joon pronksist, märgiga (○ / ×) paremal. Suurused `sm`, `md`, `lg`.

**Pitser (`.seal`, `.y-seal`, `.m-seal`)** – pitserpunane ruut, hiina märk, kergelt pööratud. Klassinimesid ei kasutata muuks.

**Signature: mündid, raudrohuvarred, ploomiõis, bambusliistak** – illustreerivad heitmisviise ja on ainsad reljeefsed elemendid.

**Süvateave** – klassikaline tekst, Mawangdui, aastaring ja taro on kaardil `<details>`-i „Klassikaline tekst ja lisateave“ all; lugemises algab kõik „Lühidalt“ all lihtsast ja süveneb avamisel.

**Fookus** – 2px jaderõngas, 2px nihkega, kõigil interaktiivsetel elementidel.

## Do's and Don'ts

### Do:
- **Do** hoia tänapäevane tekst sansis ja klassikaline tekst kursiivses Cormorantis, et kaks häält oleksid eristatavad.
- **Do** kasuta pronksi (#7A5418) ainult muutuse ja võtmekoha märkimiseks.
- **Do** kasuta piiritlemiseks 1px joont (#C9D0C7) ja toonikihte (pind / süvend), mitte varje.
- **Do** kasuta monospace'i ainult arvude, joonte kohtade ja arvutuste jaoks.
- **Do** kontrolli iga uut värvi ka tumedas teemas ja telefonilaiusel 390px.

### Don't:
- **Don't** kasuta pitserpunast (#A8342A) nuppude, linkide ega hoiatuste värvina.
- **Don't** lisa esoteerilist kitši: tähistaevast, lillasid gradiente, kristalle ega „müstilisi“ ikoone.
- **Don't** lisa neoonvärve, klaasiefekte ega paksu varjuga hõljuvaid kaarte.
- **Don't** lisa liidese elementidele varju; vari kuulub ainult müntidele ja liistakule.
- **Don't** kasuta klassikalise teksti kursiivset antiikvat tänapäevase selgituse jaoks.
- **Don't** pane ümara kasti ühele küljele värvilist riba ega pealkirja kohale suurtähtedega silti; kasuta täisraami või toonitausta.
- **Don't** tee puuteala väiksemaks kui 44px.
