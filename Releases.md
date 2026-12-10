# 🏷️ Brand Releases

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  B1(["✅ beta.1\ncd5a0cc"]) --> RC1(["✅ rc.1\nae89516"]) --> RC2(["✅ rc.2\nf30d325"]) --> RC3(["✅ rc.3\ne3a4d60"]) --> GEO(["✅ Geo Sync\nwebsite#217 · brand#257"]) --> W3["🔄 W3 Consumers\nC1..C10 on rc.3 (C6 Done)"] --> V5(["⬜ v5.0.0\nIssue #150"]) --> W4["⬜ W4 Finish\n#92 · #149 · #248 deferred ($0)"]
  classDef done fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef next fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef todo fill:#F8FAFC,stroke:#64748B,color:#334155
  class B1,RC1,RC2,RC3,GEO done
  class W3 next
  class V5,W4 todo
```

## 📦 Release Line Table

| Tag | Commit | Tag Object | Assets Verified | Notes |
|---|---|---|---|---|
| [`v5.0.0-rc.3`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.3) | `e3a4d60` | `2276154` (`true valid`) | `brand-kit.zip` (`124,479,415` B), `organizer-kit.zip` (`73,352,806` B), `press-kit.zip` (`41,041,935` B), `SHA256SUMS` (`244` B) | Decision 126 activity ranking (`#1` to `#6`), Durango voice fix, and 3 region social cards ([`#250`](https://github.com/Colorado-Startups/brand/issues/250), [`#252`](https://github.com/Colorado-Startups/brand/pull/252), [run 48448924994](https://github.com/Colorado-Startups/brand/actions/runs/48448924994)) |
| [`v5.0.0-rc.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.2) | `f30d325` | `7ba9319` (`true valid`) | `brand-kit.zip` (`123,444,969` B), `organizer-kit.zip` (`73,352,813` B), `press-kit.zip` (`41,041,942` B), `SHA256SUMS` (`244` B) | Audit sweep (`#239` to `#244`), Luma preview (`#245`, `#251`, closes `#226`), 6-region lock (`#249`, decision 125) |
| [`v5.0.0-rc.1`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.1) | `ae89516` | `b90e193` (`true valid`) | 4 kit assets (`shasum -a 256 -c` OK) | Gate RC media, first `release.yml` publish (decision 122) |
| [`v5.0.0-beta.1`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-beta.1) | `cd5a0cc` | `840ec54` (`true valid`) | None (pre-`release.yml` immutable release) | Gate B1 crests & templates |

## 🔄 Consumer Pull Steps (`rc.3`)

1. Bump `brand.lock.json` to `v5.0.0-rc.3` (`e3a4d60`).
2. Pull assets via `scripts/brand/pull.mjs` and verify every SHA-256 against `dist/brand.json` (`373` downloads, `378` files in `dist/`).
3. Apply all `Consumers must` items from [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md): 6 region social cards (including `genome-basin.jpg`, `aero-plateau.jpg`, `therma-mesa.jpg`), 11 `.riv` replay scenes, CC BY kit credits, `genome-basin`/`aero-plateau`/`therma-mesa` + `.co` domains (decision 125), and `#1` to `#6` verifiable region ranking (decision 126).
