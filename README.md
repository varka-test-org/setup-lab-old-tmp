# Project name

<!-- Short project description. -->

## Setup after copying the template

1. Replace `area:example` in `.github/labels.yml` with the parts of this project.
2. Merge that change to `main`: the "Sync labels" workflow creates the labels.
3. Fill in `AGENTS.md`.
4. Uncomment the blocks for this project's stack in `.github/dependabot.yml`.
5. Check the owners in `.github/CODEOWNERS`: replace `@OWNER` if it is still there.
6. Delete this section.

Issue forms need the `Bug`, `Feature`, and `Task` issue types in the GitHub organization.

## Context7

Agents in this project read library documentation through the Context7 MCP server.
The repository holds neither the server nor a key: each person connects it once, for all their projects.

1. Add the server:

   ```sh
   claude mcp add --scope user --transport http context7 https://mcp.context7.com/mcp/oauth
   ```

2. In Claude Code run `/mcp`, select `context7`, then **Authenticate**, and sign in to Context7 in the browser.
3. Check: `claude mcp get context7` shows `Status: ✔ Connected`.

On a machine without a browser, use a key from <https://context7.com/dashboard> instead:
`claude mcp add --scope user --transport http context7 https://mcp.context7.com/mcp --header "Authorization: Bearer YOUR_API_KEY"`.
Never put the key in this repository.

## License

Proprietary, see [LICENSE](LICENSE).
