# 🏷️ Brand Releases

```mermaid
flowchart LR
  B1(["✅ beta.1\ncd5a0cc"]) --> RC1(["✅ rc.1\nae89516"]) --> RC2(["✅ rc.2\nf30d325"]) --> W3["🔄 W3 Consumers\nC1 to C10 pin rc.2"] --> V5(["⬜ v5.0.0\nIssue #150"]) --> W4["⬜ W4 Finish\n#91 · #92 · #149 · #151"]
  classDef done fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef next fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef todo fill:#F8FAFC,stroke:#64748B,color:#334155
  class B1,RC1,RC2 done
  class W3 next
  class V5,W4 todo
```

## 📦 Release Line Table

| Tag | Commit | Tag Object | Assets Verified | Notes |
|---|---|---|---|---|
| [`v5.0.0-rc.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.2) | `f30d325` | `7ba9319` (`true valid`) | `brand-kit.zip` (`123,444,969` B), `organizer-kit.zip` (`73,352,813` B), `press-kit.zip` (`41,041,942` B), `SHA256SUMS` (`244` B) | Audit sweep (`#239` to `#244`), Luma preview (`#245`, `#251`, closes `#226`), 6-region lock (`#249`, decision 125) |
| [`v5.0.0-rc.1`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.1) | `ae89516` | `b90e193` (`true valid`) | 4 kit assets (`shasum -a 256 -c` OK) | Gate RC media, first `release.yml` publish (decision 122) |
| [`v5.0.0-beta.1`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-beta.1) | `cd5a0cc` | `840ec54` (`true valid`) | None (pre-`release.yml` immutable release) | Gate B1 crests & templates |

## 🔄 Consumer Pull Steps (`rc.2`)

1. Bump `brand.lock.json` to `v5.0.0-rc.2` (`f30d325`).
2. Pull assets via `scripts/brand/pull.mjs` and verify every SHA-256 against `dist/brand.json`.
3. Apply all four `Consumers must` items from [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md) (4 social cards, 11 `.riv` replay scenes, CC BY kit credits, and `genome-basin`, `aero-plateau`, `therma-mesa` + `.co` domains).
