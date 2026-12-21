# Aquarium Species Husbandry Baselines & Commercial Equipment Specs

Clean-room, zero-scraped-copy reference datasets covering **289 aquarium species (141 saltwater, 147 freshwater, 1 brackish — 208 linked to FishBase SpecCodes and 154 linked to WoRMS AphiaIDs)** and **104 commercial aquarium equipment & standard tank specs (30 commercial tank footprints + filters, protein skimmers, heaters, lights, and wavemakers)**.

> **Interactive 3D Stocking & Compatibility Simulator:** Want automated bioload calculations, territorial & predation conflict checks, coral reef-safety audits, and 3D swim-zone previews? Use **[TankScale](https://tank.cleartoolhub.com)** ([Technical Dossier](https://cleartoolhub.com/workbenches/tankscale/)).

## Dataset Inventory

| File | Records | Format | Contents |
| --- | :---: | :---: | --- |
| `data/species.json` / `.csv` | 289 | JSON + CSV | Scientific name, family, adult length, minimum tank volume & horizontal swim length, temperature/pH/salinity/GH ranges, schooling minimums, reef-safety ratings, stocking order tiers, and FishBase/WoRMS taxonomic provenance IDs |
| `data/equipment.json` / `.csv` | 104 | JSON + CSV | Official manufacturer flow rates (GPH), tank gallon ratings, heavy-bioload skimmer ratings, and exact L x W x H dimensions for 30 standard commercial aquariums |

## Benchmark Preview: Species Husbandry & Reef-Safety Baselines

| Common Name | Scientific Name | Water | Adult (in) | Min Gal / Len (in) | Temp (F) | Reef Safe | Tier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ocellaris Clownfish | Amphiprion ocellaris | saltwater | 3 | 20g / 20" | 74-80 | safe | Tier 2 |
| Yellow Tang | Zebrasoma flavescens | saltwater | 8 | 100g / 48" | 75-80 | safe | Tier 4 |
| Blue Hippo Tang | Paracanthurus hepatus | saltwater | 12 | 180g / 72" | 75-80 | safe | Tier 4 |
| Flame Angelfish | Centropyge loriculus | saltwater | 4 | 55g / 36" | 74-80 | caution | Tier 3 |
| Neon Tetra | Paracheirodon innesi | freshwater | 1.5 | 10g / 20" | 70-78 | na | Tier 1 |
| Oscar Cichlid | Astronotus ocellatus | freshwater | 14 | 75g / 48" | 74-81 | na | Tier 4 |
| Otocinclus Dwarf Catfish | Otocinclus vittatus | freshwater | 1.75 | 10g / 20" | 72-79 | na | Tier 3 |
| Amano Algae-Eating Shrimp | Caridina multidentata | freshwater | 2 | 10g / 16" | 65-79 | na | Tier 1 |

## Benchmark Preview: Commercial Tank Dimensions

| Brand & Model | Gallons | Length (in) | Width (in) | Height (in) | Source |
| --- | --- | --- | --- | --- | --- |
| Aqueon 5.5 Gallon Standard Glass | 5.5 | 16.25 | 8.4 | 10.5 | Aqueon official SKU 100110005 specs (16.25 x 8.4 x 10.5 in exterior with trim, 5.5g display, sumpless) |
| Aqueon 10 Gallon Standard Glass | 10 | 20.25 | 10.5 | 12.6 | Aqueon official SKU 100110010 specs (20.25 x 10.5 x 12.6 in exterior with trim, 10g display, sumpless) |
| Aqueon 15 Gallon Standard Glass | 15 | 24.5 | 12.5 | 12.75 | Aqueon official SKU 100110015 specs (24.5 x 12.5 x 12.75 in exterior with trim, 15g display, sumpless) |
| Aqueon 20 Gallon High Standard | 20 | 24.25 | 12.5 | 16.75 | Aqueon official SKU 100110020 specs (24.25 x 12.5 x 16.75 in exterior with trim [nominal 24x12x16], 20g display, sumpless) |
| Aqueon 20 Gallon Long Standard | 20 | 30.25 | 12.5 | 12.75 | Aqueon official SKU 100110021 specs (30.25 x 12.5 x 12.75 in exterior with trim [nominal 30x12x12], 20g display, sumpless) |
| Aqueon 29 Gallon Standard Glass | 29 | 30.25 | 12.5 | 18.75 | Aqueon official SKU 100110029 specs (30.25 x 12.5 x 18.75 in exterior with trim, 29g display, sumpless) |
| Coralife LED BioCube 32 AIO | 32 | 20.25 | 21.875 | 19.125 | Coralife BioCube 32 official manual specs (20.25 x 21.875 x 19.125 in tank body; 21.5 in overall height incl. LED canopy hood; 32g nominal AIO incl. rear chamber, ~24-25g swimming display) |
| Aqueon 40 Gallon Breeder | 40 | 36.25 | 18.25 | 17 | Aqueon official SKU 100110040 specs (36.25 x 18.25 x 17.0 in exterior with trim [nominal 36x18x16], 40g display, sumpless) |

## Quick Start

```bash
npm test
```

```python
import pandas as pd
sp = pd.read_csv("data/species.csv")
tangs = sp[sp["family"] == "Acanthuridae"][["commonName", "minTankGallons", "minTankLengthInches", "stockingOrderTier"]]
print(tangs.to_string(index=False))
```

## Husbandry Disclaimer

Biological temperament varies by individual animal, aquascape cover, feeding schedule, and tank maturity. Minimum tank volumes and horizontal swim lengths reflect conservative long-term welfare consensus rather than short-term juvenile holding.

## Report a Taxonomic or Husbandry Correction

Reefers and freshwater aquarists can open a structured **[Data Correction Issue](https://github.com/cleartoolhub/aquarium-species-and-equipment-specs/issues/new/choose)** citing FishBase, manufacturer datasheets, or documented husbandry consensus.

---
Maintained by **[ClearToolHub](https://cleartoolhub.com)** | Live 3D Stocking Simulator: **[https://tank.cleartoolhub.com](https://tank.cleartoolhub.com)**
