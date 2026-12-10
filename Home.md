# 🎨 Colorado Startups Brand Wiki

```mermaid
flowchart LR
  DATA["YAML & Tokens\ndata/ · tokens/"] --> TOOLS["Build & Gates\ntools/verify.sh"]
  TOOLS --> DIST["375 Shipped Assets\ndist/ · brand.json"]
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
| Latest release | [`v5.0.0-rc.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.2) (`f30d325`, signed tag `7ba9319`, proof [`#251`](https://github.com/Colorado-Startups/brand/pull/251)) |
| Luma & channels | [luma.com/coloradostartups](https://luma.com/coloradostartups) `og:image` `1200x630` live ([`#226`](https://github.com/Colorado-Startups/brand/issues/226) closed) |
| Shipped assets (`dist/`) | 375 files (`370` in `dist/brand.json`) |
| Live Brand Guide | [`colorado-startups.github.io/brand/`](https://colorado-startups.github.io/brand/) (0 rendered-audit findings, 2,385 colors) |
| Locked 6 regions | Photon Mountain · Fusion Canyon · Space Peak · Therma Mesa · Aero Plateau · Genome Basin |
| Interactive assets | 11 Rive `.riv` scenes (native `replay`), 7 `.glb` 3D crests |
| Spend | `$0` (free GitHub runners + local Pillow/shasum) |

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
| [`decisions.md`](https://github.com/Colorado-Startups/brand/blob/main/decisions.md) | Locked brand calls (decisions 1 to 125) |
| [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) | Release notes and `Consumers must` checklists |
| [`dist/README.md`](https://github.com/Colorado-Startups/brand/blob/main/dist/README.md) | Complete index of all 375 shipped files |
| [`LICENSING.md`](https://github.com/Colorado-Startups/brand/blob/main/LICENSING.md) | CC0 1.0 marks, CC BY 3.0/2.0 art, Rive & Meshy terms |
| [`governance/releases/02-release-steps.md`](https://github.com/Colorado-Startups/brand/blob/main/governance/releases/02-release-steps.md) | Tagging, immutable release pipeline, consumer pulls |
