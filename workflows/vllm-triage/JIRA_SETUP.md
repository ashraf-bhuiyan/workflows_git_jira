# JIRA Setup Instructions

This workflow uses MCP Atlassian to create JIRA issues in the Red Hat JIRA instance.

## Prerequisites

### 1. MCP Atlassian Configuration

Your MCP Atlassian server should already be configured in `~/.claude/settings.json` with:

```json
{
  "mcpServers": {
    "mcp-atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "JIRA_URL": "https://redhat.atlassian.net",
        "JIRA_USERNAME": "mbhuiyan@redhat.com",
        "JIRA_API_TOKEN": "<your-api-token>",
        "CONFLUENCE_URL": "https://redhat.atlassian.net/wiki"
      }
    }
  }
}
```

### 2. Verify JIRA Access

Before running the workflow, verify you have access to:

- **Project:** INFERENG (Inference Engineering)
- **Parent Initiative:** INFERENG-4646
- **Permissions:** Create issues, link issues

You can verify by visiting: https://issues.redhat.com/browse/INFERENG-4646

## Parent Initiative Details

**Initiative:** INFERENG-4646
**Title:** (Will be determined when accessed)
**Type:** Epic or Initiative
**Purpose:** Tracking vLLM bug fixes for evaluation and potential backporting

## JIRA Issue Configuration

### Project Key
- **INFERENG** - Inference Engineering project

### Issue Type
- Preferred: **Task**
- Alternative: **Bug** (if Task is not available)

### Priority Mapping

| CSV Priority | JIRA Priority |
|--------------|---------------|
| Critical     | Highest       |
| High         | High          |
| Medium       | Medium        |
| Low          | Low           |

### Labels
All created issues will include:
- `vllm` - Indicates vLLM upstream project
- `upstream` - Indicates upstream bug fix
- `bug-fix` - Indicates this is a bug fix
- `triage` - Indicates triaged issue

### Parent Linking

Issues will be linked to INFERENG-4646 using one of these methods:

1. **Parent field** (preferred): `{'parent': 'INFERENG-4646'}`
2. **Issue link**: Create standard issue link if parent field is not available

## Troubleshooting

### MCP Server Not Connected

If you see errors about missing MCP tools:

1. Restart Claude Code to reconnect MCP servers
2. Verify `uvx` is installed: `command -v uvx`
3. Test MCP Atlassian: `uvx mcp-atlassian --help`
4. Check `~/.claude/settings.json` configuration

### Permission Errors

If you get permission errors when creating issues:

1. Verify your JIRA account has "Create Issues" permission in INFERENG project
2. Check that INFERENG-4646 exists and is accessible
3. Verify your API token is valid and not expired
4. Try creating a test issue manually in JIRA UI first

### Parent Linking Fails

If parent linking fails:

1. Verify INFERENG-4646 is an Epic or accepts sub-tasks
2. Try using issue links instead of parent field
3. Check issue type compatibility (some types can't be children)

### Rate Limiting

If you hit rate limits:

1. The workflow includes delays between requests (1-2 seconds)
2. Consider creating issues in smaller batches
3. Wait a few minutes before retrying

## Testing the Integration

Before running the full workflow, test JIRA integration:

```
# Get the parent issue
Use mcp__mcp-atlassian__jira_get_issue with issue_key: INFERENG-4646

# Search for available fields
Use mcp__mcp-atlassian__jira_search_fields with keyword: "parent"

# Create a test issue
Use mcp__mcp-atlassian__jira_create_issue with:
- project_key: INFERENG
- summary: [TEST] vLLM Bug Fix Test
- issue_type: Task
- description: Test issue, please delete
```

If the test succeeds, you're ready to run the full workflow!

## Workflow Usage

1. Run `/fetch` to get bug fixes from GitHub
2. Run `/analyze` to prioritize them
3. Run `/generate-csv` to create the CSV report
4. Review the CSV file
5. Run `/create-jira` to create JIRA issues (will create 2-3 test issues first for approval)

## Support

For JIRA-related issues:
- Check Red Hat JIRA documentation
- Contact JIRA administrators for permission issues
- Review MCP Atlassian documentation: https://github.com/rishikavikondala/mcp-atlassian
