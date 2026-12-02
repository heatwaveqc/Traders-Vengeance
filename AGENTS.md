# Traders-Vengeance — agent bootstrap and local contract

Shared repository: heatwaveqc/Tyr-Development-Standards
Governance ref: main (resolve full SHA at session startup)
Profile: Minecraft

Resolve current [shared main](https://github.com/heatwaveqc/Tyr-Development-Standards/blob/main/AGENTS.md) SHA at startup; retrieve shared core, applicable routes and Minecraft profile at that exact SHA. Recheck before mutations/build decisions, material scope changes and handoff; reload at a safe transaction boundary. If unavailable stop affected mutations. Follow [adoption and downstream review](https://github.com/heatwaveqc/Tyr-Development-Standards/blob/main/workflows/adoption.md) and [integration-manager role](https://github.com/heatwaveqc/Tyr-Development-Standards/blob/main/roles/integration-manager.md). Before build selection/dispatch, flag open standards-review issues, applicable tooling upgrades, compatibility gaps, owner and next action. Executable CI/build tooling and software artifact pins remain immutable; preserve stricter local authority and QA gates.

## Local contract
- Purpose: Standalone Trader's Vengeance mod; preserve approved behavior and provider compatibility during migration. Pack-specific tuning remains in packs.
- State: historical import merged in #3; standalone source destination. Existing installed donor and donor workstreams remain authoritative until reviewed consumer cutover. No release implied.
- Design: approved decisions in linked GitHub issues and reviewed docs; distinguish proposals. Preserve donor history, licenses, tests, IDs, save compatibility and provenance. No duplicate active implementations.
- Writers: one writer per coherent workstream; Tyr Dev ecosystem integration manager has full integration authority over this repository (owner delegation 2026-12-01), subject to shared review, check and preservation requirements. Existing donor authority and release gates remain unchanged. Search live work in donor and destination before starting.
- Branches: main is the only permanent branch initially; temporary issue-linked PR branches from main. Initial empty-repo governance commit is bootstrap only. No force pushes or unapproved retirement.
- Checks: owner-authorized module CI on PRs and main (Java 21, Gradle 9.2.1, check jar plus retained natural-spawn static checks); require exact candidate evidence, nonempty passing JUnit and native JAR provenance. No gameplay acceptance or binary publication implied.
- Runtime/release: no full Minecraft boot, full pack assembly, launcher packaging, publishing or dependency cutover without applicable explicit authorization. Packs consume immutable reviewed versioned artifacts, not floating branches. No secrets in source.
- Work ledger: GitHub issues and linked PRs, using current shared status vocabulary. Label administration must be verified; use exact textual statuses as fallback. Source import #1 completed. CI adoption #4; Owner-approved release tooling adoption #6. Rehearsal is read-only; draft staging requires separate rights review, repository enablement and owner exact-version dispatch (direct or via owner-only console #8; fresh explicit authorization per stage, no replay or automatic retry). Owner manually publishes only after applicable QA/approval; Shared dispatch adoption approved under #6; no other new automation or exceptions authorized.
- Dependency direction: standards govern; library never depends on products; products may depend on approved library artifacts; packs own integration and pack-specific data. Any shared extraction needs demonstrated consumers, narrow contracts, regression evidence and reviewed migration.

Minecraft target for initial migration investigation: 1.21.1 NeoForge; verify exact loader, mappings, Java and dependency versions from donor before selecting build configuration.
