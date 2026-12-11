# TODO — Sistema Solare

Lavori aperti da sviluppare in seguito. Aggiornato il 2026-12-11 (stato: app verificata vs JPL Horizons DE441, zero errori console; repo riorganizzato in `app/` + `assets/`).

## Da fare

### Riconteggio satelliti (richiesto dall'utente)
Verificare i conteggi nel campo `moons` di `PLANETS[]` (`app/index.html`, righe ~376–408) contro i dati JPL correnti. Valori in app (fonte: JPL, ott 2026):

| Corpo | moons in app | Stato |
|---|---|---|
| Giove | 115 | da verificare |
| Saturno | 293 | da verificare |
| Urano | 29 | da verificare |
| Nettuno | 16 | da verificare |
| Marte | 2 (Phobos, Deimos) | da verificare |
| Terra | 1 (Luna) | da verificare |

Fonte di riferimento: [JPL — Satellites of the Planets](https://nssdc.gsfc.nasa.gov/planetary/factsheet/satellites.html). Aggiornare `fact.moons` nei casi in cui il conteggio è cambiato.

## Fisica — miglioramenti opzionali di precisione
Precisione attuale (verificata vs Horizons DE441):
- Pianeti: interno ~0,001 AU / esterno ~1° → più che adeguato per uso didattico.
- Luna: residuo Δλ ≈ 0,013°, Δβ ≤ 0,004° (termini periodici troncanti + nutazione assente).

Per portare la geometria lunare a ~0,001° (utile solo se si vuole classificare annulare/totale con margine ~0,02°):
- [ ] Aggiungere la **nutazione** (Meeus cap. 22; termine dominante Δψ ≈ −17,2″) alla longitudine/latitudine lunare in `moonState`.
- [ ] Completare i termini periodici del cap. 47 di Meeus (oggi troncanti).

## Idee (non richieste — solo se servono)
- Satelliti minori orbitanti (es. Phobos/Deimos attorno a Marte).
- Mappa/zona di visibilità delle eclissi solari dalla superficie terrestre (l'app è geocentrica: mostra l'eclissi "vista da Terra", non la zona di totalità).
- Etichette con distanza in tempo reale accanto ai corpi.