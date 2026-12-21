# Plan: Svenska övningar (A1–A2 en B1–B2)

Statische, interactieve oefensite Zweeds voor Nederlandstaligen, in twee repo's met gedeelde code:
[svenska_ovningar](https://github.com/bvweerd/svenska_ovningar) (A1–A2, hoofdstuk 0–12) en
[svenska_ovningar_b](https://github.com/bvweerd/svenska_ovningar_b) (B1–B2, hoofdstuk 13–30).
Dit is het enige planbestand, ook voor werk aan de B-site. Hoe het werkt (vraagtypen, nakijken,
id's, statistieken, publicatie) staat in de README van elke repo; werkafspraken in `CLAUDE.md`.

## Uitgangspunt: auteursrecht

De site is openbaar. De antwoordenmodellen van de cursus (© Boom 2025) behouden het recht op tekst- en
datamining uitdrukkelijk voor, dus **alle oefenstof is zelf geschreven**: teksten, zinnen, dialogen,
woordenlijsten, hoofdstuktitels en uitleg. Niets uit een lesmethode overnemen.
Wel mag het **stramien** een gangbare cursus volgen: de volgorde van grammatica en thema's en de soorten
oefeningen. Hoofdstukken zijn genummerd (0–30), niet naar de boekindeling; wie het boek heeft, kan het
ernaast gebruiken.

## De twee sites

**A1–A2** (`svenska_ovningar`): per hoofdstuk woorden, grammatica, lezen, dialoog/taak, schrijven,
luisteren, herhaling (vanaf H2); H12 met eindherhaling.

| # | Grammatica | Thema |
|---|---|---|
| 0 | sj-/tj-klank, harde/zachte klinkers, klemtoon, spreektaalvormen | uitspraak |
| 1 | presens, V2 en inversie, persoonlijke vnw., ja/nee-vragen, *inte*, *en/ett* + bepaalde vorm | kennismaken, landen, getallen, klok |
| 2 | tijdsbepaling vooraan, meervoud, imperativ, modale hulpwerkwoorden | dagritme, weekdagen |
| 3 | frequentie-adverbia, *gilla / tycka om*, subjekt- vs objektvormen | hobby's, vrije tijd |
| 4 | preteritum (zwak, sterk), subjekt/objekt/possessief | familie, verleden week |
| 5 | perfekt + supinum, preteritum ↔ perfekt, *hemma/hem*, *där/dit* | ervaringen, uitjes |
| 6 | tijdsuitdrukkingen (*om, för … sedan, i, på*), *åka/ta/gå* | reizen, OV, geld |
| 7 | nevenschikkende voegwoorden, *Det gör jag också / Inte jag heller* | zomer, natuur, regels |
| 8 | *tycka / tro / tänka*, vertellen in de verleden tijd | eten, feesten |
| 9 | stamtijden, indirecte rede | telefoneren, digitaal |
| 10 | onderschikkende voegwoorden + bijzinvolgorde, *sin/sitt/sina*, plaatsvoorzetsels | wonen, interieur |
| 11 | positionsverb (*ligger/sitter/står*) | gezondheid, dokter |
| 12 | adjectief (onbepaald/bepaald/meervoud), *liten/lilla/små*, vergelijking | Kerst, Lucia |

**B1–B2** (`svenska_ovningar_b`): per hoofdstuk een thema, praktisch doel en schrijfdoel (`content/index.yaml`);
onderdelen Läsa, Ord, Grammatik, Zoek de fout, Lyssna, Praktiskt, Skriva, Herhaling (vanaf H14).
Zweeds wordt voorgelezen met de spraakfunctie van de browser.

| # | Niv. | Thema | Grammatica |
|---|---|---|---|
| 13 | B1 | werk en solliciteren | passief met -s, som-zinnen, formele mail |
| 14 | B1 | opleiding | passief met bli, deelwoorden |
| 15 | B1 | wonen en buurt | partikelwerkwoorden (1), *där/dit/vars* |
| 16 | B1 | instanties en regels | werkwoorden op -s, formeel taalgebruik |
| 17 | B1 | gezondheid en zorg | *ska / kommer att / tänker*, voorzetsels bij werkwoorden |
| 18 | B1 | relaties | *skulle*, voorwaarde en wens |
| 19 | B1 | media en nieuws | indirecte rede, *vem som* |
| 20 | B1 | natuur en milieu | *någon/ingen*, *man/en/ens* |
| 21 | B1 | cultuur en tradities | bepaalde vorm zonder lidwoord, samenstellingen |
| 22 | B1 | reizen en verkeer | partikelwerkwoorden (2), verbindingswoorden |
| 23 | B1 | eten en consumeren | woordvorming, vergelijken |
| 24 | B1 | samenleving | mening geven, *trots att / även om / medan*; herhaling B1-grammatica |
| 25 | B2 | werk en economie | nominalisatie |
| 26 | B2 | wetenschap | deelwoordconstructies, lange naamwoordgroepen |
| 27 | B2 | politiek en debat | betoog, *det är … som* |
| 28 | B2 | taal en identiteit | register, uitdrukkingen |
| 29 | B2 | geschiedenis | lange bijzinnen, keuze van het eerste zinsdeel |
| 30 | B2 | toekomst | herhaling; herhaling B2-grammatica |

## Spelregels (vastgesteld met de eigenaar)

- **Geen AI en geen externe diensten.** Alles werkt offline in de browser; er gaan geen teksten of opnames
  naar een server. Uitzonderingen: anonieme tellingen (GoatCounter), „Fout gezien?” en opt-in synchroniseren
  via de eigen Worker.
- **De app kijkt na, niet de leerling.** Geen zelfbeoordeling; wat de app niet kan nakijken (vrije tekst),
  is oefenen zonder oordeel, met hulp en voorbeeldantwoord.
- **Geen spreken en uitspraak nakijken.** Spraakherkenning is daarvoor niet goed genoeg en werkt in de
  browser alleen via een externe dienst; terugluisteren vraagt zelfbeoordeling; er is geen
  moedertaalspreker voor echte opnames. Luisteren gebruikt de computerstem (en meldt dat).
- **Taalreview** voor elke nieuwe of gewijzigde Zweedse zin, vóór publicatie, door iemand (of een aparte
  sessie) die het werk van de schrijver niet kent: spelling, en/ett, vormen, woordvolgorde, eenduidige
  Nederlandse vertaling, niveau en idiomatisch Zweeds, alle goede antwoorden goedgekeurd en foutregels
  terecht, alleen stof uit dit en eerdere hoofdstukken, passend in de moeilijkheidslijn. Bevindingen
  verwerken of met reden afwijzen. Twijfel → eigenaar; kan die het niet beoordelen, dan weglaten.
- Op B1/B2 vooral opdrachten met een vast antwoord; vrij schrijven als laatste, vrijblijvende stap.
- **Voortgang hangt aan id's**: nooit een vraag-id, oefening-id of hoofdstuknummer veranderen.

## Onderwijskundige lijn (altijd volgen)

Elke nieuwe oefening, oefenvorm of functie past in deze lijn. Wat meetbaar is, controleert `npm test`,
`npm run difficulty-report` of `npm run content-report`; de rest hoort in de taalreview en de code-review.

1. **Vier strands in balans** (Nation): naast vormgerichte oefening ook
   - *input met aandacht voor betekenis*: de leestekst van het hoofdstuk plus **minstens 4 makkelijke
     teksten** per hoofdstuk (`kind: makkelijk`, vanaf H1): bijna alleen bekende woorden, 2–3 nagekeken
     begripsvragen; korter dan de leestekst (A1 30–80, A2 40–120, B1 60–180, B2 80–250 woorden, `LINE` in `difficulty-report`);
   - *output met aandacht voor betekenis*: geleid schrijven en, vanaf H1, **„Wat zeg je?”**
     (`kind: situatie`, minstens 4 vragen): een situatie in het Nederlands, de leerling zegt het in het
     Zweeds; meer goede antwoorden toestaan;
   - *vloeiendheid*: de vloeiendheidsronde (snelle ronde met alleen al gekende stof) en de snelle rondes.
2. **Ophalen, spreiden en afwisselen**: elke nagekeken vraag of elk woord komt in de dagelijkse herhaling
   (de vragen over één woord delen één kaart); nieuwe oefenvormen gebruiken de Leitner-dozen, niet hun eigen
   geheugen. De herhaling moet bij te houden zijn: ruime wachttijden, een fout kost twee dozen (bij een lange taak met één stap fout: zelfde doos), vroeg
   ophalen telt niet, en het dagdoel is wat klaarstaat (hooguit 60), zonder achterstand te tonen.
3. **Feedback in lagen**: tip (foutregel of diagnose) → regel met link naar de uitleg → antwoord. Bij een
   nieuwe vraag horen foutregels voor de te verwachten fouten.
4. **De app kijkt na**: geen zelfbeoordeling; wat niet na te kijken is, is oefenen zonder oordeel.
5. **Van vorm naar gebruik**: per onderwerp herkennen → maken → kiezen → gemengd → gebruik (lezen, taak,
   situatie, schrijven); vertalen is één van de vormen, niet de hoofdvorm (vanaf A2 gaat er een deel naar
   situatieopdrachten en Zweeds → Zweeds).
6. **Kan-doen-uitspraken beloven wat de app meet**: formuleer ze als wat de vragen erover toetsen.
7. **Instap op niveau**: de plaatsingstoets per hoofdstuk zet wat je al kunt meteen hoger in de herhaling.
8. **Uitspraak**: luisteren met de computerstem (en dat melden); onderscheid horen (sj/tj, lang/kort,
   woordaccent 1/2) komt in H0 en in de herhaling terug. Geen spreken nakijken.
9. **Woordenschat**: per hoofdstuk thematisch én frequent; op B1–B2 gericht op de meest gebruikte woorden.
10. **Eigen werk**: alle stof zelf geschreven; methoden (ook hun antwoordmodellen) worden niet ingelezen of
    gemined.

## Moeilijkheidslijn en volgorde

Zaagtand: binnen een hoofdstuk oplopend; oudere stof komt in de herhaling terug op het niveau van toen.
De getallen zijn een eigen richtlijn; de A1/A2-grens bij H6/H7 is een aanname.
`npm run difficulty-report` bewaakt de lijn (`!` = eronder; hoe er gemeten wordt: bovenaan het script).

| Hoofdstuk | Niveau | Leestekst (woorden) | Antwoordzin (woorden) | Vragen |
|---|---|---|---|---|
| H1–H6 | A1 | 70–120 | 4–6 | ≥ 80 |
| H7–H12 | A2 | 120–200 | 6–9 | ≥ 80 |
| H13–H24 | B1 | 200–350 | 8–12 | ≥ 70 |
| H25–H30 | B2 | 350–500 | 10–15 | ≥ 70 |

Vaste volgorde per hoofdstuk (`npm test` controleert hem; details in README, „Volgorde in een hoofdstuk”):
- A-site: woorden → per onderwerp herkennen → vorm → kiezen → gemengd (vertalen, „Wat zeg je?”, zoek de
  fout) → lezen (ook makkelijk lezen) → dialoog en taak → schrijven → luisteren → herhaling → overige woordenschat.
- B-site: Läsa (ook makkelijk lezen) → Ord → Grammatik (herkennen → maken → kiezen) → Zoek de fout → Lyssna →
  Praktiskt (ook „Wat zeg je?”) → Skriva → Herhaling → overige woordenschat.

Geen grammatica uit een later hoofdstuk (ook getest).

## Gedaan (november 2026)

- **Voortgang na wissen** (december 2026): de synccode als wachtwoord bewaren (Chrome/Edge via de API, andere
  browsers via een formulier) en met één knop terughalen; „Al eerder geoefend?” in „Zo werkt het”; GoatCounter
  krijgt bij een koppellink alleen `/koppel`, nooit de code.
- **Synchroniseren gezipt** (december 2026): de Worker bewaart de voortgang gezipt in D1 (±5× kleiner; alles af
  ±180–240 kB) met een grens van 5 MB uitgepakt (was 1 MB); de app verstuurt gezipt zodra de Worker `gzip: true`
  meldt. Oude rijen en oude apps blijven werken. Worker staat live.
- **Alle uitleg afdrukken** (december 2026): `#/grammatica/print` zet alle uitlegkaarten achter elkaar, elk op
  een eigen A4, met vooraf een inhoudsvel; link bovenaan de grammatica-index.
- **Meldingen #88–#97** (december 2026): slepen op Android, „Ook goed: …” na een goede vertaling, eigen
  foutregels bij woorden (`tips`); lange taken in herhaling, fouten en mix: 3 willekeurige stappen (`reviewVersion`).
- **Na de meting** (december 2026): uitleg met alle vormen na „woorden in een zin” (werkwoorden uit `verbs.yaml`,
  zelfstandige naamwoorden) en na meervoud (welke groep), tips bij een regelmatig gemaakte vorm van een onregelmatig
  werkwoord; hints op alle B-kaarten; een vervolgverhaal over Daan in H13–H30; B1-leesteksten H13–H20 met iets langere zinnen
  (nu 13–18 woorden per zin). Antwoordzinnen A2 niet verlengd: het
  misgaat bij vormen, niet bij lengte. `npm run stats` haalt nu per dag op (de lijst met paden werd te lang).
- **Dozen over tijd** (december 2026): statistieken tonen per dag, week en maand hoe de dozen groeien
  (onzeker, één keer goed, beheerst, of een lijn per doos); de app bewaart per dag de stand (`boxDays`), vanaf 17 december 2026.
- **Verhalen** (december 2026): vanaf H7 een langer vervolgverhaal per hoofdstuk (`kind: verhaal`, Fleur, Bram en
  familie Ek; A2 200–400 woorden, ≥95% bekende woorden, ±10 woorden per zin), lengte per niveau in `LINE.story`.
- **Opbouw**: A-site H0–H12 en B-site H13–H30 (Vite, vanilla JS, YAML, PWA, GitHub Pages); nakijker met
  foutanalyse, oplopende hulp en `retry`-regels; dagelijkse herhaling (Leitner), toetsen, flitskaarten (nagekeken),
  snelle rondes, werkwoordtrainer, hand-outs, prestaties, statistieken, pagina Verantwoording.
- **Didactiek**: kan-doen-uitspraken (afgevinkt bij 80% in doos 4+), vaste volgorde en moeilijkheidslijn met
  rapporten (`difficulty-report`, `content-report`, beide op 0), keuzeoefeningen met „Waarom?”, geleid schrijven,
  doeltaken, 4 makkelijke teksten en „Wat zeg je?” per hoofdstuk, luisterdialogen, Zweeds → Zweeds, ontdek de
  regel, woorden en onderwerpen komen terug in latere herhalingen, instaptoets, woordaccent.
- **Woordenschat**: A H1–H6 ±60, H7–H12 100 woorden per hoofdstuk (963 in totaal, ±1.530 verschillende woorden
  in de stof); B ±60–70 per hoofdstuk; elk woord met vormen en een voorbeeldzin, „Woorden in een zin”;
  `vocab-report` met Kelly-lijst (`scripts/data/kelly-sv.tsv`, CC BY 4.0).
- **Antwoordzinnen A2**: 50 lange zinsbouw- en omvormvragen in H10–H12.
- **Hints A** (H0–H12): de regel of denkstap in plaats van beginletters; `hint` op de grammaticakaart, `help` op
  oefening of vraag; `npm test` controleert dat een hint het antwoord niet bevat.
- **Herhaling bij te houden**: één kaart per woord, wachttijden 1–365 dagen, fout = twee dozen terug, dagdoel
  ≤ 60; oude voortgang omgezet en gespreid (`migrateSrs`); herkennen niet in de herhaling; herhaling per doos geteld
  (`herhaling/…/doos-N/…`). Open: na 1–2 weken tellingen beslissen over eerste wachttijd (10 dagen) en één kaart per
  oefening × onderwerp voor grammatica (kan-doen dan per kaart tellen).
- **Uitslag** (#39): een vraag met meer vakjes of stappen die deels meteen goed was, staat onder „Bijna goed”
  met het percentage, niet als fout; een tabel heet in de lijst naar zijn eerste kolom.
- **Browsers tellen**: één anoniem event per browser (`nieuw/<jjjj-mm>`, `nieuw/al-bezig`), in `npm run stats`.
- **Techniek**: code in lagen met register van vraagtypen (`ARCHITECTURE.md`), store, rooktest in de browser,
  UI-tests (dekking ±85%), spellingtest (hunspell); voortgang samenvoegen en synchroniseren via de Worker en
  Cloudflare D1 (`worker/README.md` in de B-repo).
- **Toon antwoord** staat er al na de eerste fout (opnieuw proberen kan ook; telt dan niet als in één keer goed).
- **Instaptoets**: vragen van overgeslagen oefeningen tellen als gedaan; zelf afmaken vervangt „✓ instap” door je score.
- **Opdracht boven een vraag** goed leesbaar (telefoon: twee regels, tik voor de rest); grammaticatermen met Nederlandse uitleg; tegels slepen zonder tekstselectie; lang of wiebelend tikken op een tablet blijft een tik; een tabel met een paar foute vakjes blijft „bijna goed”, ook na Toon antwoord, en het eindscherm noemt alleen de foute vakjes (#58); bij „Kies i en vertaal” is i een tegel (#57); „kosten (een prijs hebben)” in de woordenlijst (#59).
- **Klinkerlengte**: geen luistervragen meer (computerstem maakt lang/kort niet hoorbaar); alleen via de spelling.
- **Meldingen #73–#76**: geen Zweeds meer in de vertaling van de woordenlijst (in `note`; `npm test` bewaakt het); een lange taak met één stap fout blijft in zijn doos; stopwoordjes en krachttermen herkennen in H28 (`register`).

Alles met taalreview.

## Open / volgende stappen

1. **Meten** met `npm run stats -- --min 5` (README, „Statistieken”); er is geen testgroep. Stand 17 december 2026
   (A: 56 browsers, 10 608 antwoorden; B: 8): moeilijk zijn woorden in een zin (37–48%: onregelmatige vormen),
   meervoud (45–48%), tijdsvoorzetsels H6 (46%), tabellen en doeltaken (50–75%, weinig pogingen). Herhaling: overig
   doos 1–4 64 · 77 · 89 · 95% goed (wachttijden passen); woorden doos 1–3 71 · 68 · 79%. Volgende meting: helpen
   de vormuitleg en de tips (zie Gedaan) bij woorden in een zin en meervoud?
2. **Computerstem**: in 57 van de 215 metingen geen Zweedse stem in Chrome; pas 5 oordelen over stemmen (Microsoft
   Sofie en Bengt goed, Alva matig). Verder meten voordat er iets verandert.
3. **Spreken** blijft buiten de site; de handleiding kan een docent of taalpartner aanraden.
