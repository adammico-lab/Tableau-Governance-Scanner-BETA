## Quick Start

### Prerequisites

- [Claude Desktop](https://claude.ai/download) with agent mode enabled
- [Tableau MCP](https://github.com/tableau/tableau-mcp) installed and authenticated
- Access to a Tableau Cloud or Tableau Server site (Site Admin or Explorer+ recommended for full coverage)

### Install

1. Clone or download this repository.
2. Copy the skill folder into your Claude skills directory.
3. Restart Claude Desktop.
4. Confirm Tableau MCP is connected (you should see your site's content when you ask Claude about it).

### Example Prompts

```
Audit my site — what needs attention?
```

```
Run a governance scan on the "Marketing Analytics" project using strict thresholds
```

```
What stale content do I have? Anything not updated in 90 days?
```

```
Give me a site health report as an Excel file
```

### What You Get

A prioritized governance report with: an overall health grade, domain scores (content freshness, naming hygiene, metadata coverage, certification status, usage patterns), quick wins you can fix today, and long-term recommendations. Available as in-chat markdown, .docx, .xlsx, or an interactive HTML control tower.
