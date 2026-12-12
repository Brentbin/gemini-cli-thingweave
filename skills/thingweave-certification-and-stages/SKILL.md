---
name: thingweave-certification-and-stages
description: Use nine read-only tools for public guides, electrical compatibility and regional sourcing estimates. 查询硬件指南、电气兼容与按收货国的参考履约。
---

# ThingWeave US FCC Guidance & Hardware Stage Checklists · 美国 FCC 认证与阶段清单

The nine read-only tools cover published hardware guides and Seeed XIAO reference specifications. Use `search_dev_boards` and `get_dev_board_spec` to filter board profiles and check one model by board ID or SKU. Use `search_compatible_sensors` for DFRobot electrical compatibility and `recommend_iot_cloud_stack` to compare ThingsBoard and open-source MQTT options. For a multi-part budget or deadline, start with `localize_hardware_bom`. Keep locked components and original wiring explicit. Sign in before exporting shopping files.

九个只读工具提供已发布的硬件指南和 Seeed XIAO 参考板卡规格。使用 `search_dev_boards` 筛选型号，再用 `get_dev_board_spec` 按型号 ID 或 SKU 核对规格。

Pass an explicit shipping country to XIAO and DFRobot selection tools for sourced fulfillment estimates. 区域履约由收货国决定，射频合规另行核对。

## Endpoints & Auth · 端点与鉴权说明

- **Via `/mcp` (configured in this plugin)**: after OAuth sign-in (`read` scope), `search_guides`, `get_guide`, `certification_path`, `hardware_stage_checklist`, `search_dev_boards`, `get_dev_board_spec`, `search_compatible_sensors`, `recommend_iot_cloud_stack`, and `localize_hardware_bom` are automatically available in `tools/list` and `tools/call` without extra scopes.
  **通过 `/mcp`（本插件默认配置）**：完成 OAuth 登录（`read` 范围）后，即可使用全部 9 个公开只读工具，无需额外权限。
- **Via `/mcp/public` (standalone unauthenticated endpoint)**: `https://thingweave.com/mcp/public` (POST JSON-RPC) serves the same nine read-only tools with no login required and never touches private accounts or projects.
  **通过 `/mcp/public`（免登录公开端点）**：`https://thingweave.com/mcp/public`（POST JSON-RPC）提供相同的 9 个公开只读工具，无需登录，也不访问私有项目或账户。

## Disclaimers & Boundaries · 重要免责与边界

- **US FCC only**: `certification_path` covers **US FCC rules only**. If `target_markets` includes non-US codes (e.g., `EU`, `UK`, `CA`, `JP`, `CN`), surface `coverage_note.markets_not_covered` explicitly and state that ThingWeave returns no compliance route for those markets.
  **仅涵盖美国 FCC**：`certification_path` 仅适用于**美国 FCC 规则**；若 `target_markets` 包含非美国市场代码，必须如实说明 `coverage_note.markets_not_covered`，不得推演或编造其他法域的认证结论。
- **Not legal, regulatory, or engineering advice**: these tools quote published general guides verbatim. They are **not** a compliance verdict, test plan approval, or legal opinion. Always advise confirming the final path with an FCC-recognized test lab or TCB (Telecommunication Certification Body).
  **非法律、合规或工程认证意见**：返回内容仅为一般性公开指南原文摘录，不构成合规判定或法律意见；实际认证路径须与 FCC 认可测试实验室或 TCB 确认。
- **No automatic ordering, payment, lab booking, or manufacturing fulfillment**: ThingWeave does not book FCC labs, process payments, or execute manufacturing.
  **不支持自动下单、支付、预约实验室或制造履约**。
- **No fabricated claims**: quote or summarize only what the tools return, cite the returned canonical `https://thingweave.com` URLs, and do not invent certification costs, test durations, or regulatory outcomes.
  **严禁编造**：仅依据工具返回内容与规范 URL 作答，不得虚构认证费用、测试周期或合规结果。

## Tool Reference · 工具与参数规范

### 1. `certification_path` — US FCC Route Excerpts

Use when a user asks about wireless compliance, pre-certified modules vs. chip-down designs, or antenna placement rules:
当用户询问无线产品 FCC 认证、预认证模块与自研射频对比或天线距离要求时调用：

- `radio` *(required)*: `"wifi"` | `"bluetooth"` | `"other_radio"` | `"none"`
- `radio_source` *(optional, default `"undecided"`, ignored when `radio` is `"none"`)*:
  - `"certified_module"` (a module with its own FCC grant)
  - `"own_radio_design"` (radio designed onto your board)
  - `"undecided"`
- `near_body` *(optional boolean, default `false`)*: set `true` if the antenna may be worn or held close to the body to include antenna distance guidance.
- `target_markets` *(optional string array, max 10 items, 2–12 ASCII letters each, e.g. `["US", "EU"]`)*: triggers `coverage_note` for non-US markets.

Always surface the returned `disclaimer`, `sections`, `coverage_note` (if present), and `related_guides`.
务必向用户展示返回的 `disclaimer`、`sections`、`coverage_note`（如有）与 `related_guides`。

### 2. `hardware_stage_checklist` — Stage Checklists

Use when a user wants to know what to validate next at their current prototype stage or how to restart a stalled build:
当用户询问当前硬件原型阶段应做什么、如何验证或如何重启停滞项目时调用：

- `stage` *(required)*:
  - `"idea"` — problem definition, riskiest assumption, smallest real test
  - `"proof_of_concept"` — proving core technical feasibility
  - `"works_like"` — functional prototype & early FCC module considerations
  - `"looks_like"` — form factor & enclosure prototype
  - `"engineering_prototype"` — combined works-like + looks-like & PCB review readiness
  - `"first_100_units"` — pre-contact checklist, sampling, and early small-batch pitfalls
  - `"restart_stalled_project"` — 7-step recovery checklist for stalled hardware builds

### 3. `search_guides` & `get_guide` — General Hardware Guides

- `search_guides`: pass `query` (1–200 chars, e.g. `"pcb review checkerboard"` or `"nda manufacturer"`) and optional `limit` (1–10, default `5`). Returns matching `slug`, `title`, `summary`, `url`, and `matching_sections`.
- `get_guide`: pass `slug` (`^[a-z0-9-]+$`, e.g. `"pcb-design-review-checklist"`, `"protect-product-idea-nda-nnn"`, `"choose-pre-certified-wireless-module"`) to retrieve the full Markdown guide and canonical URL.

## Pairing with Project Planning · 与项目工作区联动

If the user wants to save stage goals, FCC assumptions, or open questions into their private project workspace, switch to the `thingweave-hardware-feasibility` or `thingweave-project-handoff` skill (`project_get`, `requirements_submit`, `context_checkpoint`, `research_brief_prepare`).
若用户希望把阶段目标、FCC 假设或待验证问题持久化保存到私有项目工作区，可衔接 `thingweave-hardware-feasibility` 或 `thingweave-project-handoff` 技能。
