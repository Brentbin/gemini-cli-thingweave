# ThingWeave for Gemini CLI

A ThingWeave client integration for hardware feasibility and project planning. It includes three skills for feasibility research, design-stage guidance, and project handoff.

## Quick install (CLI)

Connect the hosted Streamable HTTP MCP server directly:

```bash
# Full workspace (Google OAuth 2.1)
gemini mcp add --transport http thingweave https://thingweave.com/mcp

# Optional: public hardware guides only (read-only, no sign-in)
gemini mcp add --transport http thingweave-public https://thingweave.com/mcp/public
```

Then run `/mcp auth thingweave` in a Gemini CLI session when sign-in is required.

## Extension ZIP installation (fallback)

Extract this ZIP into a folder named `thingweave`. From its parent, run `gemini extensions install ./thingweave`, review the permissions, and restart the CLI. Run `gemini extensions list` to inspect the installed extension and `/mcp auth thingweave` in a Gemini CLI session when sign-in is required.

## Connect your workspace

Connect the `thingweave` MCP server. Follow the browser sign-in and review the scopes before authorizing. To check the connection without changing a project, ask “Which ThingWeave projects can this client access?” An empty list is normal for a new account. If you have a project, bind it from your account before requesting private project information. The workflow uses your client's model and the project information you authorize.

连接 `thingweave` 服务后，按浏览器提示登录并选择授权范围。测试时可先询问「这个客户端能访问哪些 ThingWeave 项目？」。新账户可能返回空列表。你可以在工作区管理项目绑定，在授权页面撤销连接。

Workspace: https://thingweave.com/account
Help: https://thingweave.com/docs
Revoke client access: https://thingweave.com/oauth/grants
Support: privacy@thingweave.com
Privacy: https://thingweave.com/privacy
Terms: https://thingweave.com/terms
