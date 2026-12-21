# georesearch-ai

# GeoResearch AI
Multi-agent research-design assistant for geography/GIS. Free-tier friendly.

## What it does
Router -> geocoding (OpenStreetMap) + imagery check (Earth Search STAC) in parallel with a literature agent (SerpApi, OpenAlex, arXiv) -> data agent -> method agent (routed by domain) -> blueprint -> independent critic with up to 2 revision loops.
If a geographic lookup fails, the report says UNVERIFIED rather than guessing.

## Notes
- Free tiers are slow: a run can take 5-17 minutes.
- Gemini model names change; set-model.py rewrites them all at once.
- No API keys are stored in the workflow file.
