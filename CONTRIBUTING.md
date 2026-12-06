# Contributing

This is a small hackathon project. Issues and pull requests are welcome, and replies may be slow.

## Set up

Needs Node.js, Python 3.13+, MongoDB and a Gemini API key. The README has the full steps and environment variables.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
(cd frontend && npm install)
(cd backend && npm install)
```

## Run checks

There is no test suite. Before opening a PR, make sure these pass:

```bash
cd frontend && npm run build
cd backend && npx tsc --noEmit
```

## Branches and pull requests

- Branch off `main` and keep each PR to one change.
- Open a PR against `main` and fill in the template.
- Every PR needs one approving review and resolved comments before it is merged. PRs are squash-merged.

## Commit messages

Short, imperative subject lines. Prefixes such as `feat:`, `fix:` and `chore:` are common in the history but not required.
