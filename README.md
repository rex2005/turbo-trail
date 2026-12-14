# Turbo Trail 🛻🦄🦖

Webbaserat endless runner-spel i en enda HTML-fil (ingen build, inga beroenden). TRE teman: **MonsterTruck**, **Unicorn** och **Dinosaurie**. Byggt för mobil (swipe) men funkar med tangentbord på desktop.

## Spel
- 3 filer. Svep **← / →** byter fil, svep **↑** hoppar (desktop: pilar/WASD + mellanslag, klick = hopp)
- Samla mynt/stjärnor/ben (+25 poäng) och överlev — poäng tjänas på tid, ochJu högre fart dess fler poäng per sekund
- Farten ökar med tiden: lugn start, vid **10 minuter** är ×28 (~870 km/h) nådd —
  toppfarten är kapad där, därefter gäller bara att överleva
- Power-ups: 🧲 magnet (suger mynt, 6 s), 🛡️ sköld (absorberar 1 krock), 2× dubbel poäng (8 s)
- Nära-miss-bonus +60 vid filbytte/hopp tätt förbi ett hinder; ramper ger höga hopp + trickhopp
- Rekord per tema sparas lokalt (localStorage)

## Teman
| Tema | Värld | Hinder | Samlingsbar |
|---|---|---|---|
| 🚚 **Leo** — MonsterTruck | Skymningscanjon, grusväg | tunnor, klippblock, barricader, clippet | Guldmynt |
| 🦄 **Elinora** — Unicorn | Fantasy äng, regnbågs väg | kristaller, törne, stenväggar | Stjärnor |
| 🦖 **Max** — Dinosaurie | Jungel vid gyllen timme | loggar, ormbäddar, stenar, storträd | Ben |

## Köra
Öppna `index.html` direkt i en webbläsare, eller:
```bash
python3 -m http.server 8095 --directory .
```

## Deploy
Statisk fil → GitHub Pages (repo-root = siten). Deploy-taggar i git-historiken.

## Teknik
- Canvas 2D, DPR-medveten, wall-clock-timing (`performance.now()`), pause vid blur/hidden
- Pseudo-3D-projektion (horisont + perspective-skalning), parallax, partiklar, synth-webbljuds-ljudeffekter (inga externa assets)
- Debug-hooks på `window.__app` för E2E-test (state/actions/probes)
- Speed-curve: `v(t) = v0 · min(1 + (t/200)³, 28)`, v0 = 260 enheter/s — ×28 vid 10 min, kapad