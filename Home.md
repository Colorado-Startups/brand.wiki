# Colorado Startups Brand Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["YAML & Tokens<br/>data/ · tokens/"] --> TOOLS["Build & Gates<br/>tools/verify.sh"]
  TOOLS --> DIST["Shipped Assets<br/>dist/ · brand.json"]
  DIST --> GUIDE["Live Brand Guide<br/>colorado-startups.github.io/brand/"]
  DIST --> KITS["Decision 140<br/>7 Regions · #294 & #296"]
  KITS --> SITES["7 Region Network<br/>coloradostartups.org + .co hosts"]
```

## KPIs

| Metric | State |
|---|---|
| Latest region decisions | Decision 140 (`brand#294`, `951245d3`): renamed `Therma Mesa` to `Therma Caldera`, added `Helios Mesa` (Bluebird `#71BFFF`), moved `Space Peak` to Columbine (`#B296FF`). Decision 106 retired (`brand#296`, `20cf44b9`). |
| `main` head | `36b5d3c` (`brand#337` Decision 148 6 sunlit Hero Agents startup-comedy tableaux, signed immutable `v5.11.0`; preceded by `dfb2244` `brand#334` Decision 147 Hero Agents rename, signed immutable `v5.10.0`; `0` open Dependabot alerts) |
| Brand update plan | `49/49` units complete (`#92` closed; live-verified on [`/brand/quality/`](https://colorado-startups.github.io/brand/quality/) and [`/brand/quality/process.html`](https://colorado-startups.github.io/brand/quality/process.html), `0` console errors, Quality `78` / Speed `83` / Consumption `91`) |
| Security | `0` open Dependabot alerts (`#2` fixed in [`brand#307`](https://github.com/Colorado-Startups/brand/pull/307); `#3` unpatched Pillow `CVE-2026-137940` dismissed as `not_used`, tracked in [`brand#308`](https://github.com/Colorado-Startups/brand/issues/308)) |
| Latest release | [**`v5.11.0`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.11.0) (immutable, SSH-signed tag `7bbb7d28` at `36b5d3c`, `verified: true`, `455` `dist/` files, 6 sunlit `dist/scenes/scene-*.jpg` tableaux, 4 assets via `release.yml` [run `51718449088`](https://github.com/Colorado-Startups/brand/actions/runs/51718449088), `dist/brand.json` SHA-256 `80360af4fb5e9d2e53364ca3cc41c7eb7d85b808fc3050405cbffda67ab9e3c5`; Decision `148`) |
| Characters (Hero Agents, `data/world.yaml`) | 10 active Hero Agents (singular Hero Agent, Decision 147): Linken, Legallas, Webseidon, Guildalf, Assistwen, Perkules, Calendriel, Resourzeus, Leaderbeard, Gameia (`Claudius` retired, transferred to `SoulCraft-Org/tekton`, Decision 142) |
| Keepers (Hero Agents, `data/world.yaml`) | 9 active Hero Agents (singular Hero Agent, Decision 147): Guildalf (`communitas`), Resourcus, Publicus, Ascendus, Venturus, Sponsorus, Mentorus, Eventus, Perkus (Decision 142) |
| Live Brand Guide | [`colorado-startups.github.io/brand/`](https://colorado-startups.github.io/brand/) |
| Locked 7 regions | Photon Mountain · Fusion Canyon · Space Peak · Therma Caldera · Helios Mesa · Aero Plateau · Genome Basin |
| Spend | `$0` billed (`2026-12` FIBO `88/1950` (`+9` in `#337`), Bria `0` mills, HF PRO ZeroGPU `11.0/40 min` (`$2.00` credit untouched, recharge off, `$0.00` billed), Comfy Cloud signed out / `0` credits used, Meshy Pro `750` credits: `600` monthly + `150` permanent) |

## Next Session Pickup (Board [`#5`](https://github.com/orgs/Colorado-Startups/projects/5))

| Pos | Priority | Issue / Card | Status | Next Concrete Action |
|---:|---|---|---|---|
| `0` | `P1` | `Colympus Startup-Comedy Parody Scenes` (Board `#5` `PVTI_lADOE8y6T84BrhKKzhUjVDA`) | `Done` | Shipped in [`brand#337`](https://github.com/Colorado-Startups/brand/pull/337) (`36b5d3c`, Decision 148) and signed immutable [`v5.11.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.11.0): 6 original sunlit tableaux starring all 10 Hero Agents (`dist/scenes/scene-*.jpg`, `1200x800` JPEG quality 92 settled, `check_ink` `0` findings, IPTC XMP AI provenance, `data/team-scenes.yaml`, `dist/brand.json` `team_scenes`; `$0` billed). |
| `0` | `P1` | `Hero Agents rename` (Board `#5` `PVTI_lADOE8y6T84BrhKKzhUxchQ`) | `Done` | Shipped in [`brand#334`](https://github.com/Colorado-Startups/brand/pull/334) (`dfb2244`, Decision 147) and signed immutable [`v5.10.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.10.0): renamed all AI characters from retired wording to **Hero Agents** (singular **Hero Agent**) across `data/`, `art/`, `guide/`, `dist/`, and `plugin/` with explicit AI-powered disclosures and `alt_text` (`$0` billed / `0` render calls). Wave 1 (Boards `#43`, `#48`, `#49`; `colympus#37` and `colympus-app#45` pin `v5.10.0`, `character-kit#108` rename) Wave 2 (`7/7` regions: `photon-mountain#165`, `fusion-canyon#59`, `space-peak#319`, `genome-basin#21`, `aero-plateau#22`, `therma-caldera#25`, `helios-mesa#6`), Wave 3 (`8` Data & MCP boards), Wave 4A (`8` boards), and Wave 4B (`15` boards) are `Done` (**`46/46` Hero Agents org boards `Done`**, `website-private#1045` `30afd51f`, `$0` billed). |
| `0` | `P3` | [`#295`](https://github.com/Colorado-Startups/brand/issues/295) Custom region art (consolidates `#248`) & [`#326`](https://github.com/Colorado-Startups/brand/issues/326) Helios Mesa painting | `Done` | Closed in [`brand#327`](https://github.com/Colorado-Startups/brand/pull/327) (`37f4298`, Decision 145): Grand Mesa / Colorado National Monument / Grand Valley painting, top-right social card, `focus: 0.25` templates, and `dist/3d/helios-mesa.glb` (`2,980,852` B, `30` Meshy Pro credits, `$0` billed). Shipped in signed `v5.8.1` and live in `website#474` (`8/8` 3D GLBs). |
| `1` | `P2` | `Helios Mesa Motion Parity & 7-Region Sunlit LTX-2.5 Video Loops` (Board `#5` DraftIssue) | `Done` | Shipped in [`brand#331`](https://github.com/Colorado-Startups/brand/pull/331) (`56dcfdb`, Decision 146) and signed immutable [`v5.9.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.9.0): all 7 region hero loops BT.709-graded (`140` to `466 KB`, `0.0 px` camera drift, `grade-clips` `51496997374`, `clip-check` green, `$0` billed). |
| `2` | `P2` | `Sunlit Colorado Startups & Colympus Hero Trailer Pack (LTX-2.5 + Comfy Cloud)` (Board `#5` DraftIssue) | `Todo` | Flagship 10 to 15 s daylight hero trailer for `coloradostartups.org` + `/colympus/` showcase clip on `$0` lanes. |

## Locked 7-Region Matrix (Decisions 125 to 140, `< 100 sq mi`)

| Region | Area · Roads | Domain | Geography & Core Cities | Hue |
|---|---|---|---|---|
| **Photon Mountain** | `92 sq mi` (`0.97x`) · `9` roads | `photonmountain.co` | Flatirons · Boulder, Golden, Arvada, Denver (West) | Aspen Gold (`#FFD100`) |
| **Fusion Canyon** | `98 sq mi` (`1.03x`) · `8` roads | `fusioncanyon.co` | Poudre Canyon · Fort Collins, Loveland, Windsor, Greeley | Alpenglow (`#FF9B5A`) |
| **Space Peak** | `93 sq mi` (`0.98x`) · `5` roads | `spacepeak.co` | Pikes Peak · Colorado Springs, Fountain | Columbine (`#B296FF`) |
| **Therma Caldera** | `98 sq mi` (`1.03x`) · `8` roads | `thermacaldera.co` (`thermamesa.co` 301) | Florida Mesa & San Juan Basin · Durango, Bayfield, Ignacio | Meadow (`#75E07C`) |
| **Helios Mesa** | `86 sq mi` (`0.91x`) · `11` roads | `heliosmesa.co` | Grand Valley · Grand Junction, Fruita, Palisade (`Mack`, `Whitewater` loop endpoints) | Bluebird (`#71BFFF`) |
| **Aero Plateau** | `98 sq mi` (`1.03x`) · `4` roads | `aeroplateau.co` | Colorado High Plains · Centennial, Lone Tree, Greenwood Village | Red Rocks (`#FD7276`) |
| **Genome Basin** | `95 sq mi` (`1.00x`) · `8` roads | `genomebasin.co` | Denver Basin · Aurora, Glendale, Cherry Hills Village, Denver (East/South) | Hanging Lake (`#14DFE0`) |

## Editable Templates

| Platform | Asset | Link | Share Status |
|---|---|---|---|
| **Google Slides** | 13-slide Master Brand v5 Deck | [One-click Copy](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/copy) · [View](https://docs.google.com/presentation/d/1XkKlJbjyIo05fP3h2ZtRk3HiKWv2GRPU2JbRWe_HA24/edit?usp=sharing) | Public (`anyoneWithLink` reader) |
| **Canva Deck** | 5-slide Brand v5 Deck (`DAHdSWTMxFM`) | [`canva.link/b2rfldjdzxgwb4n`](https://canva.link/b2rfldjdzxgwb4n) | Public (`Can view`) |
| **Canva Social** | `1080x1080` Spotlight (`DAHdSbQwMG0`) | [`canva.link/97rm4yocqtlfk12`](https://canva.link/97rm4yocqtlfk12) | Public (`Can view`) |
| **Canva Event Cover** | `1600x800` Banner (`DAHdSWmxUUM`) | [`canva.link/0zghduwth2y36yi`](https://canva.link/0zghduwth2y36yi) | Public (`Can view`) |
| **Adobe Express** | 13-slide Brand v5 Deck | [`express.adobe.com/publishedV2/...42a9911d`](https://express.adobe.com/publishedV2/urn:aaid:sc:US:42a9911d-f075-5a7b-ad48-362ab47db513) | Public (`Allow remix`) |
| **Figma Tokens** | DTCG token files (`dist/figma/`) | [`dist/figma/`](https://github.com/Colorado-Startups/brand/tree/main/dist/figma) | Shipped (`$0` Starter plan) |

## Canonical Docs

| Document | Purpose |
|---|---|
| [`AGENTS.md`](https://github.com/Colorado-Startups/brand/blob/main/AGENTS.md) | Canonical repo rules, precedence, verify command, PR workflow (`CLAUDE.md` imports `@AGENTS.md`) |
| [`decisions.md`](https://github.com/Colorado-Startups/brand/blob/main/decisions.md) | Locked brand calls (Decision 106 retired in `#296`; Decision 140 adds 7 regions) |
| [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) | Release notes and `Consumers must` checklists |
| [`dist/README.md`](https://github.com/Colorado-Startups/brand/blob/main/dist/README.md) | Index of shipped assets in `dist/` |
| [`LICENSING.md`](https://github.com/Colorado-Startups/brand/blob/main/LICENSING.md) | CC0 1.0 marks, CC BY 3.0/2.0 art, Rive & Meshy terms |

## Canonical Character Art (Brand Decision 141)

Single source of truth for all character visuals (2026-12-22): `Colorado-Startups/brand` owns wide social cards (`dist/social/*.jpg`), keeper stills (`dist/website/*.png`), and Rive scenes (`dist/rive/*`); `Colorado-Startups/character-kit` owns `512x512` and `1024x1024` gold-octagon avatars plus `avatars/manifest.json` SHA-256 digests; downstream consumers (`website`, `colympus`, `colympus-app`, and all 10 character OSS and Store repos) sync only from those two upstream repos.

| Character | Reconciled Canonical Look | Upstream Source |
| --- | --- | --- |
| **Linken** | Hand-painted cobalt-tunic elf scout (replaces green-hat gnome and 3D render) | `dist/social/link.jpg` + `character-kit/avatars/linken-*.png` |
| **Guildalf** | Mountain wizard with slate-grey hat and lantern staff (replaces Communitas keeper still; compiled `.riv` published in [`brand#306`](https://github.com/Colorado-Startups/brand/pull/306) closing [`brand#300`](https://github.com/Colorado-Startups/brand/issues/300), synced in [`website#409`](https://github.com/Colorado-Startups/website/pull/409)) | `dist/social/guildalf.jpg` + `dist/website/communitas*.png` + `dist/rive/keeper-communitas.riv` + `character-kit/avatars/guildalf-*.png` |
| **Resourzeus** | Armored alpine atlas keeper with glowing lightning staff | `dist/social/resourzeus.jpg` + `character-kit/avatars/resourzeus-*.png` |
| **Leaderbeard** | Braided red-beard mountain blacksmith with golden trophy (closes Decision 138 deferral) | `dist/social/leaderbeard.jpg` + `character-kit/avatars/leaderbeard-*.png` |
