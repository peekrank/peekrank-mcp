---
name: ai-visibility-check
description: Check whether ChatGPT, Gemini, Google AI Mode and Perplexity name or recommend a brand, using PeekRank's Prompt Tracking, and find the sites those answers cite. Use when the user asks whether AI assistants recommend them, about GEO or AEO, or about their share of voice in AI answers.
---

# AI visibility check with PeekRank

1. Call `get_ai_visibility` for the project: for each tracked prompt and engine, whether the brand is named and in what
   place, plus its share of voice against the other brands named.
2. If the project tracks no prompts yet, suggest three to five questions a buyer would ask an assistant (for example
   "best rank tracker for agencies"). Then either run them once with `check_ai_prompts` or ask them every week with
   `set_up_prompt_tracking`. Both are billed from the workspace's PeekRank balance: give the user the cost from the
   tool's description and ask before running them.
3. `get_ai_answer` shows one engine's full answer when the user wants to read the wording.
4. `get_ai_sources` lists the sites the engines cite, including third-party pages cited where the brand isn't named:
   those are the places worth being on. `ai_topic_sources` looks up a topic without tracked prompts (billed).
5. `get_ai_overviews` shows whether Google's AI Overviews cite the site on its tracked keywords.
6. Answer with where the brand shows up and where it doesn't, which brands are named instead, and three actions (pages
   to get onto, content to add).
