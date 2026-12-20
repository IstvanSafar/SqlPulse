# SqlPulse - Productivity Extension for SSMS

[![SSMS 18-22](https://img.shields.io/badge/SSMS-18--22-blue.svg)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)
[![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6.svg)]()
[![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.8-purple.svg)]()
![Downloads](https://img.shields.io/github/downloads/IstvanSafar/SqlPulse/total)


**SqlPulse** is a productivity extension for SQL Server Management Studio that adds query history, result grid filtering, SQL code analysis, execution plan comparison, live SQL profiling, workspace management, and safety features to SSMS.

### What's New — v0.1.315 (2026-12-20)

- **Fix:** the SqlPulse submenu (Filter Grid, Save As, Copy As) was missing from the Results Grid right-click menu ([#6](https://github.com/IstvanSafar/SqlPulse/issues/6)).

**v0.1.312 (2026-11-11)**

- **New: server load in the watermark** — `{cpu}` shows SQL Server CPU and `{blocked}` the number of blocked requests (only while something is blocked). Opt-in switch, read every 30 seconds over a separate connection; needs `VIEW SERVER STATE`. See [Server load](#server-load-cpu-and-blocked).
- **Fix:** watermark text that is taller than the editor now shrinks to fit instead of cutting off the last lines.
- **Connection watermark** (v0.1.311) — every query editor shows its own connection as large faded text behind the code: server, database, alias, login, and the SQL Server version (e.g. *SQL Server 2025*). Colored with the connection color, follows *Change Connection* instantly, and stays empty for editors without a connection. See [Connection watermark](#connection-watermark).
- **Update required for SSMS 22.12** (since v0.1.310). The extension installer that ships with SSMS 22.12 rejects older SqlPulse packages (install fails with exit code 1012, *"version Invalid is not vsixV1, vsixV2, or vsixV3"*). If you use SSMS 22.12 or newer, please install the latest version.
- **Editor Background** (v0.1.310) — show your own image behind the text of every query editor. See [Editor Background](#editor-background).
- See [full changelog](WHATSNEW.md) for older versions.

## Features


| Feature | Description |
|---------|-------------|
| **Query History** | Automatically captures every executed query. Search, filter by date, and replay with one click. |
| **Result Grid Filter** | Live row filtering directly in the SSMS result grid. Type to search across all columns instantly. |
| **Data Export** | Export result grids to XLSX, CSV or JSON. |
| **SQL Formatter** | Format T-SQL with configurable rules (keyword casing, indentation, newlines). |
| **Keyboard Shortcuts** | Configurable keyboard shortcuts for all major features (Profiler, History, Plan Analyzer, Object Search, SQL Inspector, Quick Connect, Format SQL, Script Object). Shortcuts only fire when SSMS is the active window. Configure via **Settings → Keyboard Shortcuts**. |
| **SQL Profiler** | Live query capture via Extended Events (XE). Unified event stream with per-type row coloring, grouped view, top CPU/duration/reads panels, blocking tree, wait stats, dev mode, export to CSV/JSON, and one-click plan analysis for slow queries. |
| **Transaction Guard** | Floating reminder when an open transaction is detected on the active query window. Auto-dismisses on commit or rollback. Enable and configure the check interval (1–60 s) via **Settings → Transaction Guard**. Requires `VIEW SERVER STATE` on the SQL Server login. |
| **Important DB Alert** | Configure server/database patterns (wildcards supported). A colored floating banner appears whenever you switch to a matching — typically production — database. |
| **Connection Strip** | A thin colored bar at the bottom of every query editor showing the current server and database. Color is configurable per connection in **Settings → Connections**. Toggle and resize there as well. |
| **Editor Background** | Show an image behind the text of every query editor. Pick a file, then set opacity, stretch mode, size, position and margin in **Settings → Editor Background**. Follows theme changes. |
| **Connection Watermark** | Each query editor shows its connection — server, database, alias, login, SQL Server version — as large faded text behind the code, in the connection's color. Optionally also the server's CPU and blocked requests. Editors without a connection show nothing. Configure in **Settings → Editor Background**. |

#### Visuals

*Result Grid Filter*
![Result Grid Filter](docspict/Animation.webp)

*Data Export*
![Data Export](docspict/ResultGrid_ExportMenu.png)

*Keyboard Shortcuts settings*
![Keyboard Shortcuts Settings](docspict/keyboard-shortcuts-settings.png)

*Important DB Alert — colored banner on production database switch*
![Important DB Alert](docspict/ImportantDbAlert_Form.png)

*Connection Strip — colored bar at the bottom of the query editor*
![Connection Strip](docspict/ConnectionStrip_Editor.png)

*Editor Background — your own image behind the query text*
![Editor Background in the query editor](docspict/EditorBackground_Editor.webp)

*Connection Watermark — server, database and SQL Server version behind the code, in the connection color*
![Connection Watermark in the query editor](docspict/EditorBackground_Watermark_Editor.webp)

*SQL Profiler — live XE-based query capture with blocking tree and wait stats*
![SQL Profiler Window](docspict/Profiler_Window.png)

*SQL Profiler — top queries panel (CPU / duration / reads / wait types from captured events)*
![SQL Profiler Top Queries](docspict/Profiler_TopQueries.png)

*SQL Profiler — blocking tree view (blocker → blocked session hierarchy)*
![SQL Profiler Blocking Tree](docspict/Profiler_BlockingTree.png)


| Feature | Description |
|---------|-------------|
| **SQL Code Inspector** | 50+ static analysis rules across 4 categories: modernization, performance, best practices, and security. AST-based detection using ScriptDom. |
| **Execution Plan Analyzer** | Visual plan tree, side-by-side plan comparison, table usage summary, and operator search within complex plans. |
| **Advanced Grid Filter** | Multi-condition filters with AND/OR logic and 9 operators (Contains, Regex, Equals, Starts With, etc.). |
| **Session Management** | Save and restore entire tab groups with connection contexts. Resume complex tasks exactly where you left off. |
| **Object Search** | Fast full-text search across all database objects (tables, views, procedures, functions) with cached metadata. |
| **Quick Connect** | Floating dropdown showing your preferred and recent connections. Type in the built-in search box to instantly filter by label, server, or database name. Click a connection to open a new query window, or hover and click **Replace** to change the connection on the active editor tab. Click **Save current** to save the active editor's connection with a custom label — ideal for bookmarking a client database found from a support ticket. Manage and bulk-import connections via **Settings → Connections** (CSV import supported). |
| **Tab Management** | Auto-rename and color-code query tabs based on environment. Red for Production, Green for Dev - prevent accidental executions. |
| **Grid Conditional Formatting** | Color result grid rows or cells based on column values — e.g. highlight ERROR rows in red, WARNING in orange. Define multiple rules with 13 operators (Contains, Regex, >, <, Is Empty, etc.), combinable with AND/OR into compound conditions. Built-in **zebra striping** (alternating row colors). Condition rules always override the zebra base layer. Applies instantly after each query. |
| **DB & Job Grouping** | Organize databases and SQL Agent jobs into colored groups in Object Explorer. |
| **Query Playbooks** | Define multi-step query workflows with connection overrides. Execute, track results, and export. |
| **Excel Export** | Export result grids to XLSX (OpenXML). |
| **Encrypted History** | AES-256 encrypted history storage with passphrase protection. |
| **SQL Server History Backend** | Store query history in a shared SQL Server table for team-wide access. |
| **Dependency view** | Quick dependency view from object search or from the the code thab when you select an object|

#### Visuals
*Session Management*
![Session Management](docspict/HistoryWindow_Sessions.png)

*Object Explorer Database and Job Grouping*
![DB Grouping](docspict/ObjectExplorer_DBGrouping.png)
![Job Grouping](docspict/ObjectExplorer_JobGrouping.png)

*Object Search*
![Object Search Results](docspict/ObjectSearch_Results.png)
![Object Search Definition](docspict/ObjectSearch_Definition.png)

*SQL Code Inspector*
![SQL Code Inspector](docspict/SQLCodeInspector_Window.png)

*Quick Connect — preferred and recent connections dropdown*
![Quick Connect Popup](docspict/QuickConnect_Popup.png)

*Grid Conditional Formatting — color rows and cells by column value*
![Conditional Formatting Settings](docspict/ConditionalFormatting_Settings.png)
![Conditional Formatting Grid](docspict/ConditionalFormatting_Grid.png)

*Zebra Rows — alternating row colors with condition rule override*
![Zebra Rows](docspict/ConditionalFormatting_Zebra.png)

## Integration in SSMS

SqlPulse integrates seamlessly into SSMS via the Tools menu and context menus.

*Tools Menu*
![SSMS Tools Menu](docspict/SSMS_ToolsMenu.png)
![SSMS Tools Menu Expanded](docspict/SSMS_ToolsMenu_Expanded.png)

*Query Editor Context Menu*
![Query Editor Context Menu](docspict/QueryEditor_ContextMenu.png)
![Query Editor Context Menu Expanded](docspict/QueryEditor_ContextMenu_Expanded.png)

## Settings

SqlPulse is highly configurable to suit your workflow.

The settings dialog has a **built-in search box** at the top of the navigation panel. Type any keyword — feature name, setting label, or related term — to instantly filter and jump to the relevant page. For example, type `transaction` to go straight to Transaction Guard, or `shortcut` for Keyboard Shortcuts.

![General Settings](docspict/Settings_General.png)
![Storage Settings](docspict/Settings_Storage.png)
![History Settings](docspict/Settings_History.png)
![Session Settings](docspict/Settings_Sessions.png)
![DB Groups Settings](docspict/Settings_DBGroups.png)
![Job Groups Settings](docspict/Settings_JobGroups.png)
![Shared Settings](docspict/Settings_Shared.png)
![Plan Analyzer Settings](docspict/Settings_PlanAnalyzer.png)
![SQL Formatter Settings](docspict/Settings_SQLFormatter.png)
![Advanced Settings](docspict/Settings_Advanced.png)

![Transaction Guard Settings](docspict/Settings_TransactionGuard.png)

### Editor Background

**Tools → SqlPulse → Settings... → Grid & Display → Editor Background** (or type `background` in the settings search box).

1. Click **Browse...** and pick an image (PNG, JPG, BMP or GIF). The feature switches on automatically; a preview and the image size appear below.
2. **Opacity** — 5–100 %, default 20 %. Keep it low so the code stays readable.
3. **Stretch** — *Uniform* fits the image into a box, *None* keeps its natural size (never larger than the box), *UniformToFill* covers the whole editor keeping the aspect ratio, *Fill* stretches it to the editor.
4. **Size** — how much of the editor the box may take (used by *None* and *Uniform*).
5. **Horizontal / Vertical position** and **Margin** — default is the bottom-right corner with a 16 px margin.

Click **OK**: every open query editor updates immediately, no restart needed. PNG files with transparency look good in both light and dark themes. Animated GIFs show their first frame.

![Editor Background Settings](docspict/EditorBackground_Settings.png)

### Connection watermark

Same page, **Connection watermark** section. Tick **Show connection info in query editors** and click **OK**.

- **Text** — one item per line. Placeholders:

  | Placeholder | Example |
  |-------------|---------|
  | `{server}` | `PRODSQL01` |
  | `{database}` | `Sales` |
  | `{alias}` | the name you gave the connection in **Settings → Connections** |
  | `{login}` | SQL login, or `DOMAIN\user` for Windows authentication |
  | `{version}` | `16.00.4135` |
  | `{product}` | `SQL Server 2022` |
  | `{cpu}` | `23%` — needs the server load switch, see below |
  | `{blocked}` | `3` — only while requests are blocked; needs the server load switch |

  A line whose placeholders are all empty is left out (e.g. `{alias}` for a connection you never saved). The default is `{server}`, `{database}`, `{product}`, `CPU {cpu}`, `Blocked: {blocked}`.
- **Font size**, **Opacity**, **Horizontal / Vertical position** — default is 36 pt, 25 %, top-right corner.
- **Color** — the connection's color from **Settings → Connections** (same as the Connection Strip), or black/white matching the theme.

Editors **without a connection show nothing**. After *Change Connection* the watermark updates within a fraction of a second. It works on its own or together with a background image. The SQL Server version is read from the editor's already open connection — no extra query is sent to the server. If the text is taller or wider than the editor, it shrinks to fit; the font size is the maximum.

#### Server load ({cpu} and {blocked})

Tick **Show server load: fill {cpu} and {blocked}** on the same page. This is the only part of the watermark that queries the server:

- Every **30 seconds** per server, SqlPulse opens a short **separate** connection (visible on the server as *SqlPulse monitor*) and reads the SQL Server process CPU and the number of blocked requests. Your query window's own session is never used.
- `{blocked}` only appears while something is actually blocked — a line like `Blocked: {blocked}` stays hidden while everything is fine.
- Requires **`VIEW SERVER STATE`** on the login. Without it — or if the SQL login's password is not available to the extension — `{cpu}` and `{blocked}` simply stay empty.
- Switched off (the default), nothing is sent to the server. Existing templates are not changed: add `CPU {cpu}` and `Blocked: {blocked}` yourself if you saved a template before v0.1.312.

*Server load switch with the CPU line in the watermark*
![Server load in the Connection Watermark](docspict/EditorBackground_ServerLoad.png)

![Connection Watermark Settings](docspict/EditorBackground_Watermark_Settings.png)

## Installation

### Setup Installer (Recommended)

1. Download the latest **SqlPulseInstaller.exe** from [Releases](https://github.com/IstvanSafar/SqlPulse/releases)
2. Run the installer (requires administrator rights)
3. Restart SSMS
4. The **SqlPulse** menu appears under **Tools**

![SqlPulse Installer Start](docspict/Installer_Start.png)
![SqlPulse Installer Running](docspict/Installer_Running.png)
![SqlPulse Installer Finished](docspict/Installer_Finished.png)

> The installer automatically detects all SSMS versions on your machine and installs the extension for each.

> **Install for all users:** enabled by default. In corporate environments where day-to-day accounts have no admin rights, the installer is typically run elevated under a separate admin account — with this option on, SqlPulse installs into the shared per-machine location so it shows up in **every** Windows user's SSMS, not just the admin account that ran the installer. Uncheck it to install for the current user only.

## Quick Start

![SqlPulse Menu](docspict/Screenshot%202026-03-02%20165309.png)

| Action | How |
|--------|-----|
| Open Query History | **Tools** > **SqlPulse** > **Query History** |
| Filter Result Grid | Right-click result grid > **Filter Grid...** |
| Format SQL | **Tools** > **SqlPulse** > **Format SQL** |
| Inspect SQL Code | **Tools** > **SqlPulse** > **Analyze Query** |
| Analyze Execution Plan | **Tools** > **SqlPulse** > **Plan Analyzer** |
| Search Objects | **Tools** > **SqlPulse** > **Object Search** |
| Live SQL Profiler | **Tools** > **SqlPulse** > **SQL Profiler** |
| Quick Connect | **Tools** > **SqlPulse** > **Quick Connect** (also toolbar button) |
| Search connections | Open Quick Connect — type in the search box at the top |
| Save active connection | Open Quick Connect → click **Save current** → type a label → Enter |
| Bulk import connections | **Settings → Connections → Import CSV...** |
| Add new connection | **Settings → Connections → Add**, the **Profiler → +** button, or **Quick Connect → + Add** |
| Keyboard Shortcuts | **Tools** > **SqlPulse** > **Settings** > **Keyboard Shortcuts** |
| Connection Strip | Automatic — configure in **Settings → Connections** |
| Grid Conditional Formatting | **Settings** > **Grid Formatting** — add rules (or enable Zebra Rows), then run a query |
| Transaction Guard | **Settings** > **Transaction Guard** — enable and set check interval |
| Open Settings | **Tools** > **SqlPulse** > **Settings** |

## Keyboard Shortcuts

All major features can be bound to custom keyboard shortcuts via **Tools → SqlPulse → Settings → Keyboard Shortcuts**.

Shortcuts only fire when SSMS is the active window — they will never interfere with other applications.

| Feature | Default |
|---------|---------|
| SQL Profiler | Ctrl+Shift+P (disabled by default) |
| Query History | Ctrl+Shift+H (disabled by default) |
| Plan Analyzer | — (disabled by default) |
| Object Search | — (disabled by default) |
| SQL Inspector | — (disabled by default) |
| Quick Connect | — (disabled by default) |
| Format SQL | — (disabled by default) |
| Script Object | Ctrl+Shift+S (enabled by default) |

## SQL Profiler

The SQL Profiler captures live query activity via Extended Events (XE) and displays it in a dockable tool window inside SSMS.

### Views

| View | Description |
|------|-------------|
| **Raw Stream** | Every captured event in arrival order. Color-coded by duration (orange = 100 ms+, red = 1 s+). |
| **Grouped View** | Events grouped by normalized SQL fingerprint — shows count, avg/max duration, total CPU and reads. |
| **Blocking Tree** | Hierarchical view of blocking chains. Root = blocker SPID, children = blocked sessions with wait type and duration. Empty when no blocking is detected. |

### Top Panels (last 30 seconds)

The toolbar shows four summary panels refreshed every polling cycle:

| Panel | Description |
|-------|-------------|
| **Top CPU** | Top 3 queries by CPU time |
| **Top Duration** | Top 3 queries by elapsed time |
| **Top Reads** | Top 3 queries by logical reads |
| **Top Waits** | Top 4 wait types by frequency — visible when **Wait stats** checkbox is enabled. Excludes `SLEEP*` and empty waits. |

### Memory Management

The profiler keeps captured events in memory with a configurable cap:

- **Max events** field (default: 5 000) — when the in-memory buffer exceeds this limit, the oldest 1 000 events are removed in a single batch trim.
- The status bar shows a live count: `3 241 stored` or `5 000 / 5 000 (capped)` when the cap is reached.
- The visible **Events** list is always capped at 2 000 rows for UI performance regardless of the stored count.

### Session File (Save to file)

Enable the **Save to file** checkbox to stream all captured events to a compressed JSONL file:

- File location: `%LOCALAPPDATA%\SqlPulseTool\profiler_YYYYMMDD_HHmmss.jsonl.gz`
- Format: one JSON object per line (JSONL), compressed with GZip
- Flushed every 100 events; also flushed on Clear and Stop
- Use `Export JSON` to export the current in-memory buffer to a flat JSON file

To read the session file:
```powershell
# Decompress and view in PowerShell:
$reader = [System.IO.StreamReader]::new(
    [System.IO.Compression.GZipStream]::new(
        [System.IO.File]::OpenRead("C:\...\profiler_20260316_120000.jsonl.gz"),
        [System.IO.Compression.CompressionMode]::Decompress))
while (($line = $reader.ReadLine()) -ne $null) { $line }
$reader.Close()
```

### Connecting

Type a server name in the server box or pick one from the dropdown (lists your preferred and recently used servers). Click **Start**.

- Click the **+** button next to the server dropdown to add a new preferred connection without leaving the Profiler. The settings dialog opens with a new connection ready to fill in — when you save and close, the new server appears in the dropdown.
- If the selected server is saved as a **SQL Server Auth** connection (username + password in **Settings → Connections**), the Profiler connects automatically using the stored credentials. No extra login prompt.
- If the selected server was auto-detected from the active SSMS editor, the existing SSMS connection is reused.
- Otherwise, Windows Authentication (`Integrated Security=SSPI`) is used.

### Modes

| Mode | Description |
|------|-------------|
| **Dev** | Captures only your own sessions (filtered by login name auto-detected from the active SSMS editor). |
| **DBA** | Captures all sessions on the server. |

### Filters

- **Hide system** — filters out `sp_reset_connection`, SSMS internal queries, and XE ring buffer reads.
- **Only slow (>500 ms)** — show only events above the slow threshold.
- **Alert > N ms** — highlights a "Slow query detected" banner in the status bar when any event exceeds the threshold. Optionally pauses capture automatically.
- **Text filter** — filters by SQL text, login, or database. Supports regular expressions.
- **Column filters** — right-click any row and use Filter by DB / Login / SPID.
- **Advanced filters** — expandable builder with AND/OR logic and 8 operators (Contains, Equals, Starts With, >, <=, etc.).

## Transaction Guard

Transaction Guard watches the active query window and shows a floating warning when an open transaction is detected. The banner auto-dismisses as soon as the transaction is committed or rolled back.

### Setup

1. Open **Tools → SqlPulse → Settings → Transaction Guard**
2. Check **Enable Transaction Guard**
3. Set the **Check interval** (1–60 seconds, default: 5 s)

![Transaction Guard Settings](docspict/Settings_TransactionGuard.png)

*Transaction Guard — floating reminder for open transactions*
![Transaction Guard Alert](docspict/Transactionguard_Alert.png)

### Required permission

Transaction Guard reads `sys.dm_exec_sessions` to detect open transactions. The SQL Server login used in SSMS must have `VIEW SERVER STATE`. Without it the guard produces no warnings.

Grant the permission once per login:

```sql
GRANT VIEW SERVER STATE TO [your_login];
```

### How it works

- Every N seconds (configurable), SqlPulse queries `sys.dm_exec_sessions` for the specific session (`session_id`) of the active SSMS query window.
- If `open_transaction_count > 0`, the floating banner appears.
- Switching to another query window updates the guard to that window's session.
- Disabling Transaction Guard in Settings immediately stops polling and closes any open banner.

## Preferred Connections

Preferred Connections is the central list of servers you work with. Once configured, your connections appear in **Quick Connect**, power the **Connection Strip** colors, and let the **SQL Profiler** connect with the correct credentials automatically.

Manage connections via **Tools → SqlPulse → Settings → Connections**.

### Authentication modes

| Mode | How to configure | How it works |
|------|-----------------|--------------|
| **Windows Authentication** | Leave the Username field empty | Connects with `Integrated Security=SSPI` — no password stored anywhere |
| **SQL Server Authentication** | Enter a username and password | Password is stored in **Windows Credential Manager** (`SqlPulseTool:<server>:<username>`), never in `settings.json` |

### Adding a new connection

| From | How |
|------|-----|
| **Settings** | **Tools → SqlPulse → Settings → Connections → Add** |
| **SQL Profiler toolbar** | Click the **+** button next to the server dropdown |
| **Quick Connect popup** | Click **+ Add** in the popup header |
| **Quick Connect: Save current** | Click **Save current** in the popup header, type a label, press Enter |

All entry points open the Connections settings page with a new connection ready to fill in.

### Saving the active connection (quick bookmark)

When you receive a support ticket for an unfamiliar database, open Quick Connect and click **Save current**. A small form appears showing the active server and database — type a descriptive label (e.g. the company name) and press Enter. The connection is added to your Preferred list immediately.

Next time you need it, open Quick Connect and type part of the label to find it instantly in the search box.

### Bulk import from CSV

If you maintain a spreadsheet of customer databases, import them all at once:

1. Open **Tools → SqlPulse → Settings → Connections → Import CSV...**
2. Select your `.csv` file

CSV format (header row optional, auto-detected):

```
Label,Server,Database
Acme Corp,PROD-SQL-03,CUST_PRD_RG7_2019
Big Client,PROD-SQL-01,BIG_PROD_DB
```

Quoted fields are supported (`"Acme, Corp"` works). Rows with an empty Server column are skipped.

### How the Profiler uses saved connections

When you type or select a server name in the Profiler and click **Start**:

- If the server matches a **SQL Auth** preferred connection, the Profiler connects using the stored username and password from Windows Credential Manager automatically — no extra prompt.
- If the server was auto-detected from the active SSMS editor, the existing SSMS connection string is reused as-is.
- Otherwise (no match, or Windows Auth), `Integrated Security=SSPI` is used.

### Security note

SQL Auth passwords are stored exclusively in the Windows Credential Manager under the current Windows user account. They are never written to `settings.json`, never exported via **Settings → Export**, and never transmitted anywhere. Deleting a connection from the list also removes the corresponding Credential Manager entry.

## SQL Code Inspector Rules

50+ rules across 4 categories, powered by Microsoft ScriptDom AST analysis.

<details>
<summary><strong>Modernization (20 rules)</strong> - Legacy pattern detection with modern T-SQL suggestions</summary>

| Rule | Detection | Suggestion |
|------|-----------|------------|
| SQL001 | `LTRIM(RTRIM(x))` nesting | `TRIM()` (2017+) |
| SQL002 | `FOR XML PATH('')` aggregation | `STRING_AGG()` (2017+) |
| SQL003 | `IF OBJECT_ID... DROP` pattern | `DROP IF EXISTS` (2016+) |
| SQL004 | `RAISERROR` usage | `THROW` (2012+) |
| SQL005 | `ISNULL` concatenation | `CONCAT()` (2012+) |
| SQL006 | Stored proc without `SET NOCOUNT ON` | Add `SET NOCOUNT ON` |
| SQL007 | Simple `CASE` with one `WHEN`+`ELSE` | `IIF()` (2012+) |
| SQL008 | `@@IDENTITY` | `SCOPE_IDENTITY()` |
| SQL009 | `sp_` prefix on user procs | Rename without `sp_` prefix |
| SQL010 | `SELECT TOP` without `ORDER BY` | Add `ORDER BY` |
| SQL011 | `EXEC()` with string concatenation | `sp_executesql` |
| SQL012 | Old-style comma `JOIN` | ANSI `JOIN` syntax |
| SQL013 | `GETDATE()` | `SYSDATETIME()` for higher precision |
| SQL014 | `TEXT`/`NTEXT`/`IMAGE` types | `VARCHAR(MAX)`/`NVARCHAR(MAX)`/`VARBINARY(MAX)` |
| SQL015 | Missing semicolon terminator | Add `;` |
| SQL016 | Other deprecated data types | Modern replacements |
| SQL017 | `GOTO` statement | Structured control flow |
| SQL021 | `TOP (100) PERCENT` | Remove (ignored by optimizer) |
| SQL024 | `DATETIME` type | `DATETIME2` for precision |
| SQL027 | `MERGE` without `HOLDLOCK` | Add `WITH (HOLDLOCK)` |

</details>

<details>
<summary><strong>Performance (21 rules)</strong> - Query performance anti-patterns</summary>

| Rule | Detection | Impact |
|------|-----------|--------|
| PERF001 | `SELECT *` | Unnecessary I/O, blocks covering indexes |
| PERF002 | `NOLOCK` / `READUNCOMMITTED` | Dirty reads, data inconsistency |
| PERF003 | Cursor declarations | Row-by-row processing |
| PERF004 | Scalar UDF in queries | Hidden RBAR, blocks parallelism |
| PERF005 | `NOT IN (subquery)` | NULL handling issues, poor plans |
| PERF006 | `LIKE '%pattern'` | Cannot use index seek |
| PERF007 | `N''` literal vs `varchar` column | Implicit conversion, index scan |
| PERF008 | Function on column in `WHERE`/`JOIN` | Non-SARGable, forces scan |
| PERF009 | `INSERT` without column list | Fragile, breaks on schema changes |
| PERF010 | `UNION` (implicit `DISTINCT`) | Unnecessary sort, use `UNION ALL` |
| PERF011 | Table variables for large sets | No statistics, cardinality = 1 |
| PERF012 | `WHILE` loops | Set-based alternatives preferred |
| PERF013 | `EXISTS(SELECT *)` | Use `EXISTS(SELECT 1)` |
| PERF014 | Scalar subqueries | May execute per row |
| PERF015 | `ORDER BY` ordinal position | Fragile, hard to read |
| PERF016 | Excessive `DISTINCT` | May mask join issues |
| PERF018 | Large `IN (...)` literal list | Use temp table or TVP |
| PERF019 | `ORDER BY NEWID()` | Expensive random sort |
| PERF021 | Random sampling patterns | Consider `TABLESAMPLE` |
| PERF023 | `OR` across multiple columns | Consider `UNION ALL` |
| PERF032 | `LEFT JOIN` with `WHERE` filter on right | Effectively `INNER JOIN` |

</details>

<details>
<summary><strong>Best Practice (9 rules)</strong> - Code quality and safety</summary>

| Rule | Detection |
|------|-----------|
| BP001 | `EXEC proc` without schema prefix |
| BP002 | `IF`/`ELSE` without `BEGIN...END` |
| BP005 | Procedure with `TRANSACTION` missing `SET XACT_ABORT ON` |
| BP008 | Statement missing semicolon terminator |
| BP011 | `DELETE`/`UPDATE` without `WHERE` |
| BP012 | `ROLLBACK` without `@@TRANCOUNT` check |
| BP013 | `WAITFOR DELAY` usage |
| BP018 | `FLOAT`/`REAL` for exact values |

</details>

<details>
<summary><strong>Security (1 rule)</strong></summary>

| Rule | Detection |
|------|-----------|
| SEC001 | `UPDATE`/`DELETE` without `WHERE` - affects all rows |

</details>

## Query History Backends

| Backend | Use Case |
|---------|----------|
| **JSON** (default) | Local file, optional AES-256 encryption, portable |
| **SQLite** | Local database, fast queries, good for large history |
| **SQL Server** | Shared team history via central table |

## Compatibility

| SSMS Version | Status |
|--------------|--------|
| SSMS 18.x | Supported |
| SSMS 19.x | Supported |
| SSMS 20.x | Supported |
| SSMS 22.x | Supported (SSMS 22.12 and newer: SqlPulse v0.1.310 or newer required) |

**Requirements:** Windows 10 or later, .NET Framework 4.8 (included with SSMS).

## Licensing

SqlPulse is **free** - every feature, for personal and commercial use alike. There is no paid tier, no
licence key and no activation step, and that is not going to change for the features shipped today.

The extension makes **no network calls**: nothing is sent anywhere, there is no account and no
telemetry, and it works fully offline. Your settings and query history stay on your machine.

> Earlier builds (0.1.298 and older) shipped a Free/Pro split whose free period was time-limited in
> code and would have expired on **2026-09-01**, silently reducing grid filtering, XLSX export and
> history retention. That tier is gone as of 0.1.299 - **please update if you are on an older build.**

## Troubleshooting

**Install fails with exit code 1012 ("version Invalid is not vsixV1, vsixV2, or vsixV3")**
- You are on SSMS 22.12 or newer with a SqlPulse installer older than v0.1.310. Download the latest installer from [Releases](https://github.com/IstvanSafar/SqlPulse/releases).

**Extension doesn't load after install**
- Restart SSMS completely (close all instances)
- Check `%LOCALAPPDATA%\SqlPulseTool\extension.log` for errors

**Filter toolbar doesn't appear**
- Execute a query first so a result grid is visible
- Right-click the result grid and select **Filter Grid...**

**Code Inspector shows no results**
- Ensure the active document contains valid T-SQL
- Click **Analyze** or switch to the SQL Inspector tool window

**Releases**

[GitHub Releases](https://github.com/IstvanSafar/SqlPulse/releases)


## Security & Privacy

- [Security policy](SECURITY.md) — what data leaves your machine (nothing)
- [Privacy policy](PRIVACY.md) — what is stored locally and what (if anything) is transmitted

## Support

- **Bug reports & feature requests:** [GitHub Issues](https://github.com/IstvanSafar/SqlPulse/issues)
- **Discussions:** [GitHub Discussions](https://github.com/IstvanSafar/SqlPulse/discussions)
- **Log file:** `%LOCALAPPDATA%\SqlPulseTool\extension.log` (attach when reporting issues)
