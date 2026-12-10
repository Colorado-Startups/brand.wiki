# 🎨 Colorado Startups Brand Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["YAML & Tokens\ndata/ · tokens/"] --> TOOLS["Build & Gates\ntools/verify.sh"]
  TOOLS --> DIST["378 Shipped Assets\ndist/ · brand.json"]
  DIST --> GUIDE["Live Brand Guide\ncolorado-startups.github.io/brand/"]
  DIST --> KITS["Signed Releases\nbrand · organizer · press kits"]
  KITS --> SITES["6 Region & Org Sites\n.co network"]
  classDef source fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  classDef build fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef live fill:#ECFDF5,stroke:#059669,color:#065F46
  class DATA,TOOLS source
  class DIST,KITS build
  class GUIDE,SITES live
```

## 📊 KPIs

| Metric | State |
|---|---|
| Latest release | [`v5.0.0-rc.3`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.3) (`e3a4d60`, signed tag `2276154` `true valid`, [run 48448924994](https://github.com/Colorado-Startups/brand/actions/runs/48448924994), Decision 126 + [`#250`](https://github.com/Colorado-Startups/brand/issues/250)/[`#252`](https://github.com/Colorado-Startups/brand/pull/252)) |
| Previous RC & proof | [`v5.0.0-rc.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.2) (`f30d325`, signed tag `7ba9319`, proof [`#251`](https://github.com/Colorado-Startups/brand/pull/251)) + Luma `og:image` `1200x630` live ([`#226`](https://github.com/Colorado-Startups/brand/issues/226) closed) |
| Recent merges & closures | [`#258`](https://github.com/Colorado-Startups/brand/pull/258) (`b328351`, `39/1/9` handoff docs + Owner Q1-Q3 + queue), [`#257`](https://github.com/Colorado-Startups/brand/pull/257) (`8a6ec81`, Decision 127 `< 100 sq mi` regions & central Aurora), [`#256`](https://github.com/Colorado-Startups/brand/pull/256) (`874c91b`, closes [`#151`](https://github.com/Colorado-Startups/brand/issues/151), 5 editable templates live in `#templates`), [`#91`](https://github.com/Colorado-Startups/brand/issues/91) closed (decision 123), [`#254`](https://github.com/Colorado-Startups/brand/issues/254) closed, [`#253`](https://github.com/Colorado-Startups/brand/pull/253) (`c4054a3`), [`#255`](https://github.com/Colorado-Startups/brand/pull/255) (`a222fa4`) |
| Shipped assets (`dist/`) | 378 files (`373` in `dist/brand.json`, including 6 region social cards) |
| Live Brand Guide | [`colorado-startups.github.io/brand/`](https://colorado-startups.github.io/brand/) (0 rendered-audit findings, 2,385 colors, 5 editable links) |
| Locked 6 regions | Photon Mountain · Fusion Canyon · Space Peak · Therma Mesa · Aero Plateau · Genome Basin |
| Interactive assets | 11 Rive `.riv` scenes (native `replay`), 7 `.glb` 3D crests |
| Spend | `$0` (free GitHub runners + Chrome + Starter tiers) |

## 🚀 Next Session Pickup (Ordered by Priority, `39 Done · 1 Doing · 9 To do` · Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5) `0..12`)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  GEO["✅ Geo PR Done: website#217 + brand#257\n(< 100 sq mi regions, Decision 127)"] --> P0_150(["2. P0: #150 Signed v5.0.0\nGate R Passes"])
  W3["1. P1: W3 Consumers on rc.3\nC1..C5, C8..C10 (Wave-4 PRs open; C6 .github#42 Done)"] --> P0_150 --> W4["3. P2/P3 W4 Finish\n#232 Clips · #149 Scan · #92 Tabs · Optional Figma Starter Draft · #248 ($0)"]
```

| Order | Priority | Issue / Card | Owner / Dependency | Next Concrete Action |
|---:|---|---|---|---|
| 1 | `P0` | [`#150`](https://github.com/Colorado-Startups/brand/issues/150) Release `v5.0.0` | Ready after W3 consumers pass Gate R | Cut signed `v5.0.0` once Wave-4 consumers pass Gate R (`website#217` and `brand#257` Decision 127 already merged) |
| 2 | `P1` | `C1..C4, C8..C10` (`rc.3`) | Active Wave-4 consumer PRs | Merge open Wave-4 PRs (`space-peak#302`, `photon-mountain#140`, `fusion-canyon#43`, `genome-basin#10`, `aero-plateau#10`, `therma-mesa#10`) pinned to `v5.0.0-rc.3` and `< 100 sq mi` regions (`.github` `C6` already on `rc.3` via `.github#42` `a967a6f`) |
| 3 | `P1` | `C5` (`coloradostartups-site`) | Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5) | Pin `v5.0.0-rc.3` (`e3a4d60`) for volunteer kit and cards |
| 4 | `P2` | [`#232`](https://github.com/Colorado-Startups/brand/issues/232) Website brand clips | Wait for `website` `W2` | Coordinate with Lane 3 (`coloradostartups.org`) to swap finished region clips |
| 5 | `P2` | [`#149`](https://github.com/Colorado-Startups/brand/issues/149) Final scan (`U42`) | After `v5.0.0` tag | Run section 15 final scan across every Brand Guide page and asset (optional free Starter Figma Draft file if useful) |
| 6 | `P3` | [`#92`](https://github.com/Colorado-Startups/brand/issues/92) Quality feature tabs | After `v5.0.0` tag | Build per-feature Quality/Speed/Consumption tabs (`U40`) |
| 7 | `P3` | [`#248`](https://github.com/Colorado-Startups/brand/issues/248) Therma Mesa art | Deferred post-`v5.0.0` (`$0` lane) | Paul confirmed `2026-12-09`: defer post-`v5.0.0` on `$0` render lane |

## 🧩 Editable Templates (`#151` Done, Live in [`#templates`](https://colorado-startups.github.io/brand/#templates))

| Platform | Asset | Link | Share Status |
|---|---|---|---|
| **Google Slides** | 13-slide Master Brand v5 Deck | [One-click Copy](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/copy) · [View](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/edit?usp=sharing) | ✅ Public (`anyoneWithLink` reader) |
| **Canva Deck** | 5-slide Brand v5 Deck (`DAHdSWTMxFM`) | [`canva.link/b2rfldjdzxgwb4n`](https://canva.link/b2rfldjdzxgwb4n) | ✅ Public (`Anyone with the link`, `Can view`; `#254` fixed & closed) |
| **Canva Social** | `1080x1080` Spotlight (`DAHdSbQwMG0`) | [`canva.link/97rm4yocqtlfk12`](https://canva.link/97rm4yocqtlfk12) | ✅ Public (`Anyone with the link`, `Can view`) |
| **Canva Event Cover** | `1600x800` Banner (`DAHdSWmxUUM`) | [`canva.link/0zghduwth2y36yi`](https://canva.link/0zghduwth2y36yi) | ✅ Public (`Anyone with the link`, `Can view`) |
| **Adobe Express** | 13-slide Brand v5 Deck (Slide 5 table swapped to free PNG) | [`express.adobe.com/publishedV2/...42a9911d`](https://express.adobe.com/publishedV2/urn:aaid:sc:US:42a9911d-f075-5a7b-ad48-362ab47db513) | ✅ Public (`Publish document` + `Allow remix`, HTTP `200`, anonymous `Remix` verified) |
| **Figma Tokens** | 8 DTCG token files (`dist/figma/`) | [`dist/figma/`](https://github.com/Colorado-Startups/brand/tree/main/dist/figma) | ✅ Shipped (`$0` Starter plan; optional free Starter Design file post-`v5.0.0`) |

## 🏔️ Locked 6-Region Matrix (Decisions 125 & 127, All `< 100 sq mi`)

| Region | Area | Domain | Geography & Towns | Hue |
|---|---|---|---|---|
| **Photon Mountain** | `75 sq mi` (`0.79x`) | `photonmountain.co` | Flatirons · Boulder, Golden, Arvada, Denver | Aspen Gold (`#FFD100`) |
| **Fusion Canyon** | `81 sq mi` (`0.85x`) | `fusioncanyon.co` | Poudre Canyon · Fort Collins, Loveland, Windsor | Alpenglow (`#FF9B5A`) |
| **Space Peak** | `89 sq mi` (`0.94x`) | `spacepeak.co` | Pikes Peak · Colorado Springs, Manitou Springs (`Fountain` on map) | Bluebird (`#71BFFF`) |
| **Therma Mesa** | `97 sq mi` (`1.02x`) | `thermamesa.co` | Florida Mesa & San Juan Basin · Durango, Bayfield (`Pagosa Springs` nearby) | Meadow (`#75E07C`) |
| **Aero Plateau** | `92 sq mi` (`0.97x`) | `aeroplateau.co` | Colorado High Plains · Centennial, Lone Tree, Greenwood Village (`Watkins` nearby) | Red Rocks (`#FD7276`) |
| **Genome Basin** | `82 sq mi` (`0.86x`) | `genomebasin.co` | Denver Basin · Aurora (Fitzsimons & CU Anschutz), Glendale, Cherry Hills Village (Decision 127) | Hanging Lake (`#14DFE0`) |

## 📚 Canonical Docs

| Document | Purpose |
|---|---|
| [`CLAUDE.md`](https://github.com/Colorado-Startups/brand/blob/main/CLAUDE.md) | Repo rules, precedence, verify command, PR workflow |
| [`decisions.md`](https://github.com/Colorado-Startups/brand/blob/main/decisions.md) | Locked brand calls (decisions 1 to 127) |
| [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) | Release notes and `Consumers must` checklists |
| [`dist/README.md`](https://github.com/Colorado-Startups/brand/blob/main/dist/README.md) | Complete index of all 378 shipped files |
| [`LICENSING.md`](https://github.com/Colorado-Startups/brand/blob/main/LICENSING.md) | CC0 1.0 marks, CC BY 3.0/2.0 art, Rive & Meshy terms |
| [`governance/releases/02-release-steps.md`](https://github.com/Colorado-Startups/brand/blob/main/governance/releases/02-release-steps.md) | Tagging, immutable release pipeline, consumer pulls |
