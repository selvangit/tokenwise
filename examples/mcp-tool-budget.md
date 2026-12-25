# MCP servers have a token budget too

Every connected MCP server loads its tool definitions into context before you type a word. Ten servers you rarely use can cost more per turn than the work itself — and that cost repeats on every turn of the session.

## Audit in 3 steps
1. **List** every connected server and count its tools. Note which ones you actually called this week.
2. **Disable** servers with zero calls this week. Re-enable per project, not globally — a database server belongs in the project that queries it, not in every session.
3. **Scope** what stays: prefer read-only / least-privilege modes where the server offers them, and cap result sizes (list/search tools returning hundreds of rows are a silent context leak).

## Rule of thumb
If a server's tools are loaded but uncalled for a week, it is rent with no tenant. Pay it per project, or stop paying it.
