# 🏷️ Brand Releases

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  B1(["✅ beta.1<br/>cd5a0cc"]) --> RC1(["✅ rc.1<br/>ae89516"]) --> RC2(["✅ rc.2<br/>f30d325"]) --> RC3(["✅ rc.3<br/>e3a4d60"]) --> V5(["✅ v5.0.0<br/>862c358"]) --> V51(["✅ v5.1.0<br/>7b35c7a · Webseidon"]) --> V52(["✅ v5.2.0<br/>a5e35ee · Guildalf"]) --> V532(["✅ v5.3.2<br/>b6ec2ed · Unified Guildalf"]) --> V540(["✅ v5.4.0<br/>aaf67b6 · C4 + #232 Verified"]) --> V550(["✅ v5.5.0<br/>Legallas /agents/"]) --> NEXT["🔄 main 42bf872<br/>Decisions 137-142 · Ready for v5.6.0"]
  classDef done fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef next fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef todo fill:#F8FAFC,stroke:#64748B,color:#334155
  class B1,RC1,RC2,RC3,V5,V51,V52,V532,V540 done
  class V550 next
```

## 📦 Release Line Table

| Tag | Commit | Tag Object | Assets Verified | Notes |
|---|---|---|---|---|
| `main` (`42bf872`) | Head | `#282` to `#302`, `#293`, `#298` merged | Ready to tag `v5.6.0` | Decisions `137` to `142`: `Helios Mesa`, `Therma Caldera`, `Calendriel`, `Leaderbeard`, `Resourzeus`, `Gameia`, `9` keepers, `Claudius` retired, Dependabot clean |
| [**`v5.5.0`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.5.0) | `#279` (`79b9048`) | Tagged release | `brand-kit.zip` (`125,210,686` B), `organizer-kit.zip` (`73,352,801` B), `press-kit.zip` (`41,041,930` B), `SHA256SUMS` (`244` B) | Enables `Legallas` (`agents_page: true`, `7/7` keepers for `/agents/`), rebuilds `dist/brand.json` |
| [**`v5.4.0`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.4.0) | `aaf67b6` | Tag `v5.4.0` | `brand-kit.zip` (`125,210,736` B, `a064554c...`), `organizer-kit.zip` (`73,352,801` B, `ff1f8270...`), `press-kit.zip` (`41,041,930` B, `3587ce2f...`), `SHA256SUMS` (`244` B) | Stable `Latest` immutable release ([`#276`](https://github.com/Colorado-Startups/brand/pull/276), closes [`#269`](https://github.com/Colorado-Startups/brand/issues/269) & [`#274`](https://github.com/Colorado-Startups/brand/issues/274)): `Assistwen` & `Perkules` cards rendered (`dist/social/assistwen.jpg`, `dist/social/perkules.jpg`, `agents_page: true`) |
| [**`v5.3.2`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.3.2) | `b6ec2ed` | Signed SSH tag (`verified: true`) | `brand-kit.zip` (`124,785,551` B, `e38b9e5c...`), `organizer-kit.zip` (`73,352,801` B, `cb61e167...`), `press-kit.zip` (`41,041,930` B, `1ff667f1...`), `SHA256SUMS` (`244` B) | Decision 134 (`#271`, `Guildalf` display unification at `$0` spend) & Decision 135 (`#272`, `Assistwen` rename) |
| [**`v5.2.0`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.2.0) | `a5e35ee` | `988b88f` (`true valid`) | `brand-kit.zip`, `organizer-kit.zip`, `press-kit.zip`, `SHA256SUMS` | Stable immutable release ([`#268`](https://github.com/Colorado-Startups/brand/pull/268), closes [`#267`](https://github.com/Colorado-Startups/brand/issues/267), [run 48651948968](https://github.com/Colorado-Startups/brand/actions/runs/48651948968)): `Guildalf` portrait (`dist/social/guildalf.jpg`) & `agents_page: true` |
| [**`v5.1.0`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.1.0) | `7b35c7a` | `a207068` (`true valid`) | `brand-kit.zip` (`124,635,615` B, `e08c9e98...`), `organizer-kit.zip` (`73,352,801` B, `c52265b7...`), `press-kit.zip` (`41,041,930` B, `7c4c7d97...`), `SHA256SUMS` (`244` B) | Stable `Latest` immutable release ([`#265`](https://github.com/Colorado-Startups/brand/pull/265), [run 48638157652](https://github.com/Colorado-Startups/brand/actions/runs/48638157652)): Decisions 130 (`#263`, Webseidon `agents_page: true`) & 131 (`#264`, L0 to L5 tiers, Sparks, 5-tab nav, `/perks/`) |
| [**`v5.0.0`**](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0) | `862c358` | `0f274aa` (`true valid`) | `brand-kit.zip` (`124,480,132` B, `1bfc3bb0...`), `organizer-kit.zip` (`73,352,801` B, `c2503d00...`), `press-kit.zip` (`41,041,930` B, `c647dcc1...`), `SHA256SUMS` (`244` B) | Stable `Latest` immutable release ([`#261`](https://github.com/Colorado-Startups/brand/pull/261), closes [`#150`](https://github.com/Colorado-Startups/brand/issues/150), [run 48483207475](https://github.com/Colorado-Startups/brand/actions/runs/48483207475)): Decisions 67 to 129 (`#257`..`#260`), `378` `dist/` files, `5` editable templates (`#256`/`#151`), `$0` |
| [`v5.0.0-rc.3`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.3) | `e3a4d60` | `2276154` (`true valid`) | `brand-kit.zip` (`124,479,415` B), `organizer-kit.zip` (`73,352,806` B), `press-kit.zip` (`41,041,935` B), `SHA256SUMS` (`244` B) | Decision 126 activity ranking (`#1` to `#6`), Durango voice fix, and 3 region social cards ([`#250`](https://github.com/Colorado-Startups/brand/issues/250), [`#252`](https://github.com/Colorado-Startups/brand/pull/252), [run 48448924994](https://github.com/Colorado-Startups/brand/actions/runs/48448924994)) |
| [`v5.0.0-rc.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.2) | `f30d325` | `7ba9319` (`true valid`) | `brand-kit.zip` (`123,444,969` B), `organizer-kit.zip` (`73,352,813` B), `press-kit.zip` (`41,041,942` B), `SHA256SUMS` (`244` B) | Audit sweep (`#239` to `#244`), Luma preview (`#245`, `#251`, closes `#226`), 6-region lock (`#249`, decision 125) |
| [`v5.0.0-rc.1`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-rc.1) | `ae89516` | `b90e193` (`true valid`) | 4 kit assets (`shasum -a 256 -c` OK) | Gate RC media, first `release.yml` publish (decision 122) |
| [`v5.0.0-beta.1`](https://github.com/Colorado-Startups/brand/releases/tag/v5.0.0-beta.1) | `cd5a0cc` | `840ec54` (`true valid`) | None (pre-`release.yml` immutable release) | Gate B1 crests & templates |

## 🔄 Consumer Pull Steps (`v5.5.0` Latest)

1. Bump `brand.lock.json` to `v5.5.0` (`79b9048`) or next release bundling Decisions `137`-`139`.
2. Pull assets via `scripts/brand/pull.mjs` and verify every SHA-256 against `dist/brand.json`.
3. Apply all `Consumers must` items from [`CHANGELOG.md`](https://github.com/Colorado-Startups/brand/blob/main/CHANGELOG.md): Land of Light light-only palette, 6 locked regions + `.co` domains + Decisions 127 to 129 `< 100 sq mi` bounds, `#1` to `#6` verifiable region ranking, 6 region social cards, 11 `.riv` replay scenes, rebuilt clips + crest posters, and CC BY / CC0 1.0 credits.
