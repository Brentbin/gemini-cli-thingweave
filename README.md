# ThingWeave for Gemini CLI

A ThingWeave client integration for hardware feasibility and project planning. It includes three skills for feasibility research, design-stage guidance, and project handoff.

Install from the [Gemini CLI Extensions Directory](https://geminicli.com/extensions/?name=Brentbingemini-cli-thingweave), download [thingweave-gemini-cli-0.1.0.zip](https://thingweave.com/downloads/thingweave-gemini-cli-0.1.0.zip) into a folder named `thingweave`, or clone this repository directly:

```bash
git clone https://github.com/Brentbin/gemini-cli-thingweave.git thingweave && gemini extensions install ./thingweave
```

Review the permissions and restart the CLI. Run `gemini extensions list` to inspect the installed extension and `/mcp auth thingweave` in a Gemini CLI session when sign-in is required.

## OAuth 2.1 scopes & tools

| Scope | Capabilities & tools |
| --- | --- |
| `read` | Read requirements, research, build plans, approved attachments, and compute task status (`compute_tasks_list`, `compute_task_get`) for connected projects. |
| `project:write` | Submit requirements, research findings, context checkpoints, and draft build plans. |
| `attachment:write` | Prepare and upload attachments; each new file still requires item-by-item approval in the web workspace. |
| `export` | Export project asset packs (`asset_export`). Exports are not engineering sign-off and are never sent to suppliers. |
| `compute:write` | Submit compute, simulation, or calibration tasks, update run status, and return structured experiment results (`compute_task_submit`, `compute_task_update`, `experiment_result_submit`). |

## Connect your workspace

Connect the `thingweave` MCP server. Follow the browser sign-in and review the scopes before authorizing. To check the connection without changing a project, ask “Which ThingWeave projects can this client access?” An empty list is normal for a new account. If you have a project, bind it from your account before requesting private project information. The workflow uses your client's model and the project information you authorize.

连接 `thingweave` 服务后，按浏览器提示登录并选择授权范围。测试时可先询问「这个客户端能访问哪些 ThingWeave 项目？」。新账户可能返回空列表。你可以在工作区管理项目绑定，在授权页面撤销连接。

Workspace: https://thingweave.com/account
Agent setup: https://thingweave.com/agent-setup
Help: https://thingweave.com/docs
Revoke client access: https://thingweave.com/oauth/grants
Support: privacy@thingweave.com
Privacy: https://thingweave.com/privacy
Terms: https://thingweave.com/terms
