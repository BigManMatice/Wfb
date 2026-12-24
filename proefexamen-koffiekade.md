# PROEFEXAMEN — Web Frontend Basics (KoffieKade)

| Examenonderdeel | Gegevens |
| :--- | :--- |
| **Voor- en familienaam** | |
| **Opleiding** | Graduaat programmeren |
| **Opleidingsonderdeel** | Web Frontend Basics (WFB) |
| **Academiejaar** | 2026-2027 – JH1 |
| **Examenperiode** | Proefexamen |

## Algemene instructies examen

- Dit is een proefexamen voor de module Web Frontend Basics (WFB).
- Schrijf je voor- en familienaam bovenaan dit document.
- Lees aandachtig de volledige opdracht door bij de start van het examen.
- Er mag geen enkele AI-tool gebruikt worden voor dit examen. Het ongeoorloofd gebruik van AI leidt automatisch tot het opstarten van een fraudedossier volgens het onderwijs- en examenreglement (OER).
- Controleer je HTML-code altijd via de W3C HTML Validator zodat je pagina geen validatiefouten bevat.

Veel succes!

## Puntenverdeling

| Onderdeel | Punten |
| :--- | ---: |
| **Algemeen** | **10** |
| — Mappenstructuur en naamgeving | 2 |
| — Semantische en geldige HTML | 3 |
| — CSS-kleurvariabelen (`:root` en `var()`) | 3 |
| — Correcte bestandsverwijzingen | 2 |
| **Paginakop en navigatie** | **10** |
| — Logo en navigatielinks | 5 |
| — Vormgeving en uitlijning | 5 |
| **Hero** | **10** |
| — Inhoud en call-to-action | 5 |
| — Vormgeving | 5 |
| **Producten** | **20** |
| — HTML en productinformatie | 10 |
| — Productkaarten en responsiveness | 10 |
| **Branderij en informatie** | **20** |
| — Inhoud, afbeelding (`figure`/`figcaption`) en voordelen | 8 |
| — Prijstabel (`thead`/`tbody`) | 7 |
| — Geordende lijst (3 stappen) | 5 |
| **Proeverij en contact** | **20** |
| — Contactinformatie | 4 |
| — Formulier en browservalidatie | 8 |
| — Vormgeving en responsiveness | 8 |
| **Slotzin en footer** | **5** |
| **Responsiveness (algemeen)** | **5** |
| **TOTAAL** | **100** |

---

## Uitwerking: KoffieKade

Je hoeft de volgorde van dit document niet strikt te volgen; kies gerust welk onderdeel je eerst wil uitwerken. Gebruik de bijgevoegde referentiescreenshot van de volledige desktopwebsite om de structuur, verhoudingen en visuele hiërarchie nauwkeurig na te bouwen.

### 1. Algemeen

#### Mappenstructuur en naamgeving
- Behoud een overzichtelijke mappenstructuur: plaats HTML in `index.html`, stylesheets in de map `assets/` (`assets/style.css` en `assets/index.css`) en afbeeldingen in `images/`.
- Gebruik relatieve paden voor alle lokale afbeeldingen en stylesheets.
- Gebruik betekenisvolle `alt`-teksten voor alle informatieve afbeeldingen.

#### HTML en semantiek
- Voorzie een geldige HTML5-basisstructuur (`<!DOCTYPE html>`, `<html lang="nl">`, `<head>` met `<meta charset="utf-8">` en `<meta name="viewport" content="width=device-width, initial-scale=1.0">`).
- Gebruik zo veel mogelijk **semantische elementen** (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<figcaption>`, `<footer>`) in plaats van generieke `<div>`-containers waar dat passend is.
- Koppel elk formulierlabel aan het juiste invoerveld met het `for`- en `id`-attribuut.
- Je HTML-bestand mag geen validatiefouten bevatten in de W3C HTML Validator.

#### CSS en kleurvariabelen
- Schrijf overzichtelijke CSS en benut de cascade en overerving waar dat zinvol is.
- Definieer alle kleuren als custom properties in `:root` van `assets/style.css` en gebruik ze in zowel `assets/style.css` als `assets/index.css` via `var(--naam)`. Herhaal geen losse kleurwaarden in je CSS-regels.
- Gebruik onderstaande HSL-kleuren voor het kleurenpalet:
  - Basistekst: `hsl(24, 30%, 16%)`
  - Donkerbruin (primair / hero): `hsl(24, 48%, 22%)`
  - Donkerder espresso (hero-vlak / footer): `hsl(24, 52%, 14%)`
  - Linkkleur (warm koper): `hsl(28, 75%, 36%)`
  - Accentkleur (karameloranje): `hsl(24, 85%, 45%)`
  - Donkeroranje (hover/focus): `hsl(24, 85%, 36%)`
  - Lichtaccent (zacht beige-oranje): `hsl(34, 45%, 88%)`
  - Lichte hero-tekst: `hsl(36, 45%, 94%)`
  - Crème achtergrond: `hsl(34, 33%, 95%)`
  - Tabelrand: `hsl(30, 22%, 84%)`
  - Invoerveldrand: `hsl(30, 18%, 82%)`
  - Wit: `hsl(0, 0%, 100%)`

### 2. Paginakop en navigatie

- Toon in de `<header>` het **KoffieKade**-logo (icoon + merknaam) als link naar `index.html`.
- Plaats binnen `<nav>` een ongeordende lijst (`<ul>`) met links naar **Producten**, **Branderij**, **Proeverij** en **Contact**. Elke link scrolt via een ankerlink (`#id`) naar de juiste sectie op de pagina.
- Lijn het logo links en de navigatielinks rechts netjes uit met Flexbox. Zorg ervoor dat de navigatielinks op smalle schermen netjes naar een volgende regel kunnen lopen (`flex-wrap: wrap`).

### 3. Hero

- Plaats de hero-sectie in een opvallend, donker espresso-kleurig vlak met afgeronde hoeken (`border-radius`).
- Toon de hoofdtitel (`<h1>`): **Vers gebrande koffie voor elke zetmethode**.
- Toon de introductietekst: *Bij KoffieKade branden we elke week kleinschalig in Brugge. Voor 15 uur besteld, morgen verzonden.*
- Voorzie rechts of onderaan de tekst een opvallende karameloranje knop (**Bekijk onze koffies**) die naar de productsectie (`#producten`) scrolt.

### 4. Producten

- Maak een sectie **Populaire koffies** met vier productkaarten (gebruik voor elke kaart een `<article>`):
  - **Brugse Blend** — Volle espresso met toetsen van pure chocolade en geroosterde hazelnoot. — **€ 12,95**
  - **Ethiopië Yirgacheffe** — Bloemige filterkoffie met frisse citrus en bergamot uit het hoogland. — **€ 14,50**
  - **Colombia Supremo** — Evenwichtige koffie met zachte karamel en rijp rood fruit. — **€ 13,75**
  - **Decafé Peru** — Cafeïnevrije koffie op basis van een natuurlijk suikerrietproces. — **€ 13,25**
- Toon bij elk product een productafbeelding met een beschrijvende `alt`-tekst.
- Vermeld achter elke prijs duidelijk **incl. btw**.
- Gebruik CSS Grid (`repeat(auto-fit, minmax(..., 1fr))` of `auto-fill`) zodat de browser zelf het aantal kolommen per rij bepaalt. Kies een minimale kaartbreedte zodat de vier kaarten op desktop naast elkaar staan en op smalle schermen automatisch onder elkaar vallen zonder horizontale scrollbar.
- Voeg gecentreerd onder de kaarten de melding toe: **Gratis verzending vanaf € 45.**

### 5. Branderij en informatie

- Maak een sectie **Waarom KoffieKade?** met links een afbeelding van de koffiebranderij in een `<figure>`-element met `<figcaption>`: *Onze branderij in hartje Brugge.*
- Plaats rechts naast de afbeelding (op desktop, met voldoende ruimte) een ongeordende lijst (`<ul>`) met de vier voordelen:
  - Direct trade: eerlijke prijs voor boeren.
  - Wekelijks vers gebrand in kleine batches.
  - Gratis zetadvies bij elke bestelling.
  - Duurzame en recyclebare verpakkingen.
- Voeg daaronder een tabel toe met als bijschrift (`<caption>`) **Prijzen per zak van 250 g** en gebruik `<thead>` en `<tbody>` met de kolommen **Koffiesoort**, **Brandprofiel** en **Prijs**:

| Koffiesoort | Brandprofiel | Prijs |
| :--- | :--- | ---: |
| Brugse Blend | Medium-donker | € 12,95 |
| Ethiopië Yirgacheffe | Licht | € 14,50 |
| Colombia Supremo | Medium | € 13,75 |
| Decafé Peru | Medium-donker | € 13,25 |

- Maak tot slot een geordende lijst (`<ol>`) met de titel **In 3 stappen vers gebrand**:
  1. Koffiebessen plukken & verwerken.
  2. Wekelijks kleinschalig branden.
  3. Vers verpakt & direct verzonden.

### 6. Proeverij en contact

- Voorzie de sectie **Vraag een proefpakket aan** met links de contactgegevens en rechts het aanvraagformulier (naast elkaar op desktop; gestapeld op kleinere schermen).
- Toon in het contactgedeelte het telefoonnummer **050 00 00 00**, het e-mailadres **info@koffiekade.example** en de openingsuren: **Ma-Za 09:00 - 18:00**.
- Het formulier verstuurt gegevens via `POST` naar `https://jkorpela.fi/cgi-bin/echo.cgi`.
- Voorzie de volgende invoervelden met aanklikbare `<label>`-elementen boven of bij elk veld:
  - **Naam** (`type="text"`, verplicht)
  - **E-mailadres** (`type="email"`, verplicht)
  - **Telefoonnummer** (`type="tel"`)
  - **Zetmethode** (`<select>` met opties zoals *Espresso*, *Filterkoffie*, *French Press*, *Aeropress*)
  - **Aantal zakken** (`type="number"`, minimum `2`, maximum `100`, stapgrootte `2`)
  - **Opmerkingen** (`<textarea>`)
  - Verplicht selectievakje (`type="checkbox"`, `required`): **Ik ga akkoord met de privacyvoorwaarden.**
- Zorg dat invoervelden hetzelfde lettertype overerven als de rest van de pagina (`font: inherit`).
- Voorzie een verzendknop **Proefpakket aanvragen** met een duidelijke kleurverandering voor `:hover` en `:focus`.

### 7. Slotzin en footer

- Toon onderaan de hoofdpagina een grote, gecentreerde slotzin: **Bestel vóór 15 uur en je koffie ligt morgen in je brievenbus. Zetadvies krijg je er gratis bij.** Laat de woorden **vóór 15 uur** en **gratis** (of **morgen** en **gratis**) opvallen met de accentkleur.
- Voorzie een donkere `<footer>` met de tekst: **© 2026 KoffieKade - Meer over eerlijke koffie op fairtradebelgium.be**.
- Laat de link naar `https://www.fairtradebelgium.be` openen in een nieuw tabblad (`target="_blank"`) met `rel="noopener noreferrer"`.

### 8. Responsiveness

- Zorg dat de volledige pagina vlot leesbaar en bruikbaar is op zowel mobiel als desktop (mobile-first aanpak met relatieve eenheden zoals `rem` en een media query waar nodig).
- Controleer of de header, het hero-blok, de productkaarten, de branderij-sectie (afbeelding naast info) en het contact-/formuliergedeelte zich netjes aanpassen aan de schermbreedte.

---

## Paginainhoud (teksten om over te nemen)

Gebruik onderstaande teksten bij het opbouwen van je HTML-pagina:

> **Navigatie:** KoffieKade — Producten | Branderij | Proeverij | Contact
>
> **Hero:** Vers gebrande koffie voor elke zetmethode. Bij KoffieKade branden we elke week kleinschalig in Brugge. Voor 15 uur besteld, morgen verzonden. — Knop: Bekijk onze koffies
>
> **Producten:** Populaire koffies
> - Brugse Blend — Volle espresso met toetsen van pure chocolade en geroosterde hazelnoot. — € 12,95 incl. btw
> - Ethiopië Yirgacheffe — Bloemige filterkoffie met frisse citrus en bergamot uit het hoogland. — € 14,50 incl. btw
> - Colombia Supremo — Evenwichtige koffie met zachte karamel en rijp rood fruit. — € 13,75 incl. btw
> - Decafé Peru — Cafeïnevrije koffie op basis van een natuurlijk suikerrietproces. — € 13,25 incl. btw
> - Ondertekst: Gratis verzending vanaf € 45.
>
> **Branderij:** Waarom KoffieKade? — Bijschrift: Onze branderij in hartje Brugge.
> - Voordelen: Direct trade: eerlijke prijs voor boeren. / Wekelijks vers gebrand in kleine batches. / Gratis zetadvies bij elke bestelling. / Duurzame en recyclebare verpakkingen.
> - Tabel: Prijzen per zak van 250 g (zie tabel hierboven)
> - Stappenplan: In 3 stappen vers gebrand — 1. Koffiebessen plukken & verwerken. 2. Wekelijks kleinschalig branden. 3. Vers verpakt & direct verzonden.
>
> **Proeverij & Contact:** Vraag een proefpakket aan — 050 00 00 00 | info@koffiekade.example | Openingsuren: Ma-Za 09:00 - 18:00 — Formuliervelden: Naam, E-mailadres, Telefoonnummer, Zetmethode, Aantal zakken, Opmerkingen, Ik ga akkoord met de privacyvoorwaarden. — Knop: Proefpakket aanvragen
>
> **Slotzin & Footer:** Bestel vóór 15 uur en je koffie ligt morgen in je brievenbus. Zetadvies krijg je er gratis bij. — © 2026 KoffieKade - Meer over eerlijke koffie op fairtradebelgium.be
