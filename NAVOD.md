# Pracovní deník – appka pro Android

Jednoduchá offline appka (PWA), která funguje jako běžná appka na telefonu, ale je
napsaná jen v HTML/CSS/JS – takže jde snadno číst a upravovat.

## Co appka umí

- **Příchod teď / Odchod teď** – jedno klepnutí, čas se zaokrouhlí na nejbližší čtvrthodinu.
- Ruční úprava data, příchodu, odchodu i pauzy (pauzu jde i odklepat tlačítkem ▶ Pauza / ⏹ Konec pauzy).
- Automatický výpočet odpracovaných hodin (odchod − příchod − pauza).
- Speciální dny (svátek, dovolená, nemoc, kavalčík…) bez počítání hodin.
- Přehled po měsících s celkovým součtem.
- Export do CSV (pro fakturaci) a záloha/obnova dat přes JSON soubor.
- Všechna data zůstávají **jen v tomto telefonu** (localStorage) – nikam se neposílají.

## Jak appku upravovat

Všechno je v jednom souboru `index.html`:
- Barvy a vzhled → sekce `<style>` nahoře (proměnné `--navy`, `--gold` atd.).
- Chování appky → sekce `<script>` dole, okomentováno v češtině.
- Např. pokud bys chtěl zaokrouhlování „dolů" místo „na nejbližší", uprav funkci
  `roundTimeString()` – místo `Math.round(...)` použij `Math.floor(...)`.

### Konkrétní příklady drobných úprav

**Změnit nabídku rychlých voleb (chipy) pro celodenní volno:**
Najdi v HTML (kolem `id="absenceChips"`) řádky jako
`<span class="chip" data-note="svátek">svátek</span>` — přidej/uber/přejmenuj podle potřeby.
Text v `data-note="…"` je to, co se uloží jako poznámka; text mezi `>…</span>` je to, co
se zobrazí na tlačítku.

**Změnit barvu appky:** v `<style>` najdi `--navy:#1F3B57;` a změň hex kód barvy.

**Upravit, jak appka počítá zaokrouhlené hodiny:** funkce `computeHoursFromEntry()` v `<script>`
– tady se počítá skutečný čas mínus pauza a teprve výsledek se zaokrouhlí na čtvrthodinu.

Doporučený postup, když si nejsi jistý: uprav si kopii souboru, otevři ji v Chromu a vyzkoušej,
než ji nahradíš na GitHubu (appka běžící z GitHub Pages se aktualizuje jen po nahrání nové verze
souboru, ne automaticky).

## Jak appku dostat na telefon (2 způsoby)

### A) Nejrychlejší – bez instalace čehokoliv
1. Zkopíruj celou složku `denik-app` do telefonu (např. přes USB kabel nebo Zálohu Disku Google).
2. V telefonu otevři soubor `index.html` v Chromu (přes Správce souborů → otevřít v Chrome).
3. Appka funguje okamžitě, offline. Přes menu Chromu (⋮) zvol **„Přidat na plochu"** – dostaneš
   ikonku jako běžná appka. (V tomto režimu se ale nenainstaluje service worker pro cache – appce to
   ale vůbec nevadí, protože je celá lokální a žádný internet nepotřebuje.)

### B) „Plnohodnotná" PWA appka (jde nainstalovat jako opravdová appka s vlastním oknem)
Pro to appka potřebuje běžet přes `https://` nebo `localhost` – ne jako soubor. Nejjednodušší
bezplatná cesta je **GitHub Pages**:

1. Založ si zdarma účet na github.com (pokud nemáš).
2. Vytvoř nový repozitář (např. `denik-app`) a nahraj do něj všechny soubory z této složky
   (`index.html`, `manifest.json`, `service-worker.js`, složku `icons`).
3. V nastavení repozitáře (Settings → Pages) zapni GitHub Pages pro branch `main`.
4. Po pár minutách appka poběží na adrese typu `https://tvoje-jmeno.github.io/denik-app/`.
5. Otevři tu adresu v Chromu na telefonu → objeví se nabídka **„Nainstalovat appku"** /
   „Přidat na plochu" – appka se pak chová jako plnohodnotná offline appka i s vlastní ikonou
   a bez adresního řádku prohlížeče.

Tohle je i dobrý první krůček k učení – GitHub Pages je zdarma a nic nemusíš programovat navíc,
appka je hotová.

## Jak appku upravovat

Všechno je v jednom souboru `index.html`:
- Barvy a vzhled → sekce `<style>` nahoře (proměnné `--navy`, `--gold` atd.).
- Chování appky → sekce `<script>` dole, okomentováno v češtině.
- Např. pokud bys chtěl zaokrouhlování „dolů" místo „na nejbližší", uprav funkci
  `roundTimeString()` – místo `Math.round(...)` použij `Math.floor(...)`.

## Poznámka k datům

Appka ukládá záznamy do `localStorage` prohlížeče, ve kterém appku otevíráš. To znamená:
- Data zůstanou uložená i po zavření appky a restartu telefonu.
- Pokud appku smažeš z Chrome (vymažeš data appky/prohlížeče), záznamy zmizí – proto je
  dobré si občas udělat **zálohu (JSON)** tlačítkem v appce.
- Appka běžící z GitHub Pages a appka otevřená přímo ze souboru mají **oddělená** úložiště
  (jiný "origin") – takže když appku přesuneš ze způsobu A na způsob B, musíš si data
  přenést přes export/import JSON.
