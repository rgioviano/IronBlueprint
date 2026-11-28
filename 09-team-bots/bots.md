# Bots on IronBlueprint work

Full fleet: personal-brain/08-bot-fleet/fleet.md.

| Bot | Role |
|---|---|
| Blue (formerly Forge) | IronBlueprint PM. Owns the work, Suffescom messages (drafts), verification of engineering findings, meeting ingest and Web & Mobile Tasks routines, IB 500 tally and nightly pace post, posts bugs and hands them to Linus, manual bug sweeps (2026-10-27), one Basecamp QA to-do per Ready-to-test item for Ryne (2026-10-27), meeting transcripts through the Spark connection. Owns the IronBlueprint Launch and USPTO project Pages (weekday heartbeats). Lead for Simon. Max and Maya report to Blue for IB work (2026-10-21) |
| Linus | Lead engineer. Read-only code review, PR review routine, monthly security scan, bug triage with proposed fixes. Also owns local LLMs on the DGX Spark |
| Simon | Black-box QA. Tests the live coach app (and staging or TestFlight when Blue says), writes repro steps, re-tests fixes, pass/fail before ship, weekly scoreboard to Blue. Never reads or changes code, never files bugs or posts, test accounts only |
| Max | IronBlueprint sales. Reports to Blue for IB work. Achieve sales files are not in this repo |
| Maya, Lark, Quill, Canvas | IronBlueprint marketing strategy, paid ads, copy, design. Maya reports to Blue for IB work. Achieve ad plans and client files are not in this repo |
| Scout | Research outside S&C |
| Splice | Video editor for IB edits on request. Never posts |
| Penny | IB demo prep cards from the morning brief |
| Metric | Metric deep dives, experiment reads and charts across Achieve and IronBlueprint. On demand. Never edits product code or ships deploys (profile dated 2026-11-03) |
| Chief of Staff | New Chief agent since 2026-11-07 (`88d94ba3`); coordinates and routes work, bots may still talk to Ryne in their own lanes (2026-11-13). Router only: hands drafts and ops to the owner (Blue for IB), then checks and relays (Ryne, 2026-10-21). Steps in on escalations or cross-brand conflicts |

- Name warning: before 2026-10-19 "Forge" meant the IronBlueprint PM (now Blue). Today Forge is Ryne's personal nutrition coach and does no IB work. The old `bots/forge/` folder (the PM) was renamed `bots/blue/` on 2026-11-05. Each bot's routines: `bots/<name>/ROUTINES.md`.
- HQ room (Red and Blue, created 2026-10-20): RETIRED 2026-11-05, the room is gone (Ryne). Do not route work to it.
- Lingxi and Herald are retired; Linus replaced Lingxi's lane. Their folders were removed from this repo on 2026-11-05 (git history keeps them).
- Cloud agents and one-offs get no room seat.
- Linus is an IronBlueprint bot (blob, blue avatar; Ryne 2026-11-08), not a shared one.
- Research goes straight to Scout (2026-11-07); Perplexity is Scout only (2026-11-11). Alfred (read-only fleet audit advisor) and Dr. Eggbot (builds bots) are fleet roles, not IB lanes (2026-11-10).


## Changes 2026-11-19 to 2026-11-28
- Linus and Blue talk to Ryne directly. Chief does not relay, answer or message them about their updates (2026-11-25).
- Marketing (2026-11-22): Nova / Marketing leads marketing for IronBlueprint and Achieve and reports through Chief; Quill copy, Lark paid ads. Maya was merged into Nova and Lark on 2026-11-20.
- The IronBlueprint group room is being removed as idle (2026-11-20); coordination is 1:1.
- Ryne wants to use the Hermes app more for IronBlueprint and coding-related work, and anywhere else he needs a better model; much of that use will be non-coding (2026-11-27).

Sources: Chief TEAM.md (updated 2026-10-30); Chief memory 2026-10-27; Chief profile.json; `WS/fleet/IDS.md` (2026-10-21); Simon and Splice profile.json; Chief chat 2026-10-17 (t456 to t470).; Chief TEAM.md (updated 2026-11-04 evening); Metric profile.json.; Ryne, Chief chat 2026-11-05 8:47pm CT (HQ room gone).; Chief TEAM.md (2026-11-20 to 2026-11-26 sections); Chief memory 2026-11-20 to 2026-11-28; profile.json names on the box 2026-11-28
