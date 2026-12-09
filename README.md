# ThingWeave for Gemini CLI

A ThingWeave client integration for hardware feasibility and project planning. It includes three skills for feasibility research, design-stage guidance, and project handoff.

Extract this ZIP into a folder named `thingweave`. From its parent, run `gemini extensions install ./thingweave`, review the permissions, and restart the CLI. Run `gemini extensions list` to inspect the installed extension and `/mcp auth thingweave` in a Gemini CLI session when sign-in is required.

## Connect your workspace

Connect the `thingweave` MCP server. Follow the browser sign-in and review the scopes before authorizing. To check the connection without changing a project, ask “Which ThingWeave projects can this client access?” An empty list is normal for a new account. If you have a project, bind it from your account before requesting private project information. The workflow uses your client's model and the project information you authorize.

连接 `thingweave` 服务后，按浏览器提示登录并选择授权范围。测试时可先询问「这个客户端能访问哪些 ThingWeave 项目？」。新账户可能返回空列表。你可以在工作区管理项目绑定，在授权页面撤销连接。

## Documentation & Agent Discovery

- [llms.txt](https://thingweave.com/llms.txt) — English site index of public pages, hardware guides, and official repositories.
- [Agent Setup Guide (Markdown)](https://thingweave.com/agent-setup.md) — English bootstrap instructions for `/mcp/public` (no sign-in) and `/mcp` (OAuth 2.1).
- [Agent Setup Page](https://thingweave.com/agent-setup) — Web setup overview and client repository links.
- [Agent Skill (SKILL.md)](https://thingweave.com/SKILL.md) — Full ThingWeave client skill, waypath workflow, and boundaries.
- [Public Read-Only MCP Endpoint](https://thingweave.com/mcp/public) — Unauthenticated JSON-RPC endpoint for four read-only hardware guide tools (`search_guides`, `get_guide`, `certification_path`, `hardware_stage_checklist`) without signing in.

ThingWeave: https://thingweave.com
Workspace: https://thingweave.com/account
English guide & agent index: https://thingweave.com/agent-setup.md | https://thingweave.com/llms.txt
Docs (Simplified Chinese default): https://thingweave.com/docs
Revoke client access: https://thingweave.com/oauth/grants
Support: privacy@thingweave.com
Privacy: https://thingweave.com/privacy
Terms: https://thingweave.com/terms
