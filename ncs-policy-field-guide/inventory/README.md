# Natural climate solutions policy inventory

**Interface · Field guide · December 2026**
*Where people, land, and tech meet*

## Summary

Timber, grazing, budgets and review rules shape natural climate solutions (NCS) more than climate law does. This inventory covers 299 current U.S. policies that touch NCS. NCS means protecting, managing and restoring ecosystems to store carbon or avoid emissions. The policies span forests, farms and soils, grasslands, wetlands, coasts and urban trees.

Each policy is tagged by its tie to the U.S. Department of Agriculture (USDA) Forest Service. So you can split the data into Forest Service and non-Forest Service groups. Status is current as of December 8, 2026. This is a desk inventory, not legal advice. Check the primary text before you rely on a detail.

## Plate 01: Ten things to know cold

1. **Timber output is now the main federal mandate.** Executive Order (EO) 14225, an emergency determination covering about 112 million acres, and the One Big Beautiful Bill Act (OBBBA) all push harvest volume. OBBBA requires Forest Service timber sales to rise by 250 million board feet a year through fiscal year (FY) 2034. No current federal forest policy names carbon as an objective.
2. **Environmental review and lawsuits are much narrower.** Four changes stack up:
   - the USDA rule on the National Environmental Policy Act (NEPA), final April 3, 2026;
   - the Council on Environmental Quality (CEQ) rules, which are gone;
   - the Supreme Court's *Seven County* ruling (2025) and the new Forest Service objection rule;
   - the 2026 permitting law's 150-day window to sue.

   Together they change how anyone can raise carbon on a project.
3. **The proposed rescission of the Roadless Rule is the largest pending change to protected carbon.** It covers about 44.7 million acres. No final rule has been issued.
4. **The reorganization is stayed, not dead.** A federal court paused it on October 13, 2026, and the appeal is at the Ninth Circuit. The plan would:
   - move headquarters to Salt Lake City;
   - replace regions with state directors;
   - merge research into one organization.
5. **Money is where the fight is.** Congress gave the Forest Service about $8.6 billion for FY2026. The FY2027 request ends research, State and Private Forestry, and the Collaborative Forest Landscape Restoration Program (CFLRP). It also moves fire to the Department of the Interior. A continuing resolution (CR) runs to December 11, 2026.
6. **The fire funding fix ends after FY2027.** Without renewal, the agency goes back to borrowing from restoration budgets to fight fire.
7. **Reforestation has the broadest support.** In FY2025 the Forest Service replanted a record 286,641 acres. The backlog was 3.04 million acres, out of 3.66 million acres of total need. Nurseries and seed supply are the bottleneck.
8. **Forest Inventory and Analysis (FIA) is the measurement backbone of U.S. forest carbon,** including for voluntary carbon markets. The Environmental Protection Agency (EPA) has not published the national greenhouse gas inventory since 2024. The FY2027 request ends Forest Service research funding.
9. **The farm bill is unfinished.** The 2018 farm bill's forestry authorities ran through FY2026. The House passed H.R. 7567. The Senate bill, S. 5526, is out of committee but has had no floor vote. Both carry parts of the Fix Our Forests Act, but not its limits on lawsuits.
10. **National forests can't sell carbon credits, and state-led management is arriving fast.** California's forest offset protocol excludes non-tribal federal land. So do the forest management methods approved by the Integrity Council for the Voluntary Carbon Market (ICVCM). By spring 2026 the Forest Service had signed 20-year shared stewardship agreements with six states and two tribes. Most are framed around timber volume. They are where carbon terms could be written in.

## Plate 02: Scope

The inventory covers policies that are in force, active, proposed, pending, stayed or lapsing. It also covers policies rescinded in 2025 and 2026, because their absence shapes the field now.

- **Federal:** statutes, pending bills, appropriations, executive orders, regulations, agency directives and strategies, programs, partnership authorities and court cases.
- **State and tribal:** policies that reach national forests, forest carbon finance or state-led management.
- **International and market standards:** the Paris Agreement and the U.N. climate treaty, carbon market integrity rules, protocols, disclosure rules and trade measures.

Coverage is deepest for forests and the Forest Service.

## Plate 03: Forest Service groups

Each policy carries one of five tags in the field `fs_nexus`. The first three make up the Forest Service group. The last two make up the non-Forest Service group.

| Tag | Meaning | Examples |
|---|---|---|
| FS-specific | Written for the Forest Service, or run mainly by it | National Forest Management Act, REPLANT Act, Roadless Rule, FIA |
| FS among several agencies | Applies to the Forest Service and other agencies together | Healthy Forests Restoration Act, Good Neighbor Authority, farm bill |
| Cross-cutting law that binds FS | A national law that isn't about forests, but that the Forest Service must follow | NEPA, Endangered Species Act, Clean Water Act, Clean Air Act |
| Indirect FS effect | No legal hold on the Forest Service, but shapes its budgets, markets, partners or neighbors | State cap-and-trade, carbon market rules, Bureau of Land Management (BLM) grazing rules |
| No FS nexus | No realistic path to Forest Service land or the agency | Cropland soil programs, coastal blue carbon |

Each record also has `fs_nexus_note`, one sentence on how it reaches the Forest Service, and `ecosystems`.

## Plate 04: Field legend

- **Effect on NCS:** supports, mixed, hinders, or neutral and enabling. "Mixed" usually means a policy speeds fuel work that protects carbon, but also loosens protection for mature forests or environmental review.
- **Salience, 1 to 5:** how central the policy is to NCS right now. 5 means know it cold.
- **Confidence:** how sure Interface is that the status is current.
  - **High:** checked against a primary or recent authoritative source.
  - **Medium:** checked against reputable secondary sources or search results.
  - **Low:** current status not confirmed. See `GAPS-AND-VERIFICATION.md`.

## Plate 05: What is here

| Path | What it is |
|---|---|
| `INDEX.md` | Every policy by type, with its Forest Service tag, status, effect, salience and confidence |
| `policies/<type>/<id>.md` | One brief per policy: status, what it is, why it matters, key provisions and numbers, 2025 to 2026 changes, what to watch, related policies, sources and a self-test question |
| `WATCHLIST-2027.md` | What to watch next for each salience 4 or 5 policy |
| `SOURCES.md` | Every source, with the policies it supports |
| `GAPS-AND-VERIFICATION.md` | What is thin, unconfirmed or missing |
| `data/` | The inventory as a spreadsheet, CSV and JSON, one row per policy |

## Plate 06: Method

Interface built this inventory from December 6 to 8, 2026, in three passes.

1. **Federal and international policy.** Five research passes covered statutes; bills and appropriations; executive actions, rules and court cases; federal programs; and state, tribal and international policy.
2. **Gaps and checks.** A second pass checked status and filled gaps.
3. **The rest of NCS.** A third pass added farm soils and grasslands, wetlands and coasts, and national laws that bind the Forest Service. It also tagged every policy by Forest Service tie and ecosystem.

Each pass checked 2025 and 2026 status against web sources. Every brief lists its sources.

## Plate 07: Abbreviations

| Short form | Full name |
|---|---|
| ACEP | Agricultural Conservation Easement Program |
| BLM | Bureau of Land Management |
| CE | Categorical exclusion (a class of action exempt from detailed NEPA review) |
| CEQ | Council on Environmental Quality |
| CFLRP | Collaborative Forest Landscape Restoration Program |
| CR | Continuing resolution |
| CRA | Congressional Review Act |
| CRP | Conservation Reserve Program |
| CSP | Conservation Stewardship Program |
| CWA | Clean Water Act |
| EO | Executive order |
| EQIP | Environmental Quality Incentives Program |
| ESA | Endangered Species Act |
| FIA | Forest Inventory and Analysis |
| FLPMA | Federal Land Policy and Management Act |
| FS | USDA Forest Service |
| FY | Fiscal year (October 1 to September 30) |
| GNA | Good Neighbor Authority |
| HFRA | Healthy Forests Restoration Act |
| ICVCM | Integrity Council for the Voluntary Carbon Market |
| IIJA | Infrastructure Investment and Jobs Act (2021) |
| IRA | Inflation Reduction Act (2022) |
| LWCF | Land and Water Conservation Fund |
| NCS | Natural climate solutions |
| NEPA | National Environmental Policy Act |
| NFMA | National Forest Management Act |
| NFS | National Forest System |
| NHPA | National Historic Preservation Act |
| NRCS | Natural Resources Conservation Service |
| OBBBA | One Big Beautiful Bill Act (2025) |
| RGGI | Regional Greenhouse Gas Initiative |
| USDA | U.S. Department of Agriculture |
| WOTUS | Waters of the United States (the reach of the Clean Water Act) |
