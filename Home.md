# 🎨 Colorado Startups Brand Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["YAML & Tokens\ndata/ · tokens/"] --> TOOLS["Build & Gates\ntools/verify.sh"]
  TOOLS --> DIST["380 Shipped Assets\ndist/ · brand.json"]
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
| Latest release | [**`v5.3.2`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.3.2) (`b6ec2ed`, signed tag `v5.3.2`, [run 48685490338](https://github.com/Colorado-Startups/brand/actions/runs/48685490338), Decision 134 `Guildalf` unification [`#271`](https://github.com/Colorado-Startups/brand/pull/271) + Decision 135 `Assistwen` [`#272`](https://github.com/Colorado-Startups/brand/pull/272), changelog [`#273`](https://github.com/Colorado-Startups/brand/pull/273)) |
| Previous releases | [`v5.2.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.2.0) (`a5e35ee`, [PR #268](https://github.com/Colorado-Startups/brand/pull/268)), [`v5.1.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.1.0) (`7b35c7a`), [`v5.0.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0) (`862c358`), [`v5.0.0-rc.3`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.3) (`e3a4d60`), [`v5.0.0-rc.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.2) (`f30d325`, proof [`#251`](https://github.com/Colorado-Startups/brand/pull/251)) + Luma `og:image` `1200x630` live ([`#226`](https://github.com/Colorado-Startups/brand/issues/226) closed) |
| Recent merges & closures | [`#275`](https://github.com/Colorado-Startups/brand/pull/275) (`Decision 136`, `Perkules`), [`#273`](https://github.com/Colorado-Startups/brand/pull/273) (`b6ec2ed`, `v5.3.2`), [`#271`](https://github.com/Colorado-Startups/brand/pull/271) (`c40e82a`, Decision 134), [`#272`](https://github.com/Colorado-Startups/brand/pull/272) (`9b22ec8`, Decision 135), [`#268`](https://github.com/Colorado-Startups/brand/pull/268) (`a5e35ee`, `v5.2.0`), [`#266`](https://github.com/Colorado-Startups/brand/pull/266) (Decision 132), [`#265`](https://github.com/Colorado-Startups/brand/pull/265) (`7b35c7a`, `v5.1.0`) |
| Characters (`data/world.yaml`) | Claudius (`live`), Linken (`live`), Webseidon (`live`, `agents_page: true`), Guildalf (`live`, `agents_page: true`, unified keeper + project identity), Legallas (`agents_page: false`), Assistwen (`#269` pending portrait); `TRADEMARKS.md`: +Perkules (`#274` pending portrait) |
| Shipped assets (`dist/`) | 380 files (`374` in `dist/brand.json`, including 6 region social cards and `guildalf.jpg`) |
| Live Brand Guide | [`colorado-startups.github.io/brand/`](https://colorado-startups.github.io/brand/) (0 rendered-audit findings, 2,385 colors, 5 editable links) |
| Locked 6 regions | Photon Mountain · Fusion Canyon · Space Peak · Therma Mesa · Aero Plateau · Genome Basin |
| Interactive assets | 11 Rive `.riv` scenes (native `replay`), 7 `.glb` 3D crests |
| Spend | `$0` (free GitHub runners + Chrome + Starter tiers) |

## 🚀 Next Session Pickup (`85 Done · 0 In Progress · 9 Todo` · Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5) `0..8`)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DONE["✅ v5.3.2 + Decisions 134-136 Shipped<br/>Guildalf · Assistwen · Perkules (#275)"] --> CONS["1. P1 Consumers on Latest<br/>C4 website · C5 coloradostartups-site"] --> W4["2. P2/P3 Finish<br/>#232 Clips · #149 Scan · #269/#274 Art · #92 · #248 · L0-L5"]
```

| Pos | Priority | Issue / Card | Owner / Dependency | Next Concrete Action |
|---:|---|---|---|---|
| `0` | `P1` | `C4` (`coloradostartups.org`) | `website` (`#251` `v5.3.2` merged) | Pair remaining `v5.0.0` region clips (`#232`) and finish consumer checklist |
| `1` | `P1` | `C5` (`coloradostartups-site`) | Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5) | Pull latest volunteer kit and `Consumers must` items |
| `2` | `P2` | [`#232`](https://github.com/Colorado-Startups/brand/issues/232) Website brand clips | Paired with `C4` | Swap finished `v5.0.0` region clips on `coloradostartups.org` and verify live playback |
| `3` | `P2` | [`#149`](https://github.com/Colorado-Startups/brand/issues/149) Final scan (`U42`) | Unblocked by `v5.0.0` | Run plan section 15 final scan across every Brand Guide page and `dist/` asset (+ optional free Starter Figma Draft) |
| `4` | `P2` | [`#269`](https://github.com/Colorado-Startups/brand/issues/269) Assistwen portrait | Unblocked by `#272` | Render and grade `dist/social/assistwen.jpg` + register `data/world.yaml` |
| `5` | `P2` | [`#274`](https://github.com/Colorado-Startups/brand/issues/274) Perkules portrait | Unblocked by `#275` | Render and grade `dist/social/perkules.jpg` + register `data/world.yaml` |
| `6` | `P3` | [`#92`](https://github.com/Colorado-Startups/brand/issues/92) Quality feature tabs | Unblocked by `v5.0.0` | Build per-feature Quality/Speed/Consumption tabs (`U40`) |
| `7` | `P3` | [`#248`](https://github.com/Colorado-Startups/brand/issues/248) Therma Mesa art | Deferred post-`v5.0.0` (`$0` lane) | Paul confirmed `2026-12-09`: defer post-`v5.0.0` on `$0` render lane |
| `8` | `P3` | `Design L0-L5 ascent SVG crest badges` | Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5) | Create Trailhead to 14er ascent SVG crest badge set (Decision 131) |

## 🧩 Editable Templates (`#151` Done, Live in [`#templates`](https://colorado-startups.github.io/brand/#templates))

| Platform | Asset | Link | Share Status |
|---|---|---|---|
| **Google Slides** | 13-slide Master Brand v5 Deck | [One-click Copy](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/copy) · [View](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/edit?usp=sharing) | ✅ Public (`anyoneWithLink` reader) |
| **Canva Deck** | 5-slide Brand v5 Deck (`DAHdSWTMxFM`) | [`canva.link/b2rfldjdzxgwb4n`](https://canva.link/b2rfldjdzxgwb4n) | ✅ Public (`Anyone with the link`, `Can view`; `#254` fixed & closed) |
| **Canva Social** | `1080x1080` Spotlight (`DAHdSbQwMG0`) | [`canva.link/97rm4yocqtlfk12`](https://canva.link/97rm4yocqtlfk12) | ✅ Public (`Anyone with the link`, `Can view`) |
| **Canva Event Cover** | `1600x800` Banner (`DAHdSWmxUUM`) | [`canva.link/0zghduwth2y36yi`](https://canva.link/0zghduwth2y36yi) | ✅ Public (`Anyone with the link`, `Can view`) |
| **Adobe Express** | 13-slide Brand v5 Deck (Slide 5 table swapped to free PNG) | [`express.adobe.com/publishedV2/...42a9911d`](https://express.adobe.com/publishedV2/urn:aaid:sc:US:42a9911d-f075-5a7b-ad48-362ab47db513) | ✅ Public (`Publish document` + `Allow remix`, HTTP `200`, anonymous `Remix` verified) |
| **Figma Tokens** | 8 DTCG token files (`dist/figma/`) | [`dist/figma/`](https://github.com/Colorado-Startups/brand/tree/main/dist/figma) | ✅ Shipped (`$0` Starter plan; optional free Starter Design file post-`v5.0.0`) |

## 🏔️ Locked 6-Region Matrix (Decisions 125 to 129, `< 100 sq mi`, `<= 8` Soft Road Target)

| Region | Area · Roads | Domain | Geography & Towns | Hue |
|---|---|---|---|---|
| **Photon Mountain** | `99 sq mi` (`1.04x`) · `10` roads | `photonmountain.co` | Flatirons · Boulder, Golden, Arvada, Denver | Aspen Gold (`#FFD100`) |
| **Fusion Canyon** | `81 sq mi` (`0.85x`) · `6` roads | `fusioncanyon.co` | Poudre Canyon · Fort Collins, Loveland, Windsor | Alpenglow (`#FF9B5A`) |
| **Space Peak** | `89 sq mi` (`0.94x`) · `5` roads | `spacepeak.co` | Pikes Peak · Colorado Springs, Manitou Springs (`Fountain` on map) | Bluebird (`#71BFFF`) |
| **Therma Mesa** | `71 sq mi` (`0.75x`) · `7` roads | `thermamesa.co` | Florida Mesa & San Juan Basin · Durango, Bayfield (`Pagosa Springs` nearby) | Meadow (`#75E07C`) |
| **Aero Plateau** | `96 sq mi` (`1.01x`) · `8` roads | `aeroplateau.co` | Colorado High Plains · Centennial, Lone Tree, Greenwood Village (`Watkins` nearby) | Red Rocks (`#FD7276`) |
| **Genome Basin** | `76 sq mi` (`0.80x`) · `8` roads | `genomebasin.co` | Denver Basin · Aurora (Fitzsimons & CU Anschutz), Glendale, Cherry Hills Village | Hanging Lake (`#14DFE0`) |

## 📚 Canonical Docs

| Document | Purpose |
|---|---|
| [`CLAUDE.md`](https://github.com/Colorado-Startups/brand/blob/main/CLAUDE.md) | Repo rules, precedence, verify command, PR workflow |
| [`decisions.md`](https://github.com/Colorado-Startups/brand/blob/main/decisions.md) | Locked brand calls (decisions 1 to 136) |
| [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) | Release notes and `Consumers must` checklists |
| [`dist/README.md`](https://github.com/Colorado-Startups/brand/blob/main/dist/README.md) | Index of shipped assets (`380` files currently in `dist/`) |
| [`LICENSING.md`](https://github.com/Colorado-Startups/brand/blob/main/LICENSING.md) | CC0 1.0 marks, CC BY 3.0/2.0 art, Rive & Meshy terms |
| [`governance/releases/02-release-steps.md`](https://github.com/Colorado-Startups/brand/blob/main/governance/releases/02-release-steps.md) | Tagging, immutable release pipeline, consumer pulls |

## 🔄 Latest Decisions (`brand#264` to `brand#275`)

| Decision | Commit / PR | Summary | Board |
| --- | --- | --- | --- |
| Decision 136 | [`brand#275`](https://github.com/Colorado-Startups/brand/pull/275) (`961d766`), [`brand#274`](https://github.com/Colorado-Startups/brand/issues/274) | Names public 3-ecosystem Perks Hub `Perkules` (`Colorado-Startups/perkules`) and `$99` companion `Perkules App` (`org.coloradostartups.perkulesapp`), keeping `Perkus` as Colorado Startups Keeper on `/perks/` | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 135 | [`brand#272`](https://github.com/Colorado-Startups/brand/pull/272) (`9b22ec8`) | Supersedes Decision 133: rename `Mailadriel` / `Mailadriel App` to `Assistwen` / `Assistwen App` (`org.coloradostartups.assistwenapp`), update `#269` for `dist/social/assistwen.jpg` | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 134 | [`brand#271`](https://github.com/Colorado-Startups/brand/pull/271) (`c40e82a`) | Unifies community AI keeper display identity (`Communitas`) under `Guildalf` at `$0` spend while keeping internal `id: communitas` and existing portraits intact | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 132 | [`brand#266`](https://github.com/Colorado-Startups/brand/pull/266), [`brand#268`](https://github.com/Colorado-Startups/brand/pull/268) | Rename platform/app to `Guildalf` / `Guildalf App` on 3 ecosystems (`GitHub + Cloudflare + MCP`) and ship `Guildalf` portrait + `v5.2.0` (`#267` closed) | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 131 | [`brand#264`](https://github.com/Colorado-Startups/brand/pull/264) (`8fd6a2a`) | `L0`-`L5` Trailhead-to-14er crests, resetting 30-day Sparks, 5-tab nav, canonical `/perks/`, Colorado Compute co-brand | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
