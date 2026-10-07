# Overload

By [Jacobo Pacheco](https://github.com/JacoboPacheco).

Drop a data center on a state's grid and watch which lines overload and who loses power.

![Overload after a 1,500 MW campus at Fort Myers: 783,883 people still without power and 1,266,110 in the path of a failure, the grid split after 9 steps](frontend/public/screenshot.png)

A 1,500 MW campus at Fort Myers on the Florida model leaves an estimated 783,883 people without power. The grid is a synthetic model. Rerun the case on the live site, or from a terminal:

```
curl -s -X POST https://shellhacks-backend-amlj.onrender.com/api/grid/cascade -H "Content-Type: application/json" -d '{"region":"FL","lat":26.6406,"lon":-81.8723,"mw":1500}'
```

The reply carries `people` (783,883), `people_hit` (1,266,110) and the nine cascade steps.

- A proposed campus can be tested before the vote: one click recalculates every line, and the cascade shows who is hit.
- Every state has a model to test it on: 48 of them, built from a public research dataset.
- The fix is priced and checked by the engine, not narrated: Florida carries 2 one-gigawatt campuses today and 7 with upgrades priced at $9.2 million to $36.6 million.

**Try it:** https://overload-jp.vercel.app/#/?at=26.6406,-81.8723&mw=1500 (press "Run the cascade")

**Code:** https://github.com/JacoboPacheco/Overload

## Limits

The grid is synthetic and the figures are estimates: people hit, costs and outage times come from a model, not from any utility, and say nothing about a real proposed project. It is a DC power flow, so voltage, reactive power and the timing of protection relays are not modeled. Only Florida's capacity study is precomputed; other states compute live and can be slow. The free-tier backend may take a minute to wake after idle.

## How it is built

- **The engine.** `backend/powerflow.py` solves a DC power flow as one sparse linear system, factored once and reused for every what-if. `backend/grid.py` serves the what-if and cascade routes: the cascade trips the most overloaded line, re-solves the whole grid and repeats until it settles or a piece splits off.
- **Fixes and capacity.** `backend/costs.py` prices upgrades by voltage class and length. `backend/danger.py` and `backend/capacity.py` search a state for where one-gigawatt campuses fit, which is the Strengthen page.
- **AI.** Gemini proposes or writes; the engine checks every number, and a labeled fallback runs when Gemini is unavailable (`backend/llm.py`, `backend/solutions.py`). Gemini never sets a headline figure.
- **Build together.** `backend/gridlock.py` reads two utilities' public construction filings into rows that keep their source page, validates them and flags overlaps in place or time. `backend/demo/gridlock/faults.py` tests the validation by injecting bad records: 1,421 of 1,452 injected records were caught.
- **The map.** React and Vite under `frontend/src/features/`, with the end-to-end check of the demo path in `frontend/e2e/demo_path.py`.

Idea, design, product decisions and direction: Jacobo Pacheco, working solo. Implemented with Claude Code. It began as a ShellHacks 2026 project, and the Build together page is built on Sperry Tech's public GridLock challenge brief.

## Run it locally

From PowerShell, in the repo root:

```
cd backend
python -m venv venv
venv\Scripts\pip install -r requirements.txt
copy .env.example .env
cd ..\frontend
npm install
cd ..
```

Open `backend\.env` and set `JWT_SECRET` (generate one with `python -c "import secrets; print(secrets.token_hex(32))"`). Add `GEMINI_API_KEY` for the AI features (free key at aistudio.google.com/apikey); without it the labeled plain versions run.

```
.\dev.ps1    # starts the backend and the frontend; the app opens at http://localhost:5173
```

If Windows says "running scripts is disabled", run `powershell -ExecutionPolicy Bypass -File .\dev.ps1` instead.

## Check that it works

```
.\check.ps1    # or: bash scripts/check.sh
```

Lints and builds the frontend, starts a throwaway backend, runs the smoke test, then opens the built app in headless Chromium and checks that it renders, logs no errors and fits a phone screen (needs `python -m pip install playwright` and `python -m playwright install chromium`; skipped otherwise). It prints `ALL CHECKS PASSED` or names what failed. CI runs the same script on every push.

## Deploying

The backend is a Render web service described by `render.yaml` (New, Blueprint, pick the repo; it runs on the free plan and uses a local SQLite file, so no database is needed). Set `ALLOWED_ORIGINS` to the frontend's URL and, optionally, `GEMINI_API_KEY` and `ELEVENLABS_API_KEY`. The frontend deploys to Vercel with the project root set to `frontend` and `VITE_API_URL` set to the backend's URL (no trailing slash). Both redeploy on every push.
