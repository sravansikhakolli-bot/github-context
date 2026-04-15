# Claude Context: github folder

This folder is synced across 3 locations. Before starting any work, figure out where you currently are and behave accordingly.

## The 3 locations

| Location | Path | Purpose |
|---|---|---|
| Local Mac | `~/github/` | Primary development machine |
| GitHub | `github.com/sravansikhakolli-bot` | Remote sync hub |
| Analytics Server | `/home/ubuntu/sravan.sikhakolli/github/` | Hosts Streamlit dashboards |

## How to detect where you are

Run `hostname` and `whoami` to orient yourself:

- **Local Mac** — user is `handpickd`
- **Analytics Server** — user is `ubuntu`, hostname resolves to `10.10.1.32`

## How to behave based on location

### On the local Mac
- This is where code is written and tested
- Push changes to GitHub after committing: `git push`
- To deploy to the server, push to GitHub then pull on the server

### On the analytics server
- This machine runs the Streamlit dashboards
- Pull latest code from GitHub before running: `git pull`
- Each project has its own `venv/` — activate it before running: `source venv/bin/activate`
- Launch dashboards with: `streamlit run app.py --server.port <port> --server.headless true`
- Do not push code from here unless explicitly asked

### On GitHub (via gh CLI or web)
- Used for syncing and reviewing code only
- Not an execution environment

## General rules
- Always `git pull` before starting work on any machine to avoid conflicts
- Each project lives in its own subfolder with its own `venv/` and `requirements.txt`
- The user's email is `sravan.sikhakolli@handpickd.in`
