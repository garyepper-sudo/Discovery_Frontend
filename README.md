# Discovery Sprint 3 — Stewardship Engine

Deploy-ready Next.js build that hardens Discovery's core engine layer.

## What Sprint 3 adds

- Evidence Object model
- Deterministic evidence extraction
- Human approval engine
- Organism Store as the core abstraction
- Relationship discovery / Strategy Graph generation
- Confidence recalculation from evidence support, contradiction, freshness, and source quality
- Executive Brief compiler
- Replayable stewardship pipeline
- `/api/stewardship` endpoint that turns uploaded/pasted material into a full organism update
- Frontend Stewardship Lab for testing the engine end-to-end

## Architecture

```text
Upload / Paste
  ↓
Evidence Extraction
  ↓
Human Approval Gate
  ↓
Approved Evidence Objects
  ↓
Organism Store
  ↓
Relationship Discovery
  ↓
Confidence Engine
  ↓
Executive Brief Compiler
```

## Apply

Replace your existing `frontend` folder with this package's `frontend` folder.

Then from your repo root:

```bash
git add .
git commit -m "Add Sprint 3 stewardship engine"
git push
```

Vercel should redeploy automatically.

## Test prompt

Paste this into the Stewardship Lab:

```text
Enterprise renewal rate fell from 91% to 78%.
Customers taking longer than 60 days to implement renewed at 62%.
Customers implemented within 30 days renewed at 93%.
Sales notes mention pricing objections, but customer interviews mention onboarding delays.
Support tickets increased 38% for enterprise integrations.
```

Expected behavior: Discovery should not jump straight to a conclusion. It should extract evidence objects, propose approval, build relationships, recalculate confidence, and compile an executive brief from the organism.
