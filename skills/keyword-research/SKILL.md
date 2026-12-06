---
name: keyword-research
description: Find keywords worth targeting for a site with PeekRank (search volume, difficulty and intent in a chosen country) and optionally start tracking the best ones. Use when the user asks for keyword ideas, what to write about, or how hard a keyword is to rank for.
---

# Keyword research with PeekRank

1. Make sure you know the site (or the PeekRank project), the market (country and language) and one to three seed
   topics. Ask for whatever is missing.
2. Look for earlier research first: `list_runs` lists saved runs and `get_run` reads one again, for free.
3. For fresh ideas, `keyword_research` is billed from the workspace's PeekRank balance. Before calling it, check
   `get_budget`, tell the user the maximum cost from the tool's description and pass it as `max_cost_usd`. For a handful
   of specific keywords, `keyword_lookup` is the cheaper choice.
4. Filter the ideas: difficulty the site can realistically reach (compare with `get_domain_metrics`), an intent the site
   can serve, and real search volume. Group them by topic.
5. Answer with a short table (keyword, volume, difficulty, intent, why it fits) and a recommended shortlist.
6. Offer to track the shortlist. `add_keywords` sets up weekly rank checks, each billed, so confirm the list and the
   number of keywords with the user before adding them.
