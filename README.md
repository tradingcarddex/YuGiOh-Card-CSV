# Yu-Gi-Oh! Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Yu-Gi-Oh! TCG set (**1,009 sets**, **19,046 cards**).

**Browse the full [Yu-Gi-Oh! Card Database](https://yugioh.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Yu-Gi-Oh! TCG set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://yugioh.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/YuGiOh-Card-CSV/main/2002/YuGiOh-Legend-of-Blue-Eyes-White-Dragon.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/YuGiOh-Card-CSV/main/2002/YuGiOh-Legend-of-Blue-Eyes-White-Dragon.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/YuGiOh-Card-CSV/main/2002/YuGiOh-Legend-of-Blue-Eyes-White-Dragon.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/YuGiOh-Card-CSV/main/2002/YuGiOh-Legend-of-Blue-Eyes-White-Dragon.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Yu-Gi-Oh! Card Database](https://yugioh.tradingcarddex.com/database) covers every Yu-Gi-Oh! TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Yu-Gi-Oh! Card Database](https://yugioh.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Yu-Gi-Oh! Card CSV Index

## Overview

| Group | Sets | Cards |
|---|---:|---:|
| Other | 36 | 2,054 |
| 2002 | 10 | 258 |
| 2003 | 5 | 121 |
| 2004 | 23 | 517 |
| 2005 | 36 | 835 |
| 2006 | 59 | 637 |
| 2007 | 59 | 556 |
| 2008 | 52 | 433 |
| 2009 | 44 | 442 |
| 2010 | 51 | 729 |
| 2011 | 55 | 742 |
| 2012 | 50 | 901 |
| 2013 | 39 | 765 |
| 2014 | 42 | 917 |
| 2015 | 39 | 680 |
| 2016 | 41 | 653 |
| 2017 | 44 | 749 |
| 2018 | 55 | 692 |
| 2019 | 60 | 871 |
| 2020 | 58 | 850 |
| 2021 | 41 | 807 |
| 2022 | 29 | 781 |
| 2023 | 31 | 728 |
| 2024 | 23 | 890 |
| 2025 | 22 | 1,076 |
| 2026 | 3 | 334 |
| 2027 | 2 | 28 |

**Total: 1,009 sets (19,046 cards) across 27 groups**

---

## Sets

### Other (36 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Adidas collaboration card](https://yugioh.tradingcarddex.com/sets/adidas-collaboration-card-card-list) | 1 | [`Other/YuGiOh-Adidas-collaboration-card.csv`](Other/YuGiOh-Adidas-collaboration-card.csv) |
| [Battles of Legend: Glorious Gallery](https://yugioh.tradingcarddex.com/sets/battles-of-legend-glorious-gallery-card-list) | 176 | [`Other/YuGiOh-Battles-of-Legend-Glorious-Gallery.csv`](Other/YuGiOh-Battles-of-Legend-Glorious-Gallery.csv) |
| [Beyond the Brave](https://yugioh.tradingcarddex.com/sets/beyond-the-brave-card-list) | 127 | [`Other/YuGiOh-Beyond-the-Brave.csv`](Other/YuGiOh-Beyond-the-Brave.csv) |
| [Blazing Dominion](https://yugioh.tradingcarddex.com/sets/blazing-dominion-card-list) | 125 | [`Other/YuGiOh-Blazing-Dominion.csv`](Other/YuGiOh-Blazing-Dominion.csv) |
| [Burst Protocol](https://yugioh.tradingcarddex.com/sets/burst-protocol-card-list) | 125 | [`Other/YuGiOh-Burst-Protocol.csv`](Other/YuGiOh-Burst-Protocol.csv) |
| [Chaos Origins](https://yugioh.tradingcarddex.com/sets/chaos-origins-card-list) | 129 | [`Other/YuGiOh-Chaos-Origins.csv`](Other/YuGiOh-Chaos-Origins.csv) |
| [Dark Crisis (25th Anniversary Edition)](https://yugioh.tradingcarddex.com/sets/dark-crisis-25th-anniversary-edition-card-list) | 1 | [`Other/YuGiOh-Dark-Crisis-25th-Anniversary-Edition.csv`](Other/YuGiOh-Dark-Crisis-25th-Anniversary-Edition.csv) |
| [EFootball collaboration cards](https://yugioh.tradingcarddex.com/sets/efootball-collaboration-cards-card-list) | 1 | [`Other/YuGiOh-EFootball-collaboration-cards.csv`](Other/YuGiOh-EFootball-collaboration-cards.csv) |
| [Kaiba's Collector Box](https://yugioh.tradingcarddex.com/sets/kaibas-collector-box-card-list) | 1 | [`Other/YuGiOh-Kaibas-Collector-Box.csv`](Other/YuGiOh-Kaibas-Collector-Box.csv) |
| [Legend of Blue Eyes White Dragon (25th Anniversary Edition)](https://yugioh.tradingcarddex.com/sets/legend-of-blue-eyes-white-dragon-25th-anniversary-edition-card-list) | 14 | [`Other/YuGiOh-Legend-of-Blue-Eyes-White-Dragon-25th-Anniversary-Edition.csv`](Other/YuGiOh-Legend-of-Blue-Eyes-White-Dragon-25th-Anniversary-Edition.csv) |
| [Legendary Arc-V Decks](https://yugioh.tradingcarddex.com/sets/legendary-arc-v-decks-card-list) | 153 | [`Other/YuGiOh-Legendary-Arc-V-Decks.csv`](Other/YuGiOh-Legendary-Arc-V-Decks.csv) |
| [Legendary Modern Decks 2026](https://yugioh.tradingcarddex.com/sets/legendary-modern-decks-2026-card-list) | 148 | [`Other/YuGiOh-Legendary-Modern-Decks-2026.csv`](Other/YuGiOh-Legendary-Modern-Decks-2026.csv) |
| [Limited Pack World Championship 2026](https://yugioh.tradingcarddex.com/sets/limited-pack-world-championship-2026-card-list) | 42 | [`Other/YuGiOh-Limited-Pack-World-Championship-2026.csv`](Other/YuGiOh-Limited-Pack-World-Championship-2026.csv) |
| [Magnificent Maestros](https://yugioh.tradingcarddex.com/sets/magnificent-maestros-card-list) | 249 | [`Other/YuGiOh-Magnificent-Maestros.csv`](Other/YuGiOh-Magnificent-Maestros.csv) |
| [Magnificent Monsters](https://yugioh.tradingcarddex.com/sets/magnificent-monsters-card-list) | 228 | [`Other/YuGiOh-Magnificent-Monsters.csv`](Other/YuGiOh-Magnificent-Monsters.csv) |
| [Maze of Muertos](https://yugioh.tradingcarddex.com/sets/maze-of-muertos-card-list) | 142 | [`Other/YuGiOh-Maze-of-Muertos.csv`](Other/YuGiOh-Maze-of-Muertos.csv) |
| [Metal Raiders (25th Anniversary Edition)](https://yugioh.tradingcarddex.com/sets/metal-raiders-25th-anniversary-edition-card-list) | 14 | [`Other/YuGiOh-Metal-Raiders-25th-Anniversary-Edition.csv`](Other/YuGiOh-Metal-Raiders-25th-Anniversary-Edition.csv) |
| [Nike collaboration cards](https://yugioh.tradingcarddex.com/sets/nike-collaboration-cards-card-list) | 1 | [`Other/YuGiOh-Nike-collaboration-cards.csv`](Other/YuGiOh-Nike-collaboration-cards.csv) |
| [OTS Tournament Pack 30](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-30-card-list) | 27 | [`Other/YuGiOh-OTS-Tournament-Pack-30.csv`](Other/YuGiOh-OTS-Tournament-Pack-30.csv) |
| [Pharaoh's Servant (25th Anniversary Edition)](https://yugioh.tradingcarddex.com/sets/pharaohs-servant-25th-anniversary-edition-card-list) | 1 | [`Other/YuGiOh-Pharaohs-Servant-25th-Anniversary-Edition.csv`](Other/YuGiOh-Pharaohs-Servant-25th-Anniversary-Edition.csv) |
| [Spell Ruler (25th Anniversary Edition)](https://yugioh.tradingcarddex.com/sets/spell-ruler-25th-anniversary-edition-card-list) | 14 | [`Other/YuGiOh-Spell-Ruler-25th-Anniversary-Edition.csv`](Other/YuGiOh-Spell-Ruler-25th-Anniversary-Edition.csv) |
| [THANK YOU PACK](https://yugioh.tradingcarddex.com/sets/thank-you-pack-card-list) | 60 | [`Other/YuGiOh-THANK-YOU-PACK.csv`](Other/YuGiOh-THANK-YOU-PACK.csv) |
| [THE CHRONICLES DECK: Spirit Charmers (All-Foil Edition)](https://yugioh.tradingcarddex.com/sets/the-chronicles-deck-spirit-charmers-all-foil-edition-card-list) | 58 | [`Other/YuGiOh-THE-CHRONICLES-DECK-Spirit-Charmers-All-Foil-Edition.csv`](Other/YuGiOh-THE-CHRONICLES-DECK-Spirit-Charmers-All-Foil-Edition.csv) |
| [THE CHRONICLES DECK: The Fallen & The Virtuous (All-Foil Edition)](https://yugioh.tradingcarddex.com/sets/the-chronicles-deck-the-fallen-and-the-virtuous-all-foil-edition-card-list) | 58 | [`Other/YuGiOh-THE-CHRONICLES-DECK-The-Fallen-and-The-Virtuous-All-Foil-Edition.csv`](Other/YuGiOh-THE-CHRONICLES-DECK-The-Fallen-and-The-Virtuous-All-Foil-Edition.csv) |
| [The Lost Art Promotion 2022 A](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2022-a-card-list) | 1 | [`Other/YuGiOh-The-Lost-Art-Promotion-2022-A.csv`](Other/YuGiOh-The-Lost-Art-Promotion-2022-A.csv) |
| [The Lost Art Promotion 2023 D](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2023-d-card-list) | 1 | [`Other/YuGiOh-The-Lost-Art-Promotion-2023-D.csv`](Other/YuGiOh-The-Lost-Art-Promotion-2023-D.csv) |
| [Ultimate Tournament Pack 1](https://yugioh.tradingcarddex.com/sets/ultimate-tournament-pack-1-card-list) | 49 | [`Other/YuGiOh-Ultimate-Tournament-Pack-1.csv`](Other/YuGiOh-Ultimate-Tournament-Pack-1.csv) |
| [Winner's Pack 2026-2027](https://yugioh.tradingcarddex.com/sets/winners-pack-2026-2027-card-list) | 40 | [`Other/YuGiOh-Winners-Pack-2026-2027.csv`](Other/YuGiOh-Winners-Pack-2026-2027.csv) |
| [Yu-Gi-Oh! at Home Sweepstakes](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-at-home-sweepstakes-card-list) | 1 | [`Other/YuGiOh-Yu-Gi-Oh-at-Home-Sweepstakes.csv`](Other/YuGiOh-Yu-Gi-Oh-at-Home-Sweepstakes.csv) |
| [Yu-Gi-Oh! Championship Series 2025 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2025-prize-cards-card-list) | 14 | [`Other/YuGiOh-Yu-Gi-Oh-Championship-Series-2025-prize-cards.csv`](Other/YuGiOh-Yu-Gi-Oh-Championship-Series-2025-prize-cards.csv) |
| [Yu-Gi-Oh! Power of Chaos: Yugi the Destiny Limited Collector's Edition](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-power-of-chaos-yugi-the-destiny-limited-collectors-edition-card-list) | 2 | [`Other/YuGiOh-Yu-Gi-Oh-Power-of-Chaos-Yugi-the-Destiny-Limited-Collectors-Edition.csv`](Other/YuGiOh-Yu-Gi-Oh-Power-of-Chaos-Yugi-the-Destiny-Limited-Collectors-Edition.csv) |
| [Yugi & Kaiba Collector Box](https://yugioh.tradingcarddex.com/sets/yugi-and-kaiba-collector-box-card-list) | 1 | [`Other/YuGiOh-Yugi-and-Kaiba-Collector-Box.csv`](Other/YuGiOh-Yugi-and-Kaiba-Collector-Box.csv) |
| [Yugi's Collector Box](https://yugioh.tradingcarddex.com/sets/yugis-collector-box-card-list) | 1 | [`Other/YuGiOh-Yugis-Collector-Box.csv`](Other/YuGiOh-Yugis-Collector-Box.csv) |
| [Yugi's Legendary Decks](https://yugioh.tradingcarddex.com/sets/yugis-legendary-decks-card-list) | 2 | [`Other/YuGiOh-Yugis-Legendary-Decks.csv`](Other/YuGiOh-Yugis-Legendary-Decks.csv) |
| [Zexal Collection Tin](https://yugioh.tradingcarddex.com/sets/zexal-collection-tin-card-list) | 10 | [`Other/YuGiOh-Zexal-Collection-Tin.csv`](Other/YuGiOh-Zexal-Collection-Tin.csv) |
| [Zombie World Structure Deck](https://yugioh.tradingcarddex.com/sets/zombie-world-structure-deck-card-list) | 37 | [`Other/YuGiOh-Zombie-World-Structure-Deck.csv`](Other/YuGiOh-Zombie-World-Structure-Deck.csv) |

### 2002 (10 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Legend of Blue Eyes White Dragon](https://yugioh.tradingcarddex.com/sets/legend-of-blue-eyes-white-dragon-card-list) | 81 | [`2002/YuGiOh-Legend-of-Blue-Eyes-White-Dragon.csv`](2002/YuGiOh-Legend-of-Blue-Eyes-White-Dragon.csv) |
| [Starter Deck: Kaiba](https://yugioh.tradingcarddex.com/sets/starter-deck-kaiba-card-list) | 12 | [`2002/YuGiOh-Starter-Deck-Kaiba.csv`](2002/YuGiOh-Starter-Deck-Kaiba.csv) |
| [Starter Deck: Yugi](https://yugioh.tradingcarddex.com/sets/starter-deck-yugi-card-list) | 5 | [`2002/YuGiOh-Starter-Deck-Yugi.csv`](2002/YuGiOh-Starter-Deck-Yugi.csv) |
| [Metal Raiders](https://yugioh.tradingcarddex.com/sets/metal-raiders-card-list) | 58 | [`2002/YuGiOh-Metal-Raiders.csv`](2002/YuGiOh-Metal-Raiders.csv) |
| [Tournament Pack: 1st Season](https://yugioh.tradingcarddex.com/sets/tournament-pack-1st-season-card-list) | 17 | [`2002/YuGiOh-Tournament-Pack-1st-Season.csv`](2002/YuGiOh-Tournament-Pack-1st-Season.csv) |
| [Magic Ruler](https://yugioh.tradingcarddex.com/sets/magic-ruler-card-list) | 35 | [`2002/YuGiOh-Magic-Ruler.csv`](2002/YuGiOh-Magic-Ruler.csv) |
| [Tournament Pack: 2nd Season](https://yugioh.tradingcarddex.com/sets/tournament-pack-2nd-season-card-list) | 12 | [`2002/YuGiOh-Tournament-Pack-2nd-Season.csv`](2002/YuGiOh-Tournament-Pack-2nd-Season.csv) |
| [Booster Pack Collectors Tins 2002](https://yugioh.tradingcarddex.com/sets/booster-pack-collectors-tins-2002-card-list) | 1 | [`2002/YuGiOh-Booster-Pack-Collectors-Tins-2002.csv`](2002/YuGiOh-Booster-Pack-Collectors-Tins-2002.csv) |
| [Pharaoh's Servant](https://yugioh.tradingcarddex.com/sets/pharaohs-servant-card-list) | 32 | [`2002/YuGiOh-Pharaohs-Servant.csv`](2002/YuGiOh-Pharaohs-Servant.csv) |
| [McDonald's Promotional Cards](https://yugioh.tradingcarddex.com/sets/mcdonalds-promotional-cards-card-list) | 5 | [`2002/YuGiOh-McDonalds-Promotional-Cards.csv`](2002/YuGiOh-McDonalds-Promotional-Cards.csv) |

### 2003 (5 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Labyrinth of Nightmare](https://yugioh.tradingcarddex.com/sets/labyrinth-of-nightmare-card-list) | 20 | [`2003/YuGiOh-Labyrinth-of-Nightmare.csv`](2003/YuGiOh-Labyrinth-of-Nightmare.csv) |
| [Starter Deck: Joey](https://yugioh.tradingcarddex.com/sets/starter-deck-joey-card-list) | 1 | [`2003/YuGiOh-Starter-Deck-Joey.csv`](2003/YuGiOh-Starter-Deck-Joey.csv) |
| [Legacy of Darkness](https://yugioh.tradingcarddex.com/sets/legacy-of-darkness-card-list) | 14 | [`2003/YuGiOh-Legacy-of-Darkness.csv`](2003/YuGiOh-Legacy-of-Darkness.csv) |
| [Pharaonic Guardian](https://yugioh.tradingcarddex.com/sets/pharaonic-guardian-card-list) | 7 | [`2003/YuGiOh-Pharaonic-Guardian.csv`](2003/YuGiOh-Pharaonic-Guardian.csv) |
| [Dark Crisis](https://yugioh.tradingcarddex.com/sets/dark-crisis-card-list) | 79 | [`2003/YuGiOh-Dark-Crisis.csv`](2003/YuGiOh-Dark-Crisis.csv) |

### 2004 (23 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Hobby League 1 participation cards B](https://yugioh.tradingcarddex.com/sets/hobby-league-1-participation-cards-b-card-list) | 2 | [`2004/YuGiOh-Hobby-League-1-participation-cards-B.csv`](2004/YuGiOh-Hobby-League-1-participation-cards-B.csv) |
| [Invasion of Chaos: Special Edition](https://yugioh.tradingcarddex.com/sets/invasion-of-chaos-special-edition-card-list) | 4 | [`2004/YuGiOh-Invasion-of-Chaos-Special-Edition.csv`](2004/YuGiOh-Invasion-of-Chaos-Special-Edition.csv) |
| [Yu-Gi-Oh! Power of Chaos: Kaiba the Revenge promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-power-of-chaos-kaiba-the-revenge-promotional-cards-card-list) | 1 | [`2004/YuGiOh-Yu-Gi-Oh-Power-of-Chaos-Kaiba-the-Revenge-promotional-cards.csv`](2004/YuGiOh-Yu-Gi-Oh-Power-of-Chaos-Kaiba-the-Revenge-promotional-cards.csv) |
| [Kids WB Duel of Destiny promotional card](https://yugioh.tradingcarddex.com/sets/kids-wb-duel-of-destiny-promotional-card-card-list) | 1 | [`2004/YuGiOh-Kids-WB-Duel-of-Destiny-promotional-card.csv`](2004/YuGiOh-Kids-WB-Duel-of-Destiny-promotional-card.csv) |
| [Ancient Sanctuary](https://yugioh.tradingcarddex.com/sets/ancient-sanctuary-card-list) | 109 | [`2004/YuGiOh-Ancient-Sanctuary.csv`](2004/YuGiOh-Ancient-Sanctuary.csv) |
| [Yu-Gi-Oh! Trading Card Game Tour 2004 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-trading-card-game-tour-2004-promotional-card-card-list) | 1 | [`2004/YuGiOh-Yu-Gi-Oh-Trading-Card-Game-Tour-2004-promotional-card.csv`](2004/YuGiOh-Yu-Gi-Oh-Trading-Card-Game-Tour-2004-promotional-card.csv) |
| [Yu-Gi-Oh! Power of Chaos: Joey the Passion promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-power-of-chaos-joey-the-passion-promotional-cards-card-list) | 3 | [`2004/YuGiOh-Yu-Gi-Oh-Power-of-Chaos-Joey-the-Passion-promotional-cards.csv`](2004/YuGiOh-Yu-Gi-Oh-Power-of-Chaos-Joey-the-Passion-promotional-cards.csv) |
| [Yu-Gi-Oh! Reshef of Destruction promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-reshef-of-destruction-promotional-cards-card-list) | 3 | [`2004/YuGiOh-Yu-Gi-Oh-Reshef-of-Destruction-promotional-cards.csv`](2004/YuGiOh-Yu-Gi-Oh-Reshef-of-Destruction-promotional-cards.csv) |
| [Exclusive Pack](https://yugioh.tradingcarddex.com/sets/exclusive-pack-card-list) | 5 | [`2004/YuGiOh-Exclusive-Pack.csv`](2004/YuGiOh-Exclusive-Pack.csv) |
| [Yu-Gi-Oh! World Championship 2004 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2004-prize-cards-card-list) | 2 | [`2004/YuGiOh-Yu-Gi-Oh-World-Championship-2004-prize-cards.csv`](2004/YuGiOh-Yu-Gi-Oh-World-Championship-2004-prize-cards.csv) |
| [Movie Pack](https://yugioh.tradingcarddex.com/sets/movie-pack-card-list) | 1 | [`2004/YuGiOh-Movie-Pack.csv`](2004/YuGiOh-Movie-Pack.csv) |
| [Collectible Tins 2004](https://yugioh.tradingcarddex.com/sets/collectible-tins-2004-card-list) | 4 | [`2004/YuGiOh-Collectible-Tins-2004.csv`](2004/YuGiOh-Collectible-Tins-2004.csv) |
| [Hobby League 1 participation cards A](https://yugioh.tradingcarddex.com/sets/hobby-league-1-participation-cards-a-card-list) | 2 | [`2004/YuGiOh-Hobby-League-1-participation-cards-A.csv`](2004/YuGiOh-Hobby-League-1-participation-cards-A.csv) |
| [Soul of the Duelist](https://yugioh.tradingcarddex.com/sets/soul-of-the-duelist-card-list) | 97 | [`2004/YuGiOh-Soul-of-the-Duelist.csv`](2004/YuGiOh-Soul-of-the-Duelist.csv) |
| [Dark Beginning 1](https://yugioh.tradingcarddex.com/sets/dark-beginning-1-card-list) | 176 | [`2004/YuGiOh-Dark-Beginning-1.csv`](2004/YuGiOh-Dark-Beginning-1.csv) |
| [Yu-Gi-Oh! Destiny Board Traveler promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-destiny-board-traveler-promotional-cards-card-list) | 2 | [`2004/YuGiOh-Yu-Gi-Oh-Destiny-Board-Traveler-promotional-cards.csv`](2004/YuGiOh-Yu-Gi-Oh-Destiny-Board-Traveler-promotional-cards.csv) |
| [Swedish Shonen Jump 2004, Issue 2 promotional card](https://yugioh.tradingcarddex.com/sets/swedish-shonen-jump-2004-issue-2-promotional-card-card-list) | 1 | [`2004/YuGiOh-Swedish-Shonen-Jump-2004-Issue-2-promotional-card.csv`](2004/YuGiOh-Swedish-Shonen-Jump-2004-Issue-2-promotional-card.csv) |
| [Tournament Pack 5](https://yugioh.tradingcarddex.com/sets/tournament-pack-5-card-list) | 1 | [`2004/YuGiOh-Tournament-Pack-5.csv`](2004/YuGiOh-Tournament-Pack-5.csv) |
| [Rise of Destiny](https://yugioh.tradingcarddex.com/sets/rise-of-destiny-card-list) | 92 | [`2004/YuGiOh-Rise-of-Destiny.csv`](2004/YuGiOh-Rise-of-Destiny.csv) |
| [Yu-Gi-Oh! Capsule Monster Coliseum promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-capsule-monster-coliseum-promotional-cards-card-list) | 2 | [`2004/YuGiOh-Yu-Gi-Oh-Capsule-Monster-Coliseum-promotional-cards.csv`](2004/YuGiOh-Yu-Gi-Oh-Capsule-Monster-Coliseum-promotional-cards.csv) |
| [Duelist League Series 6 participation card](https://yugioh.tradingcarddex.com/sets/duelist-league-series-6-participation-card-card-list) | 1 | [`2004/YuGiOh-Duelist-League-Series-6-participation-card.csv`](2004/YuGiOh-Duelist-League-Series-6-participation-card.csv) |
| [Master Collection Volume 1](https://yugioh.tradingcarddex.com/sets/master-collection-volume-1-card-list) | 6 | [`2004/YuGiOh-Master-Collection-Volume-1.csv`](2004/YuGiOh-Master-Collection-Volume-1.csv) |
| [Shonen Jump Championship 2004 Prize Card](https://yugioh.tradingcarddex.com/sets/shonen-jump-championship-2004-prize-card-card-list) | 1 | [`2004/YuGiOh-Shonen-Jump-Championship-2004-Prize-Card.csv`](2004/YuGiOh-Shonen-Jump-Championship-2004-Prize-Card.csv) |

### 2005 (36 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Hobby League 1 participation cards C](https://yugioh.tradingcarddex.com/sets/hobby-league-1-participation-cards-c-card-list) | 2 | [`2005/YuGiOh-Hobby-League-1-participation-cards-C.csv`](2005/YuGiOh-Hobby-League-1-participation-cards-C.csv) |
| [Shonen Jump Vol. 3, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-3-issue-1-promotional-card-card-list) | 1 | [`2005/YuGiOh-Shonen-Jump-Vol-3-Issue-1-promotional-card.csv`](2005/YuGiOh-Shonen-Jump-Vol-3-Issue-1-promotional-card.csv) |
| [Structure Deck: Deluxe Edition](https://yugioh.tradingcarddex.com/sets/structure-deck-deluxe-edition-card-list) | 2 | [`2005/YuGiOh-Structure-Deck-Deluxe-Edition.csv`](2005/YuGiOh-Structure-Deck-Deluxe-Edition.csv) |
| [Structure Deck: Dragon's Roar](https://yugioh.tradingcarddex.com/sets/structure-deck-dragons-roar-card-list) | 28 | [`2005/YuGiOh-Structure-Deck-Dragons-Roar.csv`](2005/YuGiOh-Structure-Deck-Dragons-Roar.csv) |
| [Structure Deck: Zombie Madness](https://yugioh.tradingcarddex.com/sets/structure-deck-zombie-madness-card-list) | 28 | [`2005/YuGiOh-Structure-Deck-Zombie-Madness.csv`](2005/YuGiOh-Structure-Deck-Zombie-Madness.csv) |
| [Rise of Destiny: Special Edition](https://yugioh.tradingcarddex.com/sets/rise-of-destiny-special-edition-card-list) | 4 | [`2005/YuGiOh-Rise-of-Destiny-Special-Edition.csv`](2005/YuGiOh-Rise-of-Destiny-Special-Edition.csv) |
| [Yu-Gi-Oh! 7 Trials to Glory: World Championship Tournament 2005 promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-7-trials-to-glory-world-championship-tournament-2005-promotional-cards-card-list) | 3 | [`2005/YuGiOh-Yu-Gi-Oh-7-Trials-to-Glory-World-Championship-Tournament-2005-promotional-cards.csv`](2005/YuGiOh-Yu-Gi-Oh-7-Trials-to-Glory-World-Championship-Tournament-2005-promotional-cards.csv) |
| [Flaming Eternity Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/flaming-eternity-sneak-peek-participation-card-card-list) | 1 | [`2005/YuGiOh-Flaming-Eternity-Sneak-Peek-Participation-Card.csv`](2005/YuGiOh-Flaming-Eternity-Sneak-Peek-Participation-Card.csv) |
| [Flaming Eternity](https://yugioh.tradingcarddex.com/sets/flaming-eternity-card-list) | 85 | [`2005/YuGiOh-Flaming-Eternity.csv`](2005/YuGiOh-Flaming-Eternity.csv) |
| [Dark Revelation Volume 1](https://yugioh.tradingcarddex.com/sets/dark-revelation-volume-1-card-list) | 129 | [`2005/YuGiOh-Dark-Revelation-Volume-1.csv`](2005/YuGiOh-Dark-Revelation-Volume-1.csv) |
| [Duelist League Series 7 participation card](https://yugioh.tradingcarddex.com/sets/duelist-league-series-7-participation-card-card-list) | 1 | [`2005/YuGiOh-Duelist-League-Series-7-participation-card.csv`](2005/YuGiOh-Duelist-League-Series-7-participation-card.csv) |
| [Structure Deck: Blaze of Destruction](https://yugioh.tradingcarddex.com/sets/structure-deck-blaze-of-destruction-card-list) | 1 | [`2005/YuGiOh-Structure-Deck-Blaze-of-Destruction.csv`](2005/YuGiOh-Structure-Deck-Blaze-of-Destruction.csv) |
| [Structure Deck: Fury from the Deep](https://yugioh.tradingcarddex.com/sets/structure-deck-fury-from-the-deep-card-list) | 1 | [`2005/YuGiOh-Structure-Deck-Fury-from-the-Deep.csv`](2005/YuGiOh-Structure-Deck-Fury-from-the-Deep.csv) |
| [The Lost Millennium Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/the-lost-millennium-sneak-peek-participation-card-card-list) | 1 | [`2005/YuGiOh-The-Lost-Millennium-Sneak-Peek-Participation-Card.csv`](2005/YuGiOh-The-Lost-Millennium-Sneak-Peek-Participation-Card.csv) |
| [The Lost Millennium](https://yugioh.tradingcarddex.com/sets/the-lost-millennium-card-list) | 85 | [`2005/YuGiOh-The-Lost-Millennium.csv`](2005/YuGiOh-The-Lost-Millennium.csv) |
| [Tournament Pack 6](https://yugioh.tradingcarddex.com/sets/tournament-pack-6-card-list) | 4 | [`2005/YuGiOh-Tournament-Pack-6.csv`](2005/YuGiOh-Tournament-Pack-6.csv) |
| [The Lost Millennium: Special Edition](https://yugioh.tradingcarddex.com/sets/the-lost-millennium-special-edition-card-list) | 4 | [`2005/YuGiOh-The-Lost-Millennium-Special-Edition.csv`](2005/YuGiOh-The-Lost-Millennium-Special-Edition.csv) |
| [Duelist League Series 8 participation card](https://yugioh.tradingcarddex.com/sets/duelist-league-series-8-participation-card-card-list) | 1 | [`2005/YuGiOh-Duelist-League-Series-8-participation-card.csv`](2005/YuGiOh-Duelist-League-Series-8-participation-card.csv) |
| [Dark Beginning 2](https://yugioh.tradingcarddex.com/sets/dark-beginning-2-card-list) | 173 | [`2005/YuGiOh-Dark-Beginning-2.csv`](2005/YuGiOh-Dark-Beginning-2.csv) |
| [Make-A-Wish Foundation promotional card](https://yugioh.tradingcarddex.com/sets/make-a-wish-foundation-promotional-card-card-list) | 1 | [`2005/YuGiOh-Make-A-Wish-Foundation-promotional-card.csv`](2005/YuGiOh-Make-A-Wish-Foundation-promotional-card.csv) |
| [Cybernetic Revolution Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/cybernetic-revolution-sneak-peek-participation-card-card-list) | 1 | [`2005/YuGiOh-Cybernetic-Revolution-Sneak-Peek-Participation-Card.csv`](2005/YuGiOh-Cybernetic-Revolution-Sneak-Peek-Participation-Card.csv) |
| [Yu-Gi-Oh! World Championship 2005 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2005-prize-cards-card-list) | 2 | [`2005/YuGiOh-Yu-Gi-Oh-World-Championship-2005-prize-cards.csv`](2005/YuGiOh-Yu-Gi-Oh-World-Championship-2005-prize-cards.csv) |
| [Cybernetic Revolution](https://yugioh.tradingcarddex.com/sets/cybernetic-revolution-card-list) | 45 | [`2005/YuGiOh-Cybernetic-Revolution.csv`](2005/YuGiOh-Cybernetic-Revolution.csv) |
| [Shonen Jump Championship 2005 Prize Card](https://yugioh.tradingcarddex.com/sets/shonen-jump-championship-2005-prize-card-card-list) | 1 | [`2005/YuGiOh-Shonen-Jump-Championship-2005-Prize-Card.csv`](2005/YuGiOh-Shonen-Jump-Championship-2005-Prize-Card.csv) |
| [Yu-Gi-Oh! Nightmare Troubadour promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-nightmare-troubadour-promotional-cards-card-list) | 3 | [`2005/YuGiOh-Yu-Gi-Oh-Nightmare-Troubadour-promotional-cards.csv`](2005/YuGiOh-Yu-Gi-Oh-Nightmare-Troubadour-promotional-cards.csv) |
| [Collectible Tins 2005](https://yugioh.tradingcarddex.com/sets/collectible-tins-2005-card-list) | 4 | [`2005/YuGiOh-Collectible-Tins-2005.csv`](2005/YuGiOh-Collectible-Tins-2005.csv) |
| [Forbidden Legacy](https://yugioh.tradingcarddex.com/sets/forbidden-legacy-card-list) | 3 | [`2005/YuGiOh-Forbidden-Legacy.csv`](2005/YuGiOh-Forbidden-Legacy.csv) |
| [Master Collection Volume 2](https://yugioh.tradingcarddex.com/sets/master-collection-volume-2-card-list) | 6 | [`2005/YuGiOh-Master-Collection-Volume-2.csv`](2005/YuGiOh-Master-Collection-Volume-2.csv) |
| [Dark Revelation Volume 2](https://yugioh.tradingcarddex.com/sets/dark-revelation-volume-2-card-list) | 81 | [`2005/YuGiOh-Dark-Revelation-Volume-2.csv`](2005/YuGiOh-Dark-Revelation-Volume-2.csv) |
| [Structure Deck: Warrior's Triumph](https://yugioh.tradingcarddex.com/sets/structure-deck-warriors-triumph-card-list) | 36 | [`2005/YuGiOh-Structure-Deck-Warriors-Triumph.csv`](2005/YuGiOh-Structure-Deck-Warriors-Triumph.csv) |
| [Swedish Shonen Jump 2005, Issue 12 promotional card](https://yugioh.tradingcarddex.com/sets/swedish-shonen-jump-2005-issue-12-promotional-card-card-list) | 1 | [`2005/YuGiOh-Swedish-Shonen-Jump-2005-Issue-12-promotional-card.csv`](2005/YuGiOh-Swedish-Shonen-Jump-2005-Issue-12-promotional-card.csv) |
| [Tournament Pack 7](https://yugioh.tradingcarddex.com/sets/tournament-pack-7-card-list) | 5 | [`2005/YuGiOh-Tournament-Pack-7.csv`](2005/YuGiOh-Tournament-Pack-7.csv) |
| [Elemental Energy Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/elemental-energy-sneak-peek-participation-card-card-list) | 1 | [`2005/YuGiOh-Elemental-Energy-Sneak-Peek-Participation-Card.csv`](2005/YuGiOh-Elemental-Energy-Sneak-Peek-Participation-Card.csv) |
| [Elemental Energy](https://yugioh.tradingcarddex.com/sets/elemental-energy-card-list) | 85 | [`2005/YuGiOh-Elemental-Energy.csv`](2005/YuGiOh-Elemental-Energy.csv) |
| [Elemental Energy: Special Edition](https://yugioh.tradingcarddex.com/sets/elemental-energy-special-edition-card-list) | 4 | [`2005/YuGiOh-Elemental-Energy-Special-Edition.csv`](2005/YuGiOh-Elemental-Energy-Special-Edition.csv) |
| [Pharaoh Tour 2005 promotional cards](https://yugioh.tradingcarddex.com/sets/pharaoh-tour-2005-promotional-cards-card-list) | 2 | [`2005/YuGiOh-Pharaoh-Tour-2005-promotional-cards.csv`](2005/YuGiOh-Pharaoh-Tour-2005-promotional-cards.csv) |

### 2006 (59 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Hobby League 2 participation card A](https://yugioh.tradingcarddex.com/sets/hobby-league-2-participation-card-a-card-list) | 1 | [`2006/YuGiOh-Hobby-League-2-participation-card-A.csv`](2006/YuGiOh-Hobby-League-2-participation-card-A.csv) |
| [Hobby League 2 participation card B](https://yugioh.tradingcarddex.com/sets/hobby-league-2-participation-card-b-card-list) | 1 | [`2006/YuGiOh-Hobby-League-2-participation-card-B.csv`](2006/YuGiOh-Hobby-League-2-participation-card-B.csv) |
| [Hobby League 2 participation card C](https://yugioh.tradingcarddex.com/sets/hobby-league-2-participation-card-c-card-list) | 1 | [`2006/YuGiOh-Hobby-League-2-participation-card-C.csv`](2006/YuGiOh-Hobby-League-2-participation-card-C.csv) |
| [Hobby League 2 participation card D](https://yugioh.tradingcarddex.com/sets/hobby-league-2-participation-card-d-card-list) | 1 | [`2006/YuGiOh-Hobby-League-2-participation-card-D.csv`](2006/YuGiOh-Hobby-League-2-participation-card-D.csv) |
| [Hobby League 2 participation card E](https://yugioh.tradingcarddex.com/sets/hobby-league-2-participation-card-e-card-list) | 1 | [`2006/YuGiOh-Hobby-League-2-participation-card-E.csv`](2006/YuGiOh-Hobby-League-2-participation-card-E.csv) |
| [Hobby League 2 participation card F](https://yugioh.tradingcarddex.com/sets/hobby-league-2-participation-card-f-card-list) | 1 | [`2006/YuGiOh-Hobby-League-2-participation-card-F.csv`](2006/YuGiOh-Hobby-League-2-participation-card-F.csv) |
| [Hobby League 3 participation card A](https://yugioh.tradingcarddex.com/sets/hobby-league-3-participation-card-a-card-list) | 1 | [`2006/YuGiOh-Hobby-League-3-participation-card-A.csv`](2006/YuGiOh-Hobby-League-3-participation-card-A.csv) |
| [Hobby League 3 participation card B](https://yugioh.tradingcarddex.com/sets/hobby-league-3-participation-card-b-card-list) | 1 | [`2006/YuGiOh-Hobby-League-3-participation-card-B.csv`](2006/YuGiOh-Hobby-League-3-participation-card-B.csv) |
| [Hobby League 3 participation card C](https://yugioh.tradingcarddex.com/sets/hobby-league-3-participation-card-c-card-list) | 1 | [`2006/YuGiOh-Hobby-League-3-participation-card-C.csv`](2006/YuGiOh-Hobby-League-3-participation-card-C.csv) |
| [Hobby League 3 participation card D](https://yugioh.tradingcarddex.com/sets/hobby-league-3-participation-card-d-card-list) | 1 | [`2006/YuGiOh-Hobby-League-3-participation-card-D.csv`](2006/YuGiOh-Hobby-League-3-participation-card-D.csv) |
| [Hobby League 3 participation card E](https://yugioh.tradingcarddex.com/sets/hobby-league-3-participation-card-e-card-list) | 1 | [`2006/YuGiOh-Hobby-League-3-participation-card-E.csv`](2006/YuGiOh-Hobby-League-3-participation-card-E.csv) |
| [Hobby League 3 participation card F](https://yugioh.tradingcarddex.com/sets/hobby-league-3-participation-card-f-card-list) | 1 | [`2006/YuGiOh-Hobby-League-3-participation-card-F.csv`](2006/YuGiOh-Hobby-League-3-participation-card-F.csv) |
| [Hobby League 3 participation card G](https://yugioh.tradingcarddex.com/sets/hobby-league-3-participation-card-g-card-list) | 1 | [`2006/YuGiOh-Hobby-League-3-participation-card-G.csv`](2006/YuGiOh-Hobby-League-3-participation-card-G.csv) |
| [Mattel Action Figure promotional cards: Series 1](https://yugioh.tradingcarddex.com/sets/mattel-action-figure-promotional-cards-series-1-card-list) | 1 | [`2006/YuGiOh-Mattel-Action-Figure-promotional-cards-Series-1.csv`](2006/YuGiOh-Mattel-Action-Figure-promotional-cards-Series-1.csv) |
| [Mattel Action Figure promotional cards: Series 2](https://yugioh.tradingcarddex.com/sets/mattel-action-figure-promotional-cards-series-2-card-list) | 4 | [`2006/YuGiOh-Mattel-Action-Figure-promotional-cards-Series-2.csv`](2006/YuGiOh-Mattel-Action-Figure-promotional-cards-Series-2.csv) |
| [Mattel Action Figure promotional cards: Series 3](https://yugioh.tradingcarddex.com/sets/mattel-action-figure-promotional-cards-series-3-card-list) | 11 | [`2006/YuGiOh-Mattel-Action-Figure-promotional-cards-Series-3.csv`](2006/YuGiOh-Mattel-Action-Figure-promotional-cards-Series-3.csv) |
| [Shonen Jump Vol. 4, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-4-issue-1-promotional-card-card-list) | 1 | [`2006/YuGiOh-Shonen-Jump-Vol-4-Issue-1-promotional-card.csv`](2006/YuGiOh-Shonen-Jump-Vol-4-Issue-1-promotional-card.csv) |
| [Duelist League Series 9 participation card](https://yugioh.tradingcarddex.com/sets/duelist-league-series-9-participation-card-card-list) | 1 | [`2006/YuGiOh-Duelist-League-Series-9-participation-card.csv`](2006/YuGiOh-Duelist-League-Series-9-participation-card.csv) |
| [Yu-Gi-Oh! GX Duel Academy promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-duel-academy-promotional-cards-card-list) | 3 | [`2006/YuGiOh-Yu-Gi-Oh-GX-Duel-Academy-promotional-cards.csv`](2006/YuGiOh-Yu-Gi-Oh-GX-Duel-Academy-promotional-cards.csv) |
| [Structure Deck: Spellcaster's Judgment](https://yugioh.tradingcarddex.com/sets/structure-deck-spellcasters-judgment-card-list) | 36 | [`2006/YuGiOh-Structure-Deck-Spellcasters-Judgment.csv`](2006/YuGiOh-Structure-Deck-Spellcasters-Judgment.csv) |
| [Duelist Pack: Chazz Princeton](https://yugioh.tradingcarddex.com/sets/duelist-pack-chazz-princeton-card-list) | 3 | [`2006/YuGiOh-Duelist-Pack-Chazz-Princeton.csv`](2006/YuGiOh-Duelist-Pack-Chazz-Princeton.csv) |
| [Duelist Pack: Jaden Yuki](https://yugioh.tradingcarddex.com/sets/duelist-pack-jaden-yuki-card-list) | 5 | [`2006/YuGiOh-Duelist-Pack-Jaden-Yuki.csv`](2006/YuGiOh-Duelist-Pack-Jaden-Yuki.csv) |
| [Shadow of Infinity](https://yugioh.tradingcarddex.com/sets/shadow-of-infinity-card-list) | 85 | [`2006/YuGiOh-Shadow-of-Infinity.csv`](2006/YuGiOh-Shadow-of-Infinity.csv) |
| [Shadow of Infinity Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/shadow-of-infinity-sneak-peek-participation-card-card-list) | 1 | [`2006/YuGiOh-Shadow-of-Infinity-Sneak-Peek-Participation-Card.csv`](2006/YuGiOh-Shadow-of-Infinity-Sneak-Peek-Participation-Card.csv) |
| [Yu-Gi-Oh! Double Pack promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-double-pack-promotional-cards-card-list) | 2 | [`2006/YuGiOh-Yu-Gi-Oh-Double-Pack-promotional-cards.csv`](2006/YuGiOh-Yu-Gi-Oh-Double-Pack-promotional-cards.csv) |
| [Starter Deck 2006: Special Edition](https://yugioh.tradingcarddex.com/sets/starter-deck-2006-special-edition-card-list) | 1 | [`2006/YuGiOh-Starter-Deck-2006-Special-Edition.csv`](2006/YuGiOh-Starter-Deck-2006-Special-Edition.csv) |
| [Duelist Pack: Special Edition](https://yugioh.tradingcarddex.com/sets/duelist-pack-special-edition-card-list) | 2 | [`2006/YuGiOh-Duelist-Pack-Special-Edition.csv`](2006/YuGiOh-Duelist-Pack-Special-Edition.csv) |
| [Yu-Gi-Oh! Ultimate Masters: World Championship Tournament 2006 promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-ultimate-masters-world-championship-tournament-2006-promotional-cards-card-list) | 3 | [`2006/YuGiOh-Yu-Gi-Oh-Ultimate-Masters-World-Championship-Tournament-2006-promotional-cards.csv`](2006/YuGiOh-Yu-Gi-Oh-Ultimate-Masters-World-Championship-Tournament-2006-promotional-cards.csv) |
| [Starter Deck 2006](https://yugioh.tradingcarddex.com/sets/starter-deck-2006-card-list) | 1 | [`2006/YuGiOh-Starter-Deck-2006.csv`](2006/YuGiOh-Starter-Deck-2006.csv) |
| [Shadow of Infinity: Special Edition](https://yugioh.tradingcarddex.com/sets/shadow-of-infinity-special-edition-card-list) | 8 | [`2006/YuGiOh-Shadow-of-Infinity-Special-Edition.csv`](2006/YuGiOh-Shadow-of-Infinity-Special-Edition.csv) |
| [Yu-Gi-Oh! GX Special Edition](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-special-edition-card-list) | 1 | [`2006/YuGiOh-Yu-Gi-Oh-GX-Special-Edition.csv`](2006/YuGiOh-Yu-Gi-Oh-GX-Special-Edition.csv) |
| [Duelist League Series 10 participation card](https://yugioh.tradingcarddex.com/sets/duelist-league-series-10-participation-card-card-list) | 1 | [`2006/YuGiOh-Duelist-League-Series-10-participation-card.csv`](2006/YuGiOh-Duelist-League-Series-10-participation-card.csv) |
| [Duelist League Series 5 participation card](https://yugioh.tradingcarddex.com/sets/duelist-league-series-5-participation-card-card-list) | 1 | [`2006/YuGiOh-Duelist-League-Series-5-participation-card.csv`](2006/YuGiOh-Duelist-League-Series-5-participation-card.csv) |
| [Tournament Pack 8](https://yugioh.tradingcarddex.com/sets/tournament-pack-8-card-list) | 7 | [`2006/YuGiOh-Tournament-Pack-8.csv`](2006/YuGiOh-Tournament-Pack-8.csv) |
| [Shonen Jump May 2006 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-may-2006-subscription-bonus-card-list) | 3 | [`2006/YuGiOh-Shonen-Jump-May-2006-subscription-bonus.csv`](2006/YuGiOh-Shonen-Jump-May-2006-subscription-bonus.csv) |
| [Shonen Jump Championship 2006 Prize Card](https://yugioh.tradingcarddex.com/sets/shonen-jump-championship-2006-prize-card-card-list) | 1 | [`2006/YuGiOh-Shonen-Jump-Championship-2006-Prize-Card.csv`](2006/YuGiOh-Shonen-Jump-Championship-2006-Prize-Card.csv) |
| [Enemy of Justice Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/enemy-of-justice-sneak-peek-participation-card-card-list) | 1 | [`2006/YuGiOh-Enemy-of-Justice-Sneak-Peek-Participation-Card.csv`](2006/YuGiOh-Enemy-of-Justice-Sneak-Peek-Participation-Card.csv) |
| [Structure Deck: Invincible Fortress](https://yugioh.tradingcarddex.com/sets/structure-deck-invincible-fortress-card-list) | 3 | [`2006/YuGiOh-Structure-Deck-Invincible-Fortress.csv`](2006/YuGiOh-Structure-Deck-Invincible-Fortress.csv) |
| [Enemy of Justice](https://yugioh.tradingcarddex.com/sets/enemy-of-justice-card-list) | 85 | [`2006/YuGiOh-Enemy-of-Justice.csv`](2006/YuGiOh-Enemy-of-Justice.csv) |
| [Yu-Gi-Oh! World Championship 2006 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2006-prize-cards-card-list) | 1 | [`2006/YuGiOh-Yu-Gi-Oh-World-Championship-2006-prize-cards.csv`](2006/YuGiOh-Yu-Gi-Oh-World-Championship-2006-prize-cards.csv) |
| [Structure Deck: Lord of the Storm](https://yugioh.tradingcarddex.com/sets/structure-deck-lord-of-the-storm-card-list) | 1 | [`2006/YuGiOh-Structure-Deck-Lord-of-the-Storm.csv`](2006/YuGiOh-Structure-Deck-Lord-of-the-Storm.csv) |
| [Yu-Gi-Oh! GX Ultimate Beginner's Pack](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-ultimate-beginners-pack-card-list) | 5 | [`2006/YuGiOh-Yu-Gi-Oh-GX-Ultimate-Beginners-Pack.csv`](2006/YuGiOh-Yu-Gi-Oh-GX-Ultimate-Beginners-Pack.csv) |
| [San Diego Comic-Con promotional cards](https://yugioh.tradingcarddex.com/sets/san-diego-comic-con-promotional-cards-card-list) | 4 | [`2006/YuGiOh-San-Diego-Comic-Con-promotional-cards.csv`](2006/YuGiOh-San-Diego-Comic-Con-promotional-cards.csv) |
| [Power of the Duelist Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/power-of-the-duelist-sneak-peek-participation-card-card-list) | 1 | [`2006/YuGiOh-Power-of-the-Duelist-Sneak-Peek-Participation-Card.csv`](2006/YuGiOh-Power-of-the-Duelist-Sneak-Peek-Participation-Card.csv) |
| [Power of the Duelist](https://yugioh.tradingcarddex.com/sets/power-of-the-duelist-card-list) | 20 | [`2006/YuGiOh-Power-of-the-Duelist.csv`](2006/YuGiOh-Power-of-the-Duelist.csv) |
| [Collectible Tins 2006 Wave 1](https://yugioh.tradingcarddex.com/sets/collectible-tins-2006-wave-1-card-list) | 3 | [`2006/YuGiOh-Collectible-Tins-2006-Wave-1.csv`](2006/YuGiOh-Collectible-Tins-2006-Wave-1.csv) |
| [Structure Deck: Dinosaur's Rage](https://yugioh.tradingcarddex.com/sets/structure-deck-dinosaurs-rage-card-list) | 36 | [`2006/YuGiOh-Structure-Deck-Dinosaurs-Rage.csv`](2006/YuGiOh-Structure-Deck-Dinosaurs-Rage.csv) |
| [Structure Deck: Dinosaur's Rage Special Set](https://yugioh.tradingcarddex.com/sets/structure-deck-dinosaurs-rage-special-set-card-list) | 1 | [`2006/YuGiOh-Structure-Deck-Dinosaurs-Rage-Special-Set.csv`](2006/YuGiOh-Structure-Deck-Dinosaurs-Rage-Special-Set.csv) |
| [Pharaoh Tour 2006 promotional cards](https://yugioh.tradingcarddex.com/sets/pharaoh-tour-2006-promotional-cards-card-list) | 2 | [`2006/YuGiOh-Pharaoh-Tour-2006-promotional-cards.csv`](2006/YuGiOh-Pharaoh-Tour-2006-promotional-cards.csv) |
| [Collectible Tins 2006 Wave 2](https://yugioh.tradingcarddex.com/sets/collectible-tins-2006-wave-2-card-list) | 3 | [`2006/YuGiOh-Collectible-Tins-2006-Wave-2.csv`](2006/YuGiOh-Collectible-Tins-2006-Wave-2.csv) |
| [Shonen Jump Vol. 4, Issue 11 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-4-issue-11-promotional-card-card-list) | 1 | [`2006/YuGiOh-Shonen-Jump-Vol-4-Issue-11-promotional-card.csv`](2006/YuGiOh-Shonen-Jump-Vol-4-Issue-11-promotional-card.csv) |
| [Cyberdark Impact Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/cyberdark-impact-sneak-peek-participation-card-list) | 1 | [`2006/YuGiOh-Cyberdark-Impact-Sneak-Peek-Participation-Card.csv`](2006/YuGiOh-Cyberdark-Impact-Sneak-Peek-Participation-Card.csv) |
| [Champion Pack: Game One](https://yugioh.tradingcarddex.com/sets/champion-pack-game-one-card-list) | 6 | [`2006/YuGiOh-Champion-Pack-Game-One.csv`](2006/YuGiOh-Champion-Pack-Game-One.csv) |
| [Ultimate Edition 2](https://yugioh.tradingcarddex.com/sets/ultimate-edition-2-card-list) | 1 | [`2006/YuGiOh-Ultimate-Edition-2.csv`](2006/YuGiOh-Ultimate-Edition-2.csv) |
| [Cyberdark Impact](https://yugioh.tradingcarddex.com/sets/cyberdark-impact-card-list) | 53 | [`2006/YuGiOh-Cyberdark-Impact.csv`](2006/YuGiOh-Cyberdark-Impact.csv) |
| [Yu-Gi-Oh! GX Tag Force promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-tag-force-promotional-cards-card-list) | 3 | [`2006/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-promotional-cards.csv`](2006/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-promotional-cards.csv) |
| [Dark Revelation Volume 3](https://yugioh.tradingcarddex.com/sets/dark-revelation-volume-3-card-list) | 198 | [`2006/YuGiOh-Dark-Revelation-Volume-3.csv`](2006/YuGiOh-Dark-Revelation-Volume-3.csv) |
| [Shonen Jump Vol. 4, Issue 12 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-4-issue-12-promotional-card-card-list) | 1 | [`2006/YuGiOh-Shonen-Jump-Vol-4-Issue-12-promotional-card.csv`](2006/YuGiOh-Shonen-Jump-Vol-4-Issue-12-promotional-card.csv) |
| [McDonald's Promotional Cards 2](https://yugioh.tradingcarddex.com/sets/mcdonalds-promotional-cards-2-card-list) | 12 | [`2006/YuGiOh-McDonalds-Promotional-Cards-2.csv`](2006/YuGiOh-McDonalds-Promotional-Cards-2.csv) |

### 2007 (59 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Hobby League 4 participation card A](https://yugioh.tradingcarddex.com/sets/hobby-league-4-participation-card-a-card-list) | 1 | [`2007/YuGiOh-Hobby-League-4-participation-card-A.csv`](2007/YuGiOh-Hobby-League-4-participation-card-A.csv) |
| [Hobby League 4 participation card B](https://yugioh.tradingcarddex.com/sets/hobby-league-4-participation-card-b-card-list) | 1 | [`2007/YuGiOh-Hobby-League-4-participation-card-B.csv`](2007/YuGiOh-Hobby-League-4-participation-card-B.csv) |
| [Hobby League 4 participation card C](https://yugioh.tradingcarddex.com/sets/hobby-league-4-participation-card-c-card-list) | 1 | [`2007/YuGiOh-Hobby-League-4-participation-card-C.csv`](2007/YuGiOh-Hobby-League-4-participation-card-C.csv) |
| [Hobby League 4 participation card F](https://yugioh.tradingcarddex.com/sets/hobby-league-4-participation-card-f-card-list) | 1 | [`2007/YuGiOh-Hobby-League-4-participation-card-F.csv`](2007/YuGiOh-Hobby-League-4-participation-card-F.csv) |
| [Hobby League 5 participation card A](https://yugioh.tradingcarddex.com/sets/hobby-league-5-participation-card-a-card-list) | 1 | [`2007/YuGiOh-Hobby-League-5-participation-card-A.csv`](2007/YuGiOh-Hobby-League-5-participation-card-A.csv) |
| [Hobby League 5 participation card B](https://yugioh.tradingcarddex.com/sets/hobby-league-5-participation-card-b-card-list) | 1 | [`2007/YuGiOh-Hobby-League-5-participation-card-B.csv`](2007/YuGiOh-Hobby-League-5-participation-card-B.csv) |
| [Hobby League 5 participation card C](https://yugioh.tradingcarddex.com/sets/hobby-league-5-participation-card-c-card-list) | 1 | [`2007/YuGiOh-Hobby-League-5-participation-card-C.csv`](2007/YuGiOh-Hobby-League-5-participation-card-C.csv) |
| [Hobby League 5 participation card D](https://yugioh.tradingcarddex.com/sets/hobby-league-5-participation-card-d-card-list) | 1 | [`2007/YuGiOh-Hobby-League-5-participation-card-D.csv`](2007/YuGiOh-Hobby-League-5-participation-card-D.csv) |
| [Hobby League 5 participation card E](https://yugioh.tradingcarddex.com/sets/hobby-league-5-participation-card-e-card-list) | 1 | [`2007/YuGiOh-Hobby-League-5-participation-card-E.csv`](2007/YuGiOh-Hobby-League-5-participation-card-E.csv) |
| [Hobby League 5 participation card F](https://yugioh.tradingcarddex.com/sets/hobby-league-5-participation-card-f-card-list) | 1 | [`2007/YuGiOh-Hobby-League-5-participation-card-F.csv`](2007/YuGiOh-Hobby-League-5-participation-card-F.csv) |
| [Shonen Jump Vol. 5, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-5-issue-1-promotional-card-card-list) | 1 | [`2007/YuGiOh-Shonen-Jump-Vol-5-Issue-1-promotional-card.csv`](2007/YuGiOh-Shonen-Jump-Vol-5-Issue-1-promotional-card.csv) |
| [Yu-Gi-Oh! GX Spirit Caller promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-spirit-caller-promotional-cards-card-list) | 1 | [`2007/YuGiOh-Yu-Gi-Oh-GX-Spirit-Caller-promotional-cards.csv`](2007/YuGiOh-Yu-Gi-Oh-GX-Spirit-Caller-promotional-cards.csv) |
| [Structure Deck: Machine Re-Volt](https://yugioh.tradingcarddex.com/sets/structure-deck-machine-re-volt-card-list) | 3 | [`2007/YuGiOh-Structure-Deck-Machine-Re-Volt.csv`](2007/YuGiOh-Structure-Deck-Machine-Re-Volt.csv) |
| [Shonen Jump Championship 2007 Prize Card A](https://yugioh.tradingcarddex.com/sets/shonen-jump-championship-2007-prize-card-a-card-list) | 1 | [`2007/YuGiOh-Shonen-Jump-Championship-2007-Prize-Card-A.csv`](2007/YuGiOh-Shonen-Jump-Championship-2007-Prize-Card-A.csv) |
| [Champion Pack: Game Two](https://yugioh.tradingcarddex.com/sets/champion-pack-game-two-card-list) | 10 | [`2007/YuGiOh-Champion-Pack-Game-Two.csv`](2007/YuGiOh-Champion-Pack-Game-Two.csv) |
| [Duelist Pack: Aster Phoenix](https://yugioh.tradingcarddex.com/sets/duelist-pack-aster-phoenix-card-list) | 11 | [`2007/YuGiOh-Duelist-Pack-Aster-Phoenix.csv`](2007/YuGiOh-Duelist-Pack-Aster-Phoenix.csv) |
| [Duelist Pack: Jaden Yuki 2](https://yugioh.tradingcarddex.com/sets/duelist-pack-jaden-yuki-2-card-list) | 12 | [`2007/YuGiOh-Duelist-Pack-Jaden-Yuki-2.csv`](2007/YuGiOh-Duelist-Pack-Jaden-Yuki-2.csv) |
| [Strike of Neos Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/strike-of-neos-sneak-peek-participation-card-card-list) | 1 | [`2007/YuGiOh-Strike-of-Neos-Sneak-Peek-Participation-Card.csv`](2007/YuGiOh-Strike-of-Neos-Sneak-Peek-Participation-Card.csv) |
| [Strike of Neos](https://yugioh.tradingcarddex.com/sets/strike-of-neos-card-list) | 22 | [`2007/YuGiOh-Strike-of-Neos.csv`](2007/YuGiOh-Strike-of-Neos.csv) |
| [Duelist Pack: Zane Truesdale](https://yugioh.tradingcarddex.com/sets/duelist-pack-zane-truesdale-card-list) | 4 | [`2007/YuGiOh-Duelist-Pack-Zane-Truesdale.csv`](2007/YuGiOh-Duelist-Pack-Zane-Truesdale.csv) |
| [Strike of Neos: Special Edition](https://yugioh.tradingcarddex.com/sets/strike-of-neos-special-edition-card-list) | 2 | [`2007/YuGiOh-Strike-of-Neos-Special-Edition.csv`](2007/YuGiOh-Strike-of-Neos-Special-Edition.csv) |
| [Yu-Gi-Oh! World Championship 2007 promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2007-promotional-cards-card-list) | 3 | [`2007/YuGiOh-Yu-Gi-Oh-World-Championship-2007-promotional-cards.csv`](2007/YuGiOh-Yu-Gi-Oh-World-Championship-2007-promotional-cards.csv) |
| [Shonen Jump Vol. 5, Issue 4 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-5-issue-4-promotional-card-card-list) | 1 | [`2007/YuGiOh-Shonen-Jump-Vol-5-Issue-4-promotional-card.csv`](2007/YuGiOh-Shonen-Jump-Vol-5-Issue-4-promotional-card.csv) |
| [Force of the Breaker Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/force-of-the-breaker-sneak-peek-participation-card-card-list) | 1 | [`2007/YuGiOh-Force-of-the-Breaker-Sneak-Peek-Participation-Card.csv`](2007/YuGiOh-Force-of-the-Breaker-Sneak-Peek-Participation-Card.csv) |
| [Champion Pack: Game Three](https://yugioh.tradingcarddex.com/sets/champion-pack-game-three-card-list) | 13 | [`2007/YuGiOh-Champion-Pack-Game-Three.csv`](2007/YuGiOh-Champion-Pack-Game-Three.csv) |
| [Force of the Breaker](https://yugioh.tradingcarddex.com/sets/force-of-the-breaker-card-list) | 43 | [`2007/YuGiOh-Force-of-the-Breaker.csv`](2007/YuGiOh-Force-of-the-Breaker.csv) |
| [Shonen Jump Vol. 5, Issue 6 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-5-issue-6-promotional-card-card-list) | 1 | [`2007/YuGiOh-Shonen-Jump-Vol-5-Issue-6-promotional-card.csv`](2007/YuGiOh-Shonen-Jump-Vol-5-Issue-6-promotional-card.csv) |
| [Force of the Breaker: Special Edition](https://yugioh.tradingcarddex.com/sets/force-of-the-breaker-special-edition-card-list) | 1 | [`2007/YuGiOh-Force-of-the-Breaker-Special-Edition.csv`](2007/YuGiOh-Force-of-the-Breaker-Special-Edition.csv) |
| [Shonen Jump 2007 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-2007-subscription-bonus-card-list) | 2 | [`2007/YuGiOh-Shonen-Jump-2007-subscription-bonus.csv`](2007/YuGiOh-Shonen-Jump-2007-subscription-bonus.csv) |
| [Starter Deck: Jaden Yuki](https://yugioh.tradingcarddex.com/sets/starter-deck-jaden-yuki-card-list) | 41 | [`2007/YuGiOh-Starter-Deck-Jaden-Yuki.csv`](2007/YuGiOh-Starter-Deck-Jaden-Yuki.csv) |
| [Starter Deck: Syrus Truesdale](https://yugioh.tradingcarddex.com/sets/starter-deck-syrus-truesdale-card-list) | 41 | [`2007/YuGiOh-Starter-Deck-Syrus-Truesdale.csv`](2007/YuGiOh-Starter-Deck-Syrus-Truesdale.csv) |
| [Premium Pack (TCG)](https://yugioh.tradingcarddex.com/sets/premium-pack-tcg-card-list) | 6 | [`2007/YuGiOh-Premium-Pack-TCG.csv`](2007/YuGiOh-Premium-Pack-TCG.csv) |
| [Yu-Gi-Oh! World Championship 2007 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2007-prize-cards-card-list) | 3 | [`2007/YuGiOh-Yu-Gi-Oh-World-Championship-2007-prize-cards.csv`](2007/YuGiOh-Yu-Gi-Oh-World-Championship-2007-prize-cards.csv) |
| [Hobby League 4 participation card D](https://yugioh.tradingcarddex.com/sets/hobby-league-4-participation-card-d-card-list) | 1 | [`2007/YuGiOh-Hobby-League-4-participation-card-D.csv`](2007/YuGiOh-Hobby-League-4-participation-card-D.csv) |
| [Tactical Evolution Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/tactical-evolution-sneak-peek-participation-card-card-list) | 1 | [`2007/YuGiOh-Tactical-Evolution-Sneak-Peek-Participation-Card.csv`](2007/YuGiOh-Tactical-Evolution-Sneak-Peek-Participation-Card.csv) |
| [Tactical Evolution](https://yugioh.tradingcarddex.com/sets/tactical-evolution-card-list) | 46 | [`2007/YuGiOh-Tactical-Evolution.csv`](2007/YuGiOh-Tactical-Evolution.csv) |
| [Shonen Jump Championship 2007 Prize Card B](https://yugioh.tradingcarddex.com/sets/shonen-jump-championship-2007-prize-card-b-card-list) | 1 | [`2007/YuGiOh-Shonen-Jump-Championship-2007-Prize-Card-B.csv`](2007/YuGiOh-Shonen-Jump-Championship-2007-Prize-Card-B.csv) |
| [Collectible Tins 2007 Wave 1](https://yugioh.tradingcarddex.com/sets/collectible-tins-2007-wave-1-card-list) | 2 | [`2007/YuGiOh-Collectible-Tins-2007-Wave-1.csv`](2007/YuGiOh-Collectible-Tins-2007-Wave-1.csv) |
| [Shonen Jump Vol. 5, Issue 9 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-5-issue-9-promotional-card-card-list) | 1 | [`2007/YuGiOh-Shonen-Jump-Vol-5-Issue-9-promotional-card.csv`](2007/YuGiOh-Shonen-Jump-Vol-5-Issue-9-promotional-card.csv) |
| [Champion Pack: Game Four](https://yugioh.tradingcarddex.com/sets/champion-pack-game-four-card-list) | 16 | [`2007/YuGiOh-Champion-Pack-Game-Four.csv`](2007/YuGiOh-Champion-Pack-Game-Four.csv) |
| [Tactical Evolution: Special Edition](https://yugioh.tradingcarddex.com/sets/tactical-evolution-special-edition-card-list) | 2 | [`2007/YuGiOh-Tactical-Evolution-Special-Edition.csv`](2007/YuGiOh-Tactical-Evolution-Special-Edition.csv) |
| [Yu-Gi-Oh! GX Tag Force 2 promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-tag-force-2-promotional-cards-card-list) | 3 | [`2007/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-2-promotional-cards.csv`](2007/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-2-promotional-cards.csv) |
| [Pharaoh Tour 2007 promotional cards](https://yugioh.tradingcarddex.com/sets/pharaoh-tour-2007-promotional-cards-card-list) | 2 | [`2007/YuGiOh-Pharaoh-Tour-2007-promotional-cards.csv`](2007/YuGiOh-Pharaoh-Tour-2007-promotional-cards.csv) |
| [Rise of the Dragon Lords Structure Deck](https://yugioh.tradingcarddex.com/sets/rise-of-the-dragon-lords-structure-deck-card-list) | 2 | [`2007/YuGiOh-Rise-of-the-Dragon-Lords-Structure-Deck.csv`](2007/YuGiOh-Rise-of-the-Dragon-Lords-Structure-Deck.csv) |
| [Shonen Jump Vol. 5, Issue 11 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-5-issue-11-promotional-card-card-list) | 1 | [`2007/YuGiOh-Shonen-Jump-Vol-5-Issue-11-promotional-card.csv`](2007/YuGiOh-Shonen-Jump-Vol-5-Issue-11-promotional-card.csv) |
| [Gladiator's Assault Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/gladiators-assault-sneak-peek-participation-card-card-list) | 1 | [`2007/YuGiOh-Gladiators-Assault-Sneak-Peek-Participation-Card.csv`](2007/YuGiOh-Gladiators-Assault-Sneak-Peek-Participation-Card.csv) |
| [GX Next Generation](https://yugioh.tradingcarddex.com/sets/gx-next-generation-card-list) | 1 | [`2007/YuGiOh-GX-Next-Generation.csv`](2007/YuGiOh-GX-Next-Generation.csv) |
| [Yu-Gi-Oh! GX Volume 1 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-1-promotional-card-card-list) | 1 | [`2007/YuGiOh-Yu-Gi-Oh-GX-Volume-1-promotional-card.csv`](2007/YuGiOh-Yu-Gi-Oh-GX-Volume-1-promotional-card.csv) |
| [Hobby League 4 participation card E](https://yugioh.tradingcarddex.com/sets/hobby-league-4-participation-card-e-card-list) | 1 | [`2007/YuGiOh-Hobby-League-4-participation-card-E.csv`](2007/YuGiOh-Hobby-League-4-participation-card-E.csv) |
| [Yu-Gi-Oh! Elemental Hero Collection 1](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-elemental-hero-collection-1-card-list) | 4 | [`2007/YuGiOh-Yu-Gi-Oh-Elemental-Hero-Collection-1.csv`](2007/YuGiOh-Yu-Gi-Oh-Elemental-Hero-Collection-1.csv) |
| [Yu-Gi-Oh! Elemental Hero Collection 2](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-elemental-hero-collection-2-card-list) | 4 | [`2007/YuGiOh-Yu-Gi-Oh-Elemental-Hero-Collection-2.csv`](2007/YuGiOh-Yu-Gi-Oh-Elemental-Hero-Collection-2.csv) |
| [Dark Revelation Volume 4](https://yugioh.tradingcarddex.com/sets/dark-revelation-volume-4-card-list) | 150 | [`2007/YuGiOh-Dark-Revelation-Volume-4.csv`](2007/YuGiOh-Dark-Revelation-Volume-4.csv) |
| [Gladiator's Assault](https://yugioh.tradingcarddex.com/sets/gladiators-assault-card-list) | 69 | [`2007/YuGiOh-Gladiators-Assault.csv`](2007/YuGiOh-Gladiators-Assault.csv) |
| [Light and Darkness Power Pack](https://yugioh.tradingcarddex.com/sets/light-and-darkness-power-pack-card-list) | 1 | [`2007/YuGiOh-Light-and-Darkness-Power-Pack.csv`](2007/YuGiOh-Light-and-Darkness-Power-Pack.csv) |
| [Collectible Tins 2007 Wave 2](https://yugioh.tradingcarddex.com/sets/collectible-tins-2007-wave-2-card-list) | 2 | [`2007/YuGiOh-Collectible-Tins-2007-Wave-2.csv`](2007/YuGiOh-Collectible-Tins-2007-Wave-2.csv) |
| [Yu-Gi-Oh! GX Card Almanac promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-card-almanac-promotional-cards-card-list) | 3 | [`2007/YuGiOh-Yu-Gi-Oh-GX-Card-Almanac-promotional-cards.csv`](2007/YuGiOh-Yu-Gi-Oh-GX-Card-Almanac-promotional-cards.csv) |
| [Yu-Gi-Oh! World Championship 2008 promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2008-promotional-cards-card-list) | 3 | [`2007/YuGiOh-Yu-Gi-Oh-World-Championship-2008-promotional-cards.csv`](2007/YuGiOh-Yu-Gi-Oh-World-Championship-2008-promotional-cards.csv) |
| [Yu-Gi-Oh! GX Tag Force Evolution promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-tag-force-evolution-promotional-cards-card-list) | 2 | [`2007/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-Evolution-promotional-cards.csv`](2007/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-Evolution-promotional-cards.csv) |
| [Gladiator's Assault: Special Edition](https://yugioh.tradingcarddex.com/sets/gladiators-assault-special-edition-card-list) | 2 | [`2007/YuGiOh-Gladiators-Assault-Special-Edition.csv`](2007/YuGiOh-Gladiators-Assault-Special-Edition.csv) |

### 2008 (52 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Hobby League 6 participation card B](https://yugioh.tradingcarddex.com/sets/hobby-league-6-participation-card-b-card-list) | 1 | [`2008/YuGiOh-Hobby-League-6-participation-card-B.csv`](2008/YuGiOh-Hobby-League-6-participation-card-B.csv) |
| [Hobby League 6 participation card C](https://yugioh.tradingcarddex.com/sets/hobby-league-6-participation-card-c-card-list) | 1 | [`2008/YuGiOh-Hobby-League-6-participation-card-C.csv`](2008/YuGiOh-Hobby-League-6-participation-card-C.csv) |
| [Hobby League 6 participation card D](https://yugioh.tradingcarddex.com/sets/hobby-league-6-participation-card-d-card-list) | 1 | [`2008/YuGiOh-Hobby-League-6-participation-card-D.csv`](2008/YuGiOh-Hobby-League-6-participation-card-D.csv) |
| [Hobby League 6 participation card E](https://yugioh.tradingcarddex.com/sets/hobby-league-6-participation-card-e-card-list) | 1 | [`2008/YuGiOh-Hobby-League-6-participation-card-E.csv`](2008/YuGiOh-Hobby-League-6-participation-card-E.csv) |
| [Hobby League 6 participation card F](https://yugioh.tradingcarddex.com/sets/hobby-league-6-participation-card-f-card-list) | 1 | [`2008/YuGiOh-Hobby-League-6-participation-card-F.csv`](2008/YuGiOh-Hobby-League-6-participation-card-F.csv) |
| [Hobby League 7 participation card A](https://yugioh.tradingcarddex.com/sets/hobby-league-7-participation-card-a-card-list) | 1 | [`2008/YuGiOh-Hobby-League-7-participation-card-A.csv`](2008/YuGiOh-Hobby-League-7-participation-card-A.csv) |
| [Hobby League 7 participation card B](https://yugioh.tradingcarddex.com/sets/hobby-league-7-participation-card-b-card-list) | 1 | [`2008/YuGiOh-Hobby-League-7-participation-card-B.csv`](2008/YuGiOh-Hobby-League-7-participation-card-B.csv) |
| [Hobby League 7 participation card C](https://yugioh.tradingcarddex.com/sets/hobby-league-7-participation-card-c-card-list) | 1 | [`2008/YuGiOh-Hobby-League-7-participation-card-C.csv`](2008/YuGiOh-Hobby-League-7-participation-card-C.csv) |
| [Hobby League 7 participation card D](https://yugioh.tradingcarddex.com/sets/hobby-league-7-participation-card-d-card-list) | 1 | [`2008/YuGiOh-Hobby-League-7-participation-card-D.csv`](2008/YuGiOh-Hobby-League-7-participation-card-D.csv) |
| [Hobby League 7 participation card E](https://yugioh.tradingcarddex.com/sets/hobby-league-7-participation-card-e-card-list) | 1 | [`2008/YuGiOh-Hobby-League-7-participation-card-E.csv`](2008/YuGiOh-Hobby-League-7-participation-card-E.csv) |
| [Hobby League 7 participation card F](https://yugioh.tradingcarddex.com/sets/hobby-league-7-participation-card-f-card-list) | 1 | [`2008/YuGiOh-Hobby-League-7-participation-card-F.csv`](2008/YuGiOh-Hobby-League-7-participation-card-F.csv) |
| [Shonen Jump Vol. 6, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-6-issue-1-promotional-card-card-list) | 1 | [`2008/YuGiOh-Shonen-Jump-Vol-6-Issue-1-promotional-card.csv`](2008/YuGiOh-Shonen-Jump-Vol-6-Issue-1-promotional-card.csv) |
| [Champion Pack: Game Five](https://yugioh.tradingcarddex.com/sets/champion-pack-game-five-card-list) | 8 | [`2008/YuGiOh-Champion-Pack-Game-Five.csv`](2008/YuGiOh-Champion-Pack-Game-Five.csv) |
| [Limited Edition 1](https://yugioh.tradingcarddex.com/sets/limited-edition-1-card-list) | 4 | [`2008/YuGiOh-Limited-Edition-1.csv`](2008/YuGiOh-Limited-Edition-1.csv) |
| [Hobby League 6 participation card A](https://yugioh.tradingcarddex.com/sets/hobby-league-6-participation-card-a-card-list) | 1 | [`2008/YuGiOh-Hobby-League-6-participation-card-A.csv`](2008/YuGiOh-Hobby-League-6-participation-card-A.csv) |
| [Duelist Pack: Jaden Yuki 3](https://yugioh.tradingcarddex.com/sets/duelist-pack-jaden-yuki-3-card-list) | 18 | [`2008/YuGiOh-Duelist-Pack-Jaden-Yuki-3.csv`](2008/YuGiOh-Duelist-Pack-Jaden-Yuki-3.csv) |
| [Duelist Pack: Jesse Anderson](https://yugioh.tradingcarddex.com/sets/duelist-pack-jesse-anderson-card-list) | 13 | [`2008/YuGiOh-Duelist-Pack-Jesse-Anderson.csv`](2008/YuGiOh-Duelist-Pack-Jesse-Anderson.csv) |
| [Phantom Darkness Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/phantom-darkness-sneak-peek-participation-card-card-list) | 1 | [`2008/YuGiOh-Phantom-Darkness-Sneak-Peek-Participation-Card.csv`](2008/YuGiOh-Phantom-Darkness-Sneak-Peek-Participation-Card.csv) |
| [Shonen Jump Vol. 6, Issue 3 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-6-issue-3-promotional-card-card-list) | 1 | [`2008/YuGiOh-Shonen-Jump-Vol-6-Issue-3-promotional-card.csv`](2008/YuGiOh-Shonen-Jump-Vol-6-Issue-3-promotional-card.csv) |
| [Phantom Darkness](https://yugioh.tradingcarddex.com/sets/phantom-darkness-card-list) | 37 | [`2008/YuGiOh-Phantom-Darkness.csv`](2008/YuGiOh-Phantom-Darkness.csv) |
| [Shonen Jump Championship 2008 Prize Card](https://yugioh.tradingcarddex.com/sets/shonen-jump-championship-2008-prize-card-card-list) | 1 | [`2008/YuGiOh-Shonen-Jump-Championship-2008-Prize-Card.csv`](2008/YuGiOh-Shonen-Jump-Championship-2008-Prize-Card.csv) |
| [Duelist Pack Collection Tin 2008](https://yugioh.tradingcarddex.com/sets/duelist-pack-collection-tin-2008-card-list) | 1 | [`2008/YuGiOh-Duelist-Pack-Collection-Tin-2008.csv`](2008/YuGiOh-Duelist-Pack-Collection-Tin-2008.csv) |
| [Phantom Darkness: Special Edition](https://yugioh.tradingcarddex.com/sets/phantom-darkness-special-edition-card-list) | 2 | [`2008/YuGiOh-Phantom-Darkness-Special-Edition.csv`](2008/YuGiOh-Phantom-Darkness-Special-Edition.csv) |
| [Duelist Pack Collection Tin: Jaden Yuki](https://yugioh.tradingcarddex.com/sets/duelist-pack-collection-tin-jaden-yuki-card-list) | 1 | [`2008/YuGiOh-Duelist-Pack-Collection-Tin-Jaden-Yuki.csv`](2008/YuGiOh-Duelist-Pack-Collection-Tin-Jaden-Yuki.csv) |
| [Gold Series](https://yugioh.tradingcarddex.com/sets/gold-series-card-list) | 3 | [`2008/YuGiOh-Gold-Series.csv`](2008/YuGiOh-Gold-Series.csv) |
| [The Dark Emperor Structure Deck](https://yugioh.tradingcarddex.com/sets/the-dark-emperor-structure-deck-card-list) | 1 | [`2008/YuGiOh-The-Dark-Emperor-Structure-Deck.csv`](2008/YuGiOh-The-Dark-Emperor-Structure-Deck.csv) |
| [Shonen Jump May 2008 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-may-2008-subscription-bonus-card-list) | 1 | [`2008/YuGiOh-Shonen-Jump-May-2008-subscription-bonus.csv`](2008/YuGiOh-Shonen-Jump-May-2008-subscription-bonus.csv) |
| [Shonen Jump Vol. 6, Issue 5 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-6-issue-5-promotional-card-card-list) | 1 | [`2008/YuGiOh-Shonen-Jump-Vol-6-Issue-5-promotional-card.csv`](2008/YuGiOh-Shonen-Jump-Vol-6-Issue-5-promotional-card.csv) |
| [Light of Destruction Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/light-of-destruction-sneak-peek-participation-card-card-list) | 1 | [`2008/YuGiOh-Light-of-Destruction-Sneak-Peek-Participation-Card.csv`](2008/YuGiOh-Light-of-Destruction-Sneak-Peek-Participation-Card.csv) |
| [Champion Pack: Game Six](https://yugioh.tradingcarddex.com/sets/champion-pack-game-six-card-list) | 13 | [`2008/YuGiOh-Champion-Pack-Game-Six.csv`](2008/YuGiOh-Champion-Pack-Game-Six.csv) |
| [Light of Destruction](https://yugioh.tradingcarddex.com/sets/light-of-destruction-card-list) | 49 | [`2008/YuGiOh-Light-of-Destruction.csv`](2008/YuGiOh-Light-of-Destruction.csv) |
| [Light of Destruction: Special Edition](https://yugioh.tradingcarddex.com/sets/light-of-destruction-special-edition-card-list) | 2 | [`2008/YuGiOh-Light-of-Destruction-Special-Edition.csv`](2008/YuGiOh-Light-of-Destruction-Special-Edition.csv) |
| [Retro Pack](https://yugioh.tradingcarddex.com/sets/retro-pack-card-list) | 101 | [`2008/YuGiOh-Retro-Pack.csv`](2008/YuGiOh-Retro-Pack.csv) |
| [Premium Pack 2 (TCG)](https://yugioh.tradingcarddex.com/sets/premium-pack-2-tcg-card-list) | 3 | [`2008/YuGiOh-Premium-Pack-2-TCG.csv`](2008/YuGiOh-Premium-Pack-2-TCG.csv) |
| [Duel Terminal - Preview Wave 1](https://yugioh.tradingcarddex.com/sets/duel-terminal-preview-wave-1-card-list) | 1 | [`2008/YuGiOh-Duel-Terminal-Preview-Wave-1.csv`](2008/YuGiOh-Duel-Terminal-Preview-Wave-1.csv) |
| [Starter Deck: Yu-Gi-Oh! 5D's](https://yugioh.tradingcarddex.com/sets/starter-deck-yu-gi-oh-5ds-card-list) | 4 | [`2008/YuGiOh-Starter-Deck-Yu-Gi-Oh-5Ds.csv`](2008/YuGiOh-Starter-Deck-Yu-Gi-Oh-5Ds.csv) |
| [The Duelist Genesis Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/the-duelist-genesis-sneak-peek-participation-card-card-list) | 1 | [`2008/YuGiOh-The-Duelist-Genesis-Sneak-Peek-Participation-Card.csv`](2008/YuGiOh-The-Duelist-Genesis-Sneak-Peek-Participation-Card.csv) |
| [Collectible Tins 2008 Wave 1](https://yugioh.tradingcarddex.com/sets/collectible-tins-2008-wave-1-card-list) | 1 | [`2008/YuGiOh-Collectible-Tins-2008-Wave-1.csv`](2008/YuGiOh-Collectible-Tins-2008-Wave-1.csv) |
| [Champion Pack: Game Seven](https://yugioh.tradingcarddex.com/sets/champion-pack-game-seven-card-list) | 12 | [`2008/YuGiOh-Champion-Pack-Game-Seven.csv`](2008/YuGiOh-Champion-Pack-Game-Seven.csv) |
| [Shonen Jump Vol. 6, Issue 9 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-6-issue-9-promotional-card-card-list) | 1 | [`2008/YuGiOh-Shonen-Jump-Vol-6-Issue-9-promotional-card.csv`](2008/YuGiOh-Shonen-Jump-Vol-6-Issue-9-promotional-card.csv) |
| [The Duelist Genesis](https://yugioh.tradingcarddex.com/sets/the-duelist-genesis-card-list) | 34 | [`2008/YuGiOh-The-Duelist-Genesis.csv`](2008/YuGiOh-The-Duelist-Genesis.csv) |
| [Collectible Tins Exclusive 2008](https://yugioh.tradingcarddex.com/sets/collectible-tins-exclusive-2008-card-list) | 2 | [`2008/YuGiOh-Collectible-Tins-Exclusive-2008.csv`](2008/YuGiOh-Collectible-Tins-Exclusive-2008.csv) |
| [The Duelist Genesis: Special Edition](https://yugioh.tradingcarddex.com/sets/the-duelist-genesis-special-edition-card-list) | 2 | [`2008/YuGiOh-The-Duelist-Genesis-Special-Edition.csv`](2008/YuGiOh-The-Duelist-Genesis-Special-Edition.csv) |
| [Crossroads of Chaos Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/crossroads-of-chaos-sneak-peek-participation-card-list) | 1 | [`2008/YuGiOh-Crossroads-of-Chaos-Sneak-Peek-Participation-Card.csv`](2008/YuGiOh-Crossroads-of-Chaos-Sneak-Peek-Participation-Card.csv) |
| [Collectible Tins 2008 Wave 2](https://yugioh.tradingcarddex.com/sets/collectible-tins-2008-wave-2-card-list) | 1 | [`2008/YuGiOh-Collectible-Tins-2008-Wave-2.csv`](2008/YuGiOh-Collectible-Tins-2008-Wave-2.csv) |
| [Yu-Gi-Oh! GX Volume 2 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-2-promotional-card-card-list) | 1 | [`2008/YuGiOh-Yu-Gi-Oh-GX-Volume-2-promotional-card.csv`](2008/YuGiOh-Yu-Gi-Oh-GX-Volume-2-promotional-card.csv) |
| [Shonen Jump Vol. 6, Issue 12 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-6-issue-12-promotional-card-card-list) | 1 | [`2008/YuGiOh-Shonen-Jump-Vol-6-Issue-12-promotional-card.csv`](2008/YuGiOh-Shonen-Jump-Vol-6-Issue-12-promotional-card.csv) |
| [Crossroads of Chaos](https://yugioh.tradingcarddex.com/sets/crossroads-of-chaos-card-list) | 75 | [`2008/YuGiOh-Crossroads-of-Chaos.csv`](2008/YuGiOh-Crossroads-of-Chaos.csv) |
| [Dark Legends](https://yugioh.tradingcarddex.com/sets/dark-legends-card-list) | 11 | [`2008/YuGiOh-Dark-Legends.csv`](2008/YuGiOh-Dark-Legends.csv) |
| [Yu-Gi-Oh! GX Tag Force 3 promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-tag-force-3-promotional-cards-card-list) | 3 | [`2008/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-3-promotional-cards.csv`](2008/YuGiOh-Yu-Gi-Oh-GX-Tag-Force-3-promotional-cards.csv) |
| [Anniversary Pack](https://yugioh.tradingcarddex.com/sets/anniversary-pack-card-list) | 5 | [`2008/YuGiOh-Anniversary-Pack.csv`](2008/YuGiOh-Anniversary-Pack.csv) |
| [Crossroads of Chaos: Special Edition](https://yugioh.tradingcarddex.com/sets/crossroads-of-chaos-special-edition-card-list) | 2 | [`2008/YuGiOh-Crossroads-of-Chaos-Special-Edition.csv`](2008/YuGiOh-Crossroads-of-Chaos-Special-Edition.csv) |

### 2009 (44 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Shonen Jump Vol. 7, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-7-issue-1-promotional-card-card-list) | 1 | [`2009/YuGiOh-Shonen-Jump-Vol-7-Issue-1-promotional-card.csv`](2009/YuGiOh-Shonen-Jump-Vol-7-Issue-1-promotional-card.csv) |
| [Champion Pack: Game Eight](https://yugioh.tradingcarddex.com/sets/champion-pack-game-eight-card-list) | 14 | [`2009/YuGiOh-Champion-Pack-Game-Eight.csv`](2009/YuGiOh-Champion-Pack-Game-Eight.csv) |
| [Shonen Jump February 2009 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-february-2009-subscription-bonus-card-list) | 2 | [`2009/YuGiOh-Shonen-Jump-February-2009-subscription-bonus.csv`](2009/YuGiOh-Shonen-Jump-February-2009-subscription-bonus.csv) |
| [Duelist Pack: Yusei](https://yugioh.tradingcarddex.com/sets/duelist-pack-yusei-card-list) | 9 | [`2009/YuGiOh-Duelist-Pack-Yusei.csv`](2009/YuGiOh-Duelist-Pack-Yusei.csv) |
| [Crimson Crisis Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/crimson-crisis-sneak-peek-participation-card-card-list) | 1 | [`2009/YuGiOh-Crimson-Crisis-Sneak-Peek-Participation-Card.csv`](2009/YuGiOh-Crimson-Crisis-Sneak-Peek-Participation-Card.csv) |
| [Shonen Jump Vol. 7, Issue 3 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-7-issue-3-promotional-card-card-list) | 1 | [`2009/YuGiOh-Shonen-Jump-Vol-7-Issue-3-promotional-card.csv`](2009/YuGiOh-Shonen-Jump-Vol-7-Issue-3-promotional-card.csv) |
| [Crimson Crisis](https://yugioh.tradingcarddex.com/sets/crimson-crisis-card-list) | 87 | [`2009/YuGiOh-Crimson-Crisis.csv`](2009/YuGiOh-Crimson-Crisis.csv) |
| [Duelist Pack Collection Tin 2009](https://yugioh.tradingcarddex.com/sets/duelist-pack-collection-tin-2009-card-list) | 6 | [`2009/YuGiOh-Duelist-Pack-Collection-Tin-2009.csv`](2009/YuGiOh-Duelist-Pack-Collection-Tin-2009.csv) |
| [Spellcaster's Command Structure Deck](https://yugioh.tradingcarddex.com/sets/spellcasters-command-structure-deck-card-list) | 2 | [`2009/YuGiOh-Spellcasters-Command-Structure-Deck.csv`](2009/YuGiOh-Spellcasters-Command-Structure-Deck.csv) |
| [Spellcaster's Command Structure Deck: Special Edition](https://yugioh.tradingcarddex.com/sets/spellcasters-command-structure-deck-special-edition-card-list) | 1 | [`2009/YuGiOh-Spellcasters-Command-Structure-Deck-Special-Edition.csv`](2009/YuGiOh-Spellcasters-Command-Structure-Deck-Special-Edition.csv) |
| [Crimson Crisis: Special Edition](https://yugioh.tradingcarddex.com/sets/crimson-crisis-special-edition-card-list) | 2 | [`2009/YuGiOh-Crimson-Crisis-Special-Edition.csv`](2009/YuGiOh-Crimson-Crisis-Special-Edition.csv) |
| [Gold Series 2009](https://yugioh.tradingcarddex.com/sets/gold-series-2009-card-list) | 15 | [`2009/YuGiOh-Gold-Series-2009.csv`](2009/YuGiOh-Gold-Series-2009.csv) |
| [Shonen Jump Championship 2009 Prize Card](https://yugioh.tradingcarddex.com/sets/shonen-jump-championship-2009-prize-card-card-list) | 1 | [`2009/YuGiOh-Shonen-Jump-Championship-2009-Prize-Card.csv`](2009/YuGiOh-Shonen-Jump-Championship-2009-Prize-Card.csv) |
| [Raging Battle Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/raging-battle-sneak-peek-participation-card-card-list) | 1 | [`2009/YuGiOh-Raging-Battle-Sneak-Peek-Participation-Card.csv`](2009/YuGiOh-Raging-Battle-Sneak-Peek-Participation-Card.csv) |
| [Raging Battle](https://yugioh.tradingcarddex.com/sets/raging-battle-card-list) | 45 | [`2009/YuGiOh-Raging-Battle.csv`](2009/YuGiOh-Raging-Battle.csv) |
| [Yu-Gi-Oh! 5D's Stardust Accelerator promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-stardust-accelerator-promotional-cards-card-list) | 4 | [`2009/YuGiOh-Yu-Gi-Oh-5Ds-Stardust-Accelerator-promotional-cards.csv`](2009/YuGiOh-Yu-Gi-Oh-5Ds-Stardust-Accelerator-promotional-cards.csv) |
| [Yu-Gi-Oh! 5D's Wheelie Breakers Promotional Cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-wheelie-breakers-promotional-cards-card-list) | 3 | [`2009/YuGiOh-Yu-Gi-Oh-5Ds-Wheelie-Breakers-Promotional-Cards.csv`](2009/YuGiOh-Yu-Gi-Oh-5Ds-Wheelie-Breakers-Promotional-Cards.csv) |
| [Yu-Gi-Oh! 5D's World Championship 2009: Stardust Accelerator promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-world-championship-2009-stardust-accelerator-promotional-cards-card-list) | 2 | [`2009/YuGiOh-Yu-Gi-Oh-5Ds-World-Championship-2009-Stardust-Accelerator-promotional-cards.csv`](2009/YuGiOh-Yu-Gi-Oh-5Ds-World-Championship-2009-Stardust-Accelerator-promotional-cards.csv) |
| [Shonen Jump Vol. 7, Issue 6 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-7-issue-6-promotional-card-card-list) | 1 | [`2009/YuGiOh-Shonen-Jump-Vol-7-Issue-6-promotional-card.csv`](2009/YuGiOh-Shonen-Jump-Vol-7-Issue-6-promotional-card.csv) |
| [Yu-Gi-Oh! GX Volume 3 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-3-promotional-card-card-list) | 1 | [`2009/YuGiOh-Yu-Gi-Oh-GX-Volume-3-promotional-card.csv`](2009/YuGiOh-Yu-Gi-Oh-GX-Volume-3-promotional-card.csv) |
| [Starter Deck: Yu-Gi-Oh! 5D's 2009](https://yugioh.tradingcarddex.com/sets/starter-deck-yu-gi-oh-5ds-2009-card-list) | 2 | [`2009/YuGiOh-Starter-Deck-Yu-Gi-Oh-5Ds-2009.csv`](2009/YuGiOh-Starter-Deck-Yu-Gi-Oh-5Ds-2009.csv) |
| [Yu-Gi-Oh! R Volume 1 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-r-volume-1-promotional-card-card-list) | 1 | [`2009/YuGiOh-Yu-Gi-Oh-R-Volume-1-promotional-card.csv`](2009/YuGiOh-Yu-Gi-Oh-R-Volume-1-promotional-card.csv) |
| [Duel Terminal - Preview Wave 2](https://yugioh.tradingcarddex.com/sets/duel-terminal-preview-wave-2-card-list) | 4 | [`2009/YuGiOh-Duel-Terminal-Preview-Wave-2.csv`](2009/YuGiOh-Duel-Terminal-Preview-Wave-2.csv) |
| [Raging Battle: Special Edition](https://yugioh.tradingcarddex.com/sets/raging-battle-special-edition-card-list) | 2 | [`2009/YuGiOh-Raging-Battle-Special-Edition.csv`](2009/YuGiOh-Raging-Battle-Special-Edition.csv) |
| [Duelist Pack: Yugi](https://yugioh.tradingcarddex.com/sets/duelist-pack-yugi-card-list) | 2 | [`2009/YuGiOh-Duelist-Pack-Yugi.csv`](2009/YuGiOh-Duelist-Pack-Yugi.csv) |
| [Retro Pack 2](https://yugioh.tradingcarddex.com/sets/retro-pack-2-card-list) | 1 | [`2009/YuGiOh-Retro-Pack-2.csv`](2009/YuGiOh-Retro-Pack-2.csv) |
| [Duelist League Demo 2010](https://yugioh.tradingcarddex.com/sets/duelist-league-demo-2010-card-list) | 5 | [`2009/YuGiOh-Duelist-League-Demo-2010.csv`](2009/YuGiOh-Duelist-League-Demo-2010.csv) |
| [Ancient Prophecy Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/ancient-prophecy-sneak-peek-participation-card-card-list) | 1 | [`2009/YuGiOh-Ancient-Prophecy-Sneak-Peek-Participation-Card.csv`](2009/YuGiOh-Ancient-Prophecy-Sneak-Peek-Participation-Card.csv) |
| [Duelist League 2010 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-2010-participation-cards-card-list) | 20 | [`2009/YuGiOh-Duelist-League-2010-participation-cards.csv`](2009/YuGiOh-Duelist-League-2010-participation-cards.csv) |
| [Turbo Pack: Booster One](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-one-card-list) | 21 | [`2009/YuGiOh-Turbo-Pack-Booster-One.csv`](2009/YuGiOh-Turbo-Pack-Booster-One.csv) |
| [Collectible Tins 2009 Wave 1](https://yugioh.tradingcarddex.com/sets/collectible-tins-2009-wave-1-card-list) | 1 | [`2009/YuGiOh-Collectible-Tins-2009-Wave-1.csv`](2009/YuGiOh-Collectible-Tins-2009-Wave-1.csv) |
| [Ancient Prophecy](https://yugioh.tradingcarddex.com/sets/ancient-prophecy-card-list) | 97 | [`2009/YuGiOh-Ancient-Prophecy.csv`](2009/YuGiOh-Ancient-Prophecy.csv) |
| [Shonen Jump Vol. 7, Issue 9 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-7-issue-9-promotional-card-card-list) | 1 | [`2009/YuGiOh-Shonen-Jump-Vol-7-Issue-9-promotional-card.csv`](2009/YuGiOh-Shonen-Jump-Vol-7-Issue-9-promotional-card.csv) |
| [Collectible Tins Exclusive 2009](https://yugioh.tradingcarddex.com/sets/collectible-tins-exclusive-2009-card-list) | 2 | [`2009/YuGiOh-Collectible-Tins-Exclusive-2009.csv`](2009/YuGiOh-Collectible-Tins-Exclusive-2009.csv) |
| [Ancient Prophecy: Special Edition](https://yugioh.tradingcarddex.com/sets/ancient-prophecy-special-edition-card-list) | 2 | [`2009/YuGiOh-Ancient-Prophecy-Special-Edition.csv`](2009/YuGiOh-Ancient-Prophecy-Special-Edition.csv) |
| [Warriors' Strike Structure Deck](https://yugioh.tradingcarddex.com/sets/warriors-strike-structure-deck-card-list) | 2 | [`2009/YuGiOh-Warriors-Strike-Structure-Deck.csv`](2009/YuGiOh-Warriors-Strike-Structure-Deck.csv) |
| [Duel Disk - Yusei Version](https://yugioh.tradingcarddex.com/sets/duel-disk-yusei-version-card-list) | 1 | [`2009/YuGiOh-Duel-Disk-Yusei-Version.csv`](2009/YuGiOh-Duel-Disk-Yusei-Version.csv) |
| [Shonen Jump Vol. 7, Issue 11 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-7-issue-11-promotional-card-card-list) | 1 | [`2009/YuGiOh-Shonen-Jump-Vol-7-Issue-11-promotional-card.csv`](2009/YuGiOh-Shonen-Jump-Vol-7-Issue-11-promotional-card.csv) |
| [Stardust Overdrive Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/stardust-overdrive-sneak-peek-participation-card-card-list) | 1 | [`2009/YuGiOh-Stardust-Overdrive-Sneak-Peek-Participation-Card.csv`](2009/YuGiOh-Stardust-Overdrive-Sneak-Peek-Participation-Card.csv) |
| [Collectible Tins 2009 Wave 2](https://yugioh.tradingcarddex.com/sets/collectible-tins-2009-wave-2-card-list) | 2 | [`2009/YuGiOh-Collectible-Tins-2009-Wave-2.csv`](2009/YuGiOh-Collectible-Tins-2009-Wave-2.csv) |
| [Hidden Arsenal](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-card-list) | 30 | [`2009/YuGiOh-Hidden-Arsenal.csv`](2009/YuGiOh-Hidden-Arsenal.csv) |
| [Stardust Overdrive](https://yugioh.tradingcarddex.com/sets/stardust-overdrive-card-list) | 41 | [`2009/YuGiOh-Stardust-Overdrive.csv`](2009/YuGiOh-Stardust-Overdrive.csv) |
| [Yu-Gi-Oh! 5D's Tag Force 4 promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-tag-force-4-promotional-cards-card-list) | 1 | [`2009/YuGiOh-Yu-Gi-Oh-5Ds-Tag-Force-4-promotional-cards.csv`](2009/YuGiOh-Yu-Gi-Oh-5Ds-Tag-Force-4-promotional-cards.csv) |
| [Stardust Overdrive: Special Edition](https://yugioh.tradingcarddex.com/sets/stardust-overdrive-special-edition-card-list) | 2 | [`2009/YuGiOh-Stardust-Overdrive-Special-Edition.csv`](2009/YuGiOh-Stardust-Overdrive-Special-Edition.csv) |

### 2010 (51 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Shonen Jump Vol. 8, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-8-issue-1-promotional-card-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-Vol-8-Issue-1-promotional-card.csv`](2010/YuGiOh-Shonen-Jump-Vol-8-Issue-1-promotional-card.csv) |
| [Twilight Edition](https://yugioh.tradingcarddex.com/sets/twilight-edition-card-list) | 1 | [`2010/YuGiOh-Twilight-Edition.csv`](2010/YuGiOh-Twilight-Edition.csv) |
| [Ultimate Edition](https://yugioh.tradingcarddex.com/sets/ultimate-edition-card-list) | 1 | [`2010/YuGiOh-Ultimate-Edition.csv`](2010/YuGiOh-Ultimate-Edition.csv) |
| [Yu-Gi-Oh! GX Volume 4 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-4-promotional-card-card-list) | 1 | [`2010/YuGiOh-Yu-Gi-Oh-GX-Volume-4-promotional-card.csv`](2010/YuGiOh-Yu-Gi-Oh-GX-Volume-4-promotional-card.csv) |
| [Turbo Pack: Booster Two](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-two-card-list) | 21 | [`2010/YuGiOh-Turbo-Pack-Booster-Two.csv`](2010/YuGiOh-Turbo-Pack-Booster-Two.csv) |
| [Duelist Pack: Yusei 2](https://yugioh.tradingcarddex.com/sets/duelist-pack-yusei-2-card-list) | 10 | [`2010/YuGiOh-Duelist-Pack-Yusei-2.csv`](2010/YuGiOh-Duelist-Pack-Yusei-2.csv) |
| [Duel Terminal 1](https://yugioh.tradingcarddex.com/sets/duel-terminal-1-card-list) | 52 | [`2010/YuGiOh-Duel-Terminal-1.csv`](2010/YuGiOh-Duel-Terminal-1.csv) |
| [Yu-Gi-Oh! R Volume 3 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-r-volume-3-promotional-card-card-list) | 1 | [`2010/YuGiOh-Yu-Gi-Oh-R-Volume-3-promotional-card.csv`](2010/YuGiOh-Yu-Gi-Oh-R-Volume-3-promotional-card.csv) |
| [Absolute Powerforce Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/absolute-powerforce-sneak-peek-participation-card-card-list) | 1 | [`2010/YuGiOh-Absolute-Powerforce-Sneak-Peek-Participation-Card.csv`](2010/YuGiOh-Absolute-Powerforce-Sneak-Peek-Participation-Card.csv) |
| [Absolute Powerforce](https://yugioh.tradingcarddex.com/sets/absolute-powerforce-card-list) | 99 | [`2010/YuGiOh-Absolute-Powerforce.csv`](2010/YuGiOh-Absolute-Powerforce.csv) |
| [Machina Mayhem Structure Deck](https://yugioh.tradingcarddex.com/sets/machina-mayhem-structure-deck-card-list) | 3 | [`2010/YuGiOh-Machina-Mayhem-Structure-Deck.csv`](2010/YuGiOh-Machina-Mayhem-Structure-Deck.csv) |
| [Yu-Gi-Oh! 5D's World Championship 2010: Reverse of Arcadia promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-world-championship-2010-reverse-of-arcadia-promotional-cards-card-list) | 1 | [`2010/YuGiOh-Yu-Gi-Oh-5Ds-World-Championship-2010-Reverse-of-Arcadia-promotional-cards.csv`](2010/YuGiOh-Yu-Gi-Oh-5Ds-World-Championship-2010-Reverse-of-Arcadia-promotional-cards.csv) |
| [Shonen Jump March 2010 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-march-2010-subscription-bonus-card-list) | 2 | [`2010/YuGiOh-Shonen-Jump-March-2010-subscription-bonus.csv`](2010/YuGiOh-Shonen-Jump-March-2010-subscription-bonus.csv) |
| [Shonen Jump Vol. 8, Issue 3 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-8-issue-3-promotional-card-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-Vol-8-Issue-3-promotional-card.csv`](2010/YuGiOh-Shonen-Jump-Vol-8-Issue-3-promotional-card.csv) |
| [Duelist Pack Collection Tin 2010](https://yugioh.tradingcarddex.com/sets/duelist-pack-collection-tin-2010-card-list) | 2 | [`2010/YuGiOh-Duelist-Pack-Collection-Tin-2010.csv`](2010/YuGiOh-Duelist-Pack-Collection-Tin-2010.csv) |
| [Absolute Powerforce: Special Edition](https://yugioh.tradingcarddex.com/sets/absolute-powerforce-special-edition-card-list) | 2 | [`2010/YuGiOh-Absolute-Powerforce-Special-Edition.csv`](2010/YuGiOh-Absolute-Powerforce-Special-Edition.csv) |
| [Duelist Pack: Kaiba](https://yugioh.tradingcarddex.com/sets/duelist-pack-kaiba-card-list) | 4 | [`2010/YuGiOh-Duelist-Pack-Kaiba.csv`](2010/YuGiOh-Duelist-Pack-Kaiba.csv) |
| [Yu-Gi-Oh! R Volume 4 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-r-volume-4-promotional-card-card-list) | 1 | [`2010/YuGiOh-Yu-Gi-Oh-R-Volume-4-promotional-card.csv`](2010/YuGiOh-Yu-Gi-Oh-R-Volume-4-promotional-card.csv) |
| [Shonen Jump May 2010 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-may-2010-subscription-bonus-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-May-2010-subscription-bonus.csv`](2010/YuGiOh-Shonen-Jump-May-2010-subscription-bonus.csv) |
| [Shonen Jump Vol. 8, Issue 5 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-8-issue-5-promotional-card-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-Vol-8-Issue-5-promotional-card.csv`](2010/YuGiOh-Shonen-Jump-Vol-8-Issue-5-promotional-card.csv) |
| [The Shining Darkness Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/the-shining-darkness-sneak-peek-participation-card-card-list) | 1 | [`2010/YuGiOh-The-Shining-Darkness-Sneak-Peek-Participation-Card.csv`](2010/YuGiOh-The-Shining-Darkness-Sneak-Peek-Participation-Card.csv) |
| [The Shining Darkness](https://yugioh.tradingcarddex.com/sets/the-shining-darkness-card-list) | 46 | [`2010/YuGiOh-The-Shining-Darkness.csv`](2010/YuGiOh-The-Shining-Darkness.csv) |
| [Yu-Gi-Oh! Championship Series 2010 Prize Cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2010-prize-cards-card-list) | 6 | [`2010/YuGiOh-Yu-Gi-Oh-Championship-Series-2010-Prize-Cards.csv`](2010/YuGiOh-Yu-Gi-Oh-Championship-Series-2010-Prize-Cards.csv) |
| [Duel Terminal 2](https://yugioh.tradingcarddex.com/sets/duel-terminal-2-card-list) | 58 | [`2010/YuGiOh-Duel-Terminal-2.csv`](2010/YuGiOh-Duel-Terminal-2.csv) |
| [Starter Deck: Duelist Toolbox](https://yugioh.tradingcarddex.com/sets/starter-deck-duelist-toolbox-card-list) | 3 | [`2010/YuGiOh-Starter-Deck-Duelist-Toolbox.csv`](2010/YuGiOh-Starter-Deck-Duelist-Toolbox.csv) |
| [Yu-Gi-Oh! R Volume 5 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-r-volume-5-promotional-card-card-list) | 1 | [`2010/YuGiOh-Yu-Gi-Oh-R-Volume-5-promotional-card.csv`](2010/YuGiOh-Yu-Gi-Oh-R-Volume-5-promotional-card.csv) |
| [Gold Series 3](https://yugioh.tradingcarddex.com/sets/gold-series-3-card-list) | 5 | [`2010/YuGiOh-Gold-Series-3.csv`](2010/YuGiOh-Gold-Series-3.csv) |
| [Shonen Jump Vol. 8, Issue 7 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-8-issue-7-promotional-card-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-Vol-8-Issue-7-promotional-card.csv`](2010/YuGiOh-Shonen-Jump-Vol-8-Issue-7-promotional-card.csv) |
| [Turbo Pack: Booster Three](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-three-card-list) | 21 | [`2010/YuGiOh-Turbo-Pack-Booster-Three.csv`](2010/YuGiOh-Turbo-Pack-Booster-Three.csv) |
| [Hidden Arsenal 2](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-2-card-list) | 60 | [`2010/YuGiOh-Hidden-Arsenal-2.csv`](2010/YuGiOh-Hidden-Arsenal-2.csv) |
| [Duelist Revolution Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/duelist-revolution-sneak-peek-participation-card-card-list) | 1 | [`2010/YuGiOh-Duelist-Revolution-Sneak-Peek-Participation-Card.csv`](2010/YuGiOh-Duelist-Revolution-Sneak-Peek-Participation-Card.csv) |
| [World Championship 2010 Card Pack](https://yugioh.tradingcarddex.com/sets/world-championship-2010-card-pack-card-list) | 7 | [`2010/YuGiOh-World-Championship-2010-Card-Pack.csv`](2010/YuGiOh-World-Championship-2010-Card-Pack.csv) |
| [Duelist Revolution](https://yugioh.tradingcarddex.com/sets/duelist-revolution-card-list) | 68 | [`2010/YuGiOh-Duelist-Revolution.csv`](2010/YuGiOh-Duelist-Revolution.csv) |
| [Collectible Tins 2010 Wave 1](https://yugioh.tradingcarddex.com/sets/collectible-tins-2010-wave-1-card-list) | 7 | [`2010/YuGiOh-Collectible-Tins-2010-Wave-1.csv`](2010/YuGiOh-Collectible-Tins-2010-Wave-1.csv) |
| [Shonen Jump Vol. 8, Issue 9 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-8-issue-9-promotional-card-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-Vol-8-Issue-9-promotional-card.csv`](2010/YuGiOh-Shonen-Jump-Vol-8-Issue-9-promotional-card.csv) |
| [Duelist Revolution: Special Edition](https://yugioh.tradingcarddex.com/sets/duelist-revolution-special-edition-card-list) | 2 | [`2010/YuGiOh-Duelist-Revolution-Special-Edition.csv`](2010/YuGiOh-Duelist-Revolution-Special-Edition.csv) |
| [Duel Terminal 3](https://yugioh.tradingcarddex.com/sets/duel-terminal-3-card-list) | 53 | [`2010/YuGiOh-Duel-Terminal-3.csv`](2010/YuGiOh-Duel-Terminal-3.csv) |
| [Legendary Collection](https://yugioh.tradingcarddex.com/sets/legendary-collection-card-list) | 3 | [`2010/YuGiOh-Legendary-Collection.csv`](2010/YuGiOh-Legendary-Collection.csv) |
| [Yu-Gi-Oh! GX Volume 5 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-5-promotional-card-card-list) | 1 | [`2010/YuGiOh-Yu-Gi-Oh-GX-Volume-5-promotional-card.csv`](2010/YuGiOh-Yu-Gi-Oh-GX-Volume-5-promotional-card.csv) |
| [Structure Deck: Marik (TCG)](https://yugioh.tradingcarddex.com/sets/structure-deck-marik-tcg-card-list) | 38 | [`2010/YuGiOh-Structure-Deck-Marik-TCG.csv`](2010/YuGiOh-Structure-Deck-Marik-TCG.csv) |
| [Yu-Gi-Oh! 5D's Tag Force 5 Promotional Cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-tag-force-5-promotional-cards-card-list) | 2 | [`2010/YuGiOh-Yu-Gi-Oh-5Ds-Tag-Force-5-Promotional-Cards.csv`](2010/YuGiOh-Yu-Gi-Oh-5Ds-Tag-Force-5-Promotional-Cards.csv) |
| [Shonen Jump Vol. 8, Issue 11 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-8-issue-11-promotional-card-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-Vol-8-Issue-11-promotional-card.csv`](2010/YuGiOh-Shonen-Jump-Vol-8-Issue-11-promotional-card.csv) |
| [Collectible Tins 2010 Wave 2](https://yugioh.tradingcarddex.com/sets/collectible-tins-2010-wave-2-card-list) | 4 | [`2010/YuGiOh-Collectible-Tins-2010-Wave-2.csv`](2010/YuGiOh-Collectible-Tins-2010-Wave-2.csv) |
| [Starstrike Blast Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/starstrike-blast-sneak-peek-participation-card-card-list) | 1 | [`2010/YuGiOh-Starstrike-Blast-Sneak-Peek-Participation-Card.csv`](2010/YuGiOh-Starstrike-Blast-Sneak-Peek-Participation-Card.csv) |
| [Starstrike Blast](https://yugioh.tradingcarddex.com/sets/starstrike-blast-card-list) | 45 | [`2010/YuGiOh-Starstrike-Blast.csv`](2010/YuGiOh-Starstrike-Blast.csv) |
| [Turbo Pack: Booster Four](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-four-card-list) | 1 | [`2010/YuGiOh-Turbo-Pack-Booster-Four.csv`](2010/YuGiOh-Turbo-Pack-Booster-Four.csv) |
| [X-Saber Power-Up](https://yugioh.tradingcarddex.com/sets/x-saber-power-up-card-list) | 1 | [`2010/YuGiOh-X-Saber-Power-Up.csv`](2010/YuGiOh-X-Saber-Power-Up.csv) |
| [Duelist League 2 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-2-participation-cards-card-list) | 21 | [`2010/YuGiOh-Duelist-League-2-participation-cards.csv`](2010/YuGiOh-Duelist-League-2-participation-cards.csv) |
| [Shonen Jump December 2010 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-december-2010-subscription-bonus-card-list) | 1 | [`2010/YuGiOh-Shonen-Jump-December-2010-subscription-bonus.csv`](2010/YuGiOh-Shonen-Jump-December-2010-subscription-bonus.csv) |
| [Hidden Arsenal 3](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-3-card-list) | 60 | [`2010/YuGiOh-Hidden-Arsenal-3.csv`](2010/YuGiOh-Hidden-Arsenal-3.csv) |
| [Yu-Gi-Oh! 5D's Duel Transer promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-duel-transer-promotional-cards-card-list) | 3 | [`2010/YuGiOh-Yu-Gi-Oh-5Ds-Duel-Transer-promotional-cards.csv`](2010/YuGiOh-Yu-Gi-Oh-5Ds-Duel-Transer-promotional-cards.csv) |

### 2011 (55 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Shonen Jump Scholastic Edition Vol. 9, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-scholastic-edition-vol-9-issue-1-promotional-card-card-list) | 1 | [`2011/YuGiOh-Shonen-Jump-Scholastic-Edition-Vol-9-Issue-1-promotional-card.csv`](2011/YuGiOh-Shonen-Jump-Scholastic-Edition-Vol-9-Issue-1-promotional-card.csv) |
| [Shonen Jump Vol. 9, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-9-issue-1-promotional-card-card-list) | 1 | [`2011/YuGiOh-Shonen-Jump-Vol-9-Issue-1-promotional-card.csv`](2011/YuGiOh-Shonen-Jump-Vol-9-Issue-1-promotional-card.csv) |
| [Duelist Pack: Yusei 3](https://yugioh.tradingcarddex.com/sets/duelist-pack-yusei-3-card-list) | 19 | [`2011/YuGiOh-Duelist-Pack-Yusei-3.csv`](2011/YuGiOh-Duelist-Pack-Yusei-3.csv) |
| [Duel Terminal 4](https://yugioh.tradingcarddex.com/sets/duel-terminal-4-card-list) | 58 | [`2011/YuGiOh-Duel-Terminal-4.csv`](2011/YuGiOh-Duel-Terminal-4.csv) |
| [Storm of Ragnarok Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/storm-of-ragnarok-sneak-peek-participation-card-card-list) | 1 | [`2011/YuGiOh-Storm-of-Ragnarok-Sneak-Peek-Participation-Card.csv`](2011/YuGiOh-Storm-of-Ragnarok-Sneak-Peek-Participation-Card.csv) |
| [Storm of Ragnarok](https://yugioh.tradingcarddex.com/sets/storm-of-ragnarok-card-list) | 27 | [`2011/YuGiOh-Storm-of-Ragnarok.csv`](2011/YuGiOh-Storm-of-Ragnarok.csv) |
| [Demo Pack](https://yugioh.tradingcarddex.com/sets/demo-pack-card-list) | 1 | [`2011/YuGiOh-Demo-Pack.csv`](2011/YuGiOh-Demo-Pack.csv) |
| [Yu-Gi-Oh! 3D Bonds Beyond Time Movie Pack](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-3d-bonds-beyond-time-movie-pack-card-list) | 4 | [`2011/YuGiOh-Yu-Gi-Oh-3D-Bonds-Beyond-Time-Movie-Pack.csv`](2011/YuGiOh-Yu-Gi-Oh-3D-Bonds-Beyond-Time-Movie-Pack.csv) |
| [Yu-Gi-Oh! 3D Bonds Beyond Time Theater distribution card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-3d-bonds-beyond-time-theater-distribution-card-card-list) | 1 | [`2011/YuGiOh-Yu-Gi-Oh-3D-Bonds-Beyond-Time-Theater-distribution-card.csv`](2011/YuGiOh-Yu-Gi-Oh-3D-Bonds-Beyond-Time-Theater-distribution-card.csv) |
| [Shonen Jump Vol. 9, Issue 3 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-9-issue-3-promotional-card-card-list) | 1 | [`2011/YuGiOh-Shonen-Jump-Vol-9-Issue-3-promotional-card.csv`](2011/YuGiOh-Shonen-Jump-Vol-9-Issue-3-promotional-card.csv) |
| [Yu-Gi-Oh! GX Volume 6 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-6-promotional-card-card-list) | 1 | [`2011/YuGiOh-Yu-Gi-Oh-GX-Volume-6-promotional-card.csv`](2011/YuGiOh-Yu-Gi-Oh-GX-Volume-6-promotional-card.csv) |
| [Dragunity Legion Structure Deck](https://yugioh.tradingcarddex.com/sets/dragunity-legion-structure-deck-card-list) | 15 | [`2011/YuGiOh-Dragunity-Legion-Structure-Deck.csv`](2011/YuGiOh-Dragunity-Legion-Structure-Deck.csv) |
| [Storm of Ragnarok: Special Edition](https://yugioh.tradingcarddex.com/sets/storm-of-ragnarok-special-edition-card-list) | 2 | [`2011/YuGiOh-Storm-of-Ragnarok-Special-Edition.csv`](2011/YuGiOh-Storm-of-Ragnarok-Special-Edition.csv) |
| [Duelist Pack Collection Tin 2011](https://yugioh.tradingcarddex.com/sets/duelist-pack-collection-tin-2011-card-list) | 2 | [`2011/YuGiOh-Duelist-Pack-Collection-Tin-2011.csv`](2011/YuGiOh-Duelist-Pack-Collection-Tin-2011.csv) |
| [Shonen Jump Vol. 9, Issue 4 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-9-issue-4-promotional-card-card-list) | 1 | [`2011/YuGiOh-Shonen-Jump-Vol-9-Issue-4-promotional-card.csv`](2011/YuGiOh-Shonen-Jump-Vol-9-Issue-4-promotional-card.csv) |
| [Turbo Pack: Booster Five](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-five-card-list) | 21 | [`2011/YuGiOh-Turbo-Pack-Booster-Five.csv`](2011/YuGiOh-Turbo-Pack-Booster-Five.csv) |
| [Hidden Arsenal 4: Trishula's Triumph](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-4-trishulas-triumph-card-list) | 60 | [`2011/YuGiOh-Hidden-Arsenal-4-Trishulas-Triumph.csv`](2011/YuGiOh-Hidden-Arsenal-4-Trishulas-Triumph.csv) |
| [Extreme Victory Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/extreme-victory-sneak-peek-participation-card-card-list) | 1 | [`2011/YuGiOh-Extreme-Victory-Sneak-Peek-Participation-Card.csv`](2011/YuGiOh-Extreme-Victory-Sneak-Peek-Participation-Card.csv) |
| [Yu-Gi-Oh! World Championship Qualifier National Championships 2011 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-qualifier-national-championships-2011-prize-cards-card-list) | 3 | [`2011/YuGiOh-Yu-Gi-Oh-World-Championship-Qualifier-National-Championships-2011-prize-cards.csv`](2011/YuGiOh-Yu-Gi-Oh-World-Championship-Qualifier-National-Championships-2011-prize-cards.csv) |
| [Extreme Victory](https://yugioh.tradingcarddex.com/sets/extreme-victory-card-list) | 81 | [`2011/YuGiOh-Extreme-Victory.csv`](2011/YuGiOh-Extreme-Victory.csv) |
| [Yu-Gi-Oh! 5D's World Championship 2011: Over the Nexus promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-world-championship-2011-over-the-nexus-promotional-cards-card-list) | 6 | [`2011/YuGiOh-Yu-Gi-Oh-5Ds-World-Championship-2011-Over-the-Nexus-promotional-cards.csv`](2011/YuGiOh-Yu-Gi-Oh-5Ds-World-Championship-2011-Over-the-Nexus-promotional-cards.csv) |
| [Duelist Pack: Crow](https://yugioh.tradingcarddex.com/sets/duelist-pack-crow-card-list) | 16 | [`2011/YuGiOh-Duelist-Pack-Crow.csv`](2011/YuGiOh-Duelist-Pack-Crow.csv) |
| [Duel Terminal 5](https://yugioh.tradingcarddex.com/sets/duel-terminal-5-card-list) | 2 | [`2011/YuGiOh-Duel-Terminal-5.csv`](2011/YuGiOh-Duel-Terminal-5.csv) |
| [Duel Terminal 5a](https://yugioh.tradingcarddex.com/sets/duel-terminal-5a-card-list) | 23 | [`2011/YuGiOh-Duel-Terminal-5a.csv`](2011/YuGiOh-Duel-Terminal-5a.csv) |
| [Duelist League 3 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-3-participation-cards-card-list) | 2 | [`2011/YuGiOh-Duelist-League-3-participation-cards.csv`](2011/YuGiOh-Duelist-League-3-participation-cards.csv) |
| [Shonen Jump June/July 2011 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-june-july-2011-subscription-bonus-card-list) | 2 | [`2011/YuGiOh-Shonen-Jump-June-July-2011-subscription-bonus.csv`](2011/YuGiOh-Shonen-Jump-June-July-2011-subscription-bonus.csv) |
| [Shonen Jump Vol. 9, Issue 6 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-9-issue-6-promotional-card-card-list) | 1 | [`2011/YuGiOh-Shonen-Jump-Vol-9-Issue-6-promotional-card.csv`](2011/YuGiOh-Shonen-Jump-Vol-9-Issue-6-promotional-card.csv) |
| [Lost Sanctuary Structure Deck](https://yugioh.tradingcarddex.com/sets/lost-sanctuary-structure-deck-card-list) | 4 | [`2011/YuGiOh-Lost-Sanctuary-Structure-Deck.csv`](2011/YuGiOh-Lost-Sanctuary-Structure-Deck.csv) |
| [Gold Series 4: Pyramids Edition](https://yugioh.tradingcarddex.com/sets/gold-series-4-pyramids-edition-card-list) | 12 | [`2011/YuGiOh-Gold-Series-4-Pyramids-Edition.csv`](2011/YuGiOh-Gold-Series-4-Pyramids-Edition.csv) |
| [Yu-Gi-Oh! 5D's Volume 1 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-1-promotional-card-card-list) | 1 | [`2011/YuGiOh-Yu-Gi-Oh-5Ds-Volume-1-promotional-card.csv`](2011/YuGiOh-Yu-Gi-Oh-5Ds-Volume-1-promotional-card.csv) |
| [Starter Deck: Dawn of the Xyz](https://yugioh.tradingcarddex.com/sets/starter-deck-dawn-of-the-xyz-card-list) | 8 | [`2011/YuGiOh-Starter-Deck-Dawn-of-the-Xyz.csv`](2011/YuGiOh-Starter-Deck-Dawn-of-the-Xyz.csv) |
| [Hidden Arsenal: Special Edition](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-special-edition-card-list) | 2 | [`2011/YuGiOh-Hidden-Arsenal-Special-Edition.csv`](2011/YuGiOh-Hidden-Arsenal-Special-Edition.csv) |
| [Yu-Gi-Oh! 3D Bonds Beyond Time DVD promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-3d-bonds-beyond-time-dvd-promotional-card-card-list) | 1 | [`2011/YuGiOh-Yu-Gi-Oh-3D-Bonds-Beyond-Time-DVD-promotional-card.csv`](2011/YuGiOh-Yu-Gi-Oh-3D-Bonds-Beyond-Time-DVD-promotional-card.csv) |
| [World Championship 2011 Card Pack](https://yugioh.tradingcarddex.com/sets/world-championship-2011-card-pack-card-list) | 20 | [`2011/YuGiOh-World-Championship-2011-Card-Pack.csv`](2011/YuGiOh-World-Championship-2011-Card-Pack.csv) |
| [Turbo Pack: Booster Six](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-six-card-list) | 21 | [`2011/YuGiOh-Turbo-Pack-Booster-Six.csv`](2011/YuGiOh-Turbo-Pack-Booster-Six.csv) |
| [Generation Force Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/generation-force-sneak-peek-participation-card-card-list) | 1 | [`2011/YuGiOh-Generation-Force-Sneak-Peek-Participation-Card.csv`](2011/YuGiOh-Generation-Force-Sneak-Peek-Participation-Card.csv) |
| [Yu-Gi-Oh! Championship Series 2011 Prize Card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2011-prize-card-card-list) | 1 | [`2011/YuGiOh-Yu-Gi-Oh-Championship-Series-2011-Prize-Card.csv`](2011/YuGiOh-Yu-Gi-Oh-Championship-Series-2011-Prize-Card.csv) |
| [Yu-Gi-Oh! GX Volume 9 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-9-promotional-card-card-list) | 1 | [`2011/YuGiOh-Yu-Gi-Oh-GX-Volume-9-promotional-card.csv`](2011/YuGiOh-Yu-Gi-Oh-GX-Volume-9-promotional-card.csv) |
| [Generation Force](https://yugioh.tradingcarddex.com/sets/generation-force-card-list) | 70 | [`2011/YuGiOh-Generation-Force.csv`](2011/YuGiOh-Generation-Force.csv) |
| [Yu-Gi-Oh! GX Volume 7 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-7-promotional-card-card-list) | 1 | [`2011/YuGiOh-Yu-Gi-Oh-GX-Volume-7-promotional-card.csv`](2011/YuGiOh-Yu-Gi-Oh-GX-Volume-7-promotional-card.csv) |
| [Collectible Tins 2011 Wave 1](https://yugioh.tradingcarddex.com/sets/collectible-tins-2011-wave-1-card-list) | 3 | [`2011/YuGiOh-Collectible-Tins-2011-Wave-1.csv`](2011/YuGiOh-Collectible-Tins-2011-Wave-1.csv) |
| [Shonen Jump Vol. 9, Issue 8 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-9-issue-8-promotional-card-card-list) | 1 | [`2011/YuGiOh-Shonen-Jump-Vol-9-Issue-8-promotional-card.csv`](2011/YuGiOh-Shonen-Jump-Vol-9-Issue-8-promotional-card.csv) |
| [Generation Force: Special Edition](https://yugioh.tradingcarddex.com/sets/generation-force-special-edition-card-list) | 1 | [`2011/YuGiOh-Generation-Force-Special-Edition.csv`](2011/YuGiOh-Generation-Force-Special-Edition.csv) |
| [Duel Terminal 5b](https://yugioh.tradingcarddex.com/sets/duel-terminal-5b-card-list) | 35 | [`2011/YuGiOh-Duel-Terminal-5b.csv`](2011/YuGiOh-Duel-Terminal-5b.csv) |
| [Legendary Collection 2: The Duel Academy Years](https://yugioh.tradingcarddex.com/sets/legendary-collection-2-the-duel-academy-years-card-list) | 3 | [`2011/YuGiOh-Legendary-Collection-2-The-Duel-Academy-Years.csv`](2011/YuGiOh-Legendary-Collection-2-The-Duel-Academy-Years.csv) |
| [Legendary Collection 2: The Duel Academy Years Mega Pack](https://yugioh.tradingcarddex.com/sets/legendary-collection-2-the-duel-academy-years-mega-pack-card-list) | 47 | [`2011/YuGiOh-Legendary-Collection-2-The-Duel-Academy-Years-Mega-Pack.csv`](2011/YuGiOh-Legendary-Collection-2-The-Duel-Academy-Years-Mega-Pack.csv) |
| [Gates of the Underworld Structure Deck](https://yugioh.tradingcarddex.com/sets/gates-of-the-underworld-structure-deck-card-list) | 8 | [`2011/YuGiOh-Gates-of-the-Underworld-Structure-Deck.csv`](2011/YuGiOh-Gates-of-the-Underworld-Structure-Deck.csv) |
| [Collectible Tins 2011 Wave 2](https://yugioh.tradingcarddex.com/sets/collectible-tins-2011-wave-2-card-list) | 5 | [`2011/YuGiOh-Collectible-Tins-2011-Wave-2.csv`](2011/YuGiOh-Collectible-Tins-2011-Wave-2.csv) |
| [Photon Shockwave Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/photon-shockwave-sneak-peek-participation-card-card-list) | 1 | [`2011/YuGiOh-Photon-Shockwave-Sneak-Peek-Participation-Card.csv`](2011/YuGiOh-Photon-Shockwave-Sneak-Peek-Participation-Card.csv) |
| [Photon Shockwave](https://yugioh.tradingcarddex.com/sets/photon-shockwave-card-list) | 58 | [`2011/YuGiOh-Photon-Shockwave.csv`](2011/YuGiOh-Photon-Shockwave.csv) |
| [Duelist League 13 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-13-participation-cards-card-list) | 20 | [`2011/YuGiOh-Duelist-League-13-participation-cards.csv`](2011/YuGiOh-Duelist-League-13-participation-cards.csv) |
| [Hidden Arsenal 5: Steelswarm Invasion](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-5-steelswarm-invasion-card-list) | 60 | [`2011/YuGiOh-Hidden-Arsenal-5-Steelswarm-Invasion.csv`](2011/YuGiOh-Hidden-Arsenal-5-Steelswarm-Invasion.csv) |
| [Shonen Jump December 2011 subscription bonus](https://yugioh.tradingcarddex.com/sets/shonen-jump-december-2011-subscription-bonus-card-list) | 2 | [`2011/YuGiOh-Shonen-Jump-December-2011-subscription-bonus.csv`](2011/YuGiOh-Shonen-Jump-December-2011-subscription-bonus.csv) |
| [Shonen Jump Vol. 9, Issue 10 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-9-issue-10-promotional-card-card-list) | 1 | [`2011/YuGiOh-Shonen-Jump-Vol-9-Issue-10-promotional-card.csv`](2011/YuGiOh-Shonen-Jump-Vol-9-Issue-10-promotional-card.csv) |
| [Samurai Assault](https://yugioh.tradingcarddex.com/sets/samurai-assault-card-list) | 1 | [`2011/YuGiOh-Samurai-Assault.csv`](2011/YuGiOh-Samurai-Assault.csv) |

### 2012 (50 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Shonen Jump Vol. 10, Issue 1 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-10-issue-1-promotional-card-card-list) | 1 | [`2012/YuGiOh-Shonen-Jump-Vol-10-Issue-1-promotional-card.csv`](2012/YuGiOh-Shonen-Jump-Vol-10-Issue-1-promotional-card.csv) |
| [Turbo Pack: Booster Seven](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-seven-card-list) | 21 | [`2012/YuGiOh-Turbo-Pack-Booster-Seven.csv`](2012/YuGiOh-Turbo-Pack-Booster-Seven.csv) |
| [Yu-Gi-Oh! GX Volume 8 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-gx-volume-8-promotional-card-card-list) | 1 | [`2012/YuGiOh-Yu-Gi-Oh-GX-Volume-8-promotional-card.csv`](2012/YuGiOh-Yu-Gi-Oh-GX-Volume-8-promotional-card.csv) |
| [Order of Chaos Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/order-of-chaos-sneak-peek-participation-card-card-list) | 1 | [`2012/YuGiOh-Order-of-Chaos-Sneak-Peek-Participation-Card.csv`](2012/YuGiOh-Order-of-Chaos-Sneak-Peek-Participation-Card.csv) |
| [Order of Chaos](https://yugioh.tradingcarddex.com/sets/order-of-chaos-card-list) | 66 | [`2012/YuGiOh-Order-of-Chaos.csv`](2012/YuGiOh-Order-of-Chaos.csv) |
| [Dragons Collide Structure Deck](https://yugioh.tradingcarddex.com/sets/dragons-collide-structure-deck-card-list) | 8 | [`2012/YuGiOh-Dragons-Collide-Structure-Deck.csv`](2012/YuGiOh-Dragons-Collide-Structure-Deck.csv) |
| [Duel Terminal 6](https://yugioh.tradingcarddex.com/sets/duel-terminal-6-card-list) | 1 | [`2012/YuGiOh-Duel-Terminal-6.csv`](2012/YuGiOh-Duel-Terminal-6.csv) |
| [Duel Terminal 6a](https://yugioh.tradingcarddex.com/sets/duel-terminal-6a-card-list) | 32 | [`2012/YuGiOh-Duel-Terminal-6a.csv`](2012/YuGiOh-Duel-Terminal-6a.csv) |
| [Yu-Gi-Oh! 5D's Volume 2 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-2-promotional-card-card-list) | 1 | [`2012/YuGiOh-Yu-Gi-Oh-5Ds-Volume-2-promotional-card.csv`](2012/YuGiOh-Yu-Gi-Oh-5Ds-Volume-2-promotional-card.csv) |
| [Ra Yellow Mega Pack](https://yugioh.tradingcarddex.com/sets/ra-yellow-mega-pack-card-list) | 113 | [`2012/YuGiOh-Ra-Yellow-Mega-Pack.csv`](2012/YuGiOh-Ra-Yellow-Mega-Pack.csv) |
| [Shonen Jump Vol. 10, Issue 3 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-10-issue-3-promotional-card-card-list) | 1 | [`2012/YuGiOh-Shonen-Jump-Vol-10-Issue-3-promotional-card.csv`](2012/YuGiOh-Shonen-Jump-Vol-10-Issue-3-promotional-card.csv) |
| [Order of Chaos: Special Edition](https://yugioh.tradingcarddex.com/sets/order-of-chaos-special-edition-card-list) | 2 | [`2012/YuGiOh-Order-of-Chaos-Special-Edition.csv`](2012/YuGiOh-Order-of-Chaos-Special-Edition.csv) |
| [Premium Collection Tin](https://yugioh.tradingcarddex.com/sets/premium-collection-tin-card-list) | 14 | [`2012/YuGiOh-Premium-Collection-Tin.csv`](2012/YuGiOh-Premium-Collection-Tin.csv) |
| [Hidden Arsenal 5: Steelswarm Invasion: Special Edition](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-5-steelswarm-invasion-special-edition-card-list) | 2 | [`2012/YuGiOh-Hidden-Arsenal-5-Steelswarm-Invasion-Special-Edition.csv`](2012/YuGiOh-Hidden-Arsenal-5-Steelswarm-Invasion-Special-Edition.csv) |
| [Shonen Jump Vol. 10, Issue 4 promotional card](https://yugioh.tradingcarddex.com/sets/shonen-jump-vol-10-issue-4-promotional-card-card-list) | 1 | [`2012/YuGiOh-Shonen-Jump-Vol-10-Issue-4-promotional-card.csv`](2012/YuGiOh-Shonen-Jump-Vol-10-Issue-4-promotional-card.csv) |
| [Starter Deck: Xyz Symphony](https://yugioh.tradingcarddex.com/sets/starter-deck-xyz-symphony-card-list) | 43 | [`2012/YuGiOh-Starter-Deck-Xyz-Symphony.csv`](2012/YuGiOh-Starter-Deck-Xyz-Symphony.csv) |
| [Galactic Overlord Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/galactic-overlord-sneak-peek-participation-card-card-list) | 1 | [`2012/YuGiOh-Galactic-Overlord-Sneak-Peek-Participation-Card.csv`](2012/YuGiOh-Galactic-Overlord-Sneak-Peek-Participation-Card.csv) |
| [Galactic Overlord](https://yugioh.tradingcarddex.com/sets/galactic-overlord-card-list) | 80 | [`2012/YuGiOh-Galactic-Overlord.csv`](2012/YuGiOh-Galactic-Overlord.csv) |
| [Battle Pack: Epic Dawn](https://yugioh.tradingcarddex.com/sets/battle-pack-epic-dawn-card-list) | 85 | [`2012/YuGiOh-Battle-Pack-Epic-Dawn.csv`](2012/YuGiOh-Battle-Pack-Epic-Dawn.csv) |
| [Duel Terminal 6b](https://yugioh.tradingcarddex.com/sets/duel-terminal-6b-card-list) | 30 | [`2012/YuGiOh-Duel-Terminal-6b.csv`](2012/YuGiOh-Duel-Terminal-6b.csv) |
| [Battle Pack Tournament Prize Cards](https://yugioh.tradingcarddex.com/sets/battle-pack-tournament-prize-cards-card-list) | 16 | [`2012/YuGiOh-Battle-Pack-Tournament-Prize-Cards.csv`](2012/YuGiOh-Battle-Pack-Tournament-Prize-Cards.csv) |
| [Weekly Shonen Jump Alpha April 2012 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-alpha-april-2012-membership-promotional-card-card-list) | 1 | [`2012/YuGiOh-Weekly-Shonen-Jump-Alpha-April-2012-membership-promotional-card.csv`](2012/YuGiOh-Weekly-Shonen-Jump-Alpha-April-2012-membership-promotional-card.csv) |
| [Duelist League 14 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-14-participation-cards-card-list) | 3 | [`2012/YuGiOh-Duelist-League-14-participation-cards.csv`](2012/YuGiOh-Duelist-League-14-participation-cards.csv) |
| [Turbo Pack: Booster Eight](https://yugioh.tradingcarddex.com/sets/turbo-pack-booster-eight-card-list) | 21 | [`2012/YuGiOh-Turbo-Pack-Booster-Eight.csv`](2012/YuGiOh-Turbo-Pack-Booster-Eight.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 1 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-1-promotional-card-card-list) | 1 | [`2012/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-1-promotional-card.csv`](2012/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-1-promotional-card.csv) |
| [Gold Series: Haunted Mine](https://yugioh.tradingcarddex.com/sets/gold-series-haunted-mine-card-list) | 5 | [`2012/YuGiOh-Gold-Series-Haunted-Mine.csv`](2012/YuGiOh-Gold-Series-Haunted-Mine.csv) |
| [Ra Yellow Mega Pack: Special Edition](https://yugioh.tradingcarddex.com/sets/ra-yellow-mega-pack-special-edition-card-list) | 1 | [`2012/YuGiOh-Ra-Yellow-Mega-Pack-Special-Edition.csv`](2012/YuGiOh-Ra-Yellow-Mega-Pack-Special-Edition.csv) |
| [Samurai Warlords Structure Deck](https://yugioh.tradingcarddex.com/sets/samurai-warlords-structure-deck-card-list) | 9 | [`2012/YuGiOh-Samurai-Warlords-Structure-Deck.csv`](2012/YuGiOh-Samurai-Warlords-Structure-Deck.csv) |
| [Hidden Arsenal 6: Omega Xyz](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-6-omega-xyz-card-list) | 60 | [`2012/YuGiOh-Hidden-Arsenal-6-Omega-Xyz.csv`](2012/YuGiOh-Hidden-Arsenal-6-Omega-Xyz.csv) |
| [Collectible Tins 2012 Wave 1](https://yugioh.tradingcarddex.com/sets/collectible-tins-2012-wave-1-card-list) | 9 | [`2012/YuGiOh-Collectible-Tins-2012-Wave-1.csv`](2012/YuGiOh-Collectible-Tins-2012-Wave-1.csv) |
| [Return of the Duelist Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/return-of-the-duelist-sneak-peek-participation-card-card-list) | 1 | [`2012/YuGiOh-Return-of-the-Duelist-Sneak-Peek-Participation-Card.csv`](2012/YuGiOh-Return-of-the-Duelist-Sneak-Peek-Participation-Card.csv) |
| [Return of the Duelist](https://yugioh.tradingcarddex.com/sets/return-of-the-duelist-card-list) | 56 | [`2012/YuGiOh-Return-of-the-Duelist.csv`](2012/YuGiOh-Return-of-the-Duelist.csv) |
| [Weekly Shonen Jump Alpha July 2012 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-alpha-july-2012-membership-promotional-card-card-list) | 1 | [`2012/YuGiOh-Weekly-Shonen-Jump-Alpha-July-2012-membership-promotional-card.csv`](2012/YuGiOh-Weekly-Shonen-Jump-Alpha-July-2012-membership-promotional-card.csv) |
| [Yu-Gi-Oh! Championship Series 2012 Prize Card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2012-prize-card-card-list) | 2 | [`2012/YuGiOh-Yu-Gi-Oh-Championship-Series-2012-Prize-Card.csv`](2012/YuGiOh-Yu-Gi-Oh-Championship-Series-2012-Prize-Card.csv) |
| [Return of the Duelist: Special Edition](https://yugioh.tradingcarddex.com/sets/return-of-the-duelist-special-edition-card-list) | 2 | [`2012/YuGiOh-Return-of-the-Duelist-Special-Edition.csv`](2012/YuGiOh-Return-of-the-Duelist-Special-Edition.csv) |
| [Legendary Collection 3: Yugi's World](https://yugioh.tradingcarddex.com/sets/legendary-collection-3-yugis-world-card-list) | 4 | [`2012/YuGiOh-Legendary-Collection-3-Yugis-World.csv`](2012/YuGiOh-Legendary-Collection-3-Yugis-World.csv) |
| [Duel Terminal 7](https://yugioh.tradingcarddex.com/sets/duel-terminal-7-card-list) | 1 | [`2012/YuGiOh-Duel-Terminal-7.csv`](2012/YuGiOh-Duel-Terminal-7.csv) |
| [Duel Terminal 7a](https://yugioh.tradingcarddex.com/sets/duel-terminal-7a-card-list) | 36 | [`2012/YuGiOh-Duel-Terminal-7a.csv`](2012/YuGiOh-Duel-Terminal-7a.csv) |
| [Legendary Collection 3: Yugi's World Mega Pack](https://yugioh.tradingcarddex.com/sets/legendary-collection-3-yugis-world-mega-pack-card-list) | 35 | [`2012/YuGiOh-Legendary-Collection-3-Yugis-World-Mega-Pack.csv`](2012/YuGiOh-Legendary-Collection-3-Yugis-World-Mega-Pack.csv) |
| [Yu-Gi-Oh! 5D's Volume 3 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-3-promotional-card-card-list) | 1 | [`2012/YuGiOh-Yu-Gi-Oh-5Ds-Volume-3-promotional-card.csv`](2012/YuGiOh-Yu-Gi-Oh-5Ds-Volume-3-promotional-card.csv) |
| [Realm of the Sea Emperor Structure Deck](https://yugioh.tradingcarddex.com/sets/realm-of-the-sea-emperor-structure-deck-card-list) | 2 | [`2012/YuGiOh-Realm-of-the-Sea-Emperor-Structure-Deck.csv`](2012/YuGiOh-Realm-of-the-Sea-Emperor-Structure-Deck.csv) |
| [Weekly Shonen Jump Alpha September 2012 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-alpha-september-2012-membership-promotional-card-card-list) | 1 | [`2012/YuGiOh-Weekly-Shonen-Jump-Alpha-September-2012-membership-promotional-card.csv`](2012/YuGiOh-Weekly-Shonen-Jump-Alpha-September-2012-membership-promotional-card.csv) |
| [Collectible Tins 2012 Wave 2](https://yugioh.tradingcarddex.com/sets/collectible-tins-2012-wave-2-card-list) | 5 | [`2012/YuGiOh-Collectible-Tins-2012-Wave-2.csv`](2012/YuGiOh-Collectible-Tins-2012-Wave-2.csv) |
| [Abyss Rising Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/abyss-rising-sneak-peek-participation-card-card-list) | 1 | [`2012/YuGiOh-Abyss-Rising-Sneak-Peek-Participation-Card.csv`](2012/YuGiOh-Abyss-Rising-Sneak-Peek-Participation-Card.csv) |
| [Abyss Rising](https://yugioh.tradingcarddex.com/sets/abyss-rising-card-list) | 95 | [`2012/YuGiOh-Abyss-Rising.csv`](2012/YuGiOh-Abyss-Rising.csv) |
| [Astral Pack One](https://yugioh.tradingcarddex.com/sets/astral-pack-one-card-list) | 21 | [`2012/YuGiOh-Astral-Pack-One.csv`](2012/YuGiOh-Astral-Pack-One.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 2 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-2-promotional-card-card-list) | 1 | [`2012/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-2-promotional-card.csv`](2012/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-2-promotional-card.csv) |
| [Abyss Rising: Special Edition](https://yugioh.tradingcarddex.com/sets/abyss-rising-special-edition-card-list) | 2 | [`2012/YuGiOh-Abyss-Rising-Special-Edition.csv`](2012/YuGiOh-Abyss-Rising-Special-Edition.csv) |
| [Duelist League 15 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-15-participation-cards-card-list) | 3 | [`2012/YuGiOh-Duelist-League-15-participation-cards.csv`](2012/YuGiOh-Duelist-League-15-participation-cards.csv) |
| [Weekly Shonen Jump Alpha December 2012 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-alpha-december-2012-membership-promotional-card-card-list) | 1 | [`2012/YuGiOh-Weekly-Shonen-Jump-Alpha-December-2012-membership-promotional-card.csv`](2012/YuGiOh-Weekly-Shonen-Jump-Alpha-December-2012-membership-promotional-card.csv) |

### 2013 (39 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Collectible Tins 2012 Wave 2.5](https://yugioh.tradingcarddex.com/sets/collectible-tins-2012-wave-25-card-list) | 5 | [`2013/YuGiOh-Collectible-Tins-2012-Wave-2-5.csv`](2013/YuGiOh-Collectible-Tins-2012-Wave-2-5.csv) |
| [Cosmo Blazer Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/cosmo-blazer-sneak-peek-participation-card-card-list) | 1 | [`2013/YuGiOh-Cosmo-Blazer-Sneak-Peek-Participation-Card.csv`](2013/YuGiOh-Cosmo-Blazer-Sneak-Peek-Participation-Card.csv) |
| [Cosmo Blazer](https://yugioh.tradingcarddex.com/sets/cosmo-blazer-card-list) | 69 | [`2013/YuGiOh-Cosmo-Blazer.csv`](2013/YuGiOh-Cosmo-Blazer.csv) |
| [Duel Terminal 7b](https://yugioh.tradingcarddex.com/sets/duel-terminal-7b-card-list) | 35 | [`2013/YuGiOh-Duel-Terminal-7b.csv`](2013/YuGiOh-Duel-Terminal-7b.csv) |
| [Onslaught of the Fire Kings Structure Deck](https://yugioh.tradingcarddex.com/sets/onslaught-of-the-fire-kings-structure-deck-card-list) | 6 | [`2013/YuGiOh-Onslaught-of-the-Fire-Kings-Structure-Deck.csv`](2013/YuGiOh-Onslaught-of-the-Fire-Kings-Structure-Deck.csv) |
| [Star Pack 2013](https://yugioh.tradingcarddex.com/sets/star-pack-2013-card-list) | 3 | [`2013/YuGiOh-Star-Pack-2013.csv`](2013/YuGiOh-Star-Pack-2013.csv) |
| [Weekly Shonen Jump March 2013 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-march-2013-membership-promotional-card-card-list) | 1 | [`2013/YuGiOh-Weekly-Shonen-Jump-March-2013-membership-promotional-card.csv`](2013/YuGiOh-Weekly-Shonen-Jump-March-2013-membership-promotional-card.csv) |
| [Cosmo Blazer: Special Edition](https://yugioh.tradingcarddex.com/sets/cosmo-blazer-special-edition-card-list) | 2 | [`2013/YuGiOh-Cosmo-Blazer-Special-Edition.csv`](2013/YuGiOh-Cosmo-Blazer-Special-Edition.csv) |
| [Yu-Gi-Oh! 5D's Volume 4 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-4-promotional-card-card-list) | 1 | [`2013/YuGiOh-Yu-Gi-Oh-5Ds-Volume-4-promotional-card.csv`](2013/YuGiOh-Yu-Gi-Oh-5Ds-Volume-4-promotional-card.csv) |
| [Astral Pack Two](https://yugioh.tradingcarddex.com/sets/astral-pack-two-card-list) | 21 | [`2013/YuGiOh-Astral-Pack-Two.csv`](2013/YuGiOh-Astral-Pack-Two.csv) |
| [Hidden Arsenal 7: Knight of Stars](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-7-knight-of-stars-card-list) | 70 | [`2013/YuGiOh-Hidden-Arsenal-7-Knight-of-Stars.csv`](2013/YuGiOh-Hidden-Arsenal-7-Knight-of-Stars.csv) |
| [Lord of the Tachyon Galaxy Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/lord-of-the-tachyon-galaxy-sneak-peek-participation-card-card-list) | 1 | [`2013/YuGiOh-Lord-of-the-Tachyon-Galaxy-Sneak-Peek-Participation-Card.csv`](2013/YuGiOh-Lord-of-the-Tachyon-Galaxy-Sneak-Peek-Participation-Card.csv) |
| [Lord of the Tachyon Galaxy](https://yugioh.tradingcarddex.com/sets/lord-of-the-tachyon-galaxy-card-list) | 28 | [`2013/YuGiOh-Lord-of-the-Tachyon-Galaxy.csv`](2013/YuGiOh-Lord-of-the-Tachyon-Galaxy.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 3 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-3-promotional-card-card-list) | 1 | [`2013/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-3-promotional-card.csv`](2013/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-3-promotional-card.csv) |
| [Super Starter Power-Up Pack](https://yugioh.tradingcarddex.com/sets/super-starter-power-up-pack-card-list) | 3 | [`2013/YuGiOh-Super-Starter-Power-Up-Pack.csv`](2013/YuGiOh-Super-Starter-Power-Up-Pack.csv) |
| [Super Starter: V for Victory](https://yugioh.tradingcarddex.com/sets/super-starter-v-for-victory-card-list) | 3 | [`2013/YuGiOh-Super-Starter-V-for-Victory.csv`](2013/YuGiOh-Super-Starter-V-for-Victory.csv) |
| [Battle Pack 2: War of the Giants](https://yugioh.tradingcarddex.com/sets/battle-pack-2-war-of-the-giants-card-list) | 152 | [`2013/YuGiOh-Battle-Pack-2-War-of-the-Giants.csv`](2013/YuGiOh-Battle-Pack-2-War-of-the-Giants.csv) |
| [Duelist League 16 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-16-participation-cards-card-list) | 10 | [`2013/YuGiOh-Duelist-League-16-participation-cards.csv`](2013/YuGiOh-Duelist-League-16-participation-cards.csv) |
| [Weekly Shonen Jump July 2013 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-july-2013-membership-promotional-card-card-list) | 1 | [`2013/YuGiOh-Weekly-Shonen-Jump-July-2013-membership-promotional-card.csv`](2013/YuGiOh-Weekly-Shonen-Jump-July-2013-membership-promotional-card.csv) |
| [Number Hunters](https://yugioh.tradingcarddex.com/sets/number-hunters-card-list) | 40 | [`2013/YuGiOh-Number-Hunters.csv`](2013/YuGiOh-Number-Hunters.csv) |
| [Judgment of the Light Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/judgment-of-the-light-sneak-peek-participation-card-card-list) | 1 | [`2013/YuGiOh-Judgment-of-the-Light-Sneak-Peek-Participation-Card.csv`](2013/YuGiOh-Judgment-of-the-Light-Sneak-Peek-Participation-Card.csv) |
| [Judgment of the Light](https://yugioh.tradingcarddex.com/sets/judgment-of-the-light-card-list) | 33 | [`2013/YuGiOh-Judgment-of-the-Light.csv`](2013/YuGiOh-Judgment-of-the-Light.csv) |
| [2013 Collectible Tins Wave 1](https://yugioh.tradingcarddex.com/sets/2013-collectible-tins-wave-1-card-list) | 9 | [`2013/YuGiOh-2013-Collectible-Tins-Wave-1.csv`](2013/YuGiOh-2013-Collectible-Tins-Wave-1.csv) |
| [Yu-Gi-Oh! Championship Series 2013 Prize Card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2013-prize-card-card-list) | 2 | [`2013/YuGiOh-Yu-Gi-Oh-Championship-Series-2013-Prize-Card.csv`](2013/YuGiOh-Yu-Gi-Oh-Championship-Series-2013-Prize-Card.csv) |
| [Saga of Blue-Eyes White Dragon Structure Deck](https://yugioh.tradingcarddex.com/sets/saga-of-blue-eyes-white-dragon-structure-deck-card-list) | 40 | [`2013/YuGiOh-Saga-of-Blue-Eyes-White-Dragon-Structure-Deck.csv`](2013/YuGiOh-Saga-of-Blue-Eyes-White-Dragon-Structure-Deck.csv) |
| [Astral Pack Three](https://yugioh.tradingcarddex.com/sets/astral-pack-three-card-list) | 23 | [`2013/YuGiOh-Astral-Pack-Three.csv`](2013/YuGiOh-Astral-Pack-Three.csv) |
| [Judgment of the Light: Deluxe Edition](https://yugioh.tradingcarddex.com/sets/judgment-of-the-light-deluxe-edition-card-list) | 1 | [`2013/YuGiOh-Judgment-of-the-Light-Deluxe-Edition.csv`](2013/YuGiOh-Judgment-of-the-Light-Deluxe-Edition.csv) |
| [Legendary Collection 4: Joey's World](https://yugioh.tradingcarddex.com/sets/legendary-collection-4-joeys-world-card-list) | 3 | [`2013/YuGiOh-Legendary-Collection-4-Joeys-World.csv`](2013/YuGiOh-Legendary-Collection-4-Joeys-World.csv) |
| [Legendary Collection 4: Joey's World Mega Pack](https://yugioh.tradingcarddex.com/sets/legendary-collection-4-joeys-world-mega-pack-card-list) | 62 | [`2013/YuGiOh-Legendary-Collection-4-Joeys-World-Mega-Pack.csv`](2013/YuGiOh-Legendary-Collection-4-Joeys-World-Mega-Pack.csv) |
| [Weekly Shonen Jump September 2013 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-september-2013-membership-promotional-card-card-list) | 1 | [`2013/YuGiOh-Weekly-Shonen-Jump-September-2013-membership-promotional-card.csv`](2013/YuGiOh-Weekly-Shonen-Jump-September-2013-membership-promotional-card.csv) |
| [Shadow Specters Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/shadow-specters-sneak-peek-participation-card-card-list) | 1 | [`2013/YuGiOh-Shadow-Specters-Sneak-Peek-Participation-Card.csv`](2013/YuGiOh-Shadow-Specters-Sneak-Peek-Participation-Card.csv) |
| [Yu-Gi-Oh! 5D's Volume 5 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-5-promotional-card-card-list) | 1 | [`2013/YuGiOh-Yu-Gi-Oh-5Ds-Volume-5-promotional-card.csv`](2013/YuGiOh-Yu-Gi-Oh-5Ds-Volume-5-promotional-card.csv) |
| [Shadow Specters](https://yugioh.tradingcarddex.com/sets/shadow-specters-card-list) | 25 | [`2013/YuGiOh-Shadow-Specters.csv`](2013/YuGiOh-Shadow-Specters.csv) |
| [2013 Collectible Tins Wave 2](https://yugioh.tradingcarddex.com/sets/2013-collectible-tins-wave-2-card-list) | 9 | [`2013/YuGiOh-2013-Collectible-Tins-Wave-2.csv`](2013/YuGiOh-2013-Collectible-Tins-Wave-2.csv) |
| [Starter Deck: Kaiba Reloaded](https://yugioh.tradingcarddex.com/sets/starter-deck-kaiba-reloaded-card-list) | 49 | [`2013/YuGiOh-Starter-Deck-Kaiba-Reloaded.csv`](2013/YuGiOh-Starter-Deck-Kaiba-Reloaded.csv) |
| [Starter Deck: Yugi Reloaded](https://yugioh.tradingcarddex.com/sets/starter-deck-yugi-reloaded-card-list) | 47 | [`2013/YuGiOh-Starter-Deck-Yugi-Reloaded.csv`](2013/YuGiOh-Starter-Deck-Yugi-Reloaded.csv) |
| [Duelist League 17 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-17-participation-cards-card-list) | 2 | [`2013/YuGiOh-Duelist-League-17-participation-cards.csv`](2013/YuGiOh-Duelist-League-17-participation-cards.csv) |
| [Shadow Specters: Special Edition](https://yugioh.tradingcarddex.com/sets/shadow-specters-special-edition-card-list) | 2 | [`2013/YuGiOh-Shadow-Specters-Special-Edition.csv`](2013/YuGiOh-Shadow-Specters-Special-Edition.csv) |
| [Weekly Shonen Jump December 2013 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-december-2013-membership-promotional-card-card-list) | 1 | [`2013/YuGiOh-Weekly-Shonen-Jump-December-2013-membership-promotional-card.csv`](2013/YuGiOh-Weekly-Shonen-Jump-December-2013-membership-promotional-card.csv) |

### 2014 (42 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Primal Origin Plus](https://yugioh.tradingcarddex.com/sets/primal-origin-plus-card-list) | 1 | [`2014/YuGiOh-Primal-Origin-Plus.csv`](2014/YuGiOh-Primal-Origin-Plus.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 4 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-4-promotional-card-card-list) | 1 | [`2014/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-4-promotional-card.csv`](2014/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-4-promotional-card.csv) |
| [War of the Giants Reinforcements](https://yugioh.tradingcarddex.com/sets/war-of-the-giants-reinforcements-card-list) | 1 | [`2014/YuGiOh-War-of-the-Giants-Reinforcements.csv`](2014/YuGiOh-War-of-the-Giants-Reinforcements.csv) |
| [War of the Giants: Round 2](https://yugioh.tradingcarddex.com/sets/war-of-the-giants-round-2-card-list) | 103 | [`2014/YuGiOh-War-of-the-Giants-Round-2.csv`](2014/YuGiOh-War-of-the-Giants-Round-2.csv) |
| [Legacy of the Valiant Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/legacy-of-the-valiant-sneak-peek-participation-card-card-list) | 1 | [`2014/YuGiOh-Legacy-of-the-Valiant-Sneak-Peek-Participation-Card.csv`](2014/YuGiOh-Legacy-of-the-Valiant-Sneak-Peek-Participation-Card.csv) |
| [Legacy of the Valiant](https://yugioh.tradingcarddex.com/sets/legacy-of-the-valiant-card-list) | 32 | [`2014/YuGiOh-Legacy-of-the-Valiant.csv`](2014/YuGiOh-Legacy-of-the-Valiant.csv) |
| [Cyber Dragon Revolution Structure Deck](https://yugioh.tradingcarddex.com/sets/cyber-dragon-revolution-structure-deck-card-list) | 18 | [`2014/YuGiOh-Cyber-Dragon-Revolution-Structure-Deck.csv`](2014/YuGiOh-Cyber-Dragon-Revolution-Structure-Deck.csv) |
| [Astral Pack Four](https://yugioh.tradingcarddex.com/sets/astral-pack-four-card-list) | 19 | [`2014/YuGiOh-Astral-Pack-Four.csv`](2014/YuGiOh-Astral-Pack-Four.csv) |
| [Star Pack 2014](https://yugioh.tradingcarddex.com/sets/star-pack-2014-card-list) | 6 | [`2014/YuGiOh-Star-Pack-2014.csv`](2014/YuGiOh-Star-Pack-2014.csv) |
| [Legacy of the Valiant: Deluxe Edition](https://yugioh.tradingcarddex.com/sets/legacy-of-the-valiant-deluxe-edition-card-list) | 4 | [`2014/YuGiOh-Legacy-of-the-Valiant-Deluxe-Edition.csv`](2014/YuGiOh-Legacy-of-the-Valiant-Deluxe-Edition.csv) |
| [Weekly Shonen Jump March 2014 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-march-2014-membership-promotional-card-card-list) | 1 | [`2014/YuGiOh-Weekly-Shonen-Jump-March-2014-membership-promotional-card.csv`](2014/YuGiOh-Weekly-Shonen-Jump-March-2014-membership-promotional-card.csv) |
| [Premium Gold](https://yugioh.tradingcarddex.com/sets/premium-gold-card-list) | 17 | [`2014/YuGiOh-Premium-Gold.csv`](2014/YuGiOh-Premium-Gold.csv) |
| [Fire Fists: Special Edition](https://yugioh.tradingcarddex.com/sets/fire-fists-special-edition-card-list) | 1 | [`2014/YuGiOh-Fire-Fists-Special-Edition.csv`](2014/YuGiOh-Fire-Fists-Special-Edition.csv) |
| [Dragons of Legend](https://yugioh.tradingcarddex.com/sets/dragons-of-legend-card-list) | 47 | [`2014/YuGiOh-Dragons-of-Legend.csv`](2014/YuGiOh-Dragons-of-Legend.csv) |
| [Primal Origin Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/primal-origin-sneak-peek-participation-card-card-list) | 1 | [`2014/YuGiOh-Primal-Origin-Sneak-Peek-Participation-Card.csv`](2014/YuGiOh-Primal-Origin-Sneak-Peek-Participation-Card.csv) |
| [Primal Origin](https://yugioh.tradingcarddex.com/sets/primal-origin-card-list) | 28 | [`2014/YuGiOh-Primal-Origin.csv`](2014/YuGiOh-Primal-Origin.csv) |
| [Primal Origin: Deluxe Edition](https://yugioh.tradingcarddex.com/sets/primal-origin-deluxe-edition-card-list) | 4 | [`2014/YuGiOh-Primal-Origin-Deluxe-Edition.csv`](2014/YuGiOh-Primal-Origin-Deluxe-Edition.csv) |
| [Yu-Gi-Oh! ZEXAL World Duel Carnival promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-world-duel-carnival-promotional-cards-card-list) | 3 | [`2014/YuGiOh-Yu-Gi-Oh-ZEXAL-World-Duel-Carnival-promotional-cards.csv`](2014/YuGiOh-Yu-Gi-Oh-ZEXAL-World-Duel-Carnival-promotional-cards.csv) |
| [Duelist League 18 participation cards](https://yugioh.tradingcarddex.com/sets/duelist-league-18-participation-cards-card-list) | 5 | [`2014/YuGiOh-Duelist-League-18-participation-cards.csv`](2014/YuGiOh-Duelist-League-18-participation-cards.csv) |
| [Realm of Light Structure Deck](https://yugioh.tradingcarddex.com/sets/realm-of-light-structure-deck-card-list) | 4 | [`2014/YuGiOh-Realm-of-Light-Structure-Deck.csv`](2014/YuGiOh-Realm-of-Light-Structure-Deck.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 5 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-5-promotional-card-card-list) | 1 | [`2014/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-5-promotional-card.csv`](2014/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-5-promotional-card.csv) |
| [Space-Time Showdown Power-Up Pack](https://yugioh.tradingcarddex.com/sets/space-time-showdown-power-up-pack-card-list) | 15 | [`2014/YuGiOh-Space-Time-Showdown-Power-Up-Pack.csv`](2014/YuGiOh-Space-Time-Showdown-Power-Up-Pack.csv) |
| [Super Starter: Space-Time Showdown](https://yugioh.tradingcarddex.com/sets/super-starter-space-time-showdown-card-list) | 9 | [`2014/YuGiOh-Super-Starter-Space-Time-Showdown.csv`](2014/YuGiOh-Super-Starter-Space-Time-Showdown.csv) |
| [Astral Pack Five](https://yugioh.tradingcarddex.com/sets/astral-pack-five-card-list) | 14 | [`2014/YuGiOh-Astral-Pack-Five.csv`](2014/YuGiOh-Astral-Pack-Five.csv) |
| [Battle Pack 3: Monster League](https://yugioh.tradingcarddex.com/sets/battle-pack-3-monster-league-card-list) | 151 | [`2014/YuGiOh-Battle-Pack-3-Monster-League.csv`](2014/YuGiOh-Battle-Pack-3-Monster-League.csv) |
| [Duelist Alliance Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/duelist-alliance-sneak-peek-participation-card-card-list) | 1 | [`2014/YuGiOh-Duelist-Alliance-Sneak-Peek-Participation-Card.csv`](2014/YuGiOh-Duelist-Alliance-Sneak-Peek-Participation-Card.csv) |
| [Duelist Alliance](https://yugioh.tradingcarddex.com/sets/duelist-alliance-card-list) | 26 | [`2014/YuGiOh-Duelist-Alliance.csv`](2014/YuGiOh-Duelist-Alliance.csv) |
| [Weekly Shonen Jump August 2014 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-august-2014-membership-promotional-card-card-list) | 1 | [`2014/YuGiOh-Weekly-Shonen-Jump-August-2014-membership-promotional-card.csv`](2014/YuGiOh-Weekly-Shonen-Jump-August-2014-membership-promotional-card.csv) |
| [2014 Mega-Tin Mega Pack](https://yugioh.tradingcarddex.com/sets/2014-mega-tin-mega-pack-card-list) | 245 | [`2014/YuGiOh-2014-Mega-Tin-Mega-Pack.csv`](2014/YuGiOh-2014-Mega-Tin-Mega-Pack.csv) |
| [2014 Mega-Tins](https://yugioh.tradingcarddex.com/sets/2014-mega-tins-card-list) | 4 | [`2014/YuGiOh-2014-Mega-Tins.csv`](2014/YuGiOh-2014-Mega-Tins.csv) |
| [Yu-Gi-Oh! 5D's Volume 6 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-6-promotional-card-card-list) | 1 | [`2014/YuGiOh-Yu-Gi-Oh-5Ds-Volume-6-promotional-card.csv`](2014/YuGiOh-Yu-Gi-Oh-5Ds-Volume-6-promotional-card.csv) |
| [Yu-Gi-Oh! Championship Series 2014 Prize Card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2014-prize-card-card-list) | 2 | [`2014/YuGiOh-Yu-Gi-Oh-Championship-Series-2014-Prize-Card.csv`](2014/YuGiOh-Yu-Gi-Oh-Championship-Series-2014-Prize-Card.csv) |
| [Weekly Shonen Jump November 2014 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-november-2014-membership-promotional-card-card-list) | 1 | [`2014/YuGiOh-Weekly-Shonen-Jump-November-2014-membership-promotional-card.csv`](2014/YuGiOh-Weekly-Shonen-Jump-November-2014-membership-promotional-card.csv) |
| [Geargia Rampage Structure Deck](https://yugioh.tradingcarddex.com/sets/geargia-rampage-structure-deck-card-list) | 8 | [`2014/YuGiOh-Geargia-Rampage-Structure-Deck.csv`](2014/YuGiOh-Geargia-Rampage-Structure-Deck.csv) |
| [Legendary Collection 5D's](https://yugioh.tradingcarddex.com/sets/legendary-collection-5ds-card-list) | 4 | [`2014/YuGiOh-Legendary-Collection-5Ds.csv`](2014/YuGiOh-Legendary-Collection-5Ds.csv) |
| [Legendary Collection 5D's Mega Pack](https://yugioh.tradingcarddex.com/sets/legendary-collection-5ds-mega-pack-card-list) | 73 | [`2014/YuGiOh-Legendary-Collection-5Ds-Mega-Pack.csv`](2014/YuGiOh-Legendary-Collection-5Ds-Mega-Pack.csv) |
| [The New Challengers Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/the-new-challengers-sneak-peek-participation-card-card-list) | 1 | [`2014/YuGiOh-The-New-Challengers-Sneak-Peek-Participation-Card.csv`](2014/YuGiOh-The-New-Challengers-Sneak-Peek-Participation-Card.csv) |
| [The New Challengers](https://yugioh.tradingcarddex.com/sets/the-new-challengers-card-list) | 15 | [`2014/YuGiOh-The-New-Challengers.csv`](2014/YuGiOh-The-New-Challengers.csv) |
| [Noble Knights of the Round Table Box Set](https://yugioh.tradingcarddex.com/sets/noble-knights-of-the-round-table-box-set-card-list) | 10 | [`2014/YuGiOh-Noble-Knights-of-the-Round-Table-Box-Set.csv`](2014/YuGiOh-Noble-Knights-of-the-Round-Table-Box-Set.csv) |
| [Noble Knights of the Round Table Power-Up Pack](https://yugioh.tradingcarddex.com/sets/noble-knights-of-the-round-table-power-up-pack-card-list) | 6 | [`2014/YuGiOh-Noble-Knights-of-the-Round-Table-Power-Up-Pack.csv`](2014/YuGiOh-Noble-Knights-of-the-Round-Table-Power-Up-Pack.csv) |
| [The New Challengers: Super Edition](https://yugioh.tradingcarddex.com/sets/the-new-challengers-super-edition-card-list) | 14 | [`2014/YuGiOh-The-New-Challengers-Super-Edition.csv`](2014/YuGiOh-The-New-Challengers-Super-Edition.csv) |
| [Astral Pack Six](https://yugioh.tradingcarddex.com/sets/astral-pack-six-card-list) | 18 | [`2014/YuGiOh-Astral-Pack-Six.csv`](2014/YuGiOh-Astral-Pack-Six.csv) |

### 2015 (39 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Secrets of Eternity Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/secrets-of-eternity-sneak-peek-participation-card-card-list) | 1 | [`2015/YuGiOh-Secrets-of-Eternity-Sneak-Peek-Participation-Card.csv`](2015/YuGiOh-Secrets-of-Eternity-Sneak-Peek-Participation-Card.csv) |
| [Secrets of Eternity](https://yugioh.tradingcarddex.com/sets/secrets-of-eternity-card-list) | 30 | [`2015/YuGiOh-Secrets-of-Eternity.csv`](2015/YuGiOh-Secrets-of-Eternity.csv) |
| [HERO Strike Structure Deck](https://yugioh.tradingcarddex.com/sets/hero-strike-structure-deck-card-list) | 10 | [`2015/YuGiOh-HERO-Strike-Structure-Deck.csv`](2015/YuGiOh-HERO-Strike-Structure-Deck.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 6 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-6-promotional-card-card-list) | 1 | [`2015/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-6-promotional-card.csv`](2015/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-6-promotional-card.csv) |
| [The Secret Forces](https://yugioh.tradingcarddex.com/sets/the-secret-forces-card-list) | 14 | [`2015/YuGiOh-The-Secret-Forces.csv`](2015/YuGiOh-The-Secret-Forces.csv) |
| [Weekly Shonen Jump February 2015 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-february-2015-membership-promotional-card-card-list) | 1 | [`2015/YuGiOh-Weekly-Shonen-Jump-February-2015-membership-promotional-card.csv`](2015/YuGiOh-Weekly-Shonen-Jump-February-2015-membership-promotional-card.csv) |
| [Secrets of Eternity: Super Edition](https://yugioh.tradingcarddex.com/sets/secrets-of-eternity-super-edition-card-list) | 14 | [`2015/YuGiOh-Secrets-of-Eternity-Super-Edition.csv`](2015/YuGiOh-Secrets-of-Eternity-Super-Edition.csv) |
| [Yu-Gi-Oh! 5D's Volume 7 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-7-promotional-card-card-list) | 1 | [`2015/YuGiOh-Yu-Gi-Oh-5Ds-Volume-7-promotional-card.csv`](2015/YuGiOh-Yu-Gi-Oh-5Ds-Volume-7-promotional-card.csv) |
| [Premium Gold: Return of the Bling](https://yugioh.tradingcarddex.com/sets/premium-gold-return-of-the-bling-card-list) | 11 | [`2015/YuGiOh-Premium-Gold-Return-of-the-Bling.csv`](2015/YuGiOh-Premium-Gold-Return-of-the-Bling.csv) |
| [Demo Deck 2015](https://yugioh.tradingcarddex.com/sets/demo-deck-2015-card-list) | 4 | [`2015/YuGiOh-Demo-Deck-2015.csv`](2015/YuGiOh-Demo-Deck-2015.csv) |
| [World Superstars](https://yugioh.tradingcarddex.com/sets/world-superstars-card-list) | 24 | [`2015/YuGiOh-World-Superstars.csv`](2015/YuGiOh-World-Superstars.csv) |
| [Weekly Shonen Jump April 2015 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-april-2015-membership-promotional-card-card-list) | 1 | [`2015/YuGiOh-Weekly-Shonen-Jump-April-2015-membership-promotional-card.csv`](2015/YuGiOh-Weekly-Shonen-Jump-April-2015-membership-promotional-card.csv) |
| [Crossed Souls Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/crossed-souls-sneak-peek-participation-card-card-list) | 1 | [`2015/YuGiOh-Crossed-Souls-Sneak-Peek-Participation-Card.csv`](2015/YuGiOh-Crossed-Souls-Sneak-Peek-Participation-Card.csv) |
| [Crossed Souls](https://yugioh.tradingcarddex.com/sets/crossed-souls-card-list) | 45 | [`2015/YuGiOh-Crossed-Souls.csv`](2015/YuGiOh-Crossed-Souls.csv) |
| [2-Player Starter Deck: Yuya & Declan](https://yugioh.tradingcarddex.com/sets/2-player-starter-deck-yuya-and-declan-card-list) | 40 | [`2015/YuGiOh-2-Player-Starter-Deck-Yuya-and-Declan.csv`](2015/YuGiOh-2-Player-Starter-Deck-Yuya-and-Declan.csv) |
| [Dark Legion Starter Deck](https://yugioh.tradingcarddex.com/sets/dark-legion-starter-deck-card-list) | 5 | [`2015/YuGiOh-Dark-Legion-Starter-Deck.csv`](2015/YuGiOh-Dark-Legion-Starter-Deck.csv) |
| [Saber Force Starter Deck](https://yugioh.tradingcarddex.com/sets/saber-force-starter-deck-card-list) | 28 | [`2015/YuGiOh-Saber-Force-Starter-Deck.csv`](2015/YuGiOh-Saber-Force-Starter-Deck.csv) |
| [Astral Pack Seven](https://yugioh.tradingcarddex.com/sets/astral-pack-seven-card-list) | 21 | [`2015/YuGiOh-Astral-Pack-Seven.csv`](2015/YuGiOh-Astral-Pack-Seven.csv) |
| [Star Pack ARC-V](https://yugioh.tradingcarddex.com/sets/star-pack-arc-v-card-list) | 1 | [`2015/YuGiOh-Star-Pack-ARC-V.csv`](2015/YuGiOh-Star-Pack-ARC-V.csv) |
| [Duelist Pack: Battle City](https://yugioh.tradingcarddex.com/sets/duelist-pack-battle-city-card-list) | 4 | [`2015/YuGiOh-Duelist-Pack-Battle-City.csv`](2015/YuGiOh-Duelist-Pack-Battle-City.csv) |
| [Weekly Shonen Jump July 2015 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-july-2015-membership-promotional-card-card-list) | 1 | [`2015/YuGiOh-Weekly-Shonen-Jump-July-2015-membership-promotional-card.csv`](2015/YuGiOh-Weekly-Shonen-Jump-July-2015-membership-promotional-card.csv) |
| [Crossed Souls: Advance Edition](https://yugioh.tradingcarddex.com/sets/crossed-souls-advance-edition-card-list) | 4 | [`2015/YuGiOh-Crossed-Souls-Advance-Edition.csv`](2015/YuGiOh-Crossed-Souls-Advance-Edition.csv) |
| [Dragons of Legend 2](https://yugioh.tradingcarddex.com/sets/dragons-of-legend-2-card-list) | 44 | [`2015/YuGiOh-Dragons-of-Legend-2.csv`](2015/YuGiOh-Dragons-of-Legend-2.csv) |
| [Clash of Rebellions Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/clash-of-rebellions-sneak-peek-participation-card-card-list) | 1 | [`2015/YuGiOh-Clash-of-Rebellions-Sneak-Peek-Participation-Card.csv`](2015/YuGiOh-Clash-of-Rebellions-Sneak-Peek-Participation-Card.csv) |
| [Clash of Rebellions](https://yugioh.tradingcarddex.com/sets/clash-of-rebellions-card-list) | 28 | [`2015/YuGiOh-Clash-of-Rebellions.csv`](2015/YuGiOh-Clash-of-Rebellions.csv) |
| [Synchron Extreme Structure Deck](https://yugioh.tradingcarddex.com/sets/synchron-extreme-structure-deck-card-list) | 3 | [`2015/YuGiOh-Synchron-Extreme-Structure-Deck.csv`](2015/YuGiOh-Synchron-Extreme-Structure-Deck.csv) |
| [Yu-Gi-Oh! Championship Series 2015 Prize Card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2015-prize-card-card-list) | 2 | [`2015/YuGiOh-Yu-Gi-Oh-Championship-Series-2015-Prize-Card.csv`](2015/YuGiOh-Yu-Gi-Oh-Championship-Series-2015-Prize-Card.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 7 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-7-promotional-card-card-list) | 1 | [`2015/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-7-promotional-card.csv`](2015/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-7-promotional-card.csv) |
| [2015 Mega-Tin Mega Pack](https://yugioh.tradingcarddex.com/sets/2015-mega-tin-mega-pack-card-list) | 247 | [`2015/YuGiOh-2015-Mega-Tin-Mega-Pack.csv`](2015/YuGiOh-2015-Mega-Tin-Mega-Pack.csv) |
| [2015 Mega-Tins](https://yugioh.tradingcarddex.com/sets/2015-mega-tins-card-list) | 5 | [`2015/YuGiOh-2015-Mega-Tins.csv`](2015/YuGiOh-2015-Mega-Tins.csv) |
| [High-Speed Riders](https://yugioh.tradingcarddex.com/sets/high-speed-riders-card-list) | 24 | [`2015/YuGiOh-High-Speed-Riders.csv`](2015/YuGiOh-High-Speed-Riders.csv) |
| [Yu-Gi-Oh! 5D's volume 8 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-8-promotional-card-card-list) | 1 | [`2015/YuGiOh-Yu-Gi-Oh-5Ds-volume-8-promotional-card.csv`](2015/YuGiOh-Yu-Gi-Oh-5Ds-volume-8-promotional-card.csv) |
| [Weekly Shonen Jump October 2015 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-october-2015-membership-promotional-card-card-list) | 1 | [`2015/YuGiOh-Weekly-Shonen-Jump-October-2015-membership-promotional-card.csv`](2015/YuGiOh-Weekly-Shonen-Jump-October-2015-membership-promotional-card.csv) |
| [Astral Pack Eight](https://yugioh.tradingcarddex.com/sets/astral-pack-eight-card-list) | 18 | [`2015/YuGiOh-Astral-Pack-Eight.csv`](2015/YuGiOh-Astral-Pack-Eight.csv) |
| [Dimension of Chaos Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/dimension-of-chaos-sneak-peek-participation-card-card-list) | 1 | [`2015/YuGiOh-Dimension-of-Chaos-Sneak-Peek-Participation-Card.csv`](2015/YuGiOh-Dimension-of-Chaos-Sneak-Peek-Participation-Card.csv) |
| [Dimension of Chaos](https://yugioh.tradingcarddex.com/sets/dimension-of-chaos-card-list) | 30 | [`2015/YuGiOh-Dimension-of-Chaos.csv`](2015/YuGiOh-Dimension-of-Chaos.csv) |
| [Master of Pendulum Structure Deck](https://yugioh.tradingcarddex.com/sets/master-of-pendulum-structure-deck-card-list) | 7 | [`2015/YuGiOh-Master-of-Pendulum-Structure-Deck.csv`](2015/YuGiOh-Master-of-Pendulum-Structure-Deck.csv) |
| [Dimension of Chaos: Special Edition](https://yugioh.tradingcarddex.com/sets/dimension-of-chaos-special-edition-card-list) | 4 | [`2015/YuGiOh-Dimension-of-Chaos-Special-Edition.csv`](2015/YuGiOh-Dimension-of-Chaos-Special-Edition.csv) |
| [Clash of Rebellions: Special Edition](https://yugioh.tradingcarddex.com/sets/clash-of-rebellions-special-edition-card-list) | 1 | [`2015/YuGiOh-Clash-of-Rebellions-Special-Edition.csv`](2015/YuGiOh-Clash-of-Rebellions-Special-Edition.csv) |

### 2016 (41 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Breakers of Shadow Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/breakers-of-shadow-sneak-peek-participation-card-list) | 1 | [`2016/YuGiOh-Breakers-of-Shadow-Sneak-Peek-Participation-Card.csv`](2016/YuGiOh-Breakers-of-Shadow-Sneak-Peek-Participation-Card.csv) |
| [Breakers of Shadow](https://yugioh.tradingcarddex.com/sets/breakers-of-shadow-card-list) | 28 | [`2016/YuGiOh-Breakers-of-Shadow.csv`](2016/YuGiOh-Breakers-of-Shadow.csv) |
| [Demo Deck 2016](https://yugioh.tradingcarddex.com/sets/demo-deck-2016-card-list) | 5 | [`2016/YuGiOh-Demo-Deck-2016.csv`](2016/YuGiOh-Demo-Deck-2016.csv) |
| [Weekly Shonen Jump January 2016 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-january-2016-membership-promotional-card-card-list) | 1 | [`2016/YuGiOh-Weekly-Shonen-Jump-January-2016-membership-promotional-card.csv`](2016/YuGiOh-Weekly-Shonen-Jump-January-2016-membership-promotional-card.csv) |
| [Emperor of Darkness Structure Deck](https://yugioh.tradingcarddex.com/sets/emperor-of-darkness-structure-deck-card-list) | 12 | [`2016/YuGiOh-Emperor-of-Darkness-Structure-Deck.csv`](2016/YuGiOh-Emperor-of-Darkness-Structure-Deck.csv) |
| [WSJ Jump Pack Spring 2016 promotional card](https://yugioh.tradingcarddex.com/sets/wsj-jump-pack-spring-2016-promotional-card-card-list) | 1 | [`2016/YuGiOh-WSJ-Jump-Pack-Spring-2016-promotional-card.csv`](2016/YuGiOh-WSJ-Jump-Pack-Spring-2016-promotional-card.csv) |
| [Wing Raiders](https://yugioh.tradingcarddex.com/sets/wing-raiders-card-list) | 10 | [`2016/YuGiOh-Wing-Raiders.csv`](2016/YuGiOh-Wing-Raiders.csv) |
| [Breakers of Shadow: Special Edition](https://yugioh.tradingcarddex.com/sets/breakers-of-shadow-special-edition-card-list) | 2 | [`2016/YuGiOh-Breakers-of-Shadow-Special-Edition.csv`](2016/YuGiOh-Breakers-of-Shadow-Special-Edition.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 8 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-8-promotional-card-card-list) | 1 | [`2016/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-8-promotional-card.csv`](2016/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-8-promotional-card.csv) |
| [Premium Gold: Infinite Gold](https://yugioh.tradingcarddex.com/sets/premium-gold-infinite-gold-card-list) | 22 | [`2016/YuGiOh-Premium-Gold-Infinite-Gold.csv`](2016/YuGiOh-Premium-Gold-Infinite-Gold.csv) |
| [OTS Tournament Pack 1](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-1-card-list) | 3 | [`2016/YuGiOh-OTS-Tournament-Pack-1.csv`](2016/YuGiOh-OTS-Tournament-Pack-1.csv) |
| [Yu-Gi-Oh! 5D's Volume 9 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-5ds-volume-9-promotional-card-card-list) | 1 | [`2016/YuGiOh-Yu-Gi-Oh-5Ds-Volume-9-promotional-card.csv`](2016/YuGiOh-Yu-Gi-Oh-5Ds-Volume-9-promotional-card.csv) |
| [Millennium Pack](https://yugioh.tradingcarddex.com/sets/millennium-pack-card-list) | 4 | [`2016/YuGiOh-Millennium-Pack.csv`](2016/YuGiOh-Millennium-Pack.csv) |
| [Weekly Shonen Jump April 2016 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-april-2016-membership-promotional-card-card-list) | 1 | [`2016/YuGiOh-Weekly-Shonen-Jump-April-2016-membership-promotional-card.csv`](2016/YuGiOh-Weekly-Shonen-Jump-April-2016-membership-promotional-card.csv) |
| [Shining Victories Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/shining-victories-sneak-peek-participation-card-card-list) | 1 | [`2016/YuGiOh-Shining-Victories-Sneak-Peek-Participation-Card.csv`](2016/YuGiOh-Shining-Victories-Sneak-Peek-Participation-Card.csv) |
| [Shining Victories](https://yugioh.tradingcarddex.com/sets/shining-victories-card-list) | 22 | [`2016/YuGiOh-Shining-Victories.csv`](2016/YuGiOh-Shining-Victories.csv) |
| [Starter Deck: Yuya](https://yugioh.tradingcarddex.com/sets/starter-deck-yuya-card-list) | 11 | [`2016/YuGiOh-Starter-Deck-Yuya.csv`](2016/YuGiOh-Starter-Deck-Yuya.csv) |
| [Shining Victories: Special Edition](https://yugioh.tradingcarddex.com/sets/shining-victories-special-edition-card-list) | 1 | [`2016/YuGiOh-Shining-Victories-Special-Edition.csv`](2016/YuGiOh-Shining-Victories-Special-Edition.csv) |
| [WSJ Jump Pack Fall 2016 promotional card](https://yugioh.tradingcarddex.com/sets/wsj-jump-pack-fall-2016-promotional-card-card-list) | 1 | [`2016/YuGiOh-WSJ-Jump-Pack-Fall-2016-promotional-card.csv`](2016/YuGiOh-WSJ-Jump-Pack-Fall-2016-promotional-card.csv) |
| [Weekly Shonen Jump July 2016 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-july-2016-membership-promotional-card-card-list) | 1 | [`2016/YuGiOh-Weekly-Shonen-Jump-July-2016-membership-promotional-card.csv`](2016/YuGiOh-Weekly-Shonen-Jump-July-2016-membership-promotional-card.csv) |
| [Rise of the True Dragons Structure Deck](https://yugioh.tradingcarddex.com/sets/rise-of-the-true-dragons-structure-deck-card-list) | 5 | [`2016/YuGiOh-Rise-of-the-True-Dragons-Structure-Deck.csv`](2016/YuGiOh-Rise-of-the-True-Dragons-Structure-Deck.csv) |
| [OTS Tournament Pack 2](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-2-card-list) | 5 | [`2016/YuGiOh-OTS-Tournament-Pack-2.csv`](2016/YuGiOh-OTS-Tournament-Pack-2.csv) |
| [Yu-Gi-Oh! The Dark Side of Dimensions Movie Pack](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-the-dark-side-of-dimensions-movie-pack-card-list) | 44 | [`2016/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack.csv`](2016/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack.csv) |
| [The Dark Illusion Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/the-dark-illusion-sneak-peek-participation-card-card-list) | 1 | [`2016/YuGiOh-The-Dark-Illusion-Sneak-Peek-Participation-Card.csv`](2016/YuGiOh-The-Dark-Illusion-Sneak-Peek-Participation-Card.csv) |
| [The Dark Illusion](https://yugioh.tradingcarddex.com/sets/the-dark-illusion-card-list) | 17 | [`2016/YuGiOh-The-Dark-Illusion.csv`](2016/YuGiOh-The-Dark-Illusion.csv) |
| [Dragons of Legend: Unleashed](https://yugioh.tradingcarddex.com/sets/dragons-of-legend-unleashed-card-list) | 73 | [`2016/YuGiOh-Dragons-of-Legend-Unleashed.csv`](2016/YuGiOh-Dragons-of-Legend-Unleashed.csv) |
| [Yu-Gi-Oh! Championship Series 2016 Prize Card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2016-prize-card-card-list) | 2 | [`2016/YuGiOh-Yu-Gi-Oh-Championship-Series-2016-Prize-Card.csv`](2016/YuGiOh-Yu-Gi-Oh-Championship-Series-2016-Prize-Card.csv) |
| [2016 Mega-Tin Mega Pack](https://yugioh.tradingcarddex.com/sets/2016-mega-tin-mega-pack-card-list) | 237 | [`2016/YuGiOh-2016-Mega-Tin-Mega-Pack.csv`](2016/YuGiOh-2016-Mega-Tin-Mega-Pack.csv) |
| [2016 Mega-Tins](https://yugioh.tradingcarddex.com/sets/2016-mega-tins-card-list) | 12 | [`2016/YuGiOh-2016-Mega-Tins.csv`](2016/YuGiOh-2016-Mega-Tins.csv) |
| [Yu-Gi-Oh! ZEXAL Volume 9 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-zexal-volume-9-promotional-card-card-list) | 1 | [`2016/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-9-promotional-card.csv`](2016/YuGiOh-Yu-Gi-Oh-ZEXAL-Volume-9-promotional-card.csv) |
| [Duelist Pack: Rivals of the Pharaoh](https://yugioh.tradingcarddex.com/sets/duelist-pack-rivals-of-the-pharaoh-card-list) | 14 | [`2016/YuGiOh-Duelist-Pack-Rivals-of-the-Pharaoh.csv`](2016/YuGiOh-Duelist-Pack-Rivals-of-the-Pharaoh.csv) |
| [The Dark Illusion: Special Edition](https://yugioh.tradingcarddex.com/sets/the-dark-illusion-special-edition-card-list) | 4 | [`2016/YuGiOh-The-Dark-Illusion-Special-Edition.csv`](2016/YuGiOh-The-Dark-Illusion-Special-Edition.csv) |
| [Legendary Decks II](https://yugioh.tradingcarddex.com/sets/legendary-decks-ii-card-list) | 7 | [`2016/YuGiOh-Legendary-Decks-II.csv`](2016/YuGiOh-Legendary-Decks-II.csv) |
| [Weekly Shonen Jump October 2016 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-october-2016-membership-promotional-card-card-list) | 1 | [`2016/YuGiOh-Weekly-Shonen-Jump-October-2016-membership-promotional-card.csv`](2016/YuGiOh-Weekly-Shonen-Jump-October-2016-membership-promotional-card.csv) |
| [Structure Deck: Seto Kaiba](https://yugioh.tradingcarddex.com/sets/structure-deck-seto-kaiba-card-list) | 1 | [`2016/YuGiOh-Structure-Deck-Seto-Kaiba.csv`](2016/YuGiOh-Structure-Deck-Seto-Kaiba.csv) |
| [Structure Deck: Yugi Muto](https://yugioh.tradingcarddex.com/sets/structure-deck-yugi-muto-card-list) | 5 | [`2016/YuGiOh-Structure-Deck-Yugi-Muto.csv`](2016/YuGiOh-Structure-Deck-Yugi-Muto.csv) |
| [Invasion: Vengeance Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/invasion-vengeance-sneak-peek-participation-card-card-list) | 1 | [`2016/YuGiOh-Invasion-Vengeance-Sneak-Peek-Participation-Card.csv`](2016/YuGiOh-Invasion-Vengeance-Sneak-Peek-Participation-Card.csv) |
| [Invasion: Vengeance](https://yugioh.tradingcarddex.com/sets/invasion-vengeance-card-list) | 44 | [`2016/YuGiOh-Invasion-Vengeance.csv`](2016/YuGiOh-Invasion-Vengeance.csv) |
| [Destiny Soldiers](https://yugioh.tradingcarddex.com/sets/destiny-soldiers-card-list) | 42 | [`2016/YuGiOh-Destiny-Soldiers.csv`](2016/YuGiOh-Destiny-Soldiers.csv) |
| [OTS Tournament Pack 3](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-3-card-list) | 5 | [`2016/YuGiOh-OTS-Tournament-Pack-3.csv`](2016/YuGiOh-OTS-Tournament-Pack-3.csv) |
| [Invasion: Vengeance: Special Edition](https://yugioh.tradingcarddex.com/sets/invasion-vengeance-special-edition-card-list) | 3 | [`2016/YuGiOh-Invasion-Vengeance-Special-Edition.csv`](2016/YuGiOh-Invasion-Vengeance-Special-Edition.csv) |

### 2017 (44 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [WSJ Jump Pack Spring 2017 promotional card](https://yugioh.tradingcarddex.com/sets/wsj-jump-pack-spring-2017-promotional-card-card-list) | 1 | [`2017/YuGiOh-WSJ-Jump-Pack-Spring-2017-promotional-card.csv`](2017/YuGiOh-WSJ-Jump-Pack-Spring-2017-promotional-card.csv) |
| [Yu-Gi-Oh! The Dark Side of Dimensions Movie Pack: Gold Edition](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-the-dark-side-of-dimensions-movie-pack-gold-edition-card-list) | 61 | [`2017/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack-Gold-Edition.csv`](2017/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack-Gold-Edition.csv) |
| [Weekly Shonen Jump January 2017 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-january-2017-membership-promotional-card-card-list) | 1 | [`2017/YuGiOh-Weekly-Shonen-Jump-January-2017-membership-promotional-card.csv`](2017/YuGiOh-Weekly-Shonen-Jump-January-2017-membership-promotional-card.csv) |
| [Pendulum Domination Structure Deck](https://yugioh.tradingcarddex.com/sets/pendulum-domination-structure-deck-card-list) | 17 | [`2017/YuGiOh-Pendulum-Domination-Structure-Deck.csv`](2017/YuGiOh-Pendulum-Domination-Structure-Deck.csv) |
| [Yu-Gi-Oh! The Dark Side of Dimensions Theater distribution cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-the-dark-side-of-dimensions-theater-distribution-cards-card-list) | 1 | [`2017/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Theater-distribution-cards.csv`](2017/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Theater-distribution-cards.csv) |
| [Raging Tempest Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/raging-tempest-sneak-peek-participation-card-card-list) | 1 | [`2017/YuGiOh-Raging-Tempest-Sneak-Peek-Participation-Card.csv`](2017/YuGiOh-Raging-Tempest-Sneak-Peek-Participation-Card.csv) |
| [Raging Tempest](https://yugioh.tradingcarddex.com/sets/raging-tempest-card-list) | 20 | [`2017/YuGiOh-Raging-Tempest.csv`](2017/YuGiOh-Raging-Tempest.csv) |
| [Fusion Enforcers](https://yugioh.tradingcarddex.com/sets/fusion-enforcers-card-list) | 23 | [`2017/YuGiOh-Fusion-Enforcers.csv`](2017/YuGiOh-Fusion-Enforcers.csv) |
| [Star Pack Battle Royal](https://yugioh.tradingcarddex.com/sets/star-pack-battle-royal-card-list) | 7 | [`2017/YuGiOh-Star-Pack-Battle-Royal.csv`](2017/YuGiOh-Star-Pack-Battle-Royal.csv) |
| [Raging Tempest: Special Edition](https://yugioh.tradingcarddex.com/sets/raging-tempest-special-edition-card-list) | 1 | [`2017/YuGiOh-Raging-Tempest-Special-Edition.csv`](2017/YuGiOh-Raging-Tempest-Special-Edition.csv) |
| [Duelist Saga](https://yugioh.tradingcarddex.com/sets/duelist-saga-card-list) | 41 | [`2017/YuGiOh-Duelist-Saga.csv`](2017/YuGiOh-Duelist-Saga.csv) |
| [Weekly Shonen Jump April 2017 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-april-2017-membership-promotional-card-card-list) | 1 | [`2017/YuGiOh-Weekly-Shonen-Jump-April-2017-membership-promotional-card.csv`](2017/YuGiOh-Weekly-Shonen-Jump-April-2017-membership-promotional-card.csv) |
| [Yu-Gi-Oh! ARC-V Volume 1 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-arc-v-volume-1-promotional-card-card-list) | 1 | [`2017/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-1-promotional-card.csv`](2017/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-1-promotional-card.csv) |
| [OTS Tournament Pack 4](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-4-card-list) | 5 | [`2017/YuGiOh-OTS-Tournament-Pack-4.csv`](2017/YuGiOh-OTS-Tournament-Pack-4.csv) |
| [Dinosmasher's Fury Structure Deck](https://yugioh.tradingcarddex.com/sets/dinosmashers-fury-structure-deck-card-list) | 14 | [`2017/YuGiOh-Dinosmashers-Fury-Structure-Deck.csv`](2017/YuGiOh-Dinosmashers-Fury-Structure-Deck.csv) |
| [Machine Reactor Structure Deck](https://yugioh.tradingcarddex.com/sets/machine-reactor-structure-deck-card-list) | 7 | [`2017/YuGiOh-Machine-Reactor-Structure-Deck.csv`](2017/YuGiOh-Machine-Reactor-Structure-Deck.csv) |
| [Maximum Crisis Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/maximum-crisis-sneak-peek-participation-card-card-list) | 1 | [`2017/YuGiOh-Maximum-Crisis-Sneak-Peek-Participation-Card.csv`](2017/YuGiOh-Maximum-Crisis-Sneak-Peek-Participation-Card.csv) |
| [Maximum Crisis](https://yugioh.tradingcarddex.com/sets/maximum-crisis-card-list) | 48 | [`2017/YuGiOh-Maximum-Crisis.csv`](2017/YuGiOh-Maximum-Crisis.csv) |
| [Duelist Pack: Dimensional Guardians](https://yugioh.tradingcarddex.com/sets/duelist-pack-dimensional-guardians-card-list) | 20 | [`2017/YuGiOh-Duelist-Pack-Dimensional-Guardians.csv`](2017/YuGiOh-Duelist-Pack-Dimensional-Guardians.csv) |
| [Yu-Gi-Oh! The Dark Side of Dimensions Blu-ray & DVD promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-the-dark-side-of-dimensions-blu-ray-and-dvd-promotional-card-card-list) | 1 | [`2017/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Blu-ray-and-DVD-promotional-card.csv`](2017/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Blu-ray-and-DVD-promotional-card.csv) |
| [Maximum Crisis: Special Edition](https://yugioh.tradingcarddex.com/sets/maximum-crisis-special-edition-card-list) | 2 | [`2017/YuGiOh-Maximum-Crisis-Special-Edition.csv`](2017/YuGiOh-Maximum-Crisis-Special-Edition.csv) |
| [Pendulum Evolution](https://yugioh.tradingcarddex.com/sets/pendulum-evolution-card-list) | 10 | [`2017/YuGiOh-Pendulum-Evolution.csv`](2017/YuGiOh-Pendulum-Evolution.csv) |
| [Weekly Shonen Jump July 2017 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-july-2017-membership-promotional-card-card-list) | 1 | [`2017/YuGiOh-Weekly-Shonen-Jump-July-2017-membership-promotional-card.csv`](2017/YuGiOh-Weekly-Shonen-Jump-July-2017-membership-promotional-card.csv) |
| [Battles of Legend: Light's Revenge](https://yugioh.tradingcarddex.com/sets/battles-of-legend-lights-revenge-card-list) | 31 | [`2017/YuGiOh-Battles-of-Legend-Lights-Revenge.csv`](2017/YuGiOh-Battles-of-Legend-Lights-Revenge.csv) |
| [Starter Deck: Link Strike](https://yugioh.tradingcarddex.com/sets/starter-deck-link-strike-card-list) | 43 | [`2017/YuGiOh-Starter-Deck-Link-Strike.csv`](2017/YuGiOh-Starter-Deck-Link-Strike.csv) |
| [Code of the Duelist Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/code-of-the-duelist-sneak-peek-participation-card-card-list) | 1 | [`2017/YuGiOh-Code-of-the-Duelist-Sneak-Peek-Participation-Card.csv`](2017/YuGiOh-Code-of-the-Duelist-Sneak-Peek-Participation-Card.csv) |
| [WSJ Jump Pack Fall 2017 promotional card](https://yugioh.tradingcarddex.com/sets/wsj-jump-pack-fall-2017-promotional-card-card-list) | 1 | [`2017/YuGiOh-WSJ-Jump-Pack-Fall-2017-promotional-card.csv`](2017/YuGiOh-WSJ-Jump-Pack-Fall-2017-promotional-card.csv) |
| [Code of the Duelist](https://yugioh.tradingcarddex.com/sets/code-of-the-duelist-card-list) | 25 | [`2017/YuGiOh-Code-of-the-Duelist.csv`](2017/YuGiOh-Code-of-the-Duelist.csv) |
| [OTS Tournament Pack 5](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-5-card-list) | 2 | [`2017/YuGiOh-OTS-Tournament-Pack-5.csv`](2017/YuGiOh-OTS-Tournament-Pack-5.csv) |
| [Yu-Gi-Oh! World Championship 2017 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2017-prize-cards-card-list) | 2 | [`2017/YuGiOh-Yu-Gi-Oh-World-Championship-2017-prize-cards.csv`](2017/YuGiOh-Yu-Gi-Oh-World-Championship-2017-prize-cards.csv) |
| [2017 Mega-Tin Mega Pack](https://yugioh.tradingcarddex.com/sets/2017-mega-tin-mega-pack-card-list) | 238 | [`2017/YuGiOh-2017-Mega-Tin-Mega-Pack.csv`](2017/YuGiOh-2017-Mega-Tin-Mega-Pack.csv) |
| [2017 Mega-Tins](https://yugioh.tradingcarddex.com/sets/2017-mega-tins-card-list) | 6 | [`2017/YuGiOh-2017-Mega-Tins.csv`](2017/YuGiOh-2017-Mega-Tins.csv) |
| [Yu-Gi-Oh! Championship Series 2017 prize card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2017-prize-card-card-list) | 2 | [`2017/YuGiOh-Yu-Gi-Oh-Championship-Series-2017-prize-card.csv`](2017/YuGiOh-Yu-Gi-Oh-Championship-Series-2017-prize-card.csv) |
| [Yu-Gi-Oh! ARC-V Volume 2 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-arc-v-volume-2-promotional-card-card-list) | 1 | [`2017/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-2-promotional-card.csv`](2017/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-2-promotional-card.csv) |
| [Legendary Duelists](https://yugioh.tradingcarddex.com/sets/legendary-duelists-card-list) | 25 | [`2017/YuGiOh-Legendary-Duelists.csv`](2017/YuGiOh-Legendary-Duelists.csv) |
| [Code of the Duelist Special Edition](https://yugioh.tradingcarddex.com/sets/code-of-the-duelist-special-edition-card-list) | 4 | [`2017/YuGiOh-Code-of-the-Duelist-Special-Edition.csv`](2017/YuGiOh-Code-of-the-Duelist-Special-Edition.csv) |
| [Legendary Dragon Decks](https://yugioh.tradingcarddex.com/sets/legendary-dragon-decks-card-list) | 16 | [`2017/YuGiOh-Legendary-Dragon-Decks.csv`](2017/YuGiOh-Legendary-Dragon-Decks.csv) |
| [Circuit Break Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/circuit-break-sneak-peek-participation-card-card-list) | 1 | [`2017/YuGiOh-Circuit-Break-Sneak-Peek-Participation-Card.csv`](2017/YuGiOh-Circuit-Break-Sneak-Peek-Participation-Card.csv) |
| [Circuit Break](https://yugioh.tradingcarddex.com/sets/circuit-break-card-list) | 33 | [`2017/YuGiOh-Circuit-Break.csv`](2017/YuGiOh-Circuit-Break.csv) |
| [Weekly Shonen Jump November 2017 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-november-2017-membership-promotional-card-card-list) | 1 | [`2017/YuGiOh-Weekly-Shonen-Jump-November-2017-membership-promotional-card.csv`](2017/YuGiOh-Weekly-Shonen-Jump-November-2017-membership-promotional-card.csv) |
| [Structure Deck: Cyberse Link](https://yugioh.tradingcarddex.com/sets/structure-deck-cyberse-link-card-list) | 3 | [`2017/YuGiOh-Structure-Deck-Cyberse-Link.csv`](2017/YuGiOh-Structure-Deck-Cyberse-Link.csv) |
| [Spirit Warriors](https://yugioh.tradingcarddex.com/sets/spirit-warriors-card-list) | 26 | [`2017/YuGiOh-Spirit-Warriors.csv`](2017/YuGiOh-Spirit-Warriors.csv) |
| [Circuit Break Special Edition](https://yugioh.tradingcarddex.com/sets/circuit-break-special-edition-card-list) | 1 | [`2017/YuGiOh-Circuit-Break-Special-Edition.csv`](2017/YuGiOh-Circuit-Break-Special-Edition.csv) |
| [OTS Tournament Pack 6](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-6-card-list) | 2 | [`2017/YuGiOh-OTS-Tournament-Pack-6.csv`](2017/YuGiOh-OTS-Tournament-Pack-6.csv) |

### 2018 (55 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Weekly Shonen Jump January 2018 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-january-2018-membership-promotional-card-card-list) | 1 | [`2018/YuGiOh-Weekly-Shonen-Jump-January-2018-membership-promotional-card.csv`](2018/YuGiOh-Weekly-Shonen-Jump-January-2018-membership-promotional-card.csv) |
| [WSJ Jump Pack Spring 2018 promotional card](https://yugioh.tradingcarddex.com/sets/wsj-jump-pack-spring-2018-promotional-card-card-list) | 1 | [`2018/YuGiOh-WSJ-Jump-Pack-Spring-2018-promotional-card.csv`](2018/YuGiOh-WSJ-Jump-Pack-Spring-2018-promotional-card.csv) |
| [Advanced Demo Deck Extra Pack](https://yugioh.tradingcarddex.com/sets/advanced-demo-deck-extra-pack-card-list) | 5 | [`2018/YuGiOh-Advanced-Demo-Deck-Extra-Pack.csv`](2018/YuGiOh-Advanced-Demo-Deck-Extra-Pack.csv) |
| [Structure Deck: Wave of Light](https://yugioh.tradingcarddex.com/sets/structure-deck-wave-of-light-card-list) | 6 | [`2018/YuGiOh-Structure-Deck-Wave-of-Light.csv`](2018/YuGiOh-Structure-Deck-Wave-of-Light.csv) |
| [Extreme Force Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/extreme-force-sneak-peek-participation-card-card-list) | 1 | [`2018/YuGiOh-Extreme-Force-Sneak-Peek-Participation-Card.csv`](2018/YuGiOh-Extreme-Force-Sneak-Peek-Participation-Card.csv) |
| [Extreme Force](https://yugioh.tradingcarddex.com/sets/extreme-force-card-list) | 31 | [`2018/YuGiOh-Extreme-Force.csv`](2018/YuGiOh-Extreme-Force.csv) |
| [The Lost Art Promotion A](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-a-card-list) | 1 | [`2018/YuGiOh-The-Lost-Art-Promotion-A.csv`](2018/YuGiOh-The-Lost-Art-Promotion-A.csv) |
| [Legendary Duelists: Ancient Millennium](https://yugioh.tradingcarddex.com/sets/legendary-duelists-ancient-millennium-card-list) | 23 | [`2018/YuGiOh-Legendary-Duelists-Ancient-Millennium.csv`](2018/YuGiOh-Legendary-Duelists-Ancient-Millennium.csv) |
| [The Lost Art Promotion B](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-b-card-list) | 1 | [`2018/YuGiOh-The-Lost-Art-Promotion-B.csv`](2018/YuGiOh-The-Lost-Art-Promotion-B.csv) |
| [Yu-Gi-Oh! ARC-V Volume 3 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-arc-v-volume-3-promotional-card-card-list) | 1 | [`2018/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-3-promotional-card.csv`](2018/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-3-promotional-card.csv) |
| [Legendary Collection Kaiba](https://yugioh.tradingcarddex.com/sets/legendary-collection-kaiba-card-list) | 4 | [`2018/YuGiOh-Legendary-Collection-Kaiba.csv`](2018/YuGiOh-Legendary-Collection-Kaiba.csv) |
| [Legendary Collection Kaiba Mega Pack](https://yugioh.tradingcarddex.com/sets/legendary-collection-kaiba-mega-pack-card-list) | 17 | [`2018/YuGiOh-Legendary-Collection-Kaiba-Mega-Pack.csv`](2018/YuGiOh-Legendary-Collection-Kaiba-Mega-Pack.csv) |
| [Extreme Force Special Edition](https://yugioh.tradingcarddex.com/sets/extreme-force-special-edition-card-list) | 3 | [`2018/YuGiOh-Extreme-Force-Special-Edition.csv`](2018/YuGiOh-Extreme-Force-Special-Edition.csv) |
| [Star Pack VRAINS](https://yugioh.tradingcarddex.com/sets/star-pack-vrains-card-list) | 6 | [`2018/YuGiOh-Star-Pack-VRAINS.csv`](2018/YuGiOh-Star-Pack-VRAINS.csv) |
| [The Lost Art Promotion C](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-c-card-list) | 1 | [`2018/YuGiOh-The-Lost-Art-Promotion-C.csv`](2018/YuGiOh-The-Lost-Art-Promotion-C.csv) |
| [OTS Tournament Pack 7](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-7-card-list) | 1 | [`2018/YuGiOh-OTS-Tournament-Pack-7.csv`](2018/YuGiOh-OTS-Tournament-Pack-7.csv) |
| [OTS Tournament Pack 7 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-7-por-card-list) | 34 | [`2018/YuGiOh-OTS-Tournament-Pack-7-POR.csv`](2018/YuGiOh-OTS-Tournament-Pack-7-POR.csv) |
| [Structure Deck: Lair of Darkness](https://yugioh.tradingcarddex.com/sets/structure-deck-lair-of-darkness-card-list) | 3 | [`2018/YuGiOh-Structure-Deck-Lair-of-Darkness.csv`](2018/YuGiOh-Structure-Deck-Lair-of-Darkness.csv) |
| [Flames of Destruction Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/flames-of-destruction-sneak-peek-participation-card-card-list) | 1 | [`2018/YuGiOh-Flames-of-Destruction-Sneak-Peek-Participation-Card.csv`](2018/YuGiOh-Flames-of-Destruction-Sneak-Peek-Participation-Card.csv) |
| [The Lost Art Promotion D](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-d-card-list) | 1 | [`2018/YuGiOh-The-Lost-Art-Promotion-D.csv`](2018/YuGiOh-The-Lost-Art-Promotion-D.csv) |
| [Weekly Shonen Jump April 2018 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-april-2018-membership-promotional-card-card-list) | 1 | [`2018/YuGiOh-Weekly-Shonen-Jump-April-2018-membership-promotional-card.csv`](2018/YuGiOh-Weekly-Shonen-Jump-April-2018-membership-promotional-card.csv) |
| [Flames of Destruction](https://yugioh.tradingcarddex.com/sets/flames-of-destruction-card-list) | 26 | [`2018/YuGiOh-Flames-of-Destruction.csv`](2018/YuGiOh-Flames-of-Destruction.csv) |
| [Dark Saviors](https://yugioh.tradingcarddex.com/sets/dark-saviors-card-list) | 6 | [`2018/YuGiOh-Dark-Saviors.csv`](2018/YuGiOh-Dark-Saviors.csv) |
| [The Lost Art Promotion E](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-e-card-list) | 1 | [`2018/YuGiOh-The-Lost-Art-Promotion-E.csv`](2018/YuGiOh-The-Lost-Art-Promotion-E.csv) |
| [Flames of Destruction Special Edition](https://yugioh.tradingcarddex.com/sets/flames-of-destruction-special-edition-card-list) | 1 | [`2018/YuGiOh-Flames-of-Destruction-Special-Edition.csv`](2018/YuGiOh-Flames-of-Destruction-Special-Edition.csv) |
| [Battles of Legend: Relentless Revenge](https://yugioh.tradingcarddex.com/sets/battles-of-legend-relentless-revenge-card-list) | 57 | [`2018/YuGiOh-Battles-of-Legend-Relentless-Revenge.csv`](2018/YuGiOh-Battles-of-Legend-Relentless-Revenge.csv) |
| [The Lost Art Promotion F](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-f-card-list) | 1 | [`2018/YuGiOh-The-Lost-Art-Promotion-F.csv`](2018/YuGiOh-The-Lost-Art-Promotion-F.csv) |
| [Starter Deck: Codebreaker](https://yugioh.tradingcarddex.com/sets/starter-deck-codebreaker-card-list) | 9 | [`2018/YuGiOh-Starter-Deck-Codebreaker.csv`](2018/YuGiOh-Starter-Deck-Codebreaker.csv) |
| [Cybernetic Horizon Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/cybernetic-horizon-sneak-peek-participation-card-list) | 1 | [`2018/YuGiOh-Cybernetic-Horizon-Sneak-Peek-Participation-Card.csv`](2018/YuGiOh-Cybernetic-Horizon-Sneak-Peek-Participation-Card.csv) |
| [Cybernetic Horizon](https://yugioh.tradingcarddex.com/sets/cybernetic-horizon-card-list) | 20 | [`2018/YuGiOh-Cybernetic-Horizon.csv`](2018/YuGiOh-Cybernetic-Horizon.csv) |
| [Yu-Gi-Oh! World Championship 2018 prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2018-prize-cards-card-list) | 2 | [`2018/YuGiOh-Yu-Gi-Oh-World-Championship-2018-prize-cards.csv`](2018/YuGiOh-Yu-Gi-Oh-World-Championship-2018-prize-cards.csv) |
| [Structure Deck: Powercode Link](https://yugioh.tradingcarddex.com/sets/structure-deck-powercode-link-card-list) | 9 | [`2018/YuGiOh-Structure-Deck-Powercode-Link.csv`](2018/YuGiOh-Structure-Deck-Powercode-Link.csv) |
| [Weekly Shonen Jump July 2018 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-july-2018-membership-promotional-card-card-list) | 1 | [`2018/YuGiOh-Weekly-Shonen-Jump-July-2018-membership-promotional-card.csv`](2018/YuGiOh-Weekly-Shonen-Jump-July-2018-membership-promotional-card.csv) |
| [Shadows in Valhalla](https://yugioh.tradingcarddex.com/sets/shadows-in-valhalla-card-list) | 17 | [`2018/YuGiOh-Shadows-in-Valhalla.csv`](2018/YuGiOh-Shadows-in-Valhalla.csv) |
| [OTS Tournament Pack 8](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-8-card-list) | 5 | [`2018/YuGiOh-OTS-Tournament-Pack-8.csv`](2018/YuGiOh-OTS-Tournament-Pack-8.csv) |
| [OTS Tournament Pack 8 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-8-por-card-list) | 36 | [`2018/YuGiOh-OTS-Tournament-Pack-8-POR.csv`](2018/YuGiOh-OTS-Tournament-Pack-8-POR.csv) |
| [2018 Mega-Tin Mega Pack](https://yugioh.tradingcarddex.com/sets/2018-mega-tin-mega-pack-card-list) | 231 | [`2018/YuGiOh-2018-Mega-Tin-Mega-Pack.csv`](2018/YuGiOh-2018-Mega-Tin-Mega-Pack.csv) |
| [2018 Mega-Tins](https://yugioh.tradingcarddex.com/sets/2018-mega-tins-card-list) | 10 | [`2018/YuGiOh-2018-Mega-Tins.csv`](2018/YuGiOh-2018-Mega-Tins.csv) |
| [WSJ Jump Pack Fall 2018 promotional card](https://yugioh.tradingcarddex.com/sets/wsj-jump-pack-fall-2018-promotional-card-card-list) | 1 | [`2018/YuGiOh-WSJ-Jump-Pack-Fall-2018-promotional-card.csv`](2018/YuGiOh-WSJ-Jump-Pack-Fall-2018-promotional-card.csv) |
| [Yu-Gi-Oh! The Dark Side of Dimensions Movie Pack Special Edition](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-the-dark-side-of-dimensions-movie-pack-special-edition-card-list) | 4 | [`2018/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack-Special-Edition.csv`](2018/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack-Special-Edition.csv) |
| [Cybernetic Horizon Special Edition](https://yugioh.tradingcarddex.com/sets/cybernetic-horizon-special-edition-card-list) | 1 | [`2018/YuGiOh-Cybernetic-Horizon-Special-Edition.csv`](2018/YuGiOh-Cybernetic-Horizon-Special-Edition.csv) |
| [Yu-Gi-Oh! Championship Series 2018 prize card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2018-prize-card-card-list) | 2 | [`2018/YuGiOh-Yu-Gi-Oh-Championship-Series-2018-prize-card.csv`](2018/YuGiOh-Yu-Gi-Oh-Championship-Series-2018-prize-card.csv) |
| [Legendary Duelists: White Dragon Abyss](https://yugioh.tradingcarddex.com/sets/legendary-duelists-white-dragon-abyss-card-list) | 3 | [`2018/YuGiOh-Legendary-Duelists-White-Dragon-Abyss.csv`](2018/YuGiOh-Legendary-Duelists-White-Dragon-Abyss.csv) |
| [Legendary Hero Decks](https://yugioh.tradingcarddex.com/sets/legendary-hero-decks-card-list) | 19 | [`2018/YuGiOh-Legendary-Hero-Decks.csv`](2018/YuGiOh-Legendary-Hero-Decks.csv) |
| [Soul Fusion Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/soul-fusion-sneak-peek-participation-card-card-list) | 1 | [`2018/YuGiOh-Soul-Fusion-Sneak-Peek-Participation-Card.csv`](2018/YuGiOh-Soul-Fusion-Sneak-Peek-Participation-Card.csv) |
| [Soul Fusion](https://yugioh.tradingcarddex.com/sets/soul-fusion-card-list) | 6 | [`2018/YuGiOh-Soul-Fusion.csv`](2018/YuGiOh-Soul-Fusion.csv) |
| [Yu-Gi-Oh! Advent Calendar (2018)](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-advent-calendar-2018-card-list) | 24 | [`2018/YuGiOh-Yu-Gi-Oh-Advent-Calendar-2018.csv`](2018/YuGiOh-Yu-Gi-Oh-Advent-Calendar-2018.csv) |
| [Structure Deck: Zombie Horde](https://yugioh.tradingcarddex.com/sets/structure-deck-zombie-horde-card-list) | 3 | [`2018/YuGiOh-Structure-Deck-Zombie-Horde.csv`](2018/YuGiOh-Structure-Deck-Zombie-Horde.csv) |
| [Yu-Gi-Oh! ARC-V Volume 4 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-arc-v-volume-4-promotional-card-card-list) | 1 | [`2018/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-4-promotional-card.csv`](2018/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-4-promotional-card.csv) |
| [Hidden Summoners](https://yugioh.tradingcarddex.com/sets/hidden-summoners-card-list) | 39 | [`2018/YuGiOh-Hidden-Summoners.csv`](2018/YuGiOh-Hidden-Summoners.csv) |
| [Weekly Shonen Jump November 2018 membership promotional card](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-november-2018-membership-promotional-card-card-list) | 1 | [`2018/YuGiOh-Weekly-Shonen-Jump-November-2018-membership-promotional-card.csv`](2018/YuGiOh-Weekly-Shonen-Jump-November-2018-membership-promotional-card.csv) |
| [Weekly Shonen Jump December 2018 membership promotional cards](https://yugioh.tradingcarddex.com/sets/weekly-shonen-jump-december-2018-membership-promotional-cards-card-list) | 4 | [`2018/YuGiOh-Weekly-Shonen-Jump-December-2018-membership-promotional-cards.csv`](2018/YuGiOh-Weekly-Shonen-Jump-December-2018-membership-promotional-cards.csv) |
| [OTS Tournament Pack 9](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-9-card-list) | 1 | [`2018/YuGiOh-OTS-Tournament-Pack-9.csv`](2018/YuGiOh-OTS-Tournament-Pack-9.csv) |
| [OTS Tournament Pack 9 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-9-por-card-list) | 2 | [`2018/YuGiOh-OTS-Tournament-Pack-9-POR.csv`](2018/YuGiOh-OTS-Tournament-Pack-9-POR.csv) |
| [Soul Fusion Special Edition](https://yugioh.tradingcarddex.com/sets/soul-fusion-special-edition-card-list) | 4 | [`2018/YuGiOh-Soul-Fusion-Special-Edition.csv`](2018/YuGiOh-Soul-Fusion-Special-Edition.csv) |

### 2019 (60 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [The Lost Art Promotion G](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-g-card-list) | 1 | [`2019/YuGiOh-The-Lost-Art-Promotion-G.csv`](2019/YuGiOh-The-Lost-Art-Promotion-G.csv) |
| [WSJ Jump Pack Spring 2019 promotional card](https://yugioh.tradingcarddex.com/sets/wsj-jump-pack-spring-2019-promotional-card-card-list) | 1 | [`2019/YuGiOh-WSJ-Jump-Pack-Spring-2019-promotional-card.csv`](2019/YuGiOh-WSJ-Jump-Pack-Spring-2019-promotional-card.csv) |
| [Legendary Duelists: Sisters of the Rose](https://yugioh.tradingcarddex.com/sets/legendary-duelists-sisters-of-the-rose-card-list) | 6 | [`2019/YuGiOh-Legendary-Duelists-Sisters-of-the-Rose.csv`](2019/YuGiOh-Legendary-Duelists-Sisters-of-the-Rose.csv) |
| [Speed Duel Starter Decks: Destiny Masters](https://yugioh.tradingcarddex.com/sets/speed-duel-starter-decks-destiny-masters-card-list) | 12 | [`2019/YuGiOh-Speed-Duel-Starter-Decks-Destiny-Masters.csv`](2019/YuGiOh-Speed-Duel-Starter-Decks-Destiny-Masters.csv) |
| [Speed Duel Starter Decks: Duelists of Tomorrow](https://yugioh.tradingcarddex.com/sets/speed-duel-starter-decks-duelists-of-tomorrow-card-list) | 9 | [`2019/YuGiOh-Speed-Duel-Starter-Decks-Duelists-of-Tomorrow.csv`](2019/YuGiOh-Speed-Duel-Starter-Decks-Duelists-of-Tomorrow.csv) |
| [Savage Strike Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/savage-strike-sneak-peek-participation-card-card-list) | 1 | [`2019/YuGiOh-Savage-Strike-Sneak-Peek-Participation-Card.csv`](2019/YuGiOh-Savage-Strike-Sneak-Peek-Participation-Card.csv) |
| [Savage Strike](https://yugioh.tradingcarddex.com/sets/savage-strike-card-list) | 44 | [`2019/YuGiOh-Savage-Strike.csv`](2019/YuGiOh-Savage-Strike.csv) |
| [The Lost Art Promotion H](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-h-card-list) | 1 | [`2019/YuGiOh-The-Lost-Art-Promotion-H.csv`](2019/YuGiOh-The-Lost-Art-Promotion-H.csv) |
| [The Lost Art Promotion M](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-m-card-list) | 1 | [`2019/YuGiOh-The-Lost-Art-Promotion-M.csv`](2019/YuGiOh-The-Lost-Art-Promotion-M.csv) |
| [Yu-Gi-Oh! World Championship 2019 Japanese National Qualifiers prize cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-world-championship-2019-japanese-national-qualifiers-prize-cards-card-list) | 2 | [`2019/YuGiOh-Yu-Gi-Oh-World-Championship-2019-Japanese-National-Qualifiers-prize-cards.csv`](2019/YuGiOh-Yu-Gi-Oh-World-Championship-2019-Japanese-National-Qualifiers-prize-cards.csv) |
| [Structure Deck: Soulburner](https://yugioh.tradingcarddex.com/sets/structure-deck-soulburner-card-list) | 3 | [`2019/YuGiOh-Structure-Deck-Soulburner.csv`](2019/YuGiOh-Structure-Deck-Soulburner.csv) |
| [The Lost Art Promotion I](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-i-card-list) | 1 | [`2019/YuGiOh-The-Lost-Art-Promotion-I.csv`](2019/YuGiOh-The-Lost-Art-Promotion-I.csv) |
| [Yu-Gi-Oh! ARC-V Volume 5 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-arc-v-volume-5-promotional-card-card-list) | 1 | [`2019/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-5-promotional-card.csv`](2019/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-5-promotional-card.csv) |
| [Savage Strike Special Edition](https://yugioh.tradingcarddex.com/sets/savage-strike-special-edition-card-list) | 1 | [`2019/YuGiOh-Savage-Strike-Special-Edition.csv`](2019/YuGiOh-Savage-Strike-Special-Edition.csv) |
| [The Infinity Chasers](https://yugioh.tradingcarddex.com/sets/the-infinity-chasers-card-list) | 1 | [`2019/YuGiOh-The-Infinity-Chasers.csv`](2019/YuGiOh-The-Infinity-Chasers.csv) |
| [Speed Duel: Arena of Lost Souls](https://yugioh.tradingcarddex.com/sets/speed-duel-arena-of-lost-souls-card-list) | 8 | [`2019/YuGiOh-Speed-Duel-Arena-of-Lost-Souls.csv`](2019/YuGiOh-Speed-Duel-Arena-of-Lost-Souls.csv) |
| [Duel Power](https://yugioh.tradingcarddex.com/sets/duel-power-card-list) | 59 | [`2019/YuGiOh-Duel-Power.csv`](2019/YuGiOh-Duel-Power.csv) |
| [Yu-Gi-Oh! Day April 2019 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-day-april-2019-promotional-card-card-list) | 1 | [`2019/YuGiOh-Yu-Gi-Oh-Day-April-2019-promotional-card.csv`](2019/YuGiOh-Yu-Gi-Oh-Day-April-2019-promotional-card.csv) |
| [OTS Tournament Pack 10](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-10-card-list) | 5 | [`2019/YuGiOh-OTS-Tournament-Pack-10.csv`](2019/YuGiOh-OTS-Tournament-Pack-10.csv) |
| [OTS Tournament Pack 10 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-10-por-card-list) | 35 | [`2019/YuGiOh-OTS-Tournament-Pack-10-POR.csv`](2019/YuGiOh-OTS-Tournament-Pack-10-POR.csv) |
| [Speed Duel Tournament Pack 1](https://yugioh.tradingcarddex.com/sets/speed-duel-tournament-pack-1-card-list) | 18 | [`2019/YuGiOh-Speed-Duel-Tournament-Pack-1.csv`](2019/YuGiOh-Speed-Duel-Tournament-Pack-1.csv) |
| [Structure Deck: Order of the Spellcasters](https://yugioh.tradingcarddex.com/sets/structure-deck-order-of-the-spellcasters-card-list) | 8 | [`2019/YuGiOh-Structure-Deck-Order-of-the-Spellcasters.csv`](2019/YuGiOh-Structure-Deck-Order-of-the-Spellcasters.csv) |
| [Dark Neostorm Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/dark-neostorm-sneak-peek-participation-card-card-list) | 1 | [`2019/YuGiOh-Dark-Neostorm-Sneak-Peek-Participation-Card.csv`](2019/YuGiOh-Dark-Neostorm-Sneak-Peek-Participation-Card.csv) |
| [Dark Neostorm](https://yugioh.tradingcarddex.com/sets/dark-neostorm-card-list) | 44 | [`2019/YuGiOh-Dark-Neostorm.csv`](2019/YuGiOh-Dark-Neostorm.csv) |
| [Speed Duel: Attack from the Deep](https://yugioh.tradingcarddex.com/sets/speed-duel-attack-from-the-deep-card-list) | 5 | [`2019/YuGiOh-Speed-Duel-Attack-from-the-Deep.csv`](2019/YuGiOh-Speed-Duel-Attack-from-the-Deep.csv) |
| [The Lost Art Promotion J](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-j-card-list) | 1 | [`2019/YuGiOh-The-Lost-Art-Promotion-J.csv`](2019/YuGiOh-The-Lost-Art-Promotion-J.csv) |
| [Speed Duel Demo Deck](https://yugioh.tradingcarddex.com/sets/speed-duel-demo-deck-card-list) | 1 | [`2019/YuGiOh-Speed-Duel-Demo-Deck.csv`](2019/YuGiOh-Speed-Duel-Demo-Deck.csv) |
| [Dark Neostorm Special Edition](https://yugioh.tradingcarddex.com/sets/dark-neostorm-special-edition-card-list) | 1 | [`2019/YuGiOh-Dark-Neostorm-Special-Edition.csv`](2019/YuGiOh-Dark-Neostorm-Special-Edition.csv) |
| [The Lost Art Promotion K](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-k-card-list) | 1 | [`2019/YuGiOh-The-Lost-Art-Promotion-K.csv`](2019/YuGiOh-The-Lost-Art-Promotion-K.csv) |
| [Battles of Legend: Hero's Revenge](https://yugioh.tradingcarddex.com/sets/battles-of-legend-heros-revenge-card-list) | 39 | [`2019/YuGiOh-Battles-of-Legend-Heros-Revenge.csv`](2019/YuGiOh-Battles-of-Legend-Heros-Revenge.csv) |
| [Rising Rampage Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/rising-rampage-sneak-peek-participation-card-card-list) | 1 | [`2019/YuGiOh-Rising-Rampage-Sneak-Peek-Participation-Card.csv`](2019/YuGiOh-Rising-Rampage-Sneak-Peek-Participation-Card.csv) |
| [Rising Rampage](https://yugioh.tradingcarddex.com/sets/rising-rampage-card-list) | 52 | [`2019/YuGiOh-Rising-Rampage.csv`](2019/YuGiOh-Rising-Rampage.csv) |
| [Event Pack Speed Duel](https://yugioh.tradingcarddex.com/sets/event-pack-speed-duel-card-list) | 3 | [`2019/YuGiOh-Event-Pack-Speed-Duel.csv`](2019/YuGiOh-Event-Pack-Speed-Duel.csv) |
| [Speed Duel Starter Decks: Ultimate Predators](https://yugioh.tradingcarddex.com/sets/speed-duel-starter-decks-ultimate-predators-card-list) | 11 | [`2019/YuGiOh-Speed-Duel-Starter-Decks-Ultimate-Predators.csv`](2019/YuGiOh-Speed-Duel-Starter-Decks-Ultimate-Predators.csv) |
| [Speed Duel: Scars of Battle](https://yugioh.tradingcarddex.com/sets/speed-duel-scars-of-battle-card-list) | 8 | [`2019/YuGiOh-Speed-Duel-Scars-of-Battle.csv`](2019/YuGiOh-Speed-Duel-Scars-of-Battle.csv) |
| [The Lost Art Promotion L](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-l-card-list) | 1 | [`2019/YuGiOh-The-Lost-Art-Promotion-L.csv`](2019/YuGiOh-The-Lost-Art-Promotion-L.csv) |
| [OTS Tournament Pack 11](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-11-card-list) | 5 | [`2019/YuGiOh-OTS-Tournament-Pack-11.csv`](2019/YuGiOh-OTS-Tournament-Pack-11.csv) |
| [OTS Tournament Pack 11 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-11-por-card-list) | 5 | [`2019/YuGiOh-OTS-Tournament-Pack-11-POR.csv`](2019/YuGiOh-OTS-Tournament-Pack-11-POR.csv) |
| [Structure Deck: Rokket Revolt](https://yugioh.tradingcarddex.com/sets/structure-deck-rokket-revolt-card-list) | 11 | [`2019/YuGiOh-Structure-Deck-Rokket-Revolt.csv`](2019/YuGiOh-Structure-Deck-Rokket-Revolt.csv) |
| [Speed Duel: Scars of Battle Launch Event participation card](https://yugioh.tradingcarddex.com/sets/speed-duel-scars-of-battle-launch-event-participation-card-card-list) | 1 | [`2019/YuGiOh-Speed-Duel-Scars-of-Battle-Launch-Event-participation-card.csv`](2019/YuGiOh-Speed-Duel-Scars-of-Battle-Launch-Event-participation-card.csv) |
| [Yu-Gi-Oh! Legacy of the Duelist: Link Evolution promotional cards](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-legacy-of-the-duelist-link-evolution-promotional-cards-card-list) | 3 | [`2019/YuGiOh-Yu-Gi-Oh-Legacy-of-the-Duelist-Link-Evolution-promotional-cards.csv`](2019/YuGiOh-Yu-Gi-Oh-Legacy-of-the-Duelist-Link-Evolution-promotional-cards.csv) |
| [Fists of the Gadgets](https://yugioh.tradingcarddex.com/sets/fists-of-the-gadgets-card-list) | 42 | [`2019/YuGiOh-Fists-of-the-Gadgets.csv`](2019/YuGiOh-Fists-of-the-Gadgets.csv) |
| [Yu-Gi-Oh! Championship Series 2019 prize card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2019-prize-card-card-list) | 2 | [`2019/YuGiOh-Yu-Gi-Oh-Championship-Series-2019-prize-card.csv`](2019/YuGiOh-Yu-Gi-Oh-Championship-Series-2019-prize-card.csv) |
| [2019 Gold Sarcophagus Tin](https://yugioh.tradingcarddex.com/sets/2019-gold-sarcophagus-tin-card-list) | 12 | [`2019/YuGiOh-2019-Gold-Sarcophagus-Tin.csv`](2019/YuGiOh-2019-Gold-Sarcophagus-Tin.csv) |
| [2019 Gold Sarcophagus Tin Mega Pack](https://yugioh.tradingcarddex.com/sets/2019-gold-sarcophagus-tin-mega-pack-card-list) | 270 | [`2019/YuGiOh-2019-Gold-Sarcophagus-Tin-Mega-Pack.csv`](2019/YuGiOh-2019-Gold-Sarcophagus-Tin-Mega-Pack.csv) |
| [Yu-Gi-Oh! ARC-V Volume 6 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-arc-v-volume-6-promotional-card-card-list) | 1 | [`2019/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-6-promotional-card.csv`](2019/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-6-promotional-card.csv) |
| [Rising Rampage Special Edition](https://yugioh.tradingcarddex.com/sets/rising-rampage-special-edition-card-list) | 1 | [`2019/YuGiOh-Rising-Rampage-Special-Edition.csv`](2019/YuGiOh-Rising-Rampage-Special-Edition.csv) |
| [Legendary Duelists: Immortal Destiny](https://yugioh.tradingcarddex.com/sets/legendary-duelists-immortal-destiny-card-list) | 28 | [`2019/YuGiOh-Legendary-Duelists-Immortal-Destiny.csv`](2019/YuGiOh-Legendary-Duelists-Immortal-Destiny.csv) |
| [Yu-Gi-Oh! Advent Calendar](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-advent-calendar-card-list) | 1 | [`2019/YuGiOh-Yu-Gi-Oh-Advent-Calendar.csv`](2019/YuGiOh-Yu-Gi-Oh-Advent-Calendar.csv) |
| [Yu-Gi-Oh! Advent Calendar (2019)](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-advent-calendar-2019-card-list) | 2 | [`2019/YuGiOh-Yu-Gi-Oh-Advent-Calendar-2019.csv`](2019/YuGiOh-Yu-Gi-Oh-Advent-Calendar-2019.csv) |
| [Duel Devastator](https://yugioh.tradingcarddex.com/sets/duel-devastator-card-list) | 10 | [`2019/YuGiOh-Duel-Devastator.csv`](2019/YuGiOh-Duel-Devastator.csv) |
| [Speed Duel Tournament Pack 2](https://yugioh.tradingcarddex.com/sets/speed-duel-tournament-pack-2-card-list) | 2 | [`2019/YuGiOh-Speed-Duel-Tournament-Pack-2.csv`](2019/YuGiOh-Speed-Duel-Tournament-Pack-2.csv) |
| [Chaos Impact Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/chaos-impact-sneak-peek-participation-card-card-list) | 1 | [`2019/YuGiOh-Chaos-Impact-Sneak-Peek-Participation-Card.csv`](2019/YuGiOh-Chaos-Impact-Sneak-Peek-Participation-Card.csv) |
| [Chaos Impact](https://yugioh.tradingcarddex.com/sets/chaos-impact-card-list) | 41 | [`2019/YuGiOh-Chaos-Impact.csv`](2019/YuGiOh-Chaos-Impact.csv) |
| [Mystic Fighters](https://yugioh.tradingcarddex.com/sets/mystic-fighters-card-list) | 18 | [`2019/YuGiOh-Mystic-Fighters.csv`](2019/YuGiOh-Mystic-Fighters.csv) |
| [Speed Duel: Trials of the Kingdom Sneak Peek participation cards](https://yugioh.tradingcarddex.com/sets/speed-duel-trials-of-the-kingdom-sneak-peek-participation-cards-card-list) | 10 | [`2019/YuGiOh-Speed-Duel-Trials-of-the-Kingdom-Sneak-Peek-participation-cards.csv`](2019/YuGiOh-Speed-Duel-Trials-of-the-Kingdom-Sneak-Peek-participation-cards.csv) |
| [Chaos Impact Special Edition](https://yugioh.tradingcarddex.com/sets/chaos-impact-special-edition-card-list) | 3 | [`2019/YuGiOh-Chaos-Impact-Special-Edition.csv`](2019/YuGiOh-Chaos-Impact-Special-Edition.csv) |
| [OTS Tournament Pack 12](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-12-card-list) | 2 | [`2019/YuGiOh-OTS-Tournament-Pack-12.csv`](2019/YuGiOh-OTS-Tournament-Pack-12.csv) |
| [OTS Tournament Pack 12 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-12-por-card-list) | 1 | [`2019/YuGiOh-OTS-Tournament-Pack-12-POR.csv`](2019/YuGiOh-OTS-Tournament-Pack-12-POR.csv) |
| [Speed Duel: Trials of the Kingdom](https://yugioh.tradingcarddex.com/sets/speed-duel-trials-of-the-kingdom-card-list) | 11 | [`2019/YuGiOh-Speed-Duel-Trials-of-the-Kingdom.csv`](2019/YuGiOh-Speed-Duel-Trials-of-the-Kingdom.csv) |

### 2020 (58 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Speed Duel Demo Deck 2020](https://yugioh.tradingcarddex.com/sets/speed-duel-demo-deck-2020-card-list) | 21 | [`2020/YuGiOh-Speed-Duel-Demo-Deck-2020.csv`](2020/YuGiOh-Speed-Duel-Demo-Deck-2020.csv) |
| [Trials of the Pharaoh - Trials of the Kingdom promotional card](https://yugioh.tradingcarddex.com/sets/trials-of-the-pharaoh-trials-of-the-kingdom-promotional-card-card-list) | 1 | [`2020/YuGiOh-Trials-of-the-Pharaoh-Trials-of-the-Kingdom-promotional-card.csv`](2020/YuGiOh-Trials-of-the-Pharaoh-Trials-of-the-Kingdom-promotional-card.csv) |
| [The Lost Art Promotion 2020 K](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-k-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-K.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-K.csv) |
| [Legendary Duelists: Magical Hero](https://yugioh.tradingcarddex.com/sets/legendary-duelists-magical-hero-card-list) | 28 | [`2020/YuGiOh-Legendary-Duelists-Magical-Hero.csv`](2020/YuGiOh-Legendary-Duelists-Magical-Hero.csv) |
| [Yu-Gi-Oh! The Dark Side of Dimensions Movie Pack Secret Edition](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-the-dark-side-of-dimensions-movie-pack-secret-edition-card-list) | 2 | [`2020/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack-Secret-Edition.csv`](2020/YuGiOh-Yu-Gi-Oh-The-Dark-Side-of-Dimensions-Movie-Pack-Secret-Edition.csv) |
| [Ignition Assault Sneak Peek Participation Card](https://yugioh.tradingcarddex.com/sets/ignition-assault-sneak-peek-participation-card-card-list) | 1 | [`2020/YuGiOh-Ignition-Assault-Sneak-Peek-Participation-Card.csv`](2020/YuGiOh-Ignition-Assault-Sneak-Peek-Participation-Card.csv) |
| [Ignition Assault](https://yugioh.tradingcarddex.com/sets/ignition-assault-card-list) | 43 | [`2020/YuGiOh-Ignition-Assault.csv`](2020/YuGiOh-Ignition-Assault.csv) |
| [SJ Jump Pack Spring 2020 promotional card](https://yugioh.tradingcarddex.com/sets/sj-jump-pack-spring-2020-promotional-card-card-list) | 1 | [`2020/YuGiOh-SJ-Jump-Pack-Spring-2020-promotional-card.csv`](2020/YuGiOh-SJ-Jump-Pack-Spring-2020-promotional-card.csv) |
| [The Lost Art Promotion N](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-n-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-N.csv`](2020/YuGiOh-The-Lost-Art-Promotion-N.csv) |
| [Structure Deck: Shaddoll Showdown](https://yugioh.tradingcarddex.com/sets/structure-deck-shaddoll-showdown-card-list) | 1 | [`2020/YuGiOh-Structure-Deck-Shaddoll-Showdown.csv`](2020/YuGiOh-Structure-Deck-Shaddoll-Showdown.csv) |
| [The Lost Art Promotion O](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-o-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-O.csv`](2020/YuGiOh-The-Lost-Art-Promotion-O.csv) |
| [Ignition Assault Special Edition](https://yugioh.tradingcarddex.com/sets/ignition-assault-special-edition-card-list) | 4 | [`2020/YuGiOh-Ignition-Assault-Special-Edition.csv`](2020/YuGiOh-Ignition-Assault-Special-Edition.csv) |
| [Duel Overload](https://yugioh.tradingcarddex.com/sets/duel-overload-card-list) | 65 | [`2020/YuGiOh-Duel-Overload.csv`](2020/YuGiOh-Duel-Overload.csv) |
| [Secret Slayers](https://yugioh.tradingcarddex.com/sets/secret-slayers-card-list) | 10 | [`2020/YuGiOh-Secret-Slayers.csv`](2020/YuGiOh-Secret-Slayers.csv) |
| [Structure Deck: Mechanized Madness](https://yugioh.tradingcarddex.com/sets/structure-deck-mechanized-madness-card-list) | 9 | [`2020/YuGiOh-Structure-Deck-Mechanized-Madness.csv`](2020/YuGiOh-Structure-Deck-Mechanized-Madness.csv) |
| [Eternity Code Premiere! promotional card](https://yugioh.tradingcarddex.com/sets/eternity-code-premiere-promotional-card-card-list) | 1 | [`2020/YuGiOh-Eternity-Code-Premiere-promotional-card.csv`](2020/YuGiOh-Eternity-Code-Premiere-promotional-card.csv) |
| [Eternity Code](https://yugioh.tradingcarddex.com/sets/eternity-code-card-list) | 43 | [`2020/YuGiOh-Eternity-Code.csv`](2020/YuGiOh-Eternity-Code.csv) |
| [Speed Duel Starter Decks: Match of the Millennium](https://yugioh.tradingcarddex.com/sets/speed-duel-starter-decks-match-of-the-millennium-card-list) | 7 | [`2020/YuGiOh-Speed-Duel-Starter-Decks-Match-of-the-Millennium.csv`](2020/YuGiOh-Speed-Duel-Starter-Decks-Match-of-the-Millennium.csv) |
| [Speed Duel Starter Decks: Twisted Nightmares](https://yugioh.tradingcarddex.com/sets/speed-duel-starter-decks-twisted-nightmares-card-list) | 15 | [`2020/YuGiOh-Speed-Duel-Starter-Decks-Twisted-Nightmares.csv`](2020/YuGiOh-Speed-Duel-Starter-Decks-Twisted-Nightmares.csv) |
| [The Lost Art Promotion 2020 D](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-d-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-D.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-D.csv) |
| [The Lost Art Promotion 2020 E](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-e-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-E.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-E.csv) |
| [The Lost Art Promotion 2020 F](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-f-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-F.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-F.csv) |
| [Yu-Gi-Oh! ARC-V Volume 7 promotional card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-arc-v-volume-7-promotional-card-card-list) | 1 | [`2020/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-7-promotional-card.csv`](2020/YuGiOh-Yu-Gi-Oh-ARC-V-Volume-7-promotional-card.csv) |
| [OTS Tournament Pack 13](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-13-card-list) | 2 | [`2020/YuGiOh-OTS-Tournament-Pack-13.csv`](2020/YuGiOh-OTS-Tournament-Pack-13.csv) |
| [OTS Tournament Pack 13 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-13-por-card-list) | 4 | [`2020/YuGiOh-OTS-Tournament-Pack-13-POR.csv`](2020/YuGiOh-OTS-Tournament-Pack-13-POR.csv) |
| [Toon Chaos](https://yugioh.tradingcarddex.com/sets/toon-chaos-card-list) | 12 | [`2020/YuGiOh-Toon-Chaos.csv`](2020/YuGiOh-Toon-Chaos.csv) |
| [Legendary Duelists: Season 1](https://yugioh.tradingcarddex.com/sets/legendary-duelists-season-1-card-list) | 10 | [`2020/YuGiOh-Legendary-Duelists-Season-1.csv`](2020/YuGiOh-Legendary-Duelists-Season-1.csv) |
| [Structure Deck: Sacred Beasts](https://yugioh.tradingcarddex.com/sets/structure-deck-sacred-beasts-card-list) | 5 | [`2020/YuGiOh-Structure-Deck-Sacred-Beasts.csv`](2020/YuGiOh-Structure-Deck-Sacred-Beasts.csv) |
| [The Lost Art Promotion 2020 I](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-i-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-I.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-I.csv) |
| [Battles of Legend: Armageddon](https://yugioh.tradingcarddex.com/sets/battles-of-legend-armageddon-card-list) | 76 | [`2020/YuGiOh-Battles-of-Legend-Armageddon.csv`](2020/YuGiOh-Battles-of-Legend-Armageddon.csv) |
| [Rise of the Duelist Premiere! promotional card](https://yugioh.tradingcarddex.com/sets/rise-of-the-duelist-premiere-promotional-card-card-list) | 1 | [`2020/YuGiOh-Rise-of-the-Duelist-Premiere-promotional-card.csv`](2020/YuGiOh-Rise-of-the-Duelist-Premiere-promotional-card.csv) |
| [The Lost Art Promotion 2020 N](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-n-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-N.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-N.csv) |
| [Trials of the Pharaoh - Match of the Millennium & Twisted Nightmares promotional card](https://yugioh.tradingcarddex.com/sets/trials-of-the-pharaoh-match-of-the-millennium-and-twisted-nightmares-promotional-card-card-list) | 1 | [`2020/YuGiOh-Trials-of-the-Pharaoh-Match-of-the-Millennium-and-Twisted-Nightmares-promotional-card.csv`](2020/YuGiOh-Trials-of-the-Pharaoh-Match-of-the-Millennium-and-Twisted-Nightmares-promotional-card.csv) |
| [Rise of the Duelist](https://yugioh.tradingcarddex.com/sets/rise-of-the-duelist-card-list) | 25 | [`2020/YuGiOh-Rise-of-the-Duelist.csv`](2020/YuGiOh-Rise-of-the-Duelist.csv) |
| [The Lost Art Promotion 2020 H](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-h-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-H.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-H.csv) |
| [2020 Tin of Lost Memories](https://yugioh.tradingcarddex.com/sets/2020-tin-of-lost-memories-card-list) | 3 | [`2020/YuGiOh-2020-Tin-of-Lost-Memories.csv`](2020/YuGiOh-2020-Tin-of-Lost-Memories.csv) |
| [2020 Tin of Lost Memories Mega Pack](https://yugioh.tradingcarddex.com/sets/2020-tin-of-lost-memories-mega-pack-card-list) | 246 | [`2020/YuGiOh-2020-Tin-of-Lost-Memories-Mega-Pack.csv`](2020/YuGiOh-2020-Tin-of-Lost-Memories-Mega-Pack.csv) |
| [KC Grand Tournament prize card](https://yugioh.tradingcarddex.com/sets/kc-grand-tournament-prize-card-card-list) | 1 | [`2020/YuGiOh-KC-Grand-Tournament-prize-card.csv`](2020/YuGiOh-KC-Grand-Tournament-prize-card.csv) |
| [The Lost Art Promotion 2020 P](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-p-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-P.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-P.csv) |
| [Dragons of Legend: The Complete Series](https://yugioh.tradingcarddex.com/sets/dragons-of-legend-the-complete-series-card-list) | 44 | [`2020/YuGiOh-Dragons-of-Legend-The-Complete-Series.csv`](2020/YuGiOh-Dragons-of-Legend-The-Complete-Series.csv) |
| [The Lost Art Promotion 2020 G](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-g-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-G.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-G.csv) |
| [Legendary Duelists: Rage of Ra](https://yugioh.tradingcarddex.com/sets/legendary-duelists-rage-of-ra-card-list) | 25 | [`2020/YuGiOh-Legendary-Duelists-Rage-of-Ra.csv`](2020/YuGiOh-Legendary-Duelists-Rage-of-Ra.csv) |
| [Remote Duel at Home Sweepstakes](https://yugioh.tradingcarddex.com/sets/remote-duel-at-home-sweepstakes-card-list) | 1 | [`2020/YuGiOh-Remote-Duel-at-Home-Sweepstakes.csv`](2020/YuGiOh-Remote-Duel-at-Home-Sweepstakes.csv) |
| [The Lost Art Promotion 2020 J](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-j-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-J.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-J.csv) |
| [The Lost Art Promotion 2020 Q](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-q-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-Q.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-Q.csv) |
| [The Lost Art Promotion 2020 R](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-r-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-R.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-R.csv) |
| [OTS Tournament Pack 14](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-14-card-list) | 4 | [`2020/YuGiOh-OTS-Tournament-Pack-14.csv`](2020/YuGiOh-OTS-Tournament-Pack-14.csv) |
| [OTS Tournament Pack 14 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-14-por-card-list) | 3 | [`2020/YuGiOh-OTS-Tournament-Pack-14-POR.csv`](2020/YuGiOh-OTS-Tournament-Pack-14-POR.csv) |
| [The Lost Art Promotion 2020 M](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-m-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-M.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-M.csv) |
| [Structure Deck: Spirit Charmers](https://yugioh.tradingcarddex.com/sets/structure-deck-spirit-charmers-card-list) | 5 | [`2020/YuGiOh-Structure-Deck-Spirit-Charmers.csv`](2020/YuGiOh-Structure-Deck-Spirit-Charmers.csv) |
| [Phantom Rage Premiere! promotional card](https://yugioh.tradingcarddex.com/sets/phantom-rage-premiere-promotional-card-card-list) | 1 | [`2020/YuGiOh-Phantom-Rage-Premiere-promotional-card.csv`](2020/YuGiOh-Phantom-Rage-Premiere-promotional-card.csv) |
| [The Lost Art Promotion 2020 L](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-l-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-L.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-L.csv) |
| [Phantom Rage](https://yugioh.tradingcarddex.com/sets/phantom-rage-card-list) | 39 | [`2020/YuGiOh-Phantom-Rage.csv`](2020/YuGiOh-Phantom-Rage.csv) |
| [Maximum Gold](https://yugioh.tradingcarddex.com/sets/maximum-gold-card-list) | 15 | [`2020/YuGiOh-Maximum-Gold.csv`](2020/YuGiOh-Maximum-Gold.csv) |
| [Speed Duel: Battle City Box](https://yugioh.tradingcarddex.com/sets/speed-duel-battle-city-box-card-list) | 21 | [`2020/YuGiOh-Speed-Duel-Battle-City-Box.csv`](2020/YuGiOh-Speed-Duel-Battle-City-Box.csv) |
| [Trials of the Pharaoh - Speed Duel: Battle City Box promotional card](https://yugioh.tradingcarddex.com/sets/trials-of-the-pharaoh-speed-duel-battle-city-box-promotional-card-card-list) | 1 | [`2020/YuGiOh-Trials-of-the-Pharaoh-Speed-Duel-Battle-City-Box-promotional-card.csv`](2020/YuGiOh-Trials-of-the-Pharaoh-Speed-Duel-Battle-City-Box-promotional-card.csv) |
| [The Lost Art Promotion 2020 O](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2020-o-card-list) | 1 | [`2020/YuGiOh-The-Lost-Art-Promotion-2020-O.csv`](2020/YuGiOh-The-Lost-Art-Promotion-2020-O.csv) |
| [Genesis Impact](https://yugioh.tradingcarddex.com/sets/genesis-impact-card-list) | 35 | [`2020/YuGiOh-Genesis-Impact.csv`](2020/YuGiOh-Genesis-Impact.csv) |

### 2021 (41 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [The Lost Art Promotion 2021 A](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-a-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-A.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-A.csv) |
| [Legendary Duelists: Season 2](https://yugioh.tradingcarddex.com/sets/legendary-duelists-season-2-card-list) | 54 | [`2021/YuGiOh-Legendary-Duelists-Season-2.csv`](2021/YuGiOh-Legendary-Duelists-Season-2.csv) |
| [Blazing Vortex Premiere! promotional card](https://yugioh.tradingcarddex.com/sets/blazing-vortex-premiere-promotional-card-card-list) | 1 | [`2021/YuGiOh-Blazing-Vortex-Premiere-promotional-card.csv`](2021/YuGiOh-Blazing-Vortex-Premiere-promotional-card.csv) |
| [Blazing Vortex](https://yugioh.tradingcarddex.com/sets/blazing-vortex-card-list) | 45 | [`2021/YuGiOh-Blazing-Vortex.csv`](2021/YuGiOh-Blazing-Vortex.csv) |
| [OTS Tournament Pack 15](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-15-card-list) | 5 | [`2021/YuGiOh-OTS-Tournament-Pack-15.csv`](2021/YuGiOh-OTS-Tournament-Pack-15.csv) |
| [OTS Tournament Pack 15 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-15-por-card-list) | 1 | [`2021/YuGiOh-OTS-Tournament-Pack-15-POR.csv`](2021/YuGiOh-OTS-Tournament-Pack-15-POR.csv) |
| [Structure Deck: Freezing Chains](https://yugioh.tradingcarddex.com/sets/structure-deck-freezing-chains-card-list) | 5 | [`2021/YuGiOh-Structure-Deck-Freezing-Chains.csv`](2021/YuGiOh-Structure-Deck-Freezing-Chains.csv) |
| [The Lost Art Promotion 2021 B](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-b-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-B.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-B.csv) |
| [The Lost Art Promotion 2021 C](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-c-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-C.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-C.csv) |
| [The Lost Art Promotion 2021 D](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-d-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-D.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-D.csv) |
| [Ghosts From the Past](https://yugioh.tradingcarddex.com/sets/ghosts-from-the-past-card-list) | 64 | [`2021/YuGiOh-Ghosts-From-the-Past.csv`](2021/YuGiOh-Ghosts-From-the-Past.csv) |
| [Ancient Guardians](https://yugioh.tradingcarddex.com/sets/ancient-guardians-card-list) | 53 | [`2021/YuGiOh-Ancient-Guardians.csv`](2021/YuGiOh-Ancient-Guardians.csv) |
| [The Lost Art Promotion 2021 E](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-e-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-E.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-E.csv) |
| [Yu-Gi-Oh! TCG Remote Duel Extravaganza participation card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-tcg-remote-duel-extravaganza-participation-card-card-list) | 1 | [`2021/YuGiOh-Yu-Gi-Oh-TCG-Remote-Duel-Extravaganza-participation-card.csv`](2021/YuGiOh-Yu-Gi-Oh-TCG-Remote-Duel-Extravaganza-participation-card.csv) |
| [Lightning Overdrive Premiere! promotional card](https://yugioh.tradingcarddex.com/sets/lightning-overdrive-premiere-promotional-card-card-list) | 1 | [`2021/YuGiOh-Lightning-Overdrive-Premiere-promotional-card.csv`](2021/YuGiOh-Lightning-Overdrive-Premiere-promotional-card.csv) |
| [Palladium Oracle Mahad Sweepstakes](https://yugioh.tradingcarddex.com/sets/palladium-oracle-mahad-sweepstakes-card-list) | 1 | [`2021/YuGiOh-Palladium-Oracle-Mahad-Sweepstakes.csv`](2021/YuGiOh-Palladium-Oracle-Mahad-Sweepstakes.csv) |
| [Lightning Overdrive](https://yugioh.tradingcarddex.com/sets/lightning-overdrive-card-list) | 38 | [`2021/YuGiOh-Lightning-Overdrive.csv`](2021/YuGiOh-Lightning-Overdrive.csv) |
| [OTS Tournament Pack 16](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-16-card-list) | 3 | [`2021/YuGiOh-OTS-Tournament-Pack-16.csv`](2021/YuGiOh-OTS-Tournament-Pack-16.csv) |
| [OTS Tournament Pack 16 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-16-por-card-list) | 2 | [`2021/YuGiOh-OTS-Tournament-Pack-16-POR.csv`](2021/YuGiOh-OTS-Tournament-Pack-16-POR.csv) |
| [Egyptian God Deck: Obelisk the Tormentor](https://yugioh.tradingcarddex.com/sets/egyptian-god-deck-obelisk-the-tormentor-card-list) | 10 | [`2021/YuGiOh-Egyptian-God-Deck-Obelisk-the-Tormentor.csv`](2021/YuGiOh-Egyptian-God-Deck-Obelisk-the-Tormentor.csv) |
| [Egyptian God Deck: Slifer the Sky Dragon](https://yugioh.tradingcarddex.com/sets/egyptian-god-deck-slifer-the-sky-dragon-card-list) | 11 | [`2021/YuGiOh-Egyptian-God-Deck-Slifer-the-Sky-Dragon.csv`](2021/YuGiOh-Egyptian-God-Deck-Slifer-the-Sky-Dragon.csv) |
| [The Lost Art Promotion 2021 F](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-f-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-F.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-F.csv) |
| [The Lost Art Promotion 2021 G](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-g-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-G.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-G.csv) |
| [King's Court](https://yugioh.tradingcarddex.com/sets/kings-court-card-list) | 28 | [`2021/YuGiOh-Kings-Court.csv`](2021/YuGiOh-Kings-Court.csv) |
| [The Lost Art Promotion 2021 H](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-h-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-H.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-H.csv) |
| [Dawn of Majesty Premiere! promotional card](https://yugioh.tradingcarddex.com/sets/dawn-of-majesty-premiere-promotional-card-card-list) | 1 | [`2021/YuGiOh-Dawn-of-Majesty-Premiere-promotional-card.csv`](2021/YuGiOh-Dawn-of-Majesty-Premiere-promotional-card.csv) |
| [Dawn of Majesty](https://yugioh.tradingcarddex.com/sets/dawn-of-majesty-card-list) | 30 | [`2021/YuGiOh-Dawn-of-Majesty.csv`](2021/YuGiOh-Dawn-of-Majesty.csv) |
| [KC Grand Tournament 2021 prize card](https://yugioh.tradingcarddex.com/sets/kc-grand-tournament-2021-prize-card-card-list) | 1 | [`2021/YuGiOh-KC-Grand-Tournament-2021-prize-card.csv`](2021/YuGiOh-KC-Grand-Tournament-2021-prize-card.csv) |
| [The Lost Art Promotion 2021 I](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-i-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-I.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-I.csv) |
| [2021 Tin of Ancient Battles](https://yugioh.tradingcarddex.com/sets/2021-tin-of-ancient-battles-card-list) | 253 | [`2021/YuGiOh-2021-Tin-of-Ancient-Battles.csv`](2021/YuGiOh-2021-Tin-of-Ancient-Battles.csv) |
| [The Lost Art Promotion 2021 J](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-j-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-J.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-J.csv) |
| [OTS Tournament Pack 17](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-17-card-list) | 2 | [`2021/YuGiOh-OTS-Tournament-Pack-17.csv`](2021/YuGiOh-OTS-Tournament-Pack-17.csv) |
| [OTS Tournament Pack 17 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-17-por-card-list) | 5 | [`2021/YuGiOh-OTS-Tournament-Pack-17-POR.csv`](2021/YuGiOh-OTS-Tournament-Pack-17-POR.csv) |
| [Structure Deck: Cyber Strike](https://yugioh.tradingcarddex.com/sets/structure-deck-cyber-strike-card-list) | 7 | [`2021/YuGiOh-Structure-Deck-Cyber-Strike.csv`](2021/YuGiOh-Structure-Deck-Cyber-Strike.csv) |
| [Legendary Duelists: Synchro Storm](https://yugioh.tradingcarddex.com/sets/legendary-duelists-synchro-storm-card-list) | 30 | [`2021/YuGiOh-Legendary-Duelists-Synchro-Storm.csv`](2021/YuGiOh-Legendary-Duelists-Synchro-Storm.csv) |
| [The Lost Art Promotion 2021 K](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-k-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-K.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-K.csv) |
| [Burst of Destiny](https://yugioh.tradingcarddex.com/sets/burst-of-destiny-card-list) | 35 | [`2021/YuGiOh-Burst-of-Destiny.csv`](2021/YuGiOh-Burst-of-Destiny.csv) |
| [Maximum Gold: El Dorado](https://yugioh.tradingcarddex.com/sets/maximum-gold-el-dorado-card-list) | 27 | [`2021/YuGiOh-Maximum-Gold-El-Dorado.csv`](2021/YuGiOh-Maximum-Gold-El-Dorado.csv) |
| [Blue-Eyes Alternative White Dragon Sweepstakes](https://yugioh.tradingcarddex.com/sets/blue-eyes-alternative-white-dragon-sweepstakes-card-list) | 1 | [`2021/YuGiOh-Blue-Eyes-Alternative-White-Dragon-Sweepstakes.csv`](2021/YuGiOh-Blue-Eyes-Alternative-White-Dragon-Sweepstakes.csv) |
| [The Lost Art Promotion 2021 L](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2021-l-card-list) | 1 | [`2021/YuGiOh-The-Lost-Art-Promotion-2021-L.csv`](2021/YuGiOh-The-Lost-Art-Promotion-2021-L.csv) |
| [Brothers of Legend](https://yugioh.tradingcarddex.com/sets/brothers-of-legend-card-list) | 80 | [`2021/YuGiOh-Brothers-of-Legend.csv`](2021/YuGiOh-Brothers-of-Legend.csv) |

### 2022 (29 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [The Lost Art Promotion 2022](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2022-card-list) | 8 | [`2022/YuGiOh-The-Lost-Art-Promotion-2022.csv`](2022/YuGiOh-The-Lost-Art-Promotion-2022.csv) |
| [The Grand Creators](https://yugioh.tradingcarddex.com/sets/the-grand-creators-card-list) | 4 | [`2022/YuGiOh-The-Grand-Creators.csv`](2022/YuGiOh-The-Grand-Creators.csv) |
| [Battle of Chaos](https://yugioh.tradingcarddex.com/sets/battle-of-chaos-card-list) | 42 | [`2022/YuGiOh-Battle-of-Chaos.csv`](2022/YuGiOh-Battle-of-Chaos.csv) |
| [OTS Tournament Pack 18](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-18-card-list) | 2 | [`2022/YuGiOh-OTS-Tournament-Pack-18.csv`](2022/YuGiOh-OTS-Tournament-Pack-18.csv) |
| [OTS Tournament Pack 18 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-18-por-card-list) | 3 | [`2022/YuGiOh-OTS-Tournament-Pack-18-POR.csv`](2022/YuGiOh-OTS-Tournament-Pack-18-POR.csv) |
| [Hidden Arsenal: Chapter 1](https://yugioh.tradingcarddex.com/sets/hidden-arsenal-chapter-1-card-list) | 7 | [`2022/YuGiOh-Hidden-Arsenal-Chapter-1.csv`](2022/YuGiOh-Hidden-Arsenal-Chapter-1.csv) |
| [Speed Duel GX: Duel Academy Box](https://yugioh.tradingcarddex.com/sets/speed-duel-gx-duel-academy-box-card-list) | 23 | [`2022/YuGiOh-Speed-Duel-GX-Duel-Academy-Box.csv`](2022/YuGiOh-Speed-Duel-GX-Duel-Academy-Box.csv) |
| [Speed Duel Tournament Pack 3](https://yugioh.tradingcarddex.com/sets/speed-duel-tournament-pack-3-card-list) | 2 | [`2022/YuGiOh-Speed-Duel-Tournament-Pack-3.csv`](2022/YuGiOh-Speed-Duel-Tournament-Pack-3.csv) |
| [Structure Deck: Albaz Strike](https://yugioh.tradingcarddex.com/sets/structure-deck-albaz-strike-card-list) | 46 | [`2022/YuGiOh-Structure-Deck-Albaz-Strike.csv`](2022/YuGiOh-Structure-Deck-Albaz-Strike.csv) |
| [Ghosts From the Past: The 2nd Haunting](https://yugioh.tradingcarddex.com/sets/ghosts-from-the-past-the-2nd-haunting-card-list) | 85 | [`2022/YuGiOh-Ghosts-From-the-Past-The-2nd-Haunting.csv`](2022/YuGiOh-Ghosts-From-the-Past-The-2nd-Haunting.csv) |
| [Dimension Force](https://yugioh.tradingcarddex.com/sets/dimension-force-card-list) | 39 | [`2022/YuGiOh-Dimension-Force.csv`](2022/YuGiOh-Dimension-Force.csv) |
| [OTS Tournament Pack 19](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-19-card-list) | 4 | [`2022/YuGiOh-OTS-Tournament-Pack-19.csv`](2022/YuGiOh-OTS-Tournament-Pack-19.csv) |
| [OTS Tournament Pack 19 (POR)](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-19-por-card-list) | 9 | [`2022/YuGiOh-OTS-Tournament-Pack-19-POR.csv`](2022/YuGiOh-OTS-Tournament-Pack-19-POR.csv) |
| [Legendary Duelists: Duels From the Deep](https://yugioh.tradingcarddex.com/sets/legendary-duelists-duels-from-the-deep-card-list) | 20 | [`2022/YuGiOh-Legendary-Duelists-Duels-From-the-Deep.csv`](2022/YuGiOh-Legendary-Duelists-Duels-From-the-Deep.csv) |
| [The Lost Art Promotion 2022 G](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2022-g-card-list) | 1 | [`2022/YuGiOh-The-Lost-Art-Promotion-2022-G.csv`](2022/YuGiOh-The-Lost-Art-Promotion-2022-G.csv) |
| [Legendary Duelists: Season 3](https://yugioh.tradingcarddex.com/sets/legendary-duelists-season-3-card-list) | 9 | [`2022/YuGiOh-Legendary-Duelists-Season-3.csv`](2022/YuGiOh-Legendary-Duelists-Season-3.csv) |
| [Power of the Elements](https://yugioh.tradingcarddex.com/sets/power-of-the-elements-card-list) | 33 | [`2022/YuGiOh-Power-of-the-Elements.csv`](2022/YuGiOh-Power-of-the-Elements.csv) |
| [Tactical Masters](https://yugioh.tradingcarddex.com/sets/tactical-masters-card-list) | 13 | [`2022/YuGiOh-Tactical-Masters.csv`](2022/YuGiOh-Tactical-Masters.csv) |
| [2022 Tin of the Pharaoh's Gods](https://yugioh.tradingcarddex.com/sets/2022-tin-of-the-pharaohs-gods-card-list) | 264 | [`2022/YuGiOh-2022-Tin-of-the-Pharaohs-Gods.csv`](2022/YuGiOh-2022-Tin-of-the-Pharaohs-Gods.csv) |
| [Speed Duel Tournament Pack 4](https://yugioh.tradingcarddex.com/sets/speed-duel-tournament-pack-4-card-list) | 5 | [`2022/YuGiOh-Speed-Duel-Tournament-Pack-4.csv`](2022/YuGiOh-Speed-Duel-Tournament-Pack-4.csv) |
| [Structure Deck: Legend of the Crystal Beasts](https://yugioh.tradingcarddex.com/sets/structure-deck-legend-of-the-crystal-beasts-card-list) | 7 | [`2022/YuGiOh-Structure-Deck-Legend-of-the-Crystal-Beasts.csv`](2022/YuGiOh-Structure-Deck-Legend-of-the-Crystal-Beasts.csv) |
| [The Lost Art Promotion 2022 K](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2022-k-card-list) | 1 | [`2022/YuGiOh-The-Lost-Art-Promotion-2022-K.csv`](2022/YuGiOh-The-Lost-Art-Promotion-2022-K.csv) |
| [Speed Duel GX: Midterm Paradox](https://yugioh.tradingcarddex.com/sets/speed-duel-gx-midterm-paradox-card-list) | 12 | [`2022/YuGiOh-Speed-Duel-GX-Midterm-Paradox.csv`](2022/YuGiOh-Speed-Duel-GX-Midterm-Paradox.csv) |
| [Yu-Gi-Oh! Championship Series 2022 prize card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2022-prize-card-card-list) | 1 | [`2022/YuGiOh-Yu-Gi-Oh-Championship-Series-2022-prize-card.csv`](2022/YuGiOh-Yu-Gi-Oh-Championship-Series-2022-prize-card.csv) |
| [Darkwing Blast](https://yugioh.tradingcarddex.com/sets/darkwing-blast-card-list) | 22 | [`2022/YuGiOh-Darkwing-Blast.csv`](2022/YuGiOh-Darkwing-Blast.csv) |
| [OTS Tournament Pack 20](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-20-card-list) | 8 | [`2022/YuGiOh-OTS-Tournament-Pack-20.csv`](2022/YuGiOh-OTS-Tournament-Pack-20.csv) |
| [Magnificent Mavens](https://yugioh.tradingcarddex.com/sets/magnificent-mavens-card-list) | 21 | [`2022/YuGiOh-Magnificent-Mavens.csv`](2022/YuGiOh-Magnificent-Mavens.csv) |
| [Battles of Legend: Crystal Revenge](https://yugioh.tradingcarddex.com/sets/battles-of-legend-crystal-revenge-card-list) | 81 | [`2022/YuGiOh-Battles-of-Legend-Crystal-Revenge.csv`](2022/YuGiOh-Battles-of-Legend-Crystal-Revenge.csv) |
| [Structure Deck: Dark World](https://yugioh.tradingcarddex.com/sets/structure-deck-dark-world-card-list) | 9 | [`2022/YuGiOh-Structure-Deck-Dark-World.csv`](2022/YuGiOh-Structure-Deck-Dark-World.csv) |

### 2023 (31 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Amazing Defenders](https://yugioh.tradingcarddex.com/sets/amazing-defenders-card-list) | 22 | [`2023/YuGiOh-Amazing-Defenders.csv`](2023/YuGiOh-Amazing-Defenders.csv) |
| [OTS Tournament Pack 21](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-21-card-list) | 7 | [`2023/YuGiOh-OTS-Tournament-Pack-21.csv`](2023/YuGiOh-OTS-Tournament-Pack-21.csv) |
| [Photon Hypernova](https://yugioh.tradingcarddex.com/sets/photon-hypernova-card-list) | 34 | [`2023/YuGiOh-Photon-Hypernova.csv`](2023/YuGiOh-Photon-Hypernova.csv) |
| [Structure Deck: Beware of Traptrix](https://yugioh.tradingcarddex.com/sets/structure-deck-beware-of-traptrix-card-list) | 7 | [`2023/YuGiOh-Structure-Deck-Beware-of-Traptrix.csv`](2023/YuGiOh-Structure-Deck-Beware-of-Traptrix.csv) |
| [Maze of Memories](https://yugioh.tradingcarddex.com/sets/maze-of-memories-card-list) | 18 | [`2023/YuGiOh-Maze-of-Memories.csv`](2023/YuGiOh-Maze-of-Memories.csv) |
| [Speed Duel Tournament Pack 5](https://yugioh.tradingcarddex.com/sets/speed-duel-tournament-pack-5-card-list) | 2 | [`2023/YuGiOh-Speed-Duel-Tournament-Pack-5.csv`](2023/YuGiOh-Speed-Duel-Tournament-Pack-5.csv) |
| [Speed Duel GX: Duelists of Shadows](https://yugioh.tradingcarddex.com/sets/speed-duel-gx-duelists-of-shadows-card-list) | 27 | [`2023/YuGiOh-Speed-Duel-GX-Duelists-of-Shadows.csv`](2023/YuGiOh-Speed-Duel-GX-Duelists-of-Shadows.csv) |
| [Legendary Collection: 25th Anniversary Edition](https://yugioh.tradingcarddex.com/sets/legendary-collection-25th-anniversary-edition-card-list) | 3 | [`2023/YuGiOh-Legendary-Collection-25th-Anniversary-Edition.csv`](2023/YuGiOh-Legendary-Collection-25th-Anniversary-Edition.csv) |
| [The Lost Art Promotion 2023 E](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2023-e-card-list) | 1 | [`2023/YuGiOh-The-Lost-Art-Promotion-2023-E.csv`](2023/YuGiOh-The-Lost-Art-Promotion-2023-E.csv) |
| [Cyberstorm Access](https://yugioh.tradingcarddex.com/sets/cyberstorm-access-card-list) | 37 | [`2023/YuGiOh-Cyberstorm-Access.csv`](2023/YuGiOh-Cyberstorm-Access.csv) |
| [The Lost Art Promotion 2023 F](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2023-f-card-list) | 1 | [`2023/YuGiOh-The-Lost-Art-Promotion-2023-F.csv`](2023/YuGiOh-The-Lost-Art-Promotion-2023-F.csv) |
| [Wild Survivors](https://yugioh.tradingcarddex.com/sets/wild-survivors-card-list) | 20 | [`2023/YuGiOh-Wild-Survivors.csv`](2023/YuGiOh-Wild-Survivors.csv) |
| [Battles of Legend: Monstrous Revenge](https://yugioh.tradingcarddex.com/sets/battles-of-legend-monstrous-revenge-card-list) | 73 | [`2023/YuGiOh-Battles-of-Legend-Monstrous-Revenge.csv`](2023/YuGiOh-Battles-of-Legend-Monstrous-Revenge.csv) |
| [OTS Tournament Pack 22](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-22-card-list) | 2 | [`2023/YuGiOh-OTS-Tournament-Pack-22.csv`](2023/YuGiOh-OTS-Tournament-Pack-22.csv) |
| [Duelist Nexus](https://yugioh.tradingcarddex.com/sets/duelist-nexus-card-list) | 28 | [`2023/YuGiOh-Duelist-Nexus.csv`](2023/YuGiOh-Duelist-Nexus.csv) |
| [The Lost Art Promotion 2023 H](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2023-h-card-list) | 1 | [`2023/YuGiOh-The-Lost-Art-Promotion-2023-H.csv`](2023/YuGiOh-The-Lost-Art-Promotion-2023-H.csv) |
| [Legendary Duelists: Soulburning Volcano](https://yugioh.tradingcarddex.com/sets/legendary-duelists-soulburning-volcano-card-list) | 32 | [`2023/YuGiOh-Legendary-Duelists-Soulburning-Volcano.csv`](2023/YuGiOh-Legendary-Duelists-Soulburning-Volcano.csv) |
| [Speed Duel: Streets of Battle City](https://yugioh.tradingcarddex.com/sets/speed-duel-streets-of-battle-city-card-list) | 4 | [`2023/YuGiOh-Speed-Duel-Streets-of-Battle-City.csv`](2023/YuGiOh-Speed-Duel-Streets-of-Battle-City.csv) |
| [The Lost Art Promotion 2023 I](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2023-i-card-list) | 1 | [`2023/YuGiOh-The-Lost-Art-Promotion-2023-I.csv`](2023/YuGiOh-The-Lost-Art-Promotion-2023-I.csv) |
| [The Pot Collection](https://yugioh.tradingcarddex.com/sets/the-pot-collection-card-list) | 15 | [`2023/YuGiOh-The-Pot-Collection.csv`](2023/YuGiOh-The-Pot-Collection.csv) |
| [The Lost Art Promotion 2023](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2023-card-list) | 5 | [`2023/YuGiOh-The-Lost-Art-Promotion-2023.csv`](2023/YuGiOh-The-Lost-Art-Promotion-2023.csv) |
| [Speed Duel Tournament Pack 6](https://yugioh.tradingcarddex.com/sets/speed-duel-tournament-pack-6-card-list) | 3 | [`2023/YuGiOh-Speed-Duel-Tournament-Pack-6.csv`](2023/YuGiOh-Speed-Duel-Tournament-Pack-6.csv) |
| [25th Anniversary Tin: Dueling Heroes](https://yugioh.tradingcarddex.com/sets/25th-anniversary-tin-dueling-heroes-card-list) | 7 | [`2023/YuGiOh-25th-Anniversary-Tin-Dueling-Heroes.csv`](2023/YuGiOh-25th-Anniversary-Tin-Dueling-Heroes.csv) |
| [25th Anniversary Tin: Dueling Heroes Mega Pack](https://yugioh.tradingcarddex.com/sets/25th-anniversary-tin-dueling-heroes-mega-pack-card-list) | 268 | [`2023/YuGiOh-25th-Anniversary-Tin-Dueling-Heroes-Mega-Pack.csv`](2023/YuGiOh-25th-Anniversary-Tin-Dueling-Heroes-Mega-Pack.csv) |
| [Structure Deck: The Crimson King](https://yugioh.tradingcarddex.com/sets/structure-deck-the-crimson-king-card-list) | 8 | [`2023/YuGiOh-Structure-Deck-The-Crimson-King.csv`](2023/YuGiOh-Structure-Deck-The-Crimson-King.csv) |
| [Yu-Gi-Oh! Championship Series 2023 prize card](https://yugioh.tradingcarddex.com/sets/yu-gi-oh-championship-series-2023-prize-card-card-list) | 1 | [`2023/YuGiOh-Yu-Gi-Oh-Championship-Series-2023-prize-card.csv`](2023/YuGiOh-Yu-Gi-Oh-Championship-Series-2023-prize-card.csv) |
| [Age of Overlord](https://yugioh.tradingcarddex.com/sets/age-of-overlord-card-list) | 44 | [`2023/YuGiOh-Age-of-Overlord.csv`](2023/YuGiOh-Age-of-Overlord.csv) |
| [OTS Tournament Pack 23](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-23-card-list) | 3 | [`2023/YuGiOh-OTS-Tournament-Pack-23.csv`](2023/YuGiOh-OTS-Tournament-Pack-23.csv) |
| [25th Anniversary Rarity Collection](https://yugioh.tradingcarddex.com/sets/25th-anniversary-rarity-collection-card-list) | 30 | [`2023/YuGiOh-25th-Anniversary-Rarity-Collection.csv`](2023/YuGiOh-25th-Anniversary-Rarity-Collection.csv) |
| [Valiant Smashers](https://yugioh.tradingcarddex.com/sets/valiant-smashers-card-list) | 18 | [`2023/YuGiOh-Valiant-Smashers.csv`](2023/YuGiOh-Valiant-Smashers.csv) |
| [Structure Deck: Fire Kings](https://yugioh.tradingcarddex.com/sets/structure-deck-fire-kings-card-list) | 6 | [`2023/YuGiOh-Structure-Deck-Fire-Kings.csv`](2023/YuGiOh-Structure-Deck-Fire-Kings.csv) |

### 2024 (23 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [The Lost Art Promotion 2024](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2024-card-list) | 5 | [`2024/YuGiOh-The-Lost-Art-Promotion-2024.csv`](2024/YuGiOh-The-Lost-Art-Promotion-2024.csv) |
| [Maze of Millennia](https://yugioh.tradingcarddex.com/sets/maze-of-millennia-card-list) | 30 | [`2024/YuGiOh-Maze-of-Millennia.csv`](2024/YuGiOh-Maze-of-Millennia.csv) |
| [2-Player Starter Set](https://yugioh.tradingcarddex.com/sets/2-player-starter-set-card-list) | 80 | [`2024/YuGiOh-2-Player-Starter-Set.csv`](2024/YuGiOh-2-Player-Starter-Set.csv) |
| [Phantom Nightmare](https://yugioh.tradingcarddex.com/sets/phantom-nightmare-card-list) | 22 | [`2024/YuGiOh-Phantom-Nightmare.csv`](2024/YuGiOh-Phantom-Nightmare.csv) |
| [OTS Tournament Pack 24](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-24-card-list) | 3 | [`2024/YuGiOh-OTS-Tournament-Pack-24.csv`](2024/YuGiOh-OTS-Tournament-Pack-24.csv) |
| [The Lost Art Promotion (series)](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-series-card-list) | 1 | [`2024/YuGiOh-The-Lost-Art-Promotion-series.csv`](2024/YuGiOh-The-Lost-Art-Promotion-series.csv) |
| [The Lost Art Promotion 2023 G](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2023-g-card-list) | 1 | [`2024/YuGiOh-The-Lost-Art-Promotion-2023-G.csv`](2024/YuGiOh-The-Lost-Art-Promotion-2023-G.csv) |
| [Battles of Legend: Chapter 1](https://yugioh.tradingcarddex.com/sets/battles-of-legend-chapter-1-card-list) | 95 | [`2024/YuGiOh-Battles-of-Legend-Chapter-1.csv`](2024/YuGiOh-Battles-of-Legend-Chapter-1.csv) |
| [25th Anniversary Ultimate Kaiba Set](https://yugioh.tradingcarddex.com/sets/25th-anniversary-ultimate-kaiba-set-card-list) | 50 | [`2024/YuGiOh-25th-Anniversary-Ultimate-Kaiba-Set.csv`](2024/YuGiOh-25th-Anniversary-Ultimate-Kaiba-Set.csv) |
| [Legacy of Destruction](https://yugioh.tradingcarddex.com/sets/legacy-of-destruction-card-list) | 11 | [`2024/YuGiOh-Legacy-of-Destruction.csv`](2024/YuGiOh-Legacy-of-Destruction.csv) |
| [The Lost Art Promotion 2024 A](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2024-a-card-list) | 1 | [`2024/YuGiOh-The-Lost-Art-Promotion-2024-A.csv`](2024/YuGiOh-The-Lost-Art-Promotion-2024-A.csv) |
| [25th Anniversary Rarity Collection II](https://yugioh.tradingcarddex.com/sets/25th-anniversary-rarity-collection-ii-card-list) | 55 | [`2024/YuGiOh-25th-Anniversary-Rarity-Collection-II.csv`](2024/YuGiOh-25th-Anniversary-Rarity-Collection-II.csv) |
| [OTS Tournament Pack 25](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-25-card-list) | 2 | [`2024/YuGiOh-OTS-Tournament-Pack-25.csv`](2024/YuGiOh-OTS-Tournament-Pack-25.csv) |
| [The Lost Art Promotion 2024 B](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2024-b-card-list) | 1 | [`2024/YuGiOh-The-Lost-Art-Promotion-2024-B.csv`](2024/YuGiOh-The-Lost-Art-Promotion-2024-B.csv) |
| [Battles of Legend: Terminal Revenge](https://yugioh.tradingcarddex.com/sets/battles-of-legend-terminal-revenge-card-list) | 91 | [`2024/YuGiOh-Battles-of-Legend-Terminal-Revenge.csv`](2024/YuGiOh-Battles-of-Legend-Terminal-Revenge.csv) |
| [The Lost Art Promotion 2024 C](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2024-c-card-list) | 1 | [`2024/YuGiOh-The-Lost-Art-Promotion-2024-C.csv`](2024/YuGiOh-The-Lost-Art-Promotion-2024-C.csv) |
| [The Infinite Forbidden](https://yugioh.tradingcarddex.com/sets/the-infinite-forbidden-card-list) | 12 | [`2024/YuGiOh-The-Infinite-Forbidden.csv`](2024/YuGiOh-The-Infinite-Forbidden.csv) |
| [25th Anniversary Tin: Dueling Mirrors](https://yugioh.tradingcarddex.com/sets/25th-anniversary-tin-dueling-mirrors-card-list) | 371 | [`2024/YuGiOh-25th-Anniversary-Tin-Dueling-Mirrors.csv`](2024/YuGiOh-25th-Anniversary-Tin-Dueling-Mirrors.csv) |
| [Rage of the Abyss](https://yugioh.tradingcarddex.com/sets/rage-of-the-abyss-card-list) | 24 | [`2024/YuGiOh-Rage-of-the-Abyss.csv`](2024/YuGiOh-Rage-of-the-Abyss.csv) |
| [OTS Tournament Pack 26](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-26-card-list) | 4 | [`2024/YuGiOh-OTS-Tournament-Pack-26.csv`](2024/YuGiOh-OTS-Tournament-Pack-26.csv) |
| [Quarter Century Bonanza](https://yugioh.tradingcarddex.com/sets/quarter-century-bonanza-card-list) | 7 | [`2024/YuGiOh-Quarter-Century-Bonanza.csv`](2024/YuGiOh-Quarter-Century-Bonanza.csv) |
| [Crossover Breakers](https://yugioh.tradingcarddex.com/sets/crossover-breakers-card-list) | 22 | [`2024/YuGiOh-Crossover-Breakers.csv`](2024/YuGiOh-Crossover-Breakers.csv) |
| [The Lost Art Promotion 2024 H](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2024-h-card-list) | 1 | [`2024/YuGiOh-The-Lost-Art-Promotion-2024-H.csv`](2024/YuGiOh-The-Lost-Art-Promotion-2024-H.csv) |

### 2025 (22 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Supreme Darkness](https://yugioh.tradingcarddex.com/sets/supreme-darkness-card-list) | 96 | [`2025/YuGiOh-Supreme-Darkness.csv`](2025/YuGiOh-Supreme-Darkness.csv) |
| [Structure Deck: Blue-Eyes White Destiny](https://yugioh.tradingcarddex.com/sets/structure-deck-blue-eyes-white-destiny-card-list) | 6 | [`2025/YuGiOh-Structure-Deck-Blue-Eyes-White-Destiny.csv`](2025/YuGiOh-Structure-Deck-Blue-Eyes-White-Destiny.csv) |
| [OTS Tournament Pack 27](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-27-card-list) | 5 | [`2025/YuGiOh-OTS-Tournament-Pack-27.csv`](2025/YuGiOh-OTS-Tournament-Pack-27.csv) |
| [Maze of the Master](https://yugioh.tradingcarddex.com/sets/maze-of-the-master-card-list) | 59 | [`2025/YuGiOh-Maze-of-the-Master.csv`](2025/YuGiOh-Maze-of-the-Master.csv) |
| [Quarter Century Stampede](https://yugioh.tradingcarddex.com/sets/quarter-century-stampede-card-list) | 13 | [`2025/YuGiOh-Quarter-Century-Stampede.csv`](2025/YuGiOh-Quarter-Century-Stampede.csv) |
| [Alliance Insight](https://yugioh.tradingcarddex.com/sets/alliance-insight-card-list) | 100 | [`2025/YuGiOh-Alliance-Insight.csv`](2025/YuGiOh-Alliance-Insight.csv) |
| [OTS Tournament Pack 28](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-28-card-list) | 4 | [`2025/YuGiOh-OTS-Tournament-Pack-28.csv`](2025/YuGiOh-OTS-Tournament-Pack-28.csv) |
| [Duelist's Advance](https://yugioh.tradingcarddex.com/sets/duelists-advance-card-list) | 48 | [`2025/YuGiOh-Duelists-Advance.csv`](2025/YuGiOh-Duelists-Advance.csv) |
| [The Lost Art Promotion 2025 A](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2025-a-card-list) | 1 | [`2025/YuGiOh-The-Lost-Art-Promotion-2025-A.csv`](2025/YuGiOh-The-Lost-Art-Promotion-2025-A.csv) |
| [Justice Hunters](https://yugioh.tradingcarddex.com/sets/justice-hunters-card-list) | 39 | [`2025/YuGiOh-Justice-Hunters.csv`](2025/YuGiOh-Justice-Hunters.csv) |
| [The Lost Art Promotion 2025 B](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2025-b-card-list) | 1 | [`2025/YuGiOh-The-Lost-Art-Promotion-2025-B.csv`](2025/YuGiOh-The-Lost-Art-Promotion-2025-B.csv) |
| [Battles of Legend: Monster Mayhem](https://yugioh.tradingcarddex.com/sets/battles-of-legend-monster-mayhem-card-list) | 134 | [`2025/YuGiOh-Battles-of-Legend-Monster-Mayhem.csv`](2025/YuGiOh-Battles-of-Legend-Monster-Mayhem.csv) |
| [Limited Pack World Championship 2025](https://yugioh.tradingcarddex.com/sets/limited-pack-world-championship-2025-card-list) | 3 | [`2025/YuGiOh-Limited-Pack-World-Championship-2025.csv`](2025/YuGiOh-Limited-Pack-World-Championship-2025.csv) |
| [WCS 2025 Limited Pack](https://yugioh.tradingcarddex.com/sets/wcs-2025-limited-pack-card-list) | 2 | [`2025/YuGiOh-WCS-2025-Limited-Pack.csv`](2025/YuGiOh-WCS-2025-Limited-Pack.csv) |
| [2025 Mega-Pack Tin](https://yugioh.tradingcarddex.com/sets/2025-mega-pack-tin-card-list) | 422 | [`2025/YuGiOh-2025-Mega-Pack-Tin.csv`](2025/YuGiOh-2025-Mega-Pack-Tin.csv) |
| [The Lost Art Promotion 2025 C](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2025-c-card-list) | 1 | [`2025/YuGiOh-The-Lost-Art-Promotion-2025-C.csv`](2025/YuGiOh-The-Lost-Art-Promotion-2025-C.csv) |
| [Doom of Dimensions](https://yugioh.tradingcarddex.com/sets/doom-of-dimensions-card-list) | 98 | [`2025/YuGiOh-Doom-of-Dimensions.csv`](2025/YuGiOh-Doom-of-Dimensions.csv) |
| [OTS Tournament Pack 29](https://yugioh.tradingcarddex.com/sets/ots-tournament-pack-29-card-list) | 9 | [`2025/YuGiOh-OTS-Tournament-Pack-29.csv`](2025/YuGiOh-OTS-Tournament-Pack-29.csv) |
| [The Lost Art Promotion 2025 D](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2025-d-card-list) | 1 | [`2025/YuGiOh-The-Lost-Art-Promotion-2025-D.csv`](2025/YuGiOh-The-Lost-Art-Promotion-2025-D.csv) |
| [The Lost Art Promotion 2025 E](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2025-e-card-list) | 1 | [`2025/YuGiOh-The-Lost-Art-Promotion-2025-E.csv`](2025/YuGiOh-The-Lost-Art-Promotion-2025-E.csv) |
| [Phantom Revenge](https://yugioh.tradingcarddex.com/sets/phantom-revenge-card-list) | 32 | [`2025/YuGiOh-Phantom-Revenge.csv`](2025/YuGiOh-Phantom-Revenge.csv) |
| [The Lost Art Promotion 2025 F](https://yugioh.tradingcarddex.com/sets/the-lost-art-promotion-2025-f-card-list) | 1 | [`2025/YuGiOh-The-Lost-Art-Promotion-2025-F.csv`](2025/YuGiOh-The-Lost-Art-Promotion-2025-F.csv) |

### 2026 (3 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Rarity Collection 5](https://yugioh.tradingcarddex.com/sets/rarity-collection-5-card-list) | 205 | [`2026/YuGiOh-Rarity-Collection-5.csv`](2026/YuGiOh-Rarity-Collection-5.csv) |
| [Ultimate Tournament Pack 2](https://yugioh.tradingcarddex.com/sets/ultimate-tournament-pack-2-card-list) | 49 | [`2026/YuGiOh-Ultimate-Tournament-Pack-2.csv`](2026/YuGiOh-Ultimate-Tournament-Pack-2.csv) |
| [Glorious Victors](https://yugioh.tradingcarddex.com/sets/glorious-victors-card-list) | 80 | [`2026/YuGiOh-Glorious-Victors.csv`](2026/YuGiOh-Glorious-Victors.csv) |

### 2027 (2 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Immortal Phoenix](https://yugioh.tradingcarddex.com/sets/immortal-phoenix-card-list) | 13 | [`2027/YuGiOh-Immortal-Phoenix.csv`](2027/YuGiOh-Immortal-Phoenix.csv) |
| [Maze of Machines](https://yugioh.tradingcarddex.com/sets/maze-of-machines-card-list) | 15 | [`2027/YuGiOh-Maze-of-Machines.csv`](2027/YuGiOh-Maze-of-Machines.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
