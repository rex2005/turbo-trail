# Turbo Trail 🛻🦄

Webbaserat endless runner-spel i en enda HTML-fil (ingen build, inga beroenden). Två teman: **MonsterTruck** och **Unicorn**. Byggt för mobil (swipe) men funkar med tangentbord på desktop.

## Spel
- 3 filer. Svep **← / →** byter fil, svep **↑** hoppar (desktop: pilar/WASD + mellanslag, klick = hopp)
- Samla mynt/stjärnor (+25 poäng) och överlev — poäng tjänas på tid, ochJu högre fart dess fler poäng per sekund
- Farten ökar med tiden: lugn start, vid **10 minuter** är ×28 (~870 km/h) nådd —
  toppfarten är kapad där, därefter gäller bara att överleva
- Rekord per tema sparas lokalt (localStorage)

## Teman
| Tema | Värld | Hinder | Samlingsbar |
|---|---|---|---|
| 🚚 **Leo** — MonsterTruck | Skymningscanjon, grusväg | tunnor, klippblock, barricader, clippet | Guldmynt |
| 🦄 **Elinora** — Unicorn | Fantasy äng, regnbågs väg | kristaller, törne, stenväggar | Stjärnor |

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