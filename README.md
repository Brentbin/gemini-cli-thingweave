# ThingWeave for Gemini CLI

A ThingWeave (`0.10.1`) client integration for cross-vendor electrical compatibility, regional BOM sourcing and local part substitutions. It includes three skills for feasibility research, design-stage guidance, and project handoff (including Topology 1 external compute).

## Quick install (CLI)

Connect your workspace.

```bash
gemini mcp add --transport http thingweave https://thingweave.com/mcp
```

Use nine public read-only tools without signing in.

```bash
gemini mcp add --transport http thingweave-public https://thingweave.com/mcp/public
```

## Install the extension from a ZIP

Extract this ZIP into a folder named `thingweave`. From its parent, run `gemini extensions install ./thingweave`, review the permissions, and restart the CLI. Run `gemini extensions list` to inspect the installed extension and `/mcp auth thingweave` in a Gemini CLI session when sign-in is required.

## Connect your workspace

Connect the `thingweave` MCP server (`https://thingweave.com/mcp`). Follow the browser sign-in (`openid email profile` only) and review the OAuth 2.1 scopes before authorizing:

- `read` *(required)* — read connected projects, requirements, research, build plans, compute tasks (`compute_tasks_list`, `compute_task_get`), and approved attachments.
- `project:write` *(optional)* — create/bind projects (`project_create`, `project_bind`), submit requirements, checkpoints, research, build plans, decisions, and cases.
- `attachment:write` *(optional)* — prepare and upload UTF-8 `.txt` attachments (`<= 5 MiB`, each requiring per-file SHA-256 web approval).
- `export` *(optional)* — export owner-only UTF-8 project packages (`asset_export`).
- `compute:write` *(optional)* — submit and update Topology 1 external compute/simulation/calibration tasks (`compute_task_submit`, `compute_task_update`) and structured experiment results (`experiment_result_submit`). ThingWeave never collects, stores, or proxies Google Colab OAuth tokens.
- `offline_access` *(when requested)* — 5-minute access tokens, 30-day idle sliding refresh expiry, 90-day absolute maximum lifetime.

To check the connection without changing a project, ask “Which ThingWeave projects can this client access?” An empty list is normal for a new account. If you have a project, bind it from your account before requesting private project information. The workflow uses your client's model and the project information you authorize. For guide and board lookups without signing in, `https://thingweave.com/mcp/public` serves `search_guides`, `get_guide`, `certification_path`, `hardware_stage_checklist`, `search_dev_boards`, `get_dev_board_spec`, `search_compatible_sensors`, `recommend_iot_cloud_stack`, `localize_hardware_bom`.

## Explicit boundaries

Formal quoting, parts procurement, manufacturing, payment, and engineering sign-off are explicitly out of scope (`payment.can_charge` is `false`). ThingWeave never collects, stores, or proxies Google Colab OAuth tokens.

连接 `thingweave` 服务后，按浏览器提示登录并选择授权范围（含 `compute:write` 与拓扑一计算工具）。正式报价、物料采购、制造履约、支付与工程签核明确不在服务范围内。

Workspace: https://thingweave.com/account
Help (English): https://thingweave.com/docs
Revoke client access: https://thingweave.com/oauth/grants
Support: privacy@thingweave.com
Privacy: https://thingweave.com/privacy
Terms: https://thingweave.com/terms

[Agent setup](https://thingweave.com/agent-setup) · [Agent setup guide (Markdown)](https://thingweave.com/agent-setup.md) · [Site and guide index](https://thingweave.com/llms.txt) · [ThingWeave skill](https://thingweave.com/SKILL.md)
