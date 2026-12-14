# Turbo Trail 🛻🦄

Webbaserat endless runner-spel i en enda HTML-fil (ingen build, inga beroenden). Två teman: **MonsterTruck** och **Unicorn**. Byggt för mobil (swipe) men funkar med tangentbord på desktop.

## Spel
- 3 filer. Svep **← / →** byter fil, svep **↑** hoppar (desktop: pilar/WASD + mellanslag, klick = hopp)
- Samla mynt/stjärnor (+25 poäng) och överlev — poäng tjänas på tid, ochJu högre fart dess fler poäng per sekund
- Farten ökar med tiden: lugn start, vid **30 minuter** ≈ ×28 farten (~870 km/h) — nästintill omöjligt att överleva
- Rekord per tema sparas lokalt (localStorage)

## Teman
| Tema | Värld | Hinder | Samlingsbar |
|---|---|---|---|
| 🛻 MonsterTruck | Skymningscanjon, grusväg | tunnor, klippblock, barricader,Clippet | Guldmynt |
| 🦄 Unicorn | Fantasy äng, regnbågs väg | kristaller, törne, stenväggar | Stjärnor |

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
- Speed-curve: `v(t) = v0 · (1 + (t/600)³)`, v0 = 260 enheter/s