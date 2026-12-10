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
| Strategy 2026 proofs | Refreshed all 6 Colorado pillar proofs ([`#253`](https://github.com/Colorado-Startups/brand/pull/253) at `c4054a3`) |
| Shipped assets (`dist/`) | 378 files (`373` in `dist/brand.json`, including 6 region social cards) |
| Live Brand Guide | [`colorado-startups.github.io/brand/`](https://colorado-startups.github.io/brand/) (0 rendered-audit findings, 2,385 colors) |
| Locked 6 regions | Photon Mountain · Fusion Canyon · Space Peak · Therma Mesa · Aero Plateau · Genome Basin |
| Interactive assets | 11 Rive `.riv` scenes (native `replay`), 7 `.glb` 3D crests |
| Spend | `$0` (free GitHub runners + local Pillow/shasum) |

## 🧩 Editable Templates (`#151`)

| Platform | Asset | Link | Share Status |
|---|---|---|---|
| **Google Slides** | 13-slide Master Brand v5 Deck | [Open](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/edit?usp=sharing) · [Copy](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/copy) | ✅ Public (`anyoneWithLink`) |
| **Canva Presentation** | 5-slide Brand v5 Deck (`DAHdSWTMxFM`) | [`canva.link/b2rfldjdzxgwb4n`](https://canva.link/b2rfldjdzxgwb4n) · [View](https://www.canva.com/d/FscvkGP0zuYQisT) | ✅ Public (`Anyone with the link`) |
| **Canva Social & Event** | Spotlight + Event Cover (`FAHdSXPtyH8`) | [Folder](https://www.canva.com/folder/FAHdSXPtyH8) · [Social](https://www.canva.com/d/pX0lktVbQP7_CX1) · [Event](https://www.canva.com/d/E62dhSUHQZInYNI) | 🟨 Built in folder (individual public links optional) |
| **Adobe Express** | 13-slide Brand v5 Deck | [Project](https://express.adobe.com/id/urn:aaid:sc:US:924f5798-a737-40ec-be2f-f7cc4c78dca7) | ⏳ Built; Share click pending |

## 📌 Open Work

| Issue | Scope | Wave / Priority |
|---|---|---|
| [`#150`](https://github.com/Colorado-Startups/brand/issues/150) | `v5.0.0` release line (`alpha.2` to `rc.3` shipped; `v5.0.0` after W3 consumers) | `P0` · In Progress |
| [`#151`](https://github.com/Colorado-Startups/brand/issues/151) | Editable templates + Brand Guide links PR | `P1` · In Progress |
| [`#232`](https://github.com/Colorado-Startups/brand/issues/232) | Place finished brand clips on `coloradostartups.org` | `P2` · W3 (`C4`) |
| [`#149`](https://github.com/Colorado-Startups/brand/issues/149) | Quality final scan of every page and asset (`U42`) | `P2` · W4 |
| [`#91`](https://github.com/Colorado-Startups/brand/issues/91) | Legacy `claude.ai` Design System artifact (candidate to close under decision 123) | `P3` · W4 |
| [`#92`](https://github.com/Colorado-Startups/brand/issues/92) | Quality feature tabs with speed and consumption (`U40`) | `P3` · W4 |
| [`#248`](https://github.com/Colorado-Startups/brand/issues/248) | Optional Durango / Florida Mesa geothermal art refresh for Therma Mesa | `P3` · Optional |
| [`#254`](https://github.com/Colorado-Startups/brand/issues/254) | Canva Presentation slide 2 `CC0 1.0` typo, `378`/`rc.3` count, and slide 4 spacing | `P3` · Bug |

## 🏔️ Locked 6-Region Matrix (Decision 125)

| Region | Domain | Geography & Towns | Hue |
|---|---|---|---|
| **Photon Mountain** | `photonmountain.co` | Flatirons · Boulder, Golden, Arvada, Denver | Aspen Gold (`#FFD100`) |
| **Fusion Canyon** | `fusioncanyon.co` | Poudre Canyon · Fort Collins, Loveland, Windsor | Alpenglow (`#FF9B5A`) |
| **Space Peak** | `spacepeak.co` | Pikes Peak · Colorado Springs, Manitou Springs | Bluebird (`#71BFFF`) |
| **Therma Mesa** | `thermamesa.co` | Florida Mesa & San Juan Basin · Durango, Pagosa Springs | Meadow (`#75E07C`) |
| **Aero Plateau** | `aeroplateau.co` | Colorado High Plains · Centennial, Watkins, Littleton, Lone Tree | Red Rocks (`#FD7276`) |
| **Genome Basin** | `genomebasin.co` | Denver Basin · Aurora (Fitzsimons & CU Anschutz) | Hanging Lake (`#14DFE0`) |

## 📚 Canonical Docs

| Document | Purpose |
|---|---|
| [`CLAUDE.md`](https://github.com/Colorado-Startups/brand/blob/main/CLAUDE.md) | Repo rules, precedence, verify command, PR workflow |
| [`decisions.md`](https://github.com/Colorado-Startups/brand/blob/main/decisions.md) | Locked brand calls (decisions 1 to 126) |
| [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) | Release notes and `Consumers must` checklists |
| [`dist/README.md`](https://github.com/Colorado-Startups/brand/blob/main/dist/README.md) | Complete index of all 378 shipped files |
| [`LICENSING.md`](https://github.com/Colorado-Startups/brand/blob/main/LICENSING.md) | CC0 1.0 marks, CC BY 3.0/2.0 art, Rive & Meshy terms |
| [`governance/releases/02-release-steps.md`](https://github.com/Colorado-Startups/brand/blob/main/governance/releases/02-release-steps.md) | Tagging, immutable release pipeline, consumer pulls |
