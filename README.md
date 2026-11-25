# Kin for Claude

The Kin plugin brings your company's [Kin](https://kinhq.in) HR system into Claude: leave, holidays, attendance,
people, payslips, approvals and, for HR, reports and payroll checks. Claude works as you, with exactly what you can
see in Kin, and shows you every change before making it. Full guide: https://mcp.kinhq.in/

## Install
- **Claude (web, desktop) and Cowork**: find **Kin** in the plugin directory, or open Customize › Plugins › Add ›
  Add marketplace and enter `https://github.com/vijay-techstalwarts/kin-claude-plugin`, then install `kin`.
- **Claude Code**:

  ```
  /plugin install kin --marketplace vijay-techstalwarts/kin-claude-plugin
  ```

  The first Kin command asks you to sign in to your Kin workspace.

Without the plugin you can still add Kin as a connector: Settings › Connectors › Add custom connector, address
`https://mcp.kinhq.in/mcp`.

## What's inside
- MCP connection: `https://mcp.kinhq.in/mcp` (OAuth sign-in to your workspace; your company decides who may connect
  and whether changes are allowed, in Kin › Settings › AI connectors).
- Skills: `kin-hr` (how Claude works with Kin), `leave-planner`, `approvals-triage`, `hr-reports`, `payroll-check`.
- Commands: `/kin:leave`, `/kin:approvals`, `/kin:whos-off`, `/kin:payslip`, `/kin:fix-attendance`, `/kin:policy`,
  `/kin:report` (HR).

## Privacy
Government ID, tax and bank numbers, phone numbers, personal email and home addresses never leave Kin. Approving and
paying payroll stays in Kin. Disconnect any time from Kin › your menu › Connected apps. Details:
https://mcp.kinhq.in/privacy

## Support
support@kinhq.in
