# Auto PR Review Agent — LangGraph Demo

This repository is a small LangGraph experiment that turns a code diff into a structured review-style response using Gemini.

## How it currently works

1. The CLI accepts a repository name and pull-request number.
2. The workflow creates a sample diff inside `src/agent.py`.
3. Gemini analyses that fixed example diff.
4. The final review text is printed to the terminal.

## Important limitation

The current `fetch_diff()` function does not call the GitHub API; it returns a hard-coded sample diff. The workflow also does not post a comment to GitHub. The repository and pull-request arguments are currently used for logging, not for retrieving the actual pull request.

The earlier README described real diff retrieval and automatic PR comments. Those features are not implemented in the current code.

## Setup

Install the dependencies in `requirements.txt` and set `GOOGLE_API_KEY` in a local `.env` file. Keep tokens and API keys out of Git.

Run the demo:

```bash
python cli.py --repo owner/repo --pr 123
```

The command analyses the sample diff, not PR #123. A real integration would need authenticated diff retrieval, file-context handling, permission checks and explicit approval before posting comments.
