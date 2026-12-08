# NCS Policy Inventory: US policies that intersect natural climate solutions, stratified by Forest Service connection

Prepared for JR ahead of the Volgenau Climate Initiative retreat (Dec 8-11, 2026). Status as of **December 6, 2026**.

## Scope
Current policies that touch natural climate solutions (NCS) across every ecosystem: forests, agricultural lands and soils, grasslands and rangelands, wetlands and peatlands, coastal and marine (blue carbon) and urban trees. Each policy is tagged by its connection to the Forest Service so the data can be split into FS and non-FS strata. Coverage is deepest for forests and the Forest Service:
- **Federal:** enacted statutes and authorities, pending bills (119th Congress lame duck), appropriations and budget, executive orders, regulations, USDA/USFS directives and strategies, federal programs across USDA, Interior, EPA, DOE, Treasury and FEMA, partnership instruments (Good Neighbor, stewardship contracting, shared stewardship, tribal co-stewardship), and court cases.
- **State and tribal:** where they reach national forests, forest carbon finance or the "state-led" management model (California, Washington, Oregon, Idaho, Montana, Utah, Arizona and others).
- **International and market standards:** Paris/UNFCCC, carbon-market integrity rules (ICVCM, CORSIA, Article 6.4), protocols, disclosure rules and trade measures that shape demand for US forest carbon.
"Current" includes in force, active, proposed, pending, stayed, lapsing, and things rescinded in 2025-2026, because their absence now shapes the field.

## Forest Service strata (field `fs_nexus`)
| Value | Meaning | Examples |
|---|---|---|
| FS-specific | Written for, or run mainly by, the Forest Service / National Forest System | NFMA, REPLANT, Roadless Rule, CFLRP, FIA, FS grazing rule |
| FS among several agencies | Applies to the Forest Service and other agencies or programs jointly | HFRA, Good Neighbor Authority, Fix Our Forests, fire funding fix, farm bill |
| Cross-cutting law that binds FS | Broad national law or rule, not about forests, that the Forest Service must follow and that shapes its projects | NEPA, ESA, Clean Water Act and WOTUS, Clean Air Act, NHPA, FLPMA, the 2026 permitting law |
| Indirect FS effect | No legal hold on the Forest Service, but shapes its budgets, markets, partners or neighbouring lands | State cap-and-trade, ICVCM rules, NRCS private-forest programs, lumber tariffs, BLM grazing rules |
| No FS nexus | NCS policy with no realistic path to Forest Service lands or the agency | Cropland soil programs, coastal blue carbon, RGGI |

"FS" = the first three rows; "non-FS" = the last two. Each record also has `fs_nexus_note`, one sentence on how it reaches the Forest Service, and `ecosystems`.

## What is here
| Path | What it is |
|---|---|
| `INDEX.md` | Every policy by type with status, NCS effect, salience and confidence |
| `policies/<type>/<id>.md` | One brief per policy: status, what it is, why it matters for NCS/USFS, key provisions, numbers, 2025-26 developments, what to watch, related policies, sources, a self-test question |
| `WATCHLIST-2027.md` | What to watch next for every salience 4-5 policy |
| `SOURCES.md` | All unique sources, with the policies each supports |
| `GAPS-AND-VERIFICATION.md` | What is thin, unverified or missing, and known conflicts |
| `data/NCS_Policy_Inventory.xlsx`, `inventory.csv`, `inventory.json` | The full inventory as data (one row per policy) |

## Field legend
- **NCS effect:** Supports / Mixed / Hinders / Neutral-enabling, judged for forest NCS outcomes (carbon kept on the land, reforestation, measurement, markets). Mixed usually means "speeds fuels work that protects carbon, but also loosens protection of mature stands or review."
- **Salience 1-5:** how central the policy is to scaling NCS in the Forest Service right now. 5 = know it cold.
- **Confidence:** how sure we are the status is current as of Dec 6, 2026. High = checked against a primary or recent authoritative source; Medium = checked against reputable secondary sources or search results; Low = could not confirm current status (see the gaps file).

## Method
Five research lanes ran in parallel on Dec 6, 2026, followed by a gap-fill and verification pass the same day. On Dec 8 three more lanes added agricultural soils and grasslands, wetlands and coastal carbon, and broad environmental laws that bind the Forest Service, and every record was tagged by Forest Service connection and ecosystem (statutes; legislation and appropriations; executive and regulatory actions and litigation; federal programs; state, tribal and international), each checking 2025-2026 status with web sources. Records were then merged, de-duplicated and cross-linked. This builds on the project's earlier research synthesis and foresight doc and the VCI prep brief. It is a desk inventory, not legal advice; check primary text before relying on any detail.

## Ten things to know cold
1. **Timber output is now the headline federal mandate.** EO 14225, the emergency determination on ~112M acres and OBBBA's +250 MMBF-a-year sale requirement (FY26-34) all push volume. Carbon is not a stated objective anywhere in current federal forest policy.
2. **Review and litigation are much narrower.** USDA's NEPA rule (final Apr 3, 2026), CEQ regs gone, Seven County (2025), the new objection rule, and the 2026 permitting law's 150-day lawsuit window change how any carbon argument can be made on a project.
3. **The Roadless rescission (proposed Aug 2026, ~44.7M acres) is the largest pending change to protected carbon stocks.** No final rule yet.
4. **The reorganization is stayed (Oct 13, 2026), not dead.** It would move HQ to Salt Lake City, replace regions with state directors and consolidate research; the appeal is at the Ninth Circuit.
5. **Money is the real battlefield.** FY26 enacted ~$8.6B for USFS; the FY27 request zeroes R&D, State & Private Forestry and CFLRP and moves fire to Interior. A CR runs to Dec 11; another CR into spring 2027 is expected.
6. **The fire funding fix expires after FY2027.** Without renewal, fire borrowing returns and eats restoration budgets.
7. **Reforestation is the consensus pathway.** REPLANT and the Reforestation Trust Fund paid for a record 286,641 acres in FY2025 against a 3.04M-acre backlog (3.66M acres total need); nurseries and seed are the bottleneck.
8. **FIA is the measurement backbone of US forest carbon,** including for voluntary markets (Verra VM0045 baselines). EPA has not published the national GHG inventory since 2024, and the FY27 request zeroes USFS research.
9. **The farm bill is unfinished.** 2018 authorities ran through FY2026; the House passed H.R. 7567, the Senate bill S. 5526 is reported but not passed. Both carry parts of Fix Our Forests (CEs, Cottonwood fix), not its litigation limits.
10. **Federal forest land is locked out of carbon markets, and the state-led model is arriving fast.** CARB's forest protocol and ICVCM's approved forest management methods exclude non-tribal federal land. Meanwhile the Forest Service signed 20-year shared stewardship agreements with six states and two tribes by spring 2026 (Idaho, Alaska, New Mexico, Wyoming and others), mostly framed around timber volume. Those agreements are where carbon terms could be written in.
