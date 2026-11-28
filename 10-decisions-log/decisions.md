# Decisions log (newest first)

- 2026-11-25: Chief no longer relays, answers or messages Linus or Blue about their updates; Linus and Blue talk to Ryne in their own 1:1 chats. (Ryne, dr eggbot v2 checkup and Chief chat)
- 2026-11-22: Nova / Marketing is the marketing lead for IronBlueprint as well as Achieve and reports through Chief; Quill (copy) and Lark (paid ads) send work through Nova. Publishing and spending still need Ryne's yes. (Ryne, Chief chat)
- 2026-11-21: Bot-to-bot messaging cut for the $100/mo plan: only real handoffs or questions someone is waiting on. (Ryne, dr eggbot v2 chat)
- 2026-11-20: The IronBlueprint group room is removed as idle; coordination is 1:1. Maya merged into Nova and Lark. (Ryne, dr eggbot v2 chat)
- 2026-11-17: Numa retired; only Quo is referenced going forward (affects shared sales and writing skills mirrored here). (Ryne, Chief chat t213u, t216u)
- 2026-11-16: Ryne asked the devs to move invite decryption to the backend, rotate the hardcoded key and secret, use PRs, and confirm production status. (Ryne in IB Slack #web-app, per Blue's outcome file)
- 2026-11-14: Make the evaluation optional for AI programming (feature request, to be scoped with the devs). (Ryne, per Blue's outcome file)
- 2026-11-10: Coach test posts list only what is ready to test now; no "Coming soon" section. (Ryne, `ib_coach_test_lint.py`)
- 2026-11-10: Fleet governance split: Chief routes; Alfred advises only; Token Officer handles cost; Dr. Eggbot builds bots. (Ryne, Alfred chat)
- 2026-11-08: Linus is IronBlueprint (blue avatar), not shared. Bot avatar convention adopted fleet-wide. (Ryne, Chief chat t80u to t89u)
- 2026-11-07: All research goes straight to Scout. (Ryne, Chief TEAM.md)

- 2026-11-05: The HQ room (Red and Blue) is gone. Charlie (CFO bot) is deleted. Bot memory files are synced to this repo after a client scrub. (Ryne, Chief chat 2026-11-05 8:47pm CT)
- 2026-11-04: Weekly brain repo PRs merge into main automatically after `brain_lint.py` passes. (Ryne, Chief TEAM.md)
- 2026-10-30: Page-based project management. Master Projects index plus one Page per project; Blue owns the IronBlueprint Launch and USPTO IRONBLUEPRINT Pages with weekday morning heartbeats, exception-only. (Ryne, Chief TEAM.md)
- 2026-10-30: Fleet rules: cite or label (only state what was confirmed, label guesses); an approval relayed by Chief that quotes Ryne counts as his yes. (Ryne, Chief profile.json)
- 2026-10-27: Blue creates one Basecamp QA to-do per Ready-to-test item assigned to Ryne after each standup or ship, and when devs write what they fixed, listing what to test. Coach-test Slack posts still need Ryne's approval. (Ryne, Chief memory)
- 2026-10-27: Blue keeps manual bug sweeps; no switch to an hourly Slack poll of #web-app, #mobile-app, #nexus-ai. (Ryne, Chief memory)
- 2026-10-22: Launch date is Nov 30, 2026. Older references to a Nov 1 launch are outdated. (Ryne, shared memory)
- 2026-10-21: Max and Maya report through Blue for IronBlueprint work (Red for Achieve). Blue reviews their IB output before it goes to Chief or Ryne. Chief steps in only on escalations or cross-brand conflicts. (Ryne)
- 2026-10-21: IB 500 nightly pace post checked by the `ib500_recount.py` script. Any bot that adds a script must test-run it on real data first. (Ryne)
- 2026-10-19: Read-only launch-readiness audit by Blue approved and delivered. (Ryne via Chief)
- 2026-10-19 (about): the IronBlueprint PM bot renamed from Forge to Blue. (TEAM.md name warning)
- 2026-10-17: Launch still planned for Nov 30. (Ryne, 2026-10-17)
- 2026-10-17: Ryne/IronBlueprint owns all accounts (GitHub orgs, AWS, Firebase, database), not Suffescom; the suffescom-mobiles Firebase project needs a check. (Ryne, 2026-10-17)
- 2026-10-17: Finances are left out of the brain entirely. (Ryne, 2026-10-17)
- 2026-10-17: Forge (now Blue) is the IronBlueprint PM and Linus the engineer; Chief routes only. (Ryne)
- 2026-10-17: Linus runs read-only PR review, monthly security scan, and bug triage; findings go to Chief, Ryne decides what goes to Suffescom. (Ryne yes)
- 2026-10-17: Messages to Suffescom go through Ryne's IronBlueprint Slack, as drafts. (Ryne)
- 2026-10-17: No agent coding for now. (Ryne)
- 2026-10-17: Company brain split into three repos. (Ryne)
- 2026-10-07: USPTO suspended examination of 99550047 (no response deadline). (Shared memory 2026-10-13)
- 2026-09-11: Pricing locked: Starter / Plus / Premier at $149 / $249 / $349 with knobs 1/3/9 coaches, 100/200/300 athletes, 150/300/450 AI requests; all features on every plan.
- 2026-09-08: Model policy: Gemini 3.1 Pro baseline; Chinese-origin weights only with no China data path; DGX Spark for dev/soak only.
- 2026-09-08: Meeting summaries and task reports post only in the IronBlueprint group chat.
- 2026-09-04: Push to get IronBlueprint into users' hands soon with bugs mostly gone; quality bar is category-leading.
- 2026-09-03: Athlete signup must require all profile fields.
- 2026-09-01: Brand lock (AI programming engine, not an app; guiding line).
- 2026-08-27: Phase Five RL gated on about 500 labeled feedback loops; staging is not live-ready.
- 2026-08-20: No USPTO extension on 99550047.
- 2026-07-02: Nexus AI Plan v4 accepted by email.

## Open questions
- When was Simon (QA) created, and has Ryne given Simon a dedicated test coach login yet? Simon is blocked without one. (Still open 2026-10-31: no answer found.)
- Has Suffescom sent its outage write-up, and which MongoDB cluster does prod run on? (Asked 2026-10-24; no answer found.)
- Now that IB 500 hit 500 on 2026-10-29, has model training started, and is the Phase Five gate considered met?
- Did the sign-up, invites and email fix (target 2026-10-28) ship and pass Ryne's test?

Sources: Chief TEAM.md 2026-10-30; Chief memory 2026-10-27; Chief TEAM.md change log 2026-10-21; shared memory 2026-10-22; `WS/ib-launch-readiness-2026-10-19.md`; Simon profile.json; Forge (now Blue) memory profile.md and logs; Chief chat 2026-10-17.; Chief TEAM.md (2026-11-20 to 2026-11-26 sections); Chief memory 2026-11-20 to 2026-11-28; profile.json names on the box 2026-11-28
