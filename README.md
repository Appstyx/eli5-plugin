# ELI5 for Codex and Claude Code

Review a pull request or see what changed before you open one. Your assistant compares both versions. ELI5 explains which requests are covered, what else changed and what still needs your judgment. Explore a view drawn for the change, such as a timeline of retry attempts or a diagram of a new layout. In **Explanation**, each topic connects the request and its outcome to the decisions and source lines behind it.

Install ELI5 on your personal GitHub account during sign-in. Choose **On demand** to avoid automatic reviews on your selected personal repositories. The repository you’re reviewing can be elsewhere. The plugin never posts to GitHub.

Use the commands for your assistant. No separate ELI5 CLI or token copying is needed.

## Codex

```sh
codex plugin marketplace add Appstyx/eli5-plugin
codex plugin add eli5@eli5bot
```

Restart Codex. Choose ELI5 in the skills menu and authenticate its MCP connection in the browser. The terminal sign-in command is `codex mcp login eli5`.

## Claude Code

```sh
claude plugin marketplace add Appstyx/eli5-plugin
claude plugin install eli5@eli5bot
```

Inside Claude Code, the same steps are `/plugin marketplace add Appstyx/eli5-plugin` and `/plugin install eli5@eli5bot`. Restart Claude Code. Use `/mcp` to authenticate the plugin server and `/eli5:eli5` to request a review. On versions with the MCP login command, use `claude mcp login plugin:eli5:eli5`.

## Try a review

- “Use ELI5 on my staged changes.”
- “Use ELI5 to explain this pull request.” Include its URL. One completed explanation uses one personal run, including any follow-up checks.
- “Show my last ELI5 result as an interactive visual review.” Reopen a completed result without another run.

Your assistant needs access to the comparison. It sends its observations to ELI5 and its model provider, and short code excerpts when ELI5 asks for them. Every review is also kept on [your account](https://eli5bot.com/accounts), private until you share its link. See [data flow, retention and recovery](plugin/README.md). Full interactive reviews are private HTML files when supported. Hosts without file output display a cited explanation.

## Remote connector

For an assistant that supports remote MCP, add `https://api.eli5bot.com/mcp` as a Streamable HTTP connector. Sign in through the browser and check the GitHub account shown. The connection can use your personal runs for up to 30 days. Revoke connections from your ELI5 profile.

The connector has no repository access. Use a repository integration in the assistant or provide the comparison there. For example, “Use ELI5 to explain the attached before and after versions. I asked to add a delivery option.” A standalone connection returns the explanation as text. Install the plugin for the review templates.

| Tool | What it does |
| --- | --- |
| `explain` | Start here with `initial`, and `about` for what the review covers. Returns the review ID and the explanation with the address of its page, or one set of follow-up questions. Identical submissions on this connection reuse the run for 15 minutes. |
| `answer` | Supplies the answers to those checks and completes the same run. |
| `draw` | Puts the visual your assistant drew on the review’s page. No charge. |
| `recover` | Retrieves a finished review on the same connection for 15 minutes without another charge. |

## Support

Email [hello@eli5bot.com](mailto:hello@eli5bot.com) for help with installation or a run. Include the assistant name and version. Keep private repository details, tokens and authorization links out of support requests.

[Privacy](https://eli5bot.com/privacy.html) · [Terms](https://eli5bot.com/terms.html) · [MIT license for the plugin](plugin/LICENSE)

The hosted ELI5 service is separate from this client license.
