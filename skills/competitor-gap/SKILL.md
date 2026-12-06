---
name: competitor-gap
description: Compare a site with its competitors using PeekRank, finding keywords they rank for that the site doesn't and backlinks they have that it lacks. Use when the user asks what competitors rank for, about keyword gaps, or for link-building prospects.
---

# Competitor gap with PeekRank

1. Confirm the site and one to three competitor domains. If the user isn't sure who competes, `domain_overview` (billed)
   shows a domain's size and its top keywords.
2. Check `list_runs` for a recent gap first. Otherwise run `competitor_gap` (keywords competitors rank for and the site
   doesn't) and `backlink_gap` (domains that link to competitors but not to the site). Both are billed from the
   workspace's PeekRank balance: give the user the maximum cost from the tool's description and ask first.
3. Read the full results with `get_run` (free, page by page).
4. Prioritise keywords with an intent the site can serve and a difficulty within reach, and link prospects that link to
   several competitors.
5. Answer with two short tables (keyword gaps, link prospects) and offer to track the best keywords with `add_keywords`,
   after the user confirms the list.
