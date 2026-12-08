# 16. Natural-Language Route Optimizer

**Sector:** Logistics · **Month 4** (Mar 8 - Apr 4) · **Level 4 of 6** · ~14 hrs per project

Dispatchers describe constraints in plain English; the system turns them into a vehicle-routing problem, solves it, and maps the routes.

### MVP (definition of done)
- [ ] Vehicle routing with time windows and capacity using Google OR-Tools
- [ ] LLM converts dispatcher instructions into a validated solver config
- [ ] Map of the resulting routes and a summary of trade-offs
- [ ] Tests that wrong or impossible constraints are caught before solving
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Re-optimize mid-day when a vehicle breaks down

**Stack:** Python, OR-Tools, Claude or OpenAI API, Folium or Leaflet
**Data:** Synthetic stops and vehicles around Toronto or another city
**Skills it proves:** Optimization, LLM-to-config translation, validation

**Rule:** synthetic or public data only. No employer or customer data, ever.
