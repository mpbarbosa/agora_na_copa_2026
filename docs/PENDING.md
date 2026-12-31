# Pending issues — living checklist

A single place to track open items so nothing gets forgotten. Tick boxes as they
land. **Last updated: 2026-12-31**
(Amazon Associates and prod go-live items only; the rest dates from 2026-06-22).

**Version state at last update:** repo/`origin/main` = `0.4.2` · **production live = `0.4.2`** ✅ in sync.

---

## 🔴 Blocked on you (external accounts) — each is a ~1-line code change once provided

- [ ] **AdSense — create a Display ad unit.** Account is active (`ca-pub-9509229216258895`); publisher id + `ads.txt` are wired, but the ad slot is a placeholder so **no ads render**. In AdSense: *Anúncios → Por unidade de anúncio → Display* → send the 10-digit `data-ad-slot` → set `ADSENSE_AD_SLOT` in `src/config.ts`.
- [ ] **AdSense — verify/connect the site.** Try the **ads.txt** method first (already published with the real pub id). If Google demands the `<head>` snippet, decide consent handling (Google Consent Mode). See ADR 0003 context.
- [ ] **Amazon Associates — confirm the tax review for `agoracopa26-20`.** Bank account linked and tax questionnaire received on 2026-12-31 (status "Completo"; Amazon quotes 3-5 business days for the review). Check that the "Incompleto" warning is gone from the account page.
- [ ] **Amazon Associates — drive ≥3 qualifying sales by ~2027-06-29** (180 days from the 2026-12-31 signup of `agoracopa26-20`) or the account is closed. The signup page only mentions one order, but the closure email for the old account cites three.
- [ ] **Amazon Associates — ask support about the old `agoracopa-20` balance.** Amazon closed that account on 2026-12-20 (fewer than three qualifying sales in 180 days); the October 2026 payout was still being withheld.

## 🟠 Ops / deploy

- [x] **Redeploy production.** Prod caught up to `0.0.308` (2026-06-22). **Standing reminder:** every code release needs a prod go-live — run the build-free `npm run go-live` on the prod host via the `go-live-prod` skill (**never** `npm run deploy` there, which rebuilds on the box). Prod moved to `host-c` on 2026-11-30 and is reached over AWS SSM, not SSH.
- [x] **Verify `0.0.308` live + GA4.** `/api/health` → `0.0.308` ✅ and the live JS bundle carries `G-53CP8JNP5R` ✅. Remaining: eyeball **GA4 Reports → Realtime** after accepting cookies on the live site to confirm `page_view` + `select_affiliate` flow.
- [ ] **Triage `npm audit` on production deps.** The 2026-12-31 go-live install reported 10 vulnerabilities (2 critical, 5 high, 3 moderate); not yet assessed for real exposure.
- [ ] **Concurrent-session push race.** The code session (`main`) and data session (`data-work` worktree) both push to `main`, causing version-collision rebases. The data-work skills are being hardened for this; until settled, reconcile when shipping code, or pause the data session during a code release. See [[project_concurrent_code_data_worktree]].
- [ ] **Prune leftover agent worktree** under `.claude/worktrees/agent-…` (`git worktree prune`). The `../agora-data` worktree is intentional — keep it.

## 🟡 Engineering — designed but not built

- [ ] **Runtime-JSON content loading** (`docs/adr/0002`). Serve the frequently-edited content JSON at runtime so data updates skip the full rebuild (removes the deploy-OOM risk for the most common change). Phase 1 ≈ half a day.
- [ ] **EC2 roadmap Phases 3–4** (`devops/copa_2026/EC2_CAPACITY_DEPLOY_SAFETY_ROADMAP.md`): systemd memory guardrails, instance upgrade-if-needed. (Phase 1 swap ✅ + Phase 2 build-free go-live ✅ done.)
- [ ] **CloudWatch monitoring** (`devops/copa_2026/CLOUDWATCH_MONITORING_ROADMAP.md`): SNS alerts + uptime canaries + dashboard. Planned, not implemented.

## 🟢 Product / analytics follow-ups

- [ ] **Tune feature-tour steps from GA4 data.** Once GA collects ~a few days, target the *actually* under-used features (low `page_view` tabs); edit `src/featureTour.ts`. Then measure if the tour lifts usage.
- [ ] **Optional: in-view coachmarks** for hidden interactions (tap-a-player opens a profile, the Escalação/Pré-jogo sub-tabs).
- [ ] **Optional: "Como usar" static page** as a supplement to the tour.
- [ ] **Step 5 — portfolio case study.** The career artifact: problem → measured → shipped → moved-the-numbers, using GA4 before/after data. Not started.

## 🔵 Content / data gaps

- [ ] **Player `pictureUrl` coverage** — 46 of 374 players missing (per [[project_picture_url_coverage]]).
- [ ] **Refresh stale coach notes after the oitavas are played** — `src/data/coachNotes.json` now has a "Leitura do treinador" note for all 48 coaches (rendered in `CoachCard`), but several reference the live bracket state (e.g. "encara o Brasil nas oitavas", "aguarda o vencedor de França x Suécia") and the alive teams' records freeze at their last finished match. Once the oitavas are played, re-ground the affected coaches' notes from the real results — same staleness pattern as `update-stale-team-analyses`; a "refresh-stale-coach-notes" pass could automate it.
- [ ] **`analyze-match` sentence length** — generate shorter sentences for readability (from the Prévia readability assessment).
- [x] **Star notes for Pépé (CIV `402261`) & Sané (GER `404353`)** — ✅ done 2026-06-25. Both round-3 games finished; notes shipped grounded in final incidents/standings. Pépé scored a decisive brace (CIV 2-0, 2nd place); Sané scored GER's opener in a 2-1 loss (GER still topped the group). Detail in `docs/roadmap.md` (Follow-up 2026-06-25). **Rule reaffirmed:** never write match/group/player editorial during a LIVE match — wait for FINISHED.

## ⚪ Benign — no action needed (recorded so they don't get re-investigated)

- AdSense `fb:app_id` "missing property" warning — cosmetic; only needed for FB share analytics.
- `/` returning HTTP `206` to the FB scraper — expected (range request); the card scrapes fine.

---

## ✅ Done (recent, for context)

- Step 0 traffic baseline · Step 1 SEO + OG/social card · Step 2 Amazon affiliate strip (originally `agoracopa-20`, now `agoracopa26-20`) · Step 3 AdSense scaffold + LGPD consent + privacy policy · Step 4 GA4 + click tracking (**activated, id `G-53CP8JNP5R`**).
- Readability fixes #1/#2/#3 (measure cap + Inter body + badge-overlap clearance).
- Prod swap file (EC2 Phase 1).
- Feature-discovery guided tour (Driver.js) shipped.
- Share button (Web Share API + copy-link fallback, GA4 `share` event).
- Git worktree for concurrent code/data sessions.
- Build-free prod go-live (`shell_scripts/10_go_live.sh` / `npm run go-live`) — EC2 Phase 2.
