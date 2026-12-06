# Storefront Lab

A hackathon prototype where a Gemini "store manager" proposes layout changes to an online storefront, and browser-driven AI shopper agents browse the result and report back. The loop runs up to 5 iterations.

Storefront Lab is the public name of this fork of [leungt30/HALT](https://github.com/leungt30/HALT), our team project from UofTHacks 13. Devpost page: https://devpost.com/software/halt-y8jwon. Demo: https://www.halt-hack.tech/

## How it works

1. The store manager (`store-manager-ai/agent.py`, Gemini `gemini-3-flash-preview`) reads logged click, add-to-cart and checkout events from the backend, plus shopper feedback from earlier rounds.
2. It proposes a new layout and saves it through the backend API.
3. Shopper agents (`customer-ai-agent/`, `browser-use` with Gemini) browse the storefront using personas from `personas.json`.
4. Each agent reports a 1-10 satisfaction score, what frustrated it and what it liked. A small server on port 8001 shows these grouped by iteration.
5. The loop repeats, up to 5 times (hard-coded in `agent.py`), and stops early if the average score is above 8.0.

## Parts

| Folder | Stack |
|---|---|
| `frontend` | React, Vite, TypeScript storefront that logs events |
| `backend` | Express, TypeScript, MongoDB |
| `store-manager-ai` | Python, Gemini; also a plain `http.server` feedback page on port 8001 |
| `customer-ai-agent` | Python, FastAPI, browser-use, Gemini |

## Running it

Needs Node.js, Python 3.13+ (per `pyproject.toml`), a MongoDB instance, a Google Gemini API key and Playwright browsers.

Tested: the frontend installs and builds (`npm install`, `npx tsc -b`, `npx vite build` in `frontend`), and the backend installs and type-checks (`npx tsc --noEmit` in `backend`).

Not tested: the Python services and the full loop were not run. These steps come from the code and are unverified.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install

(cd frontend && npm install)
(cd backend && npm install)
```

Environment variables, as read by the code:

- `backend/.env`: `MONGODB_URI`, optional `PORT` (default 3000)
- `store-manager-ai/.env`: `GOOGLE_API_KEY` (or `API_KEY`)
- `customer-ai-agent/.env`: `GOOGLE_API_KEY`

Start each in its own terminal:

```bash
cd backend && npm run dev
cd frontend && npm run dev
cd customer-ai-agent && uvicorn server:app --port 8000
cd store-manager-ai && python agent.py
```

`run_optimization_loop.sh` starts the feedback page, customer agent service and store manager against the hosted Vercel deployments. It uses `osascript` and `../.venv/bin/python`, so it only works on macOS or Linux-like setups with that venv.

## Limits

- The scores are LLM self-reports. There is no real user data, so this says nothing about real shopper behaviour or conversion.
- Only three event types are logged: click, add to cart and checkout.
- `requirements.txt` pins `google-genai==1.2.0` while `pyproject.toml` asks for `>=1.59.0`. I have not resolved this.

## Team

Built by four of us at UofTHacks 13.

- [Timothy Leung](https://devpost.com/leungt30)
- [Loic Wedji](https://devpost.com/loicwedji)
- [Hilary He](https://devpost.com/hilaryhe1012)
- [Alaqmar Gandhi](https://devpost.com/alaqmargandhi)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues as described in [SECURITY.md](SECURITY.md).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
