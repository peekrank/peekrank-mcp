---
name: seo-weekly-review
description: Review how a site's Google rankings moved with PeekRank, why they moved and what to do next. Use when the user asks how their SEO or keywords are doing, what changed this week, or why a page dropped. Needs the PeekRank server connected.
---

# Weekly SEO review with PeekRank

This review uses only free PeekRank tools: they read data PeekRank already stored and cost nothing.

1. Call `get_seo_snapshot` to see every project at a glance. If the workspace is empty or the user has just connected,
   call `get_started` instead, tell the user which setup steps are missing and what each one costs, and let the user
   choose what to do.
2. Pick the project the user means (`find` turns a name or a domain into its id) and call `whats_changed` for the last
   7 days, or the period the user names.
3. For the two or three biggest gains and losses, call `diagnose_keyword`. It tells when the move happened, whether a
   Google AI Overview appeared, and whether another page of the site took over.
4. If it helps, add `get_ai_overviews` (AI Overviews on the tracked keywords) and `get_domain_metrics` (traffic trend).
5. Answer in this order: one line on the overall trend; a short table of the biggest moves (keyword, position before →
   now, change); the likely reason for each; two or three concrete next steps.

Reading the numbers: position 1 is the top of Google, `null` means outside the top 100, and a positive change means the
keyword moved up.

Fresh checks (`check_rankings`, `scan_keyword`) are billed from the workspace's PeekRank balance. Run them only when the
user asks for fresher data, after telling them the maximum cost that the tool's description gives.

To send the review to a client, `share_link` creates a public link to the project's report. Ask the user before
creating one.
