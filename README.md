# Turbo Trail 🛻🦄🦖

Webbaserat endless runner-spel i en enda HTML-fil (ingen build, inga beroenden).
Live: https://rex2005.github.io/turbo-trail/

TRE teman: **Leo** (MonsterTruck), **Elinora** (Unicorn) och **Max** (T-Rex).
Byggt för mobil (swipe/gester) men funkar med tangentbord på desktop.

## Spel
- 3 filer. Svep **← / →** byter fil, svep **↑** eller **tryck/tappa** hoppar.
- Desktop: pilar/WASD + mellanslag hoppar, **Enter** = starta/spela igen, **Esc** = meny, **M** = ljud av/på.
- Meny: svep **← / →** byter tema, svep **↑** startar.
- Samlingsbar +25 poäng (dubbelt med 2×): guldmynt (Leo), stjärnor (Elinora), bärnstensdroppar (Max — HUD-ikonen är ben).
- Poäng tjänas på tid: `6 + 40·(mult−1)` poäng/sekund — ju högre fart, desto fler poäng.
- Farten ökar med tiden: `v(t) = 260 · min(1 + (t/200 s)³, 28)` enheter/s — lugn start, **×28 vid 10 minuter** (~870 km/h), därefter kapad; milstolpe-toast vart 5:e minut.
- Power-ups: 🧲 magnet (suger mynt framför, ~420 enheter, 6 s), 🛡️ sköld (absorberar 1 krock), 2× dubbel poäng (8 s).
- Nära-miss-bonus: +60 vid hop över hoppsbart hinder i egen fil, eller tätt förbi i grannfil; höga hinder ger +40 (dubbelt med 2×).
- Ramper: högre och längre hopp än vanligt + **2 trick** per rampe — svep ←/→ i luften = spin, **+150** per trick (dubbelt med 2×).
- Rekord per tema sparas lokalt (localStorage).
- **Uppdrag:** pool av 10 roterande uppgifter (samla mynt, nära-miss, körd distans, överlevnadstid, nådd fart, trick) — ett aktivt i taget med progress-chip nere till vänster; när ett slutförs laddas nästa direkt inne i åkningen (kedjor möjliga). Klart: bonuspoäng (+500–1800), toast + 🏅-badge. Badges och aktuellt uppdrag sparas i localStorage; menyn visar antal klara uppdrag och nästa uppgift.

## Teman
| Tema | Värld | Hinder (höga = ej hoppsbara) | Samlingsbar |
|---|---|---|---|
| 🚚 **Leo** — MonsterTruck | Skymningscanjon, grusväg | tunnor, klippblock, barricader; hög: klippspets | Guldmynt |
| 🦄 **Elinora** — Unicorn | Fantasy äng, regnbågs väg | kristaller, törne; hög: stenvägg | Stjärnor |
| 🦖 **Max** — T-Rex | Jungel vid gyllen timme | loggar, ormbäddar, stenar; hög: jätträd | Bärnstensdroppar |

## Köra
Öppna `index.html` direkt i en webbläsare, eller:
```bash
python3 -m http.server 8095 --directory .
```

## Deploy
Statisk fil → GitHub Pages (repo-root = siten). Deploy-taggar i git-historiken (`deploy-*`).

## Teknik
- Canvas 2D, DPR-medveten (max 2×), wall-clock-timing via rAF/`performance.now()`, dt kapad till 50 ms, paus vid blur/hidden.
- Pseudo-3D-projektion (horisont + perspektivskalning `s(d) = NEAR/(NEAR+d)`), parallax-åsar, partiklar (max 260), screen shake, fartstreck.
- Ljud: helt syntetiserat WebAudio — SFX + procedurmusik per tema: menylåt (Am–F–C–G), truck-groove-rock (Em–C–G–D, BPM 138→176 med farten), unicorn-dröm (harpspillorpeggio + klockor), dino-tribal (trummor + pentatonisk flöjt, BPM 116→146). Inga externa assets.
- Debug-hooks på `window.__app` för E2E-test (state/actions/probes).