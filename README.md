<div align="center">

# 🪐 Sistema Solare — Simulazione interattiva

**~80 giorni di moto planetario in 8 secondi, con posizioni calcolate (non keyframe).**

![Anteprima animata](assets/anteprima.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Single HTML file](https://img.shields.io/badge/single_file-HTML-lightgrey) ![three.js r128](https://img.shields.io/badge/three.js-r128-orange) ![No build](https://img.shields.io/badge/build-none-success)

</div>

Simulazione 3D del Sistema Solare in **un unico file HTML** (senza build, senza dipendenze se non three.js r128 da CDN). Pensata per uso didattico: posizioni reali dei corpi celesti, Luna con modello astronomico completo e **rilevamento delle eclissi in tempo reale**.

## Avvio

Basta aprire [`app/index.html`](app/index.html) nel browser (doppio clic o drag & drop).
Internet serve solo per three.js e le texture reali; senza rete la scena funziona comunque con texture procedurali generate al volo. Funziona su desktop e mobile (touch).

## Galleria

<table>
<tr>
<td><img src="assets/screenshot.jpeg" width="440" alt="Vista panoramica del sistema solare"></td>
<td><img src="assets/eclissi-annulare-2027.jpeg" width="440" alt="Eclissi solare annulare del 2027-02-06"></td>
</tr>
<tr>
<td><em>Vista panoramica: tutti e 8 i pianeti in prospettiva, orbitali ed etichette</em></td>
<td><em>Eclissi solare <strong>annulare</strong> del 6 febbraio 2027: il banner appare da solo quando la simulazione entra nella finestra dell'evento</em></td>
</tr>
</table>

## Funzionalità

### Tempo
- Play/pausa; slider di velocità logaritmico (~0,0003 → 1000 giorni/s) + preset: tempo reale, 1 h/s, 1 g/s, 1 set/s, 1 mese/s, 1 anno/s.
- Passi rapidi ±1 giorno / ±1 mese; pulsante **Oggi**; campo `datetime-local` per saltare a data/ora precise (fuso locale), riallineato automaticamente al tempo simulato (tranne mentre lo stai modificando).

### Corpi e pannello info
- Chips in alto: ☀ Sole, 8 pianeti, 🌙 Luna.
- Clic su un corpo (o chip) → pannello con dati reali (diametro, massa, periodo, giorno, inclinazione assiale, n° satelliti), **distanza dal Sole e velocità orbitale in tempo reale**, descrizione didattica.
- **Avvicina** (zoom sul corpo); alla selezione la camera segue già il corpo.

### Camera
- Trascina per ruotare, rotella/due dita per zoom.
- Viste rapide: dall'alto, dal piano, reset.

### Impostazioni (⚙, off-canvas su mobile)
- Compressione distanza / scala dimensioni corpi.
- Ellissi orbitali on/off; etichette on/off; stelle di sfondo on/off.
- **Texture reali** (dal repo three.js; richiede Internet).
- **Prossima eclissi**: tipo + data/ora UTC, aggiornata automaticamente quando la timebar supera l'evento annunciato; pulsante **🌘 Vai all'eclissi** (salta a ~45 min prima del massimo).

### Banner eclissi in corso
Quando `simDays` cade in una finestra di eclissi appare il banner: "Eclissi solare parziale/annulare/totale in corso" (🌗) o "Eclissi lunare … in corso" (🌘). Per le lunari la Luna diventa progressivamente rossa avvicinandosi alla totalità; per le penombrale resta bianca (corretto fisicamente).

### Mobile
Layout responsive (< 760px): timebar compatta e **retrattile** — collassata di default a una riga (play + data), grip in alto per espandere, scelta persistita in `localStorage`; pannello info come bottom-sheet appoggiato sopra la barra (si riposiziona da solo quando la barra cambia altezza) e comprimibile; impostazioni off-canvas con scrim; preset velocità su una riga scorrevole; hint touch ("1 dito: ruota · 2 dita: zoom").

## Fisica

### Pianeti
- Elementi kepleriani reali J2000 (a, e, i, Ω, ω, L₀, T) per Mercurio → Nettuno.
- Posizione calcolata risolvendo l'equazione di Kepler (`solveKepler`) a ogni frame.
- Distanze visive compresse (potenza 0.6 regolabile), raggi visivi con compressa `r^0.45` per rendere tutto osservabile nello stesso inquadramento.
- **Verificato vs JPL Horizons DE441**: errore interno ~0,001 AU, esterno ~1° — adeguato alla scuola.
- **Terra**: rotazione ancorata al GMST (meridiano 0° ↔ ora UT reale) e inclinazione assiale 23,44° con orientamento corretto → stagioni coerenti con le date (subsole a +23,44° il 2027-06-21, −23,44° il 2027-12-21, ≈0° agli equinizi). Gli altri pianeti conservano la rotazione propria `rotD`.

### Luna (modello reale)
- Serie trigonometriche complete del cap. 47 di Meeus (*Astronomical Algorithms*): longitudine, latitudine eclittica e distanza geocentrica con termini fino a 0,001″ + correzioni secolari.
- Distanza reale 356.400–406.700 km (non un'orbita circolare fittizia).
- Residuo vs Horizons ~0,013° (nutazione assente; vedi [TODO.md](TODO.md) per l'upgrade opzionale).

### Eclissi (classificazione topocentrica-esistenziale)
`eclipseAt(t)` calcola a ogni istante:
- **Solari** (Luna tra Terra e Sole): test esistenziale — `totale`/`annulare` solo se l'asse Sole–Luna taglia la sfera terrestre (`off < R_E`); nel punto di taglio (`q = √(R_E² − off²)`) si confrontano i raggi angolari: Luna apparentemente più grande del Sole → `totale`, più piccola → `annulare`. `parziale` solo se non c'è totale/annulare da nessuna parte e il cono di penombra lunare tocca la Terra (`off < R_E + rPm`, con `rPm = R_M + dEM·(R_S+R_M)/dES`).
- **Lunari** (Luna allineata col anti-Sole): distanza del centro lunare dal cono d'ombra → `penombrale` / `parziale` / `totale`, con raggio ombra/penombra proiettato alla distanza reale della Luna.

Risultati verificati vs Horizons (passo 1–15 min): 2025-03-29 parziale (off≈6749 km, coerente con NASA GSFC γ=1,04); 2026-08-12 totale; 2027-02-06 annulare (aS = 0,2671° vs HZ 0,2672°); 2027-02-20 penombrale lunare (max allungamento 178,94°); 2027-08-02 totale; 2028-01-26 annulare (HZ 0,351° vs app 0,352°); 2028-07-22 totale (HZ 0,6077° vs app 0,6081°, traccia stretta γ≈0,6).

## Struttura del repo

| Percorso | Contenuto |
|---|---|
| `app/index.html` | Tutta l'app (~1320 righe): è l'unico file runtime |
| `assets/` | Media del README (`anteprima.gif`, `screenshot.jpeg`, `eclissi-annulare-2027.jpeg`); non servono all'app |
| `README.md` / `TODO.md` / `AGENTS.md` | Documentazione: funzionalità/fisica, lavori aperti, note per le sessioni di lavoro |
| `LICENSE` / `.gitignore` | Licenza MIT e file ignorati dal git |

### Struttura del file (`app/index.html`, ~1370 righe)

| Area | Righe circa | Note |
|---|---|---|
| CSS | 7–309 | variabili tema, timebar, pannello, media query mobile (grip retrattile `#tbToggle`, sheet sopra `--tb-h`) |
| HTML | 312–392 | scene, chips, banner, impostazioni, infoPanel, timebar (+ grip `#tbToggle`) |
| `PLANETS` / dati | 394–479 | elementi kepleriani + fatti/descrizioni; costanti AU_KM, GM_SUN, J2000_MS |
| Texture procedurali + reali | 480–652 | noiseBlobs, bandedTexture, rockyTexture, earth/sun/ring, `loadRealTextures` |
| Fisica kepleriana | 653–694 | `solveKepler`, `eclipticFromE`, `sceneScale`, `planetScenePos`, `visualRadius` |
| **Luna Meeus cap. 47** | 695–744 | `moonState(tDays)` → `{lam, bet, distKm, lamSun}` |
| **Eclissi** | 745–797 | costanti R_SUN/R_MOON/R_EARTH; `earthSunKm`; `eclipseAt` (aS in radianti) |
| Scena three.js | 798–945 | stelle, Sole, pianeti+anelli, orbite, dimensioni |
| Camera/pick/UI corpo | 946–1108 | `applyCamera`, `pick`, `selectBody` (pannello), chips, retrattilità timebar (`setTbCollapsed`) |
| Tempo + eclissi UI | 1109–1210 | `jumpTime`, Oggi, step, slider velocità, preset, `findNextEclipse`/`refreshNextEclipse`, "Vai all'eclissi" |
| Impostazioni/mobile | 1211–1227 | slider distanza/dimensioni, checkbox, viste camera, off-canvas |
| **Loop** | 1228–1369 | `frame()`: avanzamento tempo, posizioni Luna reali, rotazione Terra via GMST, **guardia ri-scansione eclissi**, banner/tint rossa, etichette, render |

## Verifica (metodo usato)
- Ground truth: JPL Horizons API (`COMMAND='301'` Luna / `'10'` Sole, `CENTER='500@399'`, colonne a-apparent).
- Attenzione al parsing del DEC negativo: il segno sta solo sul grado → `d - m/60 - s/3600` se d<0.
- Ancoraggi: 2027-Feb-06 15:59Z S-O-T = 0,2672°; max allungamento lunare 178,9446° a 2027-Feb-20 23:15 UT.
- I media in `assets/` sono catture reali del tab del browser (tempo congelato, camera manuale), non render pre-computati.

## Limiti noti
- Posizioni geocentriche: le solari sono classificate in modo topocentrico-esistenziale (l'evento "esiste da qualche parte sulla Terra?"), ma l'app non mostra la zona di visibilità al suolo.
- Nutazione lunare assente (residuo ~0,013°, vedi [TODO.md](TODO.md)).
- I conteggi dei satelliti nei pannelli info vanno ricontrollati (vedi [TODO.md](TODO.md)).

## Licenza

MIT — vedi [LICENSE](LICENSE). © 2026 Nicola Costanzo.