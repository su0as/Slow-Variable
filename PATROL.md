# Patrol Queue

Generated 2026-12-07 by `node scripts/patrol-report.js` — pure Node, no network, no AI. This file is a read-only report; nothing here edits the data. See [AGENT_UPDATE.md](AGENT_UPDATE.md) for how to act on it.

## Kill-watch alerts

None near trigger. (Threshold: proximity ≥ 0.8 — roughly within 20% of the kill condition firing.)

## Stale — needs re-verification

62 entities past their `review_after_months` window, ranked most-overdue first.

| Entity ID | Registry | Title | Months overdue | Signal to check | cf |
|---|---|---|---|---|---|
| `tree.spacex-ipo` | Tree | SpaceX IPO | +5mo | — | hi |
| `tree.chatgpt` | Tree | ChatGPT | +3mo | — | hi |
| `tree.race` | Tree | Capability race | +3mo | — | hi |
| `tree.export` | Tree | US export controls | +3mo | [BIS Entity List updates + chip rule revisions](https://www.bis.doc.gov/index.php/policy-guidance/lists-of-parties-of-concern/entity-list) | hi |
| `tree.china` | Tree | China counters | +3mo | — | hi |
| `tree.capex` | Tree | Hyperscaler capex flood | +3mo | [Big-4 hyperscaler quarterly capex filings](https://www.sec.gov/cgi-bin/browse-edgar) | hi |
| `tree.bottleneck` | Tree | Bottleneck cascade | +3mo | — | hi |
| `tree.power` | Tree | Power becomes binding | +3mo | — | hi |
| `tree.nuke` | Tree | Nuclear repricing | +3mo | — | hi |
| `tree.loops` | Tree | Vendor financing loops | +3mo | — | md |
| `tree.gap` | Tree | The revenue gap | +3mo | — | md |
| `tree.openw` | Tree | DeepSeek shock | +3mo | — | hi |
| `tree.deflate` | Tree | Token price deflation | +3mo | — | hi |
| `tree.labor` | Tree | Labor transmission (early) | +3mo | — | md |
| `tree.anthropic-ramp` | Tree | Anthropic ramp | +3mo | — | hi |
| `tree.agentic-shift` | Tree | Agentic shift | +3mo | [SWE-bench Verified + real-world deployment evidence](https://www.swebench.com) | md |
| `tree.acquihire-wave` | Tree | Acqui-hire wave | +3mo | — | md |
| `tree.memory-supercycle` | Tree | Memory supercycle | +3mo | — | hi |
| `tree.wrapper-window` | Tree | Wrapper window | +3mo | — | hi |
| `tree.spacex-xai-merger` | Tree | SpaceX + xAI merger | +3mo | — | hi |
| `tree.orbital-compute` | Tree | Orbital compute | +3mo | — | lo |
| `tree.reasoning` | Tree | Reasoning models | +3mo | [AIME / GPQA benchmark leaderboard](https://paperswithcode.com/sota/math-word-problems-on-aime-2024) | hi |
| `tree.sovereign-ai` | Tree | Sovereign AI | +3mo | — | md |
| `tree.robotics-fm` | Tree | Robotics foundation models | +3mo | — | md |
| `tree.stablecoin-rails` | Tree | Stablecoin rails | +3mo | — | md |
| `window.sovereign-ai` | Trends | Sovereign AI Buildouts | +3mo | — | md |
| `window.stablecoin-rails` | Trends | Stablecoin Payment Rails | +3mo | — | md |
| `constraint.leading-edge-fab` | Constraints | Leading-edge fab | +3mo | TSMC AZ / Rapidus milestones | — |
| `constraint.euv-tool-order-run` | Constraints | EUV tool (order→run) | +3mo | ASML bookings by region | — |
| `constraint.hbm-qualification` | Constraints | HBM qualification | +3mo | NVDA qual announcements | — |
| `constraint.heavy-gas-turbine-slot` | Constraints | Heavy gas turbine slot | +3mo | GEV / Siemens Energy backlog | — |
| `constraint.large-power-transformer` | Constraints | Large power transformer | +3mo | DOE supply-chain reports | — |
| `constraint.grid-interconnection-us` | Constraints | Grid interconnection (US) | +3mo | LBNL Queued Up annual | — |
| `constraint.hv-transmission-line` | Constraints | HV transmission line | +3mo | FERC 1920 implementation | — |
| `constraint.nuclear-restart` | Constraints | Nuclear restart | +3mo | NRC dockets: Palisades, Duane Arnold | — |
| `constraint.new-western-reactor` | Constraints | New western reactor | +3mo | Vogtle post-mortems; next AP1000 order? | — |
| `constraint.copper-mine-discovery-ore` | Constraints | Copper mine (discovery→ore) | +3mo | TC/RC charges; major-miner M&A | — |
| `constraint.ree-separation-plant` | Constraints | REE separation plant | +3mo | MP 10X; Lynas Texas | — |
| `constraint.lng-train-fid-cargo` | Constraints | LNG train (FID→cargo) | +3mo | FIDs; Henry Hub–TTF/JKM spread | — |
| `constraint.shipyard-slot-lng-box` | Constraints | Shipyard slot (LNG/box) | +3mo | Clarksons orderbook | — |
| `constraint.demographic-cohort` | Constraints | Demographic cohort | +3mo | UN WPP revisions (fertility only) | — |
| `scenario.sc1` | Scenarios | Hormuz closure | +3mo | — | — |
| `scenario.sc2` | Scenarios | Taiwan blockade | +3mo | — | — |
| `scenario.sc3` | Scenarios | China REE/magnet embargo | +3mo | — | — |
| `scenario.sc4` | Scenarios | US power crunch deepens | +3mo | — | — |
| `scenario.sc5` | Scenarios | Cable sabotage wave | +3mo | — | — |
| `grave.nortel` | Graveyard | Nortel Networks | +3mo | — | — |
| `grave.lucent` | Graveyard | Lucent Technologies | +3mo | — | — |
| `grave.worldcom` | Graveyard | WorldCom | +3mo | — | — |
| `grave.webvan` | Graveyard | Webvan | +3mo | — | — |
| `grave.iridium` | Graveyard | Iridium (original) | +3mo | — | — |
| `grave.solyndra` | Graveyard | Solyndra | +3mo | — | — |
| `grave.katerra` | Graveyard | Katerra | +3mo | — | — |
| `grave.ftx` | Graveyard | FTX | +3mo | — | — |
| `grave.theranos` | Graveyard | Theranos | +3mo | — | — |
| `grave.wework` | Graveyard | WeWork (Son bet) | +3mo | — | — |
| `thesis.power_binds` | Theses | AI datacenter power constraints bind through at least 2029 regardless of capita… | +3mo | Grid interconnection median queue time (US, constraint.grid-interconn… | — |
| `thesis.chokepoint_bypass_decay` | Theses | Every chokepoint rent decays over 5–15 years as bypass investments arrive; date… | +3mo | Count of major chokepoint bypasses abandoned mid-construction despite… | — |
| `thesis.demography_determinism` | Theses | 2044 workforce is already born; demographic forecasts (labor supply, consumptio… | +3mo | Largest 10yr fertility-rate reversal, any tracked country | — |
| `thesis.sovereign_ai_price_insensitive` | Theses | Sovereign AI compute buildouts (Gulf, EU, Southeast Asia) represent price-insen… | +3mo | Sovereign AI program budget commitments (UAE/Saudi/EU) vs. prior-year… | — |
| `thesis.capability_window_closure` | Theses | The AI wrapper / commodity-API window closes by 2027 as model providers capture… | +3mo | Largest pure wrapper-layer company: ARR and gross-margin trend | — |
| `method.root` | Method | Operating Method | +3mo | — | — |

## Freshness summary

Fresh: 95 · Aging: 61 · Stale: 20 · Unknown vintage: 0 (176 total tracked entities, half_life_days-based — see js/store.js Store.staleStatus)

_Generated on 2026-12-07._
