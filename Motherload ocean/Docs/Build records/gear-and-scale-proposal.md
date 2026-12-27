# Proposal: diver gear, the submarine's price, and real-scale numbers

Status: PROPOSED, waiting for Austin. December 25, 2026.
The numbers are in `Data/Proposed`, separate from the design doc's data. Nothing in the design docs was changed.

## 1. Diver gear

| Breathing gear | Price | Deepest safe depth | Air |
|---|---|---|---|
| Old pony tank | Start | 18 m | about 7 min at 12 m |
| Aluminium 40 tank | $220 | 30 m | about 22 min at 12 m |
| Aluminium 80 tank | $300 | 40 m | about 19 min at 40 m |
| Twin 80s with trimix | $2,800 | 70 m | about 24 min at 70 m |
| Closed-circuit rebreather | $9,500 | 100 m | 3 hours at any depth |
| Hard diving suit | $600,000 | 305 m | 50 hours |
| Deep armour suit (sci-fi) | $25 million | 1,000 m | 50 hours |

Tank air runs out faster the deeper you go, as in real life. Air times keep 15% in reserve.

| Swimming | Price | Forward | Straight down |
|---|---|---|---|
| Old fins | Start | 0.5 m/s | 0.5 m/s |
| Long-blade fins | $150 | 0.6 m/s | 0.6 m/s |
| Hand scooter | $1,500 | 1.0 m/s | 0.7 m/s |
| Jet pack booster | $6,000 | 1.5 m/s | 0.75 m/s |

Carrying: mesh bag 20 kg (start), small float bag 50 kg ($120), large float bag 100 kg ($350), double float bags 200 kg ($900).

Going past the depth limit: use the hull rule from the design doc (damage past the limit, failure at 125%), then a rescue.
The "bends" are left out to keep it fun.

## 2. The submarine

**$4,500 used, sold in Guam.** It comes with the design doc's starting parts, so it dives to 120 m.
A real one-person submarine costs over $500,000, so this price is for play. The next hull ($750) reaches 300 m, about the same depth as the $600,000 hard suit, which makes the submarine the clear better buy.

## 3. Real scale

| Tier | Safe depth | Speed | Air (in-game) | Down and up | Left to work | Real time travelling, fast-forwarded |
|---|---|---|---|---|---|---|
| 0 | 120 m | 1.0 m/s | 15 min | 5 min | 10 min | 1 min |
| 1 | 300 m | 1.25 m/s | 25 min | 10 min | 15 min | 2 min |
| 2 | 610 m | 1.5 m/s | 40 min | 17 min | 23 min | 3 min |
| 3 | 1,700 m | 1.75 m/s | 70 min | 41 min | 29 min | 7 min |
| 4 | 4,500 m | 2.1 m/s | 125 min | 91 min | 34 min | 11 min |
| 5 | 6,500 m | 2.5 m/s | 165 min | 110 min | 55 min | 13 min |
| 6 | 10,935 m | 3.0 m/s | 225 min | 154 min | 71 min | 17 min |

- Fast-forward: divers 2x at most. Submarine 5x, and 10x below 1,000 m when nothing dangerous is near. Boats up to 10x, not in storms.
- Submarine air costs $0.02 a second instead of $0.20, because air times are much longer. Diver refills are a flat $10.
- A spare air cylinder adds 10 minutes instead of 30 seconds.
- Methane hydrate loses 5% every 30 seconds instead of every second. At real depth it would otherwise be worthless before you surfaced.
- Lights: 1 tile becomes 3 m. Sonar: 1 tile becomes 10 m.
- Map distances and sailing times stay as the design doc has them.

## 4. Checks

`python -I Tools/Balance/balance.py` runs both checks and the pacing estimate.
- **Nobody swims to the bottom quickly:** the fastest combination, the jet pack at 2x, takes 2.02 hours one way. The check was also tried with 5x and 10x allowed, and it failed as it should.
- **Every submarine tier can reach its depth and return** with at least 10 minutes to work, if all parts are the same tier.

## 5. Pacing, a rough estimate

| | Design doc | Real scale |
|---|---|---|
| Submarine | Owned at the start | about 2 h 50 min |
| Speed boat | 58 min | about 3 h 30 min |
| Salvage trawler | 2 h 33 min | about 7 h 15 min |
| Everything bought | 4.5 to 5.2 h | about 13 h |

This assumes 15 seconds to find each piece of ore, the best site and market every time, and no jobs, relics or accidents. It averages earnings instead of playing out every trip. Real play will differ, so check it in the first build.

## 6. Questions for Austin

1. Is $4,500 right for the submarine, about 3 hours in? At $3,000 it comes at about 2 h 35 min, and at $6,000 at about 3 h 15 min.
2. Is a main game of about 13 hours fine? Recommended: yes, because real depth is the point. The other way is to raise ore prices.
3. Are the diver gear prices and depths fine?

Until he answers, the build uses these numbers.

## Where the real numbers come from

- Depths: [PADI on open water limits](https://blog.padi.com/how-deep-can-open-water-vs-advanced-divers-go/), [40 m recreational limit](https://www.scubadiving.com/why-is-130-feet-depth-limit-for-recreational-scuba-diving), [technical diving to 100 m](https://www.scuba.com/blog/scuba-guides/how-deep-can-you-scuba-dive/)
- Rebreather: [price](https://www.revo-rebreathers.com/products/revo-iii-closed-circuit-rebreather/micro-ft), [100 m rating](https://divegearexpress.com/library/articles/revo-faq)
- Hard suit: [$600,000](https://www.livescience.com/43163-diving-exosuit.html), [1,000 ft rating](https://www.machinedesign.com/news/article/21817935/the-exosuit-diving-suit-stays-flexible-underwater)
- Tanks: [aluminium 80 price](https://www.scuba.com/p-aquta8/catalina-80-cubic-foot-aluminum-tank-with-pro-valve)
- Swimming speed: [fin tests, 0.65 to 0.9 m/s flat out](https://divernet.com/scuba-gear/fins/28-fins-on-test/)
- One-person submarine: [about $543,000](https://megayachtnews.com/2022/09/u-boat-worx-nemo-should-be-in-1000-hands-by-2030/)
- Estimates with no source found: the aluminium 40, trimix twins, fins, scooter and float bag prices, the 70 m trimix depth, scooter speed, submarine speeds, and the sci-fi items.
