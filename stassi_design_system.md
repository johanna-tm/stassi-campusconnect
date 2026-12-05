---
name: "Stassi — Studies Assistant"
description: "Haaga-Helian CampusConnect-palvelun opintosuunnittelun assistentti, joka yhdistää marjapinkin päävärin, CampusConnect-sinisen ja selkeän Inter-typografian."
---

## Overview

Stassi on Haaga-Helian IT-tradenomiopiskelijoille suunnattu ystävällinen, rauhallinen ja selkeä opintosuunnittelun assistentti CampusConnect-palvelussa. Käyttöliittymä on suunniteltu korkeakouluopiskelijalle: se on rohkaiseva, moderni ja helposti lähestyttävä ilman liiallista leikkisyyttä tai koristeellisuutta.

Visuaalinen tyyli pohjautuu **Corporate / Modern** -suuntaukseen pehmeillä pyöristetyillä korteilla, selkeällä kontrastilla ja rauhallisella vaaleanpunertavalla taustalla. Kaikki keskeiset tilat (valittu, suositus, huomautus) erottuvat selkeästi sekä värillä että tekstillä tai kuvakkeella.

## Colors

Väripaletti perustuu suoraan Haaga-Helian CampusConnect-ilmeeseen ja Stassin omaan marjapinkkiin identiteettiin. Mitään muita erillisiä korostusvärejä ei käytetä.

- **Primary (`#9B1C5A`):** Marjapinkki pääväri. Käytetään pääpainikkeisiin, tärkeisiin valintoihin, aktiivisiin tiloihin ja pääotsikoihin. Valkoisen tekstin kanssa kontrastisuhde on 7,76:1 (AA + AAA).
- **Secondary (`#006FA6`):** CampusConnect-sininen täydentävä väri. Käytetään toissijaisiin painikkeisiin, linkkeihin, etenemispalkkiin, aktiivisiin vaiheisiin, kuvakkeisiin ja tunnisteisiin. Valkoisen tekstin kanssa kontrastisuhde on 5,49:1 (AA).
- **Accent (`#FCE7F1`):** Vaaleanpunainen korostus- ja taustaelementtiväri. Käytetään pehmeisiin taustoihin, tietolaatikoihin ja kevyisiin korostuksiin tumman tekstin (`#29222B`, kontrasti 13,14:1) kanssa.
- **Background (`#FFF8FB`) & Surface (`#FFFFFF`):** Pehmeä vaaleanpunertava sivutausta ja puhtaanvalkoiset kortit.
- **Text (`#29222B`) & Text Muted (`#625763`):** Tumma pääteksti (kontrasti 14,78:1 sivutaustalla) ja toissijainen teksti (kontrasti 6,86:1 valkoisella kortilla).
- **Border (`#B77B98`):** Hillitty roosahtava reunaväri korteille, syöttökentille ja jakajille.

```yaml
colors:
  primary: "#9B1C5A"
  on-primary: "#FFFFFF"
  secondary: "#006FA6"
  on-secondary: "#FFFFFF"
  accent: "#FCE7F1"
  on-accent: "#29222B"
  background: "#FFF8FB"
  on-background: "#29222B"
  surface: "#FFFFFF"
  on-surface: "#29222B"
  text-muted: "#625763"
  border: "#B77B98"
```

## Typography

Typografia käyttää yksinomaan **Inter**-fonttia Google Fontsista. Selkeä sans-serif-fontti toimii luotettavasti sekä tietokoneella että mobiilinäytöllä. Tekstikoot ja painot noudattavat suoraan määriteltyä typografiahierarkiaa.

```yaml
typography:
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Käyttöliittymä on responsiivinen ja mukautuu sujuvasti sekä tietokoneen näytölle (keskitetty maksimileveys `1040px`) että mobiilinäytölle (`390px` alkaen). Rakenne perustuu 4 px ja 8 px ruudukkoon, jossa korttien sisäinen täyte (`16px`–`24px`) ja osioiden väliset välit (`24px`–`32px`) pitävät näkymät ilmavina ja helposti silmäiltävinä.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 20px
```

## Elevation & Depth

Hierarkia luodaan ensisijaisesti **Low-contrast outlines** -menetelmällä: valkoiset kortit (`#FFFFFF`) erottuvat pehmeästä sivutaustasta (`#FFF8FB`) käyttämällä `1px` tai `1.5px` reunusta (`#B77B98`) sekä erittäin hillittyä varjoa aktiivisissa tai valituissa korteissa. Valitut valintapainikkeet ja kortit eivät saa koskaan kadottaa väriään tai muuttua valkoisiksi klikattaessa.

## Shapes

Pyöristykset ovat pehmeitä ja ystävällisiä mutta ryhdikkäitä: kortit käyttävät `12px`–`16px` pyöristystä, painikkeet ja syöttökentät `8px`–`12px` pyöristystä ja valintatunnisteet (chipit/badget) pill-muotoa (`9999px`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Liike on nopeaa, hillittyä ja toiminnallista: painikkeiden ja valintatunnisteiden tilanmuutokset tapahtuvat välittömästi (`120ms`), ja näkymävaihdot sekä ilmoitukset avautuvat pehmeästi (`200ms`). Ei koristeellisia animaatioita.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Äänensävy:** Ystävällinen, selkeä, rohkaiseva ja asiantunteva suomen kieli. Puhuttelee opiskelijaa luontevasti sinutellen ("Valitse kiinnostuksen kohteesi", "Tämä suunta sopii tavoitteeseesi").
- **Avoimuus ja rehellisyys:** Stassi tuo aina selkeästi esiin, että kyseessä on suunnittelun tuki ja prototyyppi, eikä se korvaa Peppiä, opinto-ohjausta tai virallista HOPS-suunnittelua. Esimerkkikurssit merkitään aina tunnisteella "Esimerkkikurssi".
- **Painiketekstit:** Toiminnallisia ja täsmällisiä verbejä ("Etsi suuntautumisvaihtoehdot", "Tutustu kurssisuosituksiin", "Lisää valitut opintopolkuun", "Tallenna opintopolun luonnos").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
