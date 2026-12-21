# georesearch-ai

# GeoResearch AI
Multi-agent research-design assistant for geography/GIS. Free-tier friendly.

## Import
1. In n8n: + > Workflow, then ... > Import from file > georesearch-v2d-public.json
2. Add your own credentials: Google Gemini (AI Studio free key), Groq (free key), SerpApi.
3. Install the community node `n8n-nodes-serpapi` if n8n asks for it.
4. Open chat and ask a geography research question.

## What it does
Router -> geocoding (OpenStreetMap) + imagery check (Earth Search STAC) in parallel with a literature agent (SerpApi, OpenAlex, arXiv) -> data agent -> method agent (routed by domain) -> blueprint -> independent critic with up to 2 revision loops.
If a geographic lookup fails, the report says UNVERIFIED rather than guessing.

## Notes
- Free tiers are slow: a run can take 5-17 minutes.
- Gemini model names change; set-model.py rewrites them all at once.
- No API keys are stored in the workflow file.
