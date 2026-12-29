# RJFile

Ett program for Windows som åpner de fleste filene i et byggeprosjekt: tegninger, PDF-er, modeller, bilder, Word-dokumenter, tabeller, e-post og prosjektplaner.
Det er én fil, uten installasjon, og programmet finnes på norsk og engelsk. Laget av [Rune Johansen](https://r-j.no/).

*In English: [README.md](README.md).*

**Last ned:** [RJFile.exe](https://github.com/runej42-stack/rjfile/releases/latest/download/RJFile.exe) (siste utgave)
**Nettside:** [r-j.no/om-rjfile.php](https://r-j.no/om-rjfile.php)

RJFile het **CadViser** til og med versjon 72. Versjon 73 er den første som heter RJFile.

![Redigering av PDF: tekst, figurer og lag](bilder/pdf-redigering.png)

## Filer RJFile åpner

* **Tegninger:** DWG, DXF og PDF, og sikkerhetskopier fra AutoCAD (BAK, SV$)
* **Modeller:** IFC, IFCZIP og SMC (Solibri)
* **CAD:** STEP og SAT
* **Bilder:** JPG, PNG, BMP, GIF, TIFF, WebP og HEIC (HEIC trenger bildeutvidelsene fra Microsoft)
* **3D-filer:** OBJ, STL, PLY, OFF, 3MF, glTF/GLB, DAE og FBX
* **Dokumenter:** Word (DOCX), RTF og ODT
* **Tabeller:** Excel (XLSX, XLSM, XLS), ODS, CSV og TSV
* **Tekst og kode:** TXT, LOG, MD, HTML og kode (RS, PY, JSON ...)
* **Prosjektplaner:** MPP fra Microsoft Project
* **E-post:** MSG og EML
* **Annet:** SVG, SVGZ, DWF og DWFx, hjelpefiler (CHM), og ZIP med filtypene over

Tegninger, PDF-er og modeller endres aldri. En redigert PDF lagres som en ny fil.

## Dette kan du gjøre

* **Finne fram:** fullskjerm for alle filtyper, verktøyene i høyreklikkmenyen, faner for flere filer, to filer ved siden av hverandre, startside med de siste filene som bilder,
  og «Finn funksjon ...» som finner alle funksjonene.
* **Tegninger (DWG og DXF):** lag, ark, mål i riktig målestokk, sammenligning av revisjoner og utskrift i målestokk.
* **PDF:** søk i hele dokumentet, bokmerker, lenker, kommentarer med svar og status, utfylling av skjemaer som regner, redigering (endre tekst,
  fjerne område, legge til tekst og bilde, ordne sider), tekstgjenkjenning og to sider ved siden av hverandre.
* **Mål og markering:** lengde, areal og vinkel i mm, m, km, tommer eller fot, kalibrering av målestokken, skyer, piler, tekst med ramme, uthevet tekst, stempler og telling med tellere.
* **Modeller (IFC, SMC, STEP og 3D-filer):** flere filer i samme modell, 3D-filer med bilder, farger og glans, snitt, gå rundt i modellen, egenskaper, modellsjekk, kollisjoner, mengder og saker (BCF).
* **Word (DOCX, RTF og ODT):** skrive og lagre dokumenter som Word åpner riktig, med stiler, tabeller, bilder, topptekst og bunntekst,
  sidetall, innholdsfortegnelse, kommentarer, sporede endringer, fotnoter, stavekontroll, søk og erstatt, utskrift og PDF,
  og gjenoppretting etter krasj.
* **Tabeller og tekst:** Excel, ODS og CSV med sortering og filter, tekstfiler og kode med farger, Markdown, HTML og loggfiler.
* **Annet:** e-post fra Outlook med vedlegg, prosjektplaner fra Microsoft Project med Gantt, filtre og gruppering, zip-filer, hjelpefiler (CHM), SVG og DWF.
* **For alt:** norsk og engelsk, mørkt og lyst utseende, liten og stor skjerm, utskrift og «Lagre som PDF».

![En 3D-modell i fullskjerm med høyreklikkmenyen](bilder/fullskjerm-3d.png)

![Word-dokument med tabell](bilder/word.png)

![PDF med markering og to sider ved siden av hverandre](bilder/pdf-markering.png)

![Tabell med mengdeliste](bilder/tabell.png)

![Kode med farger](bilder/kode.png)

![Hjelpefil (CHM) med innholdsfortegnelse](bilder/hjelpefil.png)

Skjermbildene viser oppdiktede testfiler.

## Last ned og start

RJFile krever Windows 10 eller 11 (64-bit). Det er ingenting å installere.

1. Gå til [Releases](https://github.com/runej42-stack/rjfile/releases/latest) og last ned **RJFile.exe**.
2. Legg fila hvor du vil og dobbeltklikk på den. Du kan også bruke «Åpne med» på en fil, eller trykke Ctrl+O i programmet.

### Advarsel fra Windows første gang

Programmet er ikke digitalt signert, så Windows (SmartScreen) kan vise et blått vindu som sier «Windows beskyttet PC-en».
Trykk **Mer informasjon** og så **Kjør likevel**. Windows husker valget for den fila.

## Om koden

Tall for versjon 78:

| | |
|---|---|
| Programmeringsspråk | Rust |
| Egen kode | om lag 395 000 linjer i 620 filer (337 000 uten tomme linjer og kommentarer) |
| Av dette tester | minst 100 000 linjer |
| Automatiske tester | 1822, og 91 tester av selve vinduet. Alle var bestått før utgivelsen |
| Innebygd hjelp | 161 artikler, på norsk og engelsk |
| Åpne biblioteker | 233, ikke med i linjene over |

Ideen og valgene er mine, og programmet er laget etter min visjon, i samarbeid med en AI.

Kildekoden til RJFile er ikke lagt ut. Bibliotekene og lisensene deres står i
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). RJFile bruker en endret kopi av DWG-biblioteket acadrust (MPL-2.0).
Kildekoden til den kopien ligger i **acadrust-rjfile-78.zip** på [siden med utgivelsen](https://github.com/runej42-stack/rjfile/releases/latest).

## Innstillinger

Innstillinger, markeringer, nylige filer og ordlista ligger i mappa `%APPDATA%\RJFile`.
Første gang versjon 73 starter, kopierer det datamappa fra CadViser. Den gamle mappa endres ikke, så CadViser 71 og 72 virker som før.

## Lisens

© Rune Johansen. Alle rettigheter forbeholdt. De åpne bibliotekene tilhører dem som har laget dem, og har sine egne lisenser.

Mer om programmet og om meg: [r-j.no](https://r-j.no/).
