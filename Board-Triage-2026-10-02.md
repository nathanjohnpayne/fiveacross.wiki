Triage of [Project #7](https://github.com/users/nathanjohnpayne/projects/7) for `nathanjohnpayne/fiveacross`, run 2026-10-02 from the [github-board-triage prompt](https://github.com/nathanjohnpayne/docs/blob/main/prompts/github-board-triage.md) (private). All writes were made as `nathanjohnpayne`. Each open question was also posted as a comment on its issue. A post-run audit re-read the live board and passed all 385 checks: every label change, every lane, all 25 sub-issues with their parent links, labels and board placement, and all 48 blocked-by edges.

## 1. Counts

| | |
|---|---|
| Items reviewed | 61: the 59 open issues, [#1375](https://github.com/nathanjohnpayne/fiveacross/issues/1375) (filed during the run), and [#1282](https://github.com/nathanjohnpayne/fiveacross/issues/1282) (closed but still in In review) |
| Items changed | 61 |
| Labels created | 0 |
| Sub-issues created | 25 ([#1376](https://github.com/nathanjohnpayne/fiveacross/issues/1376)–[#1400](https://github.com/nathanjohnpayne/fiveacross/issues/1400)) |
| Dependency edges added | 48, no cycles |
| Items flagged | 3 epics, plus 41 issues (52 questions) under "Needs a human" |

Board after triage: 85 open issues, all with a Status (25 Ready, 7 In progress, 53 Backlog). Before triage, 25 open issues had no Status.

## 2. Label gaps and drift

All 10 canonical labels (`size:*`, `priority:*`, `agent-action`, `human-action`, `decision-needed`) exist with the canonical color and description; none were created and none have drifted. The repo also has a non-canonical `size:XL` label. [#1375](https://github.com/nathanjohnpayne/fiveacross/issues/1375) was the only issue using it and is now `size:L`.

## 3. What changed

- Every open issue now has exactly one size, one priority, and one action label.
- [#44](https://github.com/nathanjohnpayne/fiveacross/issues/44), [#132](https://github.com/nathanjohnpayne/fiveacross/issues/132), [#550](https://github.com/nathanjohnpayne/fiveacross/issues/550), [#972](https://github.com/nathanjohnpayne/fiveacross/issues/972) and [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973) moved from `agent-action` to `human-action` because they need a console, DNS, or an operator.
- Resized: [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973) S→M, [#1222](https://github.com/nathanjohnpayne/fiveacross/issues/1222) S→M, [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803) L→M (most of [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803) already shipped dark in [PR #1092](https://github.com/nathanjohnpayne/fiveacross/pull/1092) and [PR #1131](https://github.com/nathanjohnpayne/fiveacross/pull/1131)).
- `decision-needed` added to 26 issues.
- [#1282](https://github.com/nathanjohnpayne/fiveacross/issues/1282) moved to Done. [#632](https://github.com/nathanjohnpayne/fiveacross/issues/632) moved to In progress (PRs [#1294](https://github.com/nathanjohnpayne/fiveacross/issues/1294) and [#1302](https://github.com/nathanjohnpayne/fiveacross/issues/1302) merged within 14 days; human verification remains). [#793](https://github.com/nathanjohnpayne/fiveacross/issues/793) and [#808](https://github.com/nathanjohnpayne/fiveacross/issues/808) moved from Ready to Backlog. [#44](https://github.com/nathanjohnpayne/fiveacross/issues/44), [#132](https://github.com/nathanjohnpayne/fiveacross/issues/132), [#539](https://github.com/nathanjohnpayne/fiveacross/issues/539), [#600](https://github.com/nathanjohnpayne/fiveacross/issues/600) and [#922](https://github.com/nathanjohnpayne/fiveacross/issues/922) moved from Backlog to Ready. The 25 issues with no Status were placed.
- Blocked-by edges outside the decompositions: [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805) blocked by [#1380](https://github.com/nathanjohnpayne/fiveacross/issues/1380), [#808](https://github.com/nathanjohnpayne/fiveacross/issues/808) blocked by [#806](https://github.com/nathanjohnpayne/fiveacross/issues/806), [#1170](https://github.com/nathanjohnpayne/fiveacross/issues/1170) blocked by [#630](https://github.com/nathanjohnpayne/fiveacross/issues/630).

<details>
<summary>Per-issue changes (labels and Status)</summary>

| Issue | Labels | Status |
|---|---|---|
| [#44](https://github.com/nathanjohnpayne/fiveacross/issues/44) | +`human-action` +`priority:high` −`agent-action` | Backlog → Ready |
| [#131](https://github.com/nathanjohnpayne/fiveacross/issues/131) | +`human-action` +`priority:normal` +`size:L` | unchanged |
| [#132](https://github.com/nathanjohnpayne/fiveacross/issues/132) | +`human-action` +`priority:normal` −`agent-action` | Backlog → Ready |
| [#527](https://github.com/nathanjohnpayne/fiveacross/issues/527) | +`human-action` +`priority:normal` +`size:L` | unchanged |
| [#530](https://github.com/nathanjohnpayne/fiveacross/issues/530) | +`human-action` +`priority:normal` +`size:L` | unchanged |
| [#539](https://github.com/nathanjohnpayne/fiveacross/issues/539) | +`priority:normal` | Backlog → Ready |
| [#550](https://github.com/nathanjohnpayne/fiveacross/issues/550) | +`decision-needed` +`human-action` +`priority:normal` −`agent-action` | unchanged |
| [#600](https://github.com/nathanjohnpayne/fiveacross/issues/600) | +`human-action` +`priority:normal` +`size:S` +`track:infra` | Backlog → Ready |
| [#626](https://github.com/nathanjohnpayne/fiveacross/issues/626) | +`agent-action` +`priority:normal` +`size:L` +`track:foundation` | unchanged |
| [#630](https://github.com/nathanjohnpayne/fiveacross/issues/630) | +`human-action` +`priority:normal` +`size:S` +`track:infra` | unchanged |
| [#632](https://github.com/nathanjohnpayne/fiveacross/issues/632) | +`human-action` +`priority:normal` +`size:M` +`track:analytics` | Ready → In progress |
| [#766](https://github.com/nathanjohnpayne/fiveacross/issues/766) | +`agent-action` +`priority:normal` +`size:L` | unchanged |
| [#785](https://github.com/nathanjohnpayne/fiveacross/issues/785) | +`agent-action` +`decision-needed` +`priority:normal` +`size:M` +`track:organizer` | unchanged |
| [#786](https://github.com/nathanjohnpayne/fiveacross/issues/786) | +`size:L` +`priority:normal` +`agent-action` +`decision-needed` | unchanged |
| [#792](https://github.com/nathanjohnpayne/fiveacross/issues/792) | +`priority:normal` | unchanged |
| [#793](https://github.com/nathanjohnpayne/fiveacross/issues/793) | +`priority:normal` +`decision-needed` | Ready → Backlog |
| [#794](https://github.com/nathanjohnpayne/fiveacross/issues/794) | +`priority:normal` | unchanged |
| [#801](https://github.com/nathanjohnpayne/fiveacross/issues/801) | +`agent-action` +`decision-needed` +`priority:normal` +`size:L` | unchanged |
| [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803) | +`size:M` +`priority:normal` +`decision-needed` −`size:L` | unchanged |
| [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805) | +`decision-needed` +`priority:normal` | unchanged |
| [#806](https://github.com/nathanjohnpayne/fiveacross/issues/806) | +`priority:normal` +`decision-needed` | unchanged |
| [#808](https://github.com/nathanjohnpayne/fiveacross/issues/808) | +`decision-needed` +`priority:normal` | Ready → Backlog |
| [#809](https://github.com/nathanjohnpayne/fiveacross/issues/809) | +`priority:normal` | unchanged |
| [#888](https://github.com/nathanjohnpayne/fiveacross/issues/888) | +`human-action` +`priority:normal` +`size:L` | unchanged |
| [#922](https://github.com/nathanjohnpayne/fiveacross/issues/922) | +`human-action` +`priority:normal` +`size:S` +`track:infra` | Backlog → Ready |
| [#972](https://github.com/nathanjohnpayne/fiveacross/issues/972) | +`decision-needed` +`human-action` +`priority:normal` −`agent-action` | unchanged |
| [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973) | +`human-action` +`priority:normal` +`size:M` −`agent-action` −`size:S` | unchanged |
| [#1094](https://github.com/nathanjohnpayne/fiveacross/issues/1094) | +`agent-action` +`decision-needed` +`priority:normal` +`size:S` +`track:security` | unchanged |
| [#1095](https://github.com/nathanjohnpayne/fiveacross/issues/1095) | +`agent-action` +`priority:normal` +`size:S` +`track:security` | unchanged |
| [#1142](https://github.com/nathanjohnpayne/fiveacross/issues/1142) | +`agent-action` +`decision-needed` +`priority:normal` +`size:M` +`track:rules` | unchanged |
| [#1144](https://github.com/nathanjohnpayne/fiveacross/issues/1144) | +`decision-needed` +`human-action` +`priority:normal` +`size:M` | unchanged |
| [#1170](https://github.com/nathanjohnpayne/fiveacross/issues/1170) | +`decision-needed` +`human-action` +`priority:normal` +`size:S` | unchanged |
| [#1222](https://github.com/nathanjohnpayne/fiveacross/issues/1222) | +`human-action` +`priority:normal` +`size:M` −`size:S` | unchanged |
| [#1223](https://github.com/nathanjohnpayne/fiveacross/issues/1223) | +`human-action` +`priority:normal` | unchanged |
| [#1256](https://github.com/nathanjohnpayne/fiveacross/issues/1256) | +`agent-action` +`priority:normal` +`size:M` | (none) → Ready |
| [#1265](https://github.com/nathanjohnpayne/fiveacross/issues/1265) | +`agent-action` +`priority:high` +`size:S` | (none) → Ready |
| [#1274](https://github.com/nathanjohnpayne/fiveacross/issues/1274) | +`agent-action` +`decision-needed` +`priority:normal` +`size:M` | (none) → Backlog |
| [#1282](https://github.com/nathanjohnpayne/fiveacross/issues/1282) | — | In review → Done |
| [#1292](https://github.com/nathanjohnpayne/fiveacross/issues/1292) | +`decision-needed` +`human-action` +`priority:normal` +`size:S` | (none) → Backlog |
| [#1306](https://github.com/nathanjohnpayne/fiveacross/issues/1306) | +`agent-action` +`decision-needed` +`priority:normal` +`size:L` | (none) → Backlog |
| [#1308](https://github.com/nathanjohnpayne/fiveacross/issues/1308) | +`agent-action` +`decision-needed` +`priority:normal` +`size:S` | (none) → Backlog |
| [#1309](https://github.com/nathanjohnpayne/fiveacross/issues/1309) | +`agent-action` +`decision-needed` +`priority:normal` +`size:S` | (none) → Backlog |
| [#1310](https://github.com/nathanjohnpayne/fiveacross/issues/1310) | +`agent-action` +`decision-needed` +`priority:normal` +`size:S` | (none) → Backlog |
| [#1311](https://github.com/nathanjohnpayne/fiveacross/issues/1311) | +`agent-action` +`decision-needed` +`priority:normal` +`size:L` | (none) → Backlog |
| [#1315](https://github.com/nathanjohnpayne/fiveacross/issues/1315) | +`agent-action` +`decision-needed` +`priority:low` +`size:M` | (none) → Backlog |
| [#1316](https://github.com/nathanjohnpayne/fiveacross/issues/1316) | +`agent-action` +`decision-needed` +`priority:low` +`size:S` | (none) → Backlog |
| [#1317](https://github.com/nathanjohnpayne/fiveacross/issues/1317) | +`agent-action` +`decision-needed` +`priority:low` +`size:M` | (none) → Backlog |
| [#1318](https://github.com/nathanjohnpayne/fiveacross/issues/1318) | +`agent-action` +`decision-needed` +`priority:low` +`size:S` | (none) → Backlog |
| [#1319](https://github.com/nathanjohnpayne/fiveacross/issues/1319) | +`decision-needed` +`human-action` +`priority:normal` +`size:L` +`track:analytics` | (none) → Backlog |
| [#1334](https://github.com/nathanjohnpayne/fiveacross/issues/1334) | +`agent-action` +`priority:normal` +`size:M` +`track:infra` | (none) → Ready |
| [#1336](https://github.com/nathanjohnpayne/fiveacross/issues/1336) | +`agent-action` +`priority:normal` +`size:S` +`track:infra` | (none) → Ready |
| [#1337](https://github.com/nathanjohnpayne/fiveacross/issues/1337) | +`agent-action` +`priority:normal` +`size:M` +`track:infra` | (none) → Ready |
| [#1344](https://github.com/nathanjohnpayne/fiveacross/issues/1344) | +`agent-action` +`priority:normal` +`size:S` | (none) → Ready |
| [#1345](https://github.com/nathanjohnpayne/fiveacross/issues/1345) | +`agent-action` +`priority:normal` +`size:S` | (none) → Ready |
| [#1346](https://github.com/nathanjohnpayne/fiveacross/issues/1346) | +`decision-needed` +`human-action` +`priority:normal` +`size:M` | (none) → Backlog |
| [#1348](https://github.com/nathanjohnpayne/fiveacross/issues/1348) | +`agent-action` +`priority:normal` +`size:S` | (none) → Ready |
| [#1353](https://github.com/nathanjohnpayne/fiveacross/issues/1353) | +`human-action` | (none) → Ready |
| [#1354](https://github.com/nathanjohnpayne/fiveacross/issues/1354) | +`agent-action` | (none) → Ready |
| [#1355](https://github.com/nathanjohnpayne/fiveacross/issues/1355) | +`human-action` | (none) → Backlog |
| [#1356](https://github.com/nathanjohnpayne/fiveacross/issues/1356) | +`agent-action` +`decision-needed` | (none) → Backlog |
| [#1375](https://github.com/nathanjohnpayne/fiveacross/issues/1375) | +`size:L` +`decision-needed` −`size:XL` | (none) → Backlog |

</details>

New sub-issues [#1376](https://github.com/nathanjohnpayne/fiveacross/issues/1376)–[#1400](https://github.com/nathanjohnpayne/fiveacross/issues/1400) were created with their labels and lanes already set; see section 4.

## 4. Decompositions

| Parent | Sub-issues (size) | Order |
|---|---|---|
| [#792](https://github.com/nathanjohnpayne/fiveacross/issues/792) Look step | [#1376](https://github.com/nathanjohnpayne/fiveacross/issues/1376) S, [#1377](https://github.com/nathanjohnpayne/fiveacross/issues/1377) M, [#1378](https://github.com/nathanjohnpayne/fiveacross/issues/1378) S, [#1379](https://github.com/nathanjohnpayne/fiveacross/issues/1379) M | first three in parallel, then [#1379](https://github.com/nathanjohnpayne/fiveacross/issues/1379) |
| [#766](https://github.com/nathanjohnpayne/fiveacross/issues/766) Path root | [#1387](https://github.com/nathanjohnpayne/fiveacross/issues/1387)–[#1394](https://github.com/nathanjohnpayne/fiveacross/issues/1394) M; [#1395](https://github.com/nathanjohnpayne/fiveacross/issues/1395) M (human go-live) | [#1387](https://github.com/nathanjohnpayne/fiveacross/issues/1387) + [#1388](https://github.com/nathanjohnpayne/fiveacross/issues/1388) → [#1389](https://github.com/nathanjohnpayne/fiveacross/issues/1389) → [#1390](https://github.com/nathanjohnpayne/fiveacross/issues/1390) → {[#1391](https://github.com/nathanjohnpayne/fiveacross/issues/1391), [#1392](https://github.com/nathanjohnpayne/fiveacross/issues/1392), [#1393](https://github.com/nathanjohnpayne/fiveacross/issues/1393)} → [#1394](https://github.com/nathanjohnpayne/fiveacross/issues/1394) → [#1395](https://github.com/nathanjohnpayne/fiveacross/issues/1395) |
| [#626](https://github.com/nathanjohnpayne/fiveacross/issues/626) Path mirrors | [#1396](https://github.com/nathanjohnpayne/fiveacross/issues/1396) M, [#1397](https://github.com/nathanjohnpayne/fiveacross/issues/1397) M, [#1398](https://github.com/nathanjohnpayne/fiveacross/issues/1398) S, [#1399](https://github.com/nathanjohnpayne/fiveacross/issues/1399) M, [#1400](https://github.com/nathanjohnpayne/fiveacross/issues/1400) M (human go-live) | [#1397](https://github.com/nathanjohnpayne/fiveacross/issues/1397) after [#1387](https://github.com/nathanjohnpayne/fiveacross/issues/1387); the rest after [#1390](https://github.com/nathanjohnpayne/fiveacross/issues/1390); then [#1400](https://github.com/nathanjohnpayne/fiveacross/issues/1400) |
| [#809](https://github.com/nathanjohnpayne/fiveacross/issues/809) Isolation gate | [#1382](https://github.com/nathanjohnpayne/fiveacross/issues/1382) M, [#1383](https://github.com/nathanjohnpayne/fiveacross/issues/1383) M, [#1384](https://github.com/nathanjohnpayne/fiveacross/issues/1384) M, [#1385](https://github.com/nathanjohnpayne/fiveacross/issues/1385) M, [#1386](https://github.com/nathanjohnpayne/fiveacross/issues/1386) S | [#1382](https://github.com/nathanjohnpayne/fiveacross/issues/1382) → {[#1383](https://github.com/nathanjohnpayne/fiveacross/issues/1383), [#1384](https://github.com/nathanjohnpayne/fiveacross/issues/1384), [#1385](https://github.com/nathanjohnpayne/fiveacross/issues/1385)} → [#1386](https://github.com/nathanjohnpayne/fiveacross/issues/1386); all wait on [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805), [#806](https://github.com/nathanjohnpayne/fiveacross/issues/806), [#808](https://github.com/nathanjohnpayne/fiveacross/issues/808) |
| [#806](https://github.com/nathanjohnpayne/fiveacross/issues/806) Storage media | [#1380](https://github.com/nathanjohnpayne/fiveacross/issues/1380) M, [#1381](https://github.com/nathanjohnpayne/fiveacross/issues/1381) S (partial) | the mitigation sub-issue waits on Decision 6 |

Not decomposed, each carrying `decision-needed` in Backlog: [#793](https://github.com/nathanjohnpayne/fiveacross/issues/793), [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803), [#1306](https://github.com/nathanjohnpayne/fiveacross/issues/1306), [#1311](https://github.com/nathanjohnpayne/fiveacross/issues/1311), [#1319](https://github.com/nathanjohnpayne/fiveacross/issues/1319), [#1375](https://github.com/nathanjohnpayne/fiveacross/issues/1375).

## 5. Flagged, not moved

- [#786](https://github.com/nathanjohnpayne/fiveacross/issues/786) and [#801](https://github.com/nathanjohnpayne/fiveacross/issues/801) are In progress with no child activity in 14+ days; their open `size:L` children are decomposed or marked `decision-needed`.
- [#888](https://github.com/nathanjohnpayne/fiveacross/issues/888) is recorded as blocked by its own sub-issues [#972](https://github.com/nathanjohnpayne/fiveacross/issues/972) and [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973), so it sits In progress with open blockers. The edge is redundant, but triage only adds edges.

## 6. Needs a human

Each question below is also posted as a comment on its issue; answer there.

- **[#550](https://github.com/nathanjohnpayne/fiveacross/issues/550)**: The handoff is deployed (2026-09-10) but bodega-bay.fiveacross.app is a first-party host that signs in same-origin. Can [#550](https://github.com/nathanjohnpayne/fiveacross/issues/550)'s four-surface matrix be run now on some other host, or should it be folded into the post-cutover checklist already on [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805), with the wildcard cutover ([#539](https://github.com/nathanjohnpayne/fiveacross/issues/539), [#888](https://github.com/nathanjohnpayne/fiveacross/issues/888), [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973)) as a blocker?
- **[#600](https://github.com/nathanjohnpayne/fiveacross/issues/600)**: Has a fresh-session Google sign-in been confirmed on bodega-bay.fiveacross.app and on bodega-bay.vacaybingo.com? If yes, close [#600](https://github.com/nathanjohnpayne/fiveacross/issues/600) so [#630](https://github.com/nathanjohnpayne/fiveacross/issues/630) unblocks.
- **[#626](https://github.com/nathanjohnpayne/fiveacross/issues/626)**: The Vercel mirrors are not behind the Cloudflare Worker, and vercel.json rewrites every path (including /.well-known/fiveacross-path-capability) to /index.html. The spec says the 'hostname-aware edge layer' answers the capability endpoint but never says what does on *.vercel.app. Should the mirrors answer it (e.g. a host-conditional Vercel function or rewrite), or is the spec's permanent 'endpoint unavailable -> candidate slug goes to the network' branch the accepted behavior on mirrors? [#1397](https://github.com/nathanjohnpayne/fiveacross/issues/1397) treats an HTML body as unavailable either way, so it is not blocked.
- **[#632](https://github.com/nathanjohnpayne/fiveacross/issues/632)**: Have the four post-release steps from the 2026-09-25 13:02Z comment been done (GA4 DebugView check on property 555955246, a real daily-email session showing daily-email / email in PostHog and GA4, referral exclusions only if real return paths show them, and the audit of property 544472132 for Five Across hostnames)? If done, the ticket is ready for you to close.
- **[#766](https://github.com/nathanjohnpayne/fiveacross/issues/766)**:
  1. [#1223](https://github.com/nathanjohnpayne/fiveacross/issues/1223) (open): does the setup wizard mount at /more/create (as specs/path-addressing-and-root.md :95/:273/:431 say) or stay at /setup/* (specs/event-setup-wizard.md, src/App.tsx:296) with `setup` added to the reserved union? Sub-issue [#1387](https://github.com/nathanjohnpayne/fiveacross/issues/1387) lands the reserved module with `setup` as a stated TODO, per the owner's 2026-09-13 instruction. Deliberately NOT decomposed until this is answered: the D9 wizard route guard (mount only on the provision-enabled fiveacross.app doorway with an empty effective basename; not-found elsewhere, with no EventDraft constructed) and the doorway's provisioning-available link. Both name the mount point.
  2. Do any production hostnames/{root host} source documents (fiveacross.vercel.app, vacaybingo.vercel.app, fiveacross.app, vacaybingo.com) already carry `pathNamespace` (e.g. from a lifecycle provision or repair)? The client ignores the field today. If it is already present, the client reader ([#1389](https://github.com/nathanjohnpayne/fiveacross/issues/1389)/#1390) would turn path addressing on the moment it merges, before the service-worker handler ([#1397](https://github.com/nathanjohnpayne/fiveacross/issues/1397)) and the D3 barrier release. Either confirm it is absent, or hold [#1390](https://github.com/nathanjohnpayne/fiveacross/issues/1390) until [#1397](https://github.com/nathanjohnpayne/fiveacross/issues/1397) ships.
- **[#785](https://github.com/nathanjohnpayne/fiveacross/issues/785)**: Should [#785](https://github.com/nathanjohnpayne/fiveacross/issues/785) stay open as a standing reference checklist, or be closed now that [#786](https://github.com/nathanjohnpayne/fiveacross/issues/786)'s child tickets and specs/event-setup-wizard.md carry these constraints? If it stays open, which checklist items still lack an owning ticket (e.g. EventDoc.timezone editable, settings.dailyEmailEnabled collection, optional alternate namespace)?
- **[#786](https://github.com/nathanjohnpayne/fiveacross/issues/786)**: The epic's Decisions 1-4 (draft storage, occasion/pack ownership, slug-claim mechanics, whether any slice ships before Phase 5 opens) are not marked resolved, and [#1223](https://github.com/nathanjohnpayne/fiveacross/issues/1223) (decision-needed) still disputes the wizard mount point. Steps 1-3 and the shell already shipped, so 1 and 4 look answered de facto. Which of these are still open owner decisions?
- **[#793](https://github.com/nathanjohnpayne/fiveacross/issues/793)**:
  1. Platform creation authority (explicitly left open in [#793](https://github.com/nathanjohnpayne/fiveacross/issues/793)'s body): who may call the provisioner—any signed-in account, an allowlist, or something quota-limited? If the answer is not ready, may the provisioner ship 'dark' (decision layer + callable boundary with the policy injected, not exported from functions/src/index.ts), as the Event Invitation foundation did (functions/src/eventInvitationCallables.ts, [PR #1092](https://github.com/nathanjohnpayne/fiveacross/pull/1092))?
  2. Routing lifecycle conflict: accepted specs/event-router-registry.md § 'Provisioning, mutation, and deletion' says every hostname create must go through applyHostnameMutation (scripts/event-router-registry/hostname-lifecycle.mjs), is created status 'disabled' with ledger revision 1, and goes active only with an audited converged revision+digest (refusing 'activation-requires-convergence'); a direct Admin SDK write is a contract violation. [#793](https://github.com/nathanjohnpayne/fiveacross/issues/793)'s acceptance expects one atomic launch that leaves a claimed, usable address and returns the invite payload. Which is right for self-serve Events: does launch create the host disabled and leave activation to a separate step—and if so, what actor supplies the convergence evidence (operator, or an automated publisher/audit path), and what should the invite payload and [#794](https://github.com/nathanjohnpayne/fiveacross/issues/794) show until activation?
  3. Transaction composition: applyHostnameMutation owns its own runTransaction. Must the Event seed, Admin grant and creator membership (specs/event-membership.md grant path 2, grantedBy 'system:provisioner', create-if-absent) commit in the SAME transaction as the hostname claim—requiring the helper to run inside an outer transaction—or is a claim-then-seed sequence with compensation acceptable? And how should functions/ consume the scripts/ .mjs helper (a generated copy like functions/src/eventMembership.generated.ts, or relocating the helper)?
- **[#801](https://github.com/nathanjohnpayne/fiveacross/issues/801)**: Epic Decisions 2 (grandfather existing members), 3 (does Gay Cruise Bingo stay membership-less), 4 (invitation shape), 5 (revocation semantics) and 6 (media download-token approach) are listed as owner calls. A 2026-09-01 comment on [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803) says the owner is confirming a D4/D8 package, and [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803) itself says D4 is still open. Which of 2-6 are answered?
- **[#803](https://github.com/nathanjohnpayne/fiveacross/issues/803)**:
  1. D4 capability shape: do you accept the proposed package in specs/event-invitations.md § Owner decisions—transferable single-use bearer, 24-hour TTL, grant role 'member' only—or do you want identity-bound, multi-use-with-cap, a different TTL, or admin grants (which would make redemption the first server write path to EventDoc.admins)?
  2. D8 issuer: current live Admin roster AND an active issuer Membership only (proposed), or a new Host permission (a new MembershipRole and authority model, to be answered together with [#793](https://github.com/nathanjohnpayne/fiveacross/issues/793)'s 'who may create an Event')?
  3. Redeemed-grant revocation: does revokeEventInvitation also revoke the one provenance-matching Membership atomically (proposed), or only stop future redemptions?
  4. Enforcement-off revocation: write the durable Membership revocation now and report membershipAccess 'pending-enforcement' (proposed), or refuse revocation until the Event is enforced?
  5. Public failure detail: collapse unknown/consumed/expired/revoked into one terminal message (proposed and already shipped client-side by [#1131](https://github.com/nathanjohnpayne/fiveacross/issues/1131)), or distinguish them?
  6. Rate windows: 30 attempts per 10 minutes per caller for each of mint, redeem, and revoke (proposed), or other limits?
  7. Once the package is accepted, how do Admins actually mint and revoke in production? [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803) deliberately ships no organizer UI. Is the console/admin surface a new ticket, or is a script/operator path acceptable for the [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805) rollout?
- **[#805](https://github.com/nathanjohnpayne/fiveacross/issues/805)**: Epic [#801](https://github.com/nathanjohnpayne/fiveacross/issues/801) Decision 2 (which existing players are grandfathered into membership: all players rows, evidence-of-play only, or re-invite) and Decision 3 (does Gay Cruise Bingo get enforcement at all) are still unanswered; specs/event-membership.md D2 says [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805) must not default to one. Which do you want? Also note the live execution (owner reviews the dry-run exclusion list, flips the switch, two-account verification) is a human step even though the script and runbook are agent work.
- **[#806](https://github.com/nathanjohnpayne/fiveacross/issues/806)**:
  1. Epic Decision 6 (media download tokens): (a) leave existing tokens and gate only by storage.rules, with an explicit accepted-risk statement that every URL shared before the flip keeps working; (b) revoke and re-mint tokens, so already-shared external links 404 (revokeDeletedProofMedia/proofStorageDeletes is an in-repo precedent for rotation); or (c) stop persisting download URLs and serve short-lived signed URLs per view (a callable per media render, which conflicts with ADR 0006 offline resilience and the durable card cache)?
  2. Whatever the answer, what happens to proof-media entries already in members' CacheFirst service-worker cache (src/data/proofMediaCache.ts) when a token is revoked or a member is revoked—purge, or accept that they keep rendering on that device?
  3. Should D6's mechanism also serve [#1356](https://github.com/nathanjohnpayne/fiveacross/issues/1356) (moderation-state media for hidden, flagged, or pending Proofs), so one rotation or signed-URL path covers both, or do they stay independent?
- **[#808](https://github.com/nathanjohnpayne/fiveacross/issues/808)**: Confirm the archived read posture: members keep read-only access to the archived Event forever (the body's own lean, consistent with D5(a) where ex-members lose future reads), or a bounded window / Admin-only? If the lean is confirmed, the decision-needed flag can be cleared.
- **[#972](https://github.com/nathanjohnpayne/fiveacross/issues/972)**: Code side looks done ([PR #1120](https://github.com/nathanjohnpayne/fiveacross/pull/1120)). Who is the operator for the guarded rehearsal, and is R0 provisioning complete? Alternatively, should bullet 6 be folded into [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973) so [#972](https://github.com/nathanjohnpayne/fiveacross/issues/972) can close?
- **[#973](https://github.com/nathanjohnpayne/fiveacross/issues/973)**: Triage relabeled this `size:S` → `size:M`: the acceptance covers R0 IAM evidence, a 24-hour R1 hold, the full R2 failure matrix, three-region latency runs, and a reusable Gate 3 verifier. Should it be split into an agent ticket (the verifier) and a human ticket (the evidence runs), or stay one `size:M` ticket?
- **[#1094](https://github.com/nathanjohnpayne/fiveacross/issues/1094)**: Is it acceptable to close this as absorbed by [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805)? specs/event-membership.md (marker ordering decision) already says [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805) must require the [#1072](https://github.com/nathanjohnpayne/fiveacross/issues/1072) compatibility cutoff to be expired before flipping an Event to enforced, which is the exact residual the observation asks to confirm.
- **[#1142](https://github.com/nathanjohnpayne/fiveacross/issues/1142)**: For item 2 (a closing Event stuck in archiving): admin-facing reminder, a Functions alert after N hours, or leave as is? For item 3: should the archive claim-drain gate cover non-admin_confirmed claims (this requires changing [#269](https://github.com/nathanjohnpayne/fiveacross/issues/269)'s mode gate and the Admin.test.tsx case that pins it) or stay as documented?
- **[#1144](https://github.com/nathanjohnpayne/fiveacross/issues/1144)**: Decide the open owner questions: (3) should the client-side Hide mirror the verdict allowlist rather than stamp safetyHideStands, (6) is a marker-less hidden Proof publishable by Confirm intended, (7) suppress the derived hide alert vs coalesce across drains; also approve a Firestore TTL policy for orphaned proofScans records (item 2). Consider splitting what remains into separate tickets or closing the items that are only documented (item 4).
- **[#1170](https://github.com/nathanjohnpayne/fiveacross/issues/1170)**: Once [#630](https://github.com/nathanjohnpayne/fiveacross/issues/630) confirms the fiveacrossbingo.com redirect: deactivate or delete hostnames/bodega-bay.fiveacrossbingo.com in prod Firestore (a production data change) and decide whether functions/src/adultContent.ts reconciliation should skip retired records.
- **[#1222](https://github.com/nathanjohnpayne/fiveacross/issues/1222)**: Still open: choose option 1 (upload maps to PostHog, do not serve), 2 (build and serve maps) or 3 (accept minified frames and document). Option 1 also needs a PostHog upload token sourced via the keyless 1Password deploy path.
- **[#1223](https://github.com/nathanjohnpayne/fiveacross/issues/1223)**: Which spec is right: move the wizard to /more/create (honors the accepted tested:true path spec, route/matchPath/spec amendment cost) or keep /setup and add it to the reserved union (amends the accepted spec in three places)? The issue also says this should be settled before [#766](https://github.com/nathanjohnpayne/fiveacross/issues/766) and [#626](https://github.com/nathanjohnpayne/fiveacross/issues/626) start; it is a soft ordering, not a recorded blocked-by.
- **[#1256](https://github.com/nathanjohnpayne/fiveacross/issues/1256)**: No ticket owns the lifecycle operator CLI that would call the helper (comment of 2026-09-24 says it is worth filing before this is scheduled). Confirm whether to file it.
- **[#1265](https://github.com/nathanjohnpayne/fiveacross/issues/1265)**: The fix belongs upstream: this workflow is a kit mirror from mergepath (docs say to edit the canonical source, never a consumer copy) and mergepath still has the bug. Confirm approach: fix in nathanjohnpayne/mergepath first and let sync flow back, versus an interim local patch in fiveacross. No mergepath issue exists yet.
- **[#1274](https://github.com/nathanjohnpayne/fiveacross/issues/1274)**: Sequencing: this must land before any operator surface exposes repoint, or that surface must document the post-repoint step. Confirm which, and whether the operator CLI ticket (see [#1256](https://github.com/nathanjohnpayne/fiveacross/issues/1256) comment) will be filed.
- **[#1292](https://github.com/nathanjohnpayne/fiveacross/issues/1292)**: Should a doorway-to-not-found marker move require audited convergence evidence (like convert-to-root and the archive do), or does the spec state why it does not?
- **[#1306](https://github.com/nathanjohnpayne/fiveacross/issues/1306)**: Owner to settle scope: where Report Player entry points live, whether the block sheet offers 'Also report', where Admins see and clear reports, and the report record shape. Then split into sub-issues (rules/record, admin surface, client entry/copy, analytics).
- **[#1308](https://github.com/nathanjohnpayne/fiveacross/issues/1308)**: Confirm this should just track nathanjohnpayne/mergepath#1309 (and be closed/synced when that lands) rather than be fixed locally.
- **[#1309](https://github.com/nathanjohnpayne/fiveacross/issues/1309)**: Confirm the fix should be filed/made in nathanjohnpayne/mergepath (source + regenerate bundle) and flow back by sync; no upstream issue exists yet.
- **[#1310](https://github.com/nathanjohnpayne/fiveacross/issues/1310)**: Do you want this tracked here or folded into mergepath#1306? If a timeout turns out to be non-blocking, the guard script needs its own fail-closed deadline, which is a merge-gating change.
- **[#1311](https://github.com/nathanjohnpayne/fiveacross/issues/1311)**: Pick the enforcement mechanism (A: submitPrompt callable, recommended; B: rules-paired counter plus recount trigger; C: after-the-fact trigger) and the cap (10/20/50). Option A means Prompt submission needs signal offline (amends ADR 0006).
- **[#1315](https://github.com/nathanjohnpayne/fiveacross/issues/1315)**: pr-audit.yml is a mergepath canonical mirror: should this be closed/moved to nathanjohnpayne/mergepath (where the change must be made and then propagated) rather than worked in fiveacross?
- **[#1316](https://github.com/nathanjohnpayne/fiveacross/issues/1316)**: agent-review.yml (runParser catch at ~L877) is a mergepath mirror: move/mirror this to nathanjohnpayne/mergepath and fix upstream? Also pick: warning only, or fail the assignment step on ETIMEDOUT.
- **[#1317](https://github.com/nathanjohnpayne/fiveacross/issues/1317)**: scripts/lib/pr-body-contract.mjs is a generated mirror (header: 'Generated by scripts/lib/pr-body-contract.bundle/rebuild.mjs; DO NOT EDIT', canonical source SHA-256 recorded). Should this be re-filed in nathanjohnpayne/mergepath and closed here?
- **[#1318](https://github.com/nathanjohnpayne/fiveacross/issues/1318)**: pr-body-contract.sh is a mergepath mirror: fix upstream in nathanjohnpayne/mergepath and let it propagate (and close here)?
- **[#1319](https://github.com/nathanjohnpayne/fiveacross/issues/1319)**: Decide the mechanism: persisted client outbox drained next session, or server-derived records in the style of analyticsTransitions? Is closing the undercount worth it versus keeping the accepted residual for all trackIfCurrentEvent callers?
- **[#1334](https://github.com/nathanjohnpayne/fiveacross/issues/1334)**: Option choice (carry the selection to the hook vs refuse unsupported scoping) is left open by the issue; the agent can pick, but owner may prefer the cheaper refuse-up-front. Is this worth doing at all given there is no kit instance here?
- **[#1346](https://github.com/nathanjohnpayne/fiveacross/issues/1346)**: Self-host Bebas Neue/Oswald as precached woff2 (font-display: swap), or drop them and declare the fallback stack the design? And can you check a real iOS/Android device for Arial Narrow availability first?
- **[#1348](https://github.com/nathanjohnpayne/fiveacross/issues/1348)**: Baselines are *-chromium-darwin.png so they must be recorded on a Mac (Arial Narrow present). Can a local Mac agent do it, or do you want to run `npm run test:e2e -- d15-mockup-parity --update-snapshots` yourself and review the PNGs?
- **[#1353](https://github.com/nathanjohnpayne/fiveacross/issues/1353)**: The Firestore TTL policy on authHandoffs.expiresAt is an owner console/gcloud step: will you enable it, or may an agent run the gcloud command? The cap N (not specified) can be chosen by the agent unless you have a number.
- **[#1355](https://github.com/nathanjohnpayne/fiveacross/issues/1355)**: Do you want report auto-hide to survive admin restores (per-reporter create-only docs with trigger/getAfter-checked increments) and exclude bannedUids from the report arm, or keep ADR 0004's accepted posture?
- **[#1356](https://github.com/nathanjohnpayne/fiveacross/issues/1356)**: Which approach: Admin SDK move/rotate of `firebaseStorageDownloadTokens` on hide (restored on un-hide), or signed URLs only for moderated media? If an agent should pick, say so and this can move to Ready. Note [#806](https://github.com/nathanjohnpayne/fiveacross/issues/806)'s Decision 6 asks whether one mechanism should cover both.

## 7. Suggested order of Ready work

Agents: [#1265](https://github.com/nathanjohnpayne/fiveacross/issues/1265) (high; fix in mergepath), then [#1387](https://github.com/nathanjohnpayne/fiveacross/issues/1387) and [#1388](https://github.com/nathanjohnpayne/fiveacross/issues/1388) (they unblock 13 path sub-issues), [#1380](https://github.com/nathanjohnpayne/fiveacross/issues/1380) (unblocks [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805)), [#1376](https://github.com/nathanjohnpayne/fiveacross/issues/1376), [#1377](https://github.com/nathanjohnpayne/fiveacross/issues/1377), [#1378](https://github.com/nathanjohnpayne/fiveacross/issues/1378), [#1256](https://github.com/nathanjohnpayne/fiveacross/issues/1256) (blocks [#1395](https://github.com/nathanjohnpayne/fiveacross/issues/1395)), [#1381](https://github.com/nathanjohnpayne/fiveacross/issues/1381), [#1334](https://github.com/nathanjohnpayne/fiveacross/issues/1334), [#1336](https://github.com/nathanjohnpayne/fiveacross/issues/1336), [#1337](https://github.com/nathanjohnpayne/fiveacross/issues/1337), [#1344](https://github.com/nathanjohnpayne/fiveacross/issues/1344), [#1345](https://github.com/nathanjohnpayne/fiveacross/issues/1345), [#1348](https://github.com/nathanjohnpayne/fiveacross/issues/1348), and [#1354](https://github.com/nathanjohnpayne/fiveacross/issues/1354) (low).

Human: [#44](https://github.com/nathanjohnpayne/fiveacross/issues/44) (high; it blocks [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973), which blocks [#888](https://github.com/nathanjohnpayne/fiveacross/issues/888) and both go-lives), then [#539](https://github.com/nathanjohnpayne/fiveacross/issues/539), [#922](https://github.com/nathanjohnpayne/fiveacross/issues/922), [#132](https://github.com/nathanjohnpayne/fiveacross/issues/132), [#600](https://github.com/nathanjohnpayne/fiveacross/issues/600), [#1353](https://github.com/nathanjohnpayne/fiveacross/issues/1353).


## 8. Routing (Model / Effort)

The board has no Model or Effort fields, so routing lives here.

| Issue | Size | Model | Effort |
|---|---|---|---|
| [#44](https://github.com/nathanjohnpayne/fiveacross/issues/44) | size:M | Opus 5.5 | high |
| [#132](https://github.com/nathanjohnpayne/fiveacross/issues/132) | size:M | Sonnet 5.5 | medium |
| [#539](https://github.com/nathanjohnpayne/fiveacross/issues/539) | size:S | Sonnet 5.5 | medium |
| [#550](https://github.com/nathanjohnpayne/fiveacross/issues/550) | size:S | Sonnet 5.5 | medium |
| [#600](https://github.com/nathanjohnpayne/fiveacross/issues/600) | size:S | Sonnet 5.5 | medium |
| [#630](https://github.com/nathanjohnpayne/fiveacross/issues/630) | size:S | Sonnet 5.5 | medium |
| [#632](https://github.com/nathanjohnpayne/fiveacross/issues/632) | size:M | Sonnet 5.5 | medium |
| [#785](https://github.com/nathanjohnpayne/fiveacross/issues/785) | size:M | Sonnet 5.5 | medium |
| [#794](https://github.com/nathanjohnpayne/fiveacross/issues/794) | size:M | Sonnet 5.5 | medium |
| [#803](https://github.com/nathanjohnpayne/fiveacross/issues/803) | size:M | Opus 5.5 | high |
| [#805](https://github.com/nathanjohnpayne/fiveacross/issues/805) | size:M | Opus 5.5 | high |
| [#808](https://github.com/nathanjohnpayne/fiveacross/issues/808) | size:M | Opus 5.5 | high |
| [#922](https://github.com/nathanjohnpayne/fiveacross/issues/922) | size:S | Sonnet 5.5 | medium |
| [#972](https://github.com/nathanjohnpayne/fiveacross/issues/972) | size:M | Opus 5.5 | high |
| [#973](https://github.com/nathanjohnpayne/fiveacross/issues/973) | size:M | Opus 5.5 | high |
| [#1094](https://github.com/nathanjohnpayne/fiveacross/issues/1094) | size:S | Opus 5.5 | high |
| [#1095](https://github.com/nathanjohnpayne/fiveacross/issues/1095) | size:S | Sonnet 5.5 | medium |
| [#1142](https://github.com/nathanjohnpayne/fiveacross/issues/1142) | size:M | Opus 5.5 | high |
| [#1144](https://github.com/nathanjohnpayne/fiveacross/issues/1144) | size:M | Opus 5.5 | high |
| [#1170](https://github.com/nathanjohnpayne/fiveacross/issues/1170) | size:S | Opus 5.5 | high |
| [#1222](https://github.com/nathanjohnpayne/fiveacross/issues/1222) | size:M | Opus 5.5 | high |
| [#1223](https://github.com/nathanjohnpayne/fiveacross/issues/1223) | size:S | Opus 5.5 | high |
| [#1256](https://github.com/nathanjohnpayne/fiveacross/issues/1256) | size:M | Opus 5.5 | high |
| [#1265](https://github.com/nathanjohnpayne/fiveacross/issues/1265) | size:S | Opus 5.5 | high |
| [#1274](https://github.com/nathanjohnpayne/fiveacross/issues/1274) | size:M | Opus 5.5 | high |
| [#1292](https://github.com/nathanjohnpayne/fiveacross/issues/1292) | size:S | Opus 5.5 | high |
| [#1308](https://github.com/nathanjohnpayne/fiveacross/issues/1308) | size:S | Opus 5.5 | high |
| [#1309](https://github.com/nathanjohnpayne/fiveacross/issues/1309) | size:S | Opus 5.5 | high |
| [#1310](https://github.com/nathanjohnpayne/fiveacross/issues/1310) | size:S | Opus 5.5 | high |
| [#1315](https://github.com/nathanjohnpayne/fiveacross/issues/1315) | size:M | Opus 5.5 | high |
| [#1316](https://github.com/nathanjohnpayne/fiveacross/issues/1316) | size:S | Opus 5.5 | high |
| [#1317](https://github.com/nathanjohnpayne/fiveacross/issues/1317) | size:M | Opus 5.5 | high |
| [#1318](https://github.com/nathanjohnpayne/fiveacross/issues/1318) | size:S | Opus 5.5 | high |
| [#1334](https://github.com/nathanjohnpayne/fiveacross/issues/1334) | size:M | Opus 5.5 | high |
| [#1336](https://github.com/nathanjohnpayne/fiveacross/issues/1336) | size:S | Sonnet 5.5 | medium |
| [#1337](https://github.com/nathanjohnpayne/fiveacross/issues/1337) | size:M | Opus 5.5 | high |
| [#1344](https://github.com/nathanjohnpayne/fiveacross/issues/1344) | size:S | Sonnet 5.5 | medium |
| [#1345](https://github.com/nathanjohnpayne/fiveacross/issues/1345) | size:S | Sonnet 5.5 | medium |
| [#1346](https://github.com/nathanjohnpayne/fiveacross/issues/1346) | size:M | Opus 5.5 | high |
| [#1348](https://github.com/nathanjohnpayne/fiveacross/issues/1348) | size:S | Sonnet 5.5 | medium |
| [#1353](https://github.com/nathanjohnpayne/fiveacross/issues/1353) | size:S | Opus 5.5 | high |
| [#1354](https://github.com/nathanjohnpayne/fiveacross/issues/1354) | size:S | Opus 5.5 | high |
| [#1355](https://github.com/nathanjohnpayne/fiveacross/issues/1355) | size:M | Opus 5.5 | high |
| [#1356](https://github.com/nathanjohnpayne/fiveacross/issues/1356) | size:M | Opus 5.5 | high |
| [#1376](https://github.com/nathanjohnpayne/fiveacross/issues/1376) | size:S | Sonnet 5.5 | medium |
| [#1377](https://github.com/nathanjohnpayne/fiveacross/issues/1377) | size:M | Opus 5.5 | high |
| [#1378](https://github.com/nathanjohnpayne/fiveacross/issues/1378) | size:S | Sonnet 5.5 | medium |
| [#1379](https://github.com/nathanjohnpayne/fiveacross/issues/1379) | size:M | Sonnet 5.5 | medium |
| [#1380](https://github.com/nathanjohnpayne/fiveacross/issues/1380) | size:M | Opus 5.5 | high |
| [#1381](https://github.com/nathanjohnpayne/fiveacross/issues/1381) | size:S | Opus 5.5 | high |
| [#1382](https://github.com/nathanjohnpayne/fiveacross/issues/1382) | size:M | Opus 5.5 | high |
| [#1383](https://github.com/nathanjohnpayne/fiveacross/issues/1383) | size:M | Opus 5.5 | high |
| [#1384](https://github.com/nathanjohnpayne/fiveacross/issues/1384) | size:M | Opus 5.5 | high |
| [#1385](https://github.com/nathanjohnpayne/fiveacross/issues/1385) | size:M | Opus 5.5 | high |
| [#1386](https://github.com/nathanjohnpayne/fiveacross/issues/1386) | size:S | Opus 5.5 | high |
| [#1387](https://github.com/nathanjohnpayne/fiveacross/issues/1387) | size:M | Opus 5.5 | high |
| [#1388](https://github.com/nathanjohnpayne/fiveacross/issues/1388) | size:M | Opus 5.5 | high |
| [#1389](https://github.com/nathanjohnpayne/fiveacross/issues/1389) | size:M | Opus 5.5 | high |
| [#1390](https://github.com/nathanjohnpayne/fiveacross/issues/1390) | size:M | Opus 5.5 | high |
| [#1391](https://github.com/nathanjohnpayne/fiveacross/issues/1391) | size:M | Opus 5.5 | high |
| [#1392](https://github.com/nathanjohnpayne/fiveacross/issues/1392) | size:M | Sonnet 5.5 | medium |
| [#1393](https://github.com/nathanjohnpayne/fiveacross/issues/1393) | size:M | Opus 5.5 | high |
| [#1394](https://github.com/nathanjohnpayne/fiveacross/issues/1394) | size:M | Opus 5.5 | high |
| [#1395](https://github.com/nathanjohnpayne/fiveacross/issues/1395) | size:M | Opus 5.5 | high |
| [#1396](https://github.com/nathanjohnpayne/fiveacross/issues/1396) | size:M | Opus 5.5 | high |
| [#1397](https://github.com/nathanjohnpayne/fiveacross/issues/1397) | size:M | Opus 5.5 | high |
| [#1398](https://github.com/nathanjohnpayne/fiveacross/issues/1398) | size:S | Sonnet 5.5 | medium |
| [#1399](https://github.com/nathanjohnpayne/fiveacross/issues/1399) | size:M | Sonnet 5.5 | medium |
| [#1400](https://github.com/nathanjohnpayne/fiveacross/issues/1400) | size:M | Opus 5.5 | high |

size:L parents carry no routing: [#131](https://github.com/nathanjohnpayne/fiveacross/issues/131), [#527](https://github.com/nathanjohnpayne/fiveacross/issues/527), [#530](https://github.com/nathanjohnpayne/fiveacross/issues/530), [#626](https://github.com/nathanjohnpayne/fiveacross/issues/626), [#766](https://github.com/nathanjohnpayne/fiveacross/issues/766), [#786](https://github.com/nathanjohnpayne/fiveacross/issues/786), [#792](https://github.com/nathanjohnpayne/fiveacross/issues/792), [#793](https://github.com/nathanjohnpayne/fiveacross/issues/793), [#801](https://github.com/nathanjohnpayne/fiveacross/issues/801), [#806](https://github.com/nathanjohnpayne/fiveacross/issues/806), [#809](https://github.com/nathanjohnpayne/fiveacross/issues/809), [#888](https://github.com/nathanjohnpayne/fiveacross/issues/888), [#1306](https://github.com/nathanjohnpayne/fiveacross/issues/1306), [#1311](https://github.com/nathanjohnpayne/fiveacross/issues/1311), [#1319](https://github.com/nathanjohnpayne/fiveacross/issues/1319), [#1375](https://github.com/nathanjohnpayne/fiveacross/issues/1375).

