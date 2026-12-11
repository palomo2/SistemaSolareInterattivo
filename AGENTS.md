# AGENTS — note per sessioni successive

## Regole di comunicazione
- Rispondere **in italiano**, risposte spezzate in pezzi piccoli (niente dump lunghi).
- Chiamare l'utente "tu" è ok; tono tecnico ma diretto.

## Stato del progetto
- Struttura repo (dal 2026-12-11): `app/index.html` (unico file runtime), `assets/` (media del README), `README.md`, `TODO.md`, `AGENTS.md`, `LICENSE`, `.gitignore`.
- `app/index.html` (~1370 righe) è l'unica app: **non** creare dipendenze, build o altri file di runtime. three.js r128 via CDN già presente (riga 394). `assets/` serve solo al README (GIF/screenshot), l'app non lo legge.
- Verificata vs JPL Horizons DE441 (pianeti ~0,001 AU / ~1°; Luna ~0,013°; eclissi solare max aS = 0,2672° identico a HZ). Zero errori console.
- `TODO.md` = lavori aperti da sviluppare. **Leggerlo all'inizio della sessione** e segnare gli item completati dopo averli fatti davvero (verificati a runtime, non solo a occhio).
- `README.md` = descrizione funzionalità/fisica; aggiornarlo se si cambiano comportamenti visibili.

## Mappe rapide in `app/index.html` (righe approssimative)
- Costanti: `AU_KM`, `GM_SUN`, `J2000_MS` (=946728000000), `DEG` (~riga 402–404); dati `PLANETS[]` con `fact.moons` (riconteggio satelliti nel TODO) ~406–445.
- Luna Meeus cap. 47: `moonState(tDays)` 696–744 → `{lam, bet, distKm, lamSun}` (gradi).
- Eclissi: costanti R_SUN_KM/R_MOON_KM/R_EARTH_KM riga 746; `earthSunKm` 747–753; `eclipseAt(tDays)` 754–797. **`aS` in radianti**. Semantica: lunare `side<0`, off=dEM·sin(aL) vs rU−R_M / rU+R_M / rP+R_M → totale/parziale/penombrale; solare `side>0` **topocentrico-esistenziale**: se off<R_E → totale/annulare dal confronto R_M/dP vs R_S/dPS nel punto di taglio (q=√(R_E²−off²)); altrimenti parziale solo se off < R_E + rPm (cono penombra: rPm=R_M+dEM·(R_S+R_M)/dES).
- UI tempo: `jumpTime` 1136 (chiama `refreshNextEclipse`), btnToday 1137, step-btns ~1138–1140, handler `dateInput` 1142–1145 (`Date.parse(value)` → fuso **locale**); il loop riallinea `dateInput.value` (~1355–1357) salvo `activeElement===dateInput`.
- Eclissi UI: `nextEclipse`/`findNextEclipse`/`refreshNextEclipse` ~1147–1187 (scansione passo 1 h, max 400 gg; raffinamento ±2 h a **5 min = 1/288** di giorno — non riaprire il bug "1/12"); formato data con `toLocaleString` timeZone:"UTC".
- `btnEclGo` ~1179–1184: salta a `tMax − 45/1440` giorni.
- Loop `frame()` da ~1252: rotazione Terra via **GMST** (solo `p.id==="terra"`; gli altri pianeti usano `rotD`), guardia ri-scansione `if(nextEclipse && simDays>nextEclipse.tMax+1) refreshNextEclipse();` (riga ~1293) + blocco banner/tint rossa (~righe 1302–1320). Tint: `cU=(rU+R_MOON−off)/(2·R_MOON)`, `f=clamp((cU−0.5)/0.5)` → f=0 per penombrale (Luna bianca, corretto).
- Elementi DOM chiave: `dateMain`, `speedDisplay`, `infoPanel`, `btnResetCam`, `btnToday`, `dateInput`, `eclipseBanner`, `eclNext`, `btnEclGo`, `hint`, `tbToggle`.
- Globali di pagina: `simDays`, `playing`, `speed`, `distK`, `sizeK`, `cam{theta,phi,radius,target}`, `followId`, `planetObjs`, `moonObj` (`.mesh`/`.hit`/`.labelEl`), `sun`, `bannerCache`, `nextEclipse`.
- UI mobile: timebar **retrattile** — `#tbToggle` (grip) + classe `.collapsed` su `#timebar` (nascoste step/velocità/preset; resta play+data), `setTbCollapsed()` ~1067, scelta persistita in localStorage `tbCollapsed`, default collassata su mobile. Sheet info: `bottom:var(--tb-h)`; `--tb-h` = altezza reale di `#timebar` (ResizeObserver ~1052). `applyCamera` sottrae anche `tbFrac` dalla zona libera.

## Test a runtime (browser)
- I tool browser si chiamano **solo dentro `execute`**; `browser.evaluate` prende `tabID` + `expression`, restituisce `{tab, value}` → unwrap `.value`; avvolgere in IIFE (scope globale condiviso).
- Le variabili del `<script>` classico NON sono su `window`: usare riferimenti diretti (`simDays`, `J2000_MS`), non `window.*`.
- Se la tab è nascosta/secondaria **rAF è in pausa**: per i test, dopo aver setato `simDays`, chiamare `frame()` manualmente (è globale) invece di aspettare il timeout.
- Il tab ID può scadere al reload → rinfrescare con `tabs.list()`. Per portare in primo piano il tab dell'utente: `tabs.focus({tabID})` (non esiste `tabs.activate`).
- **Template mobile nei test**: l'app ha un template mobile (media query CSS `max-width:760px` nello stesso `index.html`: timebar compatta, bottom-sheet, off-canvas) e va **sempre incluso nei test**. Per vederlo nel browser di OpenCode la finestra va **restrinta a mano dall'utente** (~454×962): le media query rispondono solo al viewport reale, non all'emulazione. Dopo il resize verificare a runtime `matchMedia("(max-width:760px)").matches === true` prima di procedere; se è `false`, chiedere all'utente di restringere la finestra.
- Console: `tools.browser.console({tabID, level:"error"})` — deve restare a 0 errori.
- **Media per il README**: catture dal tab condiviso (tempo congelato con `playing=false` + `frame()`, camera manuale dell'utente) → frame flipbook → `C:\GlobalTools\ffmpeg.exe` con palette (palettegen/paletteuse) in `assets/anteprima.gif`. Attenzione: in PowerShell con `$ErrorActionPreference="Stop"` ffmpeg fallisce sul banner di stderr → usare `"Continue"` e controllare `$LASTEXITCODE`.

## Verifica fisica (se si toccano Luna/eclissi)
- Ground truth: JPL Horizons API v1.2:
  `https://ssd.jpl.nasa.gov/api/horizons.api?format=json&COMMAND='301'|'10'&CENTER='500@399'&START_TIME='YYYY-MM-DD HH:MM'&STOP_TIME='...'&STEP_SIZE='1m'|'15m'|'30m'`
  (virgolette `%27`, spazi `+`, `:`→`%3A`; START < STOP strettamente; Luna=301, Sole=10).
- Colonne v1.2 per CENTER='500@399': `[0]` data, `[1]` ora, `[2..4]` RA ICRF, `[5..7]` Dec ICRF, `[8..10]` RA a-apparent, `[11..13]` Dec a-apparent. **Parsing DEC: il segno sta solo sul grado** → `d - m/60 - s/3600` se d<0 (è stato già un bug).
- Sep ICRF luna×sole = ground truth senza conversioni; Meeus cap. 47 dà eclittica media of-date → residuo atteso ~0,01°.
- Ancoraggi: 2027-Feb-06 15:59Z S-O-T = **0,2672°**; max allungamento lunare **178,9446°** a 2027-Feb-20 23:15 UT (eclissi penombrale, off≈6696 km < rP+rM≈9817).
- Tolleranze: la classificazione annulare/totale richiede ~0,02° di precisione.
- in-the-sky.org è bloccato da anti-bot (Anubis): **non usarlo**, solo Horizons.

## Ambiente (Windows)
- PowerShell: `head` non esiste; **niente pipe bash-style e niente heredoc** (`<<'EOF'` fallisce) — per script Python multi-riga scrivere sempre un file `.py` e poi `python file.py`.
- Scratch: preferire una directory temporanea dell'utente (es. `%TEMP%` su Windows, `/tmp` su Linux/macOS).
- Script di lavoro (prefisso `_`) da **cancellare a fine lavoro** (è già successo: la cartella deve restare pulita, solo i file di progetto: `app/`, `assets/`, md, LICENSE, .gitignore).

## Quando si implementano i TODO
1. Riconteggio satelliti: aggiornare solo `fact.moons` in `PLANETS[]`; se il numero cambia molto anche le frasi `desc` che lo citano; verificare con websearch/JPL e citare la data della fonte.
2. Nutazione/termini Meeus: modificare **solo** `moonState` (e al massimo le soglie in `eclipseAt`); dopo ogni modifica ri-verificare i due ancoratori di sopra a runtime e che il banner/tint restino coerenti; aggiornare `README.md` e spuntare `TODO.md`.