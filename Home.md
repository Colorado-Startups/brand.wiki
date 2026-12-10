# 🎨 Colorado Startups Brand Wiki

```mermaid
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
| Recent closures | [`#91`](https://github.com/Colorado-Startups/brand/issues/91) closed (superseded by `dist/skill/` + `dist/figma/`), [`#254`](https://github.com/Colorado-Startups/brand/issues/254) closed (Canva Slide 2 `CC0 1.0`, `378`, `rc.3`), [`#253`](https://github.com/Colorado-Startups/brand/pull/253) (`c4054a3`), [`#255`](https://github.com/Colorado-Startups/brand/pull/255) (`a222fa4`) |
| Shipped assets (`dist/`) | 378 files (`373` in `dist/brand.json`, including 6 region social cards) |
| Live Brand Guide | [`colorado-startups.github.io/brand/`](https://colorado-startups.github.io/brand/) (0 rendered-audit findings, 2,385 colors) |
| Locked 6 regions | Photon Mountain · Fusion Canyon · Space Peak · Therma Mesa · Aero Plateau · Genome Basin |
| Interactive assets | 11 Rive `.riv` scenes (native `replay`), 7 `.glb` 3D crests |
| Spend | `$0` (free GitHub runners + Chrome + Starter tiers) |

## 🚀 Next Session Pickup (Ordered by Priority)

```mermaid
flowchart LR
  NOW["1. P1 #151: Merge Ready PR #256\n5 Editable Links in Guide"] --> GEO["2. Held Lock: 1d628aa5 Geo PR\n(< 100 sq mi regions in Brand)"]
  W3["3. P1: W3 Consumers on rc.3\nC1..C5, C8..C10 (Lane 3 active; C6 .github#42 Done)"] --> P0_150(["4. P0: #150 Signed v5.0.0\nGate R Passes"])
  GEO --> P0_150 --> W4["5. P2/P3 W4 Finish\n#232 Clips · #149 Scan · #92 Tabs · Optional Figma Starter Draft · #248 ($0)"]
```

| Order | Priority | Issue / Card | Owner / Dependency | Next Concrete Action |
|---:|---|---|---|---|
| 1 | `P0` | [`#150`](https://github.com/Colorado-Startups/brand/issues/150) Release `v5.0.0` | Held for `1d628aa5` Geo PR + W3 | Cut signed `v5.0.0` after `1d628aa5` Part 2 (`decisions.md` + `data/world.yaml`) merges & W3 consumers pass Gate R |
| 2 | `P1` | [`#151`](https://github.com/Colorado-Startups/brand/issues/151) Editable Templates | PR [`#256`](https://github.com/Colorado-Startups/brand/pull/256) (`fa0bbc8`, Devin Review green) | Squash-merge `#256` once `ci / ci-ok` & `pr-reviewer` complete -> closes `#151` & updates `#templates` |
| 3 | `P1` | `C1..C4, C8..C10` (`rc.3`) | Active under **Lane 3** (`73c2227e`) | Let Lane 3 pin `v5.0.0-rc.3` across `website` + 6 place repos (`.github` `C6` already on `rc.3` via `.github#42`); watch `1d628aa5` geo update |
| 4 | `P1` | `C5` (`coloradostartups-site`) | Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5) | Pin `v5.0.0-rc.3` (`e3a4d60`) for volunteer kit and cards |
| 5 | `P2` | [`#232`](https://github.com/Colorado-Startups/brand/issues/232) Website brand clips | Wait for `website` `W2` | Coordinate with Lane 3 (`coloradostartups.org`) to swap finished region clips |
| 6 | `P2` | [`#149`](https://github.com/Colorado-Startups/brand/issues/149) Final scan (`U42`) | After `v5.0.0` tag | Run section 15 final scan across every Brand Guide page and asset (optional free Starter Figma Draft file if useful) |
| 7 | `P3` | [`#92`](https://github.com/Colorado-Startups/brand/issues/92) Quality feature tabs | After `v5.0.0` tag | Build per-feature Quality/Speed/Consumption tabs (`U40`) |
| 8 | `P3` | [`#248`](https://github.com/Colorado-Startups/brand/issues/248) Therma Mesa art | Deferred post-`v5.0.0` (`$0` lane) | Paul confirmed `2026-12-09`: defer post-`v5.0.0` on `$0` render lane |

## 🧩 Editable Templates (`#151`, Wired in [`#256`](https://github.com/Colorado-Startups/brand/pull/256))

| Platform | Asset | Link | Share Status |
|---|---|---|---|
| **Google Slides** | 13-slide Master Brand v5 Deck | [One-click Copy](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/copy) · [View](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/edit?usp=sharing) | ✅ Public (`anyoneWithLink` reader) |
| **Canva Deck** | 5-slide Brand v5 Deck (`DAHdSWTMxFM`) | [`canva.link/b2rfldjdzxgwb4n`](https://canva.link/b2rfldjdzxgwb4n) | ✅ Public (`Anyone with the link`, `Can view`; `#254` fixed & closed) |
| **Canva Social** | `1080x1080` Spotlight (`DAHdSbQwMG0`) | [`canva.link/97rm4yocqtlfk12`](https://canva.link/97rm4yocqtlfk12) | ✅ Public (`Anyone with the link`, `Can view`) |
| **Canva Event Cover** | `1600x800` Banner (`DAHdSWmxUUM`) | [`canva.link/0zghduwth2y36yi`](https://canva.link/0zghduwth2y36yi) | ✅ Public (`Anyone with the link`, `Can view`) |
| **Adobe Express** | 13-slide Brand v5 Deck (Slide 5 table swapped to free PNG) | [`express.adobe.com/publishedV2/...42a9911d`](https://express.adobe.com/publishedV2/urn:aaid:sc:US:42a9911d-f075-5a7b-ad48-362ab47db513) | ✅ Public (`Publish document` + `Allow remix`, HTTP `200`, anonymous `Remix` verified) |
| **Figma Tokens** | 8 DTCG token files (`dist/figma/`) | [`dist/figma/`](https://github.com/Colorado-Startups/brand/tree/main/dist/figma) | ✅ Shipped (`$0` Starter plan; optional free Starter Design file post-`v5.0.0`) |

## 🏔️ Locked 6-Region Matrix (Decision 125)

| Region | Domain | Geography & Towns | Hue |
|---|---|---|---|
| **Photon Mountain** | `photonmountain.co` | Flatirons · Boulder, Golden, Arvada, Denver | Aspen Gold (`#FFD100`) |
| **Fusion Canyon** | `fusioncanyon.co` | Poudre Canyon · Fort Collins, Loveland, Windsor | Alpenglow (`#FF9B5A`) |
| **Space Peak** | `spacepeak.co` | Pikes Peak · Colorado Springs, Manitou Springs | Bluebird (`#71BFFF`) |
| **Therma Mesa** | `thermamesa.co` | Florida Mesa & San Juan Basin · Durango, Pagosa Springs | Meadow (`#75E07C`) |
| **Aero Plateau** | `aeroplateau.co` | Colorado High Plains · Centennial, Watkins, Littleton, Lone Tree | Red Rocks (`#FD7276`) |
| **Genome Basin** | `genomebasin.co` | Denver Basin · Aurora (Fitzsimons & CU Anschutz; `< 100 sq mi` geo update in flight) | Hanging Lake (`#14DFE0`) |

## 📚 Canonical Docs

| Document | Purpose |
|---|---|
| [`CLAUDE.md`](https://github.com/Colorado-Startups/brand/blob/main/CLAUDE.md) | Repo rules, precedence, verify command, PR workflow |
| [`decisions.md`](https://github.com/Colorado-Startups/brand/blob/main/decisions.md) | Locked brand calls (decisions 1 to 126) |
| [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) | Release notes and `Consumers must` checklists |
| [`dist/README.md`](https://github.com/Colorado-Startups/brand/blob/main/dist/README.md) | Complete index of all 378 shipped files |
| [`LICENSING.md`](https://github.com/Colorado-Startups/brand/blob/main/LICENSING.md) | CC0 1.0 marks, CC BY 3.0/2.0 art, Rive & Meshy terms |
| [`governance/releases/02-release-steps.md`](https://github.com/Colorado-Startups/brand/blob/main/governance/releases/02-release-steps.md) | Tagging, immutable release pipeline, consumer pulls |
