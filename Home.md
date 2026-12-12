# 🎨 Colorado Startups Brand Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["YAML & Tokens\ndata/ · tokens/"] --> TOOLS["Build & Gates\ntools/verify.sh"]
  TOOLS --> DIST["384 Shipped Assets\ndist/ · brand.json"]
  DIST --> GUIDE["Live Brand Guide\ncolorado-startups.github.io/brand/"]
  DIST --> KITS["Signed Releases\nv5.5.0 Live · #282..#288"]
  KITS --> SITES["6 Region & Org Sites\n.co network + /agents/ (9 Keepers)"]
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
| Latest release | [**`v5.5.0`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.5.0) (plus `main` `5212767`: [`#287`](https://github.com/Colorado-Startups/brand/pull/287) `Calendriel` card + [`#288`](https://github.com/Colorado-Startups/brand/pull/288) `Resourzeus` card; Decisions `137` to `139`: `Calendriel`, `Leaderbeard`, `Resourzeus`) |
| Previous releases | [`v5.4.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.4.0) (`aaf67b6`), [`v5.3.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.3.2) (`b6ec2ed`), [`v5.2.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.2.0) (`a5e35ee`), [`v5.1.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.1.0) (`7b35c7a`), [`v5.0.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0) (`862c358`) |
| Recent merges & closures | [`#288`](https://github.com/Colorado-Startups/brand/pull/288) (`Resourzeus` card), [`#287`](https://github.com/Colorado-Startups/brand/pull/287) (`Calendriel` card, closes `#280`), [`#286`](https://github.com/Colorado-Startups/brand/pull/286) (`Decision 139`), [`#284`](https://github.com/Colorado-Startups/brand/pull/284) (`Decision 138`), [`#282`](https://github.com/Colorado-Startups/brand/pull/282) (`Decision 137`, closes `#281`), [`#278`](https://github.com/Colorado-Startups/brand/pull/278) (`Legallas`) |
| Characters (`data/world.yaml`) | Claudius (`live`), Linken (`live`), Webseidon (`live`, `agents_page: true`), Guildalf (`live`, `agents_page: true`), Assistwen (`live`, `agents_page: true`), Perkules (`live`, `agents_page: true`), Legallas (`live`, `agents_page: true`), Calendriel (`live`, `agents_page: true`, `#287`), Resourzeus (`live`, `agents_page: true`, `#288`), plus Leaderbeard/Ascendus/Venturus/Sponsorus registered (Decision 138) |
| Shipped assets (`dist/`) | `384` files (including 6 region social cards, `guildalf.jpg`, `assistwen.jpg`, `perkules.jpg`, `calendriel.jpg`, `resourzeus.jpg`) |
| Live Brand Guide | [`colorado-startups.github.io/brand/`](https://colorado-startups.github.io/brand/) (0 rendered-audit findings, 2,385 colors, 5 editable links) |
| Locked 6 regions | Photon Mountain · Fusion Canyon · Space Peak · Therma Mesa · Aero Plateau · Genome Basin |
| Interactive assets | 11 Rive `.riv` scenes (native `replay`), 7 `.glb` 3D crests |
| Spend | `$0` (free GitHub runners + Chrome + Starter tiers) |

## 🚀 Next Session Pickup (`Done: v5.5.0 + #282..#288` · Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5))

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DONE["✅ v5.5.0 + #282..#288<br/>Calendriel · Leaderbeard · Resourzeus"] --> REL["0. P1 Next Release + C5<br/>coloradostartups-site"] --> W4["1. P2/P3 Finish<br/>#149 Scan · #92 · #248 · L0-L5"]
```

| Pos | Priority | Issue / Card | Status | Next Concrete Action |
|---:|---|---|---|---|
| `0` | `P1` | `Tag next Brand release (> v5.5.0) for #287/#288 assets & consumer pulls` | `Todo` | Tag release when ready so consumers pull `calendriel.jpg`, `resourzeus.jpg` via `brand.lock.json` (`#280`, `#281`, `#285` closed) |
| `1` | `P1` | `C5` (`coloradostartups-site`) | `Todo` | Pull `v5.5.0` / next release assets and `Consumers must` items |
| `2` | `P2` | [`#149`](https://github.com/Colorado-Startups/brand/issues/149) Final scan (`U42`) | `Todo` | Run plan section 15 final scan across every Brand Guide page and `dist/` asset |
| `3` | `P3` | [`#92`](https://github.com/Colorado-Startups/brand/issues/92) Quality feature tabs | `Todo` | Build per-feature Quality/Speed/Consumption tabs (`U40`) |
| `4` | `P3` | [`#248`](https://github.com/Colorado-Startups/brand/issues/248) Therma Mesa art | `Todo` | Optional `$0` render pass for Therma Mesa / Aero Plateau art |
| `5` | `P3` | `Design L0-L5 ascent SVG crest badges` | `Todo` | Create Trailhead to 14er ascent SVG crest badge set (Decision 131) |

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
| [`decisions.md`](https://github.com/Colorado-Startups/brand/blob/main/decisions.md) | Locked brand calls (decisions 1 to 139) |
| [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) | Release notes and `Consumers must` checklists |
| [`dist/README.md`](https://github.com/Colorado-Startups/brand/blob/main/dist/README.md) | Index of shipped assets (`384` files currently in `dist/`) |
| [`LICENSING.md`](https://github.com/Colorado-Startups/brand/blob/main/LICENSING.md) | CC0 1.0 marks, CC BY 3.0/2.0 art, Rive & Meshy terms |
| [`governance/releases/02-release-steps.md`](https://github.com/Colorado-Startups/brand/blob/main/governance/releases/02-release-steps.md) | Tagging, immutable release pipeline, consumer pulls |

## 🔄 Latest Decisions (`brand#275` to `brand#288`)

| Decision | Commit / PR | Summary | Board |
| --- | --- | --- | --- |
| Decision 139 | [`brand#286`](https://github.com/Colorado-Startups/brand/pull/286) (`ff5c703`), [`brand#288`](https://github.com/Colorado-Startups/brand/pull/288) (`5212767`) | Names public Resources Hub & paid app `Resourzeus` / `Resourzeus App` and renders navy-point graded card `dist/social/resourzeus.jpg` | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 138 | [`brand#284`](https://github.com/Colorado-Startups/brand/pull/284) (`844ed9c`) | Registers `Leaderbeard` and `Ascendus`, `Venturus`, `Sponsorus` keepers | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 137 | [`brand#282`](https://github.com/Colorado-Startups/brand/pull/282) (`81ae801`), [`brand#287`](https://github.com/Colorado-Startups/brand/pull/287) (`68654dd`) | Names `Calendriel` (`Calendar` + `Galadriel`, keeping `/mcp/eventus` compatibility alias), registers `TRADEMARKS.md`, closes `#280` & `#281`, renders `dist/social/calendriel.jpg` | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 136 | [`brand#275`](https://github.com/Colorado-Startups/brand/pull/275) (`961d766`), [`brand#274`](https://github.com/Colorado-Startups/brand/issues/274) | Names public 3-ecosystem Perks Hub `Perkules` (`Colorado-Startups/perkules`) and `$99` companion `Perkules App` (`org.coloradostartups.perkulesapp`), keeping `Perkus` as Colorado Startups Keeper on `/perks/` | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 135 | [`brand#272`](https://github.com/Colorado-Startups/brand/pull/272) (`9b22ec8`) | Supersedes Decision 133: rename `Mailadriel` / `Mailadriel App` to `Assistwen` / `Assistwen App` (`org.coloradostartups.assistwenapp`), update `#269` for `dist/social/assistwen.jpg` | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 134 | [`brand#271`](https://github.com/Colorado-Startups/brand/pull/271) (`c40e82a`) | Unifies community AI keeper display identity (`Communitas`) under `Guildalf` at `$0` spend while keeping internal `id: communitas` and existing portraits intact | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 132 | [`brand#266`](https://github.com/Colorado-Startups/brand/pull/266), [`brand#268`](https://github.com/Colorado-Startups/brand/pull/268) | Rename platform/app to `Guildalf` / `Guildalf App` on 3 ecosystems (`GitHub + Cloudflare + MCP`) and ship `Guildalf` portrait + `v5.2.0` (`#267` closed) | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
| Decision 131 | [`brand#264`](https://github.com/Colorado-Startups/brand/pull/264) (`8fd6a2a`) | `L0`-`L5` Trailhead-to-14er crests, resetting 30-day Sparks, 5-tab nav, canonical `/perks/`, Colorado Compute co-brand | [`Project #5`](https://github.com/orgs/Colorado-Startups/projects/5) |
