# ELI5 for Codex and Claude Code

Use your own ELI5 runs to understand a PR you can read or changes you haven’t pushed. The host uses its existing repository access. The target repository doesn’t need the GitHub App. The plugin never posts to GitHub.

## Install

Codex:

```sh
codex plugin marketplace add Appstyx/eli5-plugin
codex plugin add eli5@eli5bot
```

Claude Code:

```sh
claude plugin marketplace add Appstyx/eli5-plugin
claude plugin install eli5@eli5bot
```

Inside Claude Code, the same steps are `/plugin marketplace add Appstyx/eli5-plugin` and `/plugin install eli5@eli5bot`.

Restart the assistant and authenticate the ELI5 MCP server through the host’s browser sign-in (`/mcp` in Claude Code, `codex mcp login eli5` in Codex). If you have no ELI5 installation on your personal GitHub account, follow the installation link. Choose **On demand** to avoid automatic reviews on your selected personal repositories. Automatic reviews and plugin explanations use the same balance.

## Use

Invoke the ELI5 skill in Codex or `/eli5:eli5` in Claude Code. For example: “Use ELI5 to explain this PR”, “Use ELI5 on my staged changes” or “Make the last ELI5 result interactive”. The host needs read access through Git, the GitHub CLI or its repository tools. A client with no local file access cannot review uncommitted changes.

Each completed explanation uses one run from the connected account. A review can include one batch of up to three follow-up checks on the same run.

## Data flow

Your coding assistant reads the diff, relevant context and PR details under its own data policy. It sends its observations, requests, open questions and opaque references to ELI5 and its model provider, and, when ELI5 asks, excerpts of up to 1,000 characters of the code behind an observation. It also sends what the review is about: the PR's title, address and commits, or a title, repository and branch for local changes, with the file and line of each citation, and the view it drew.

ELI5 keeps the finished review on [your account](https://eli5bot.com/accounts), under Recent runs, until you delete it or for 24 months. Only you can open it, unless you create a link there. Pending observations expire after 15 minutes plus cleanup time. The service keeps individual receipts for 25 hours and monthly usage and cost totals longer. Within 15 minutes, the same connected assistant can recover a missing result with its run ID without spending another run.

## Review views

The assistant draws a view for each change with local JavaScript and the review data: a timeline for timing, actual dimensions for a layout, a table for fixed outcomes. **Explanation** groups the request, outcome, decisions and additional changes by behavior, and each citation opens the observations before and after the change. The review’s page on eli5bot.com shows the same view.

On hosts with inline visualizations, the assistant shows a compact review in the conversation. Claude Code Desktop opens the full HTML review in the Browser pane; terminals get a link and summary. Without file output, the assistant replies with cited text. The full review file contains local paths and observations; the inline view omits the citation map. Opening an external citation contacts GitHub.

The host manages sign-in for up to 30 days. Use the host’s MCP logout or revoke all devices from your ELI5 profile. See [Privacy](https://eli5bot.com/privacy.html) and [Terms](https://eli5bot.com/terms.html).
