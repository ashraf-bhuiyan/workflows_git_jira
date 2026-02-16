# vLLM Bug Triage to JIRA Workflow

A specialized workflow for analyzing vLLM GitHub repository bug fixes since v0.13, prioritizing them, generating CSV reports, and creating JIRA issues under the INFERENG-4646 initiative.

## Overview

This workflow helps the Inference Engineering team at Red Hat:

1. **Fetch** bug fixes from vLLM GitHub repository since v0.13 release
2. **Analyze** and prioritize bug fixes based on impact, severity, and relevance
3. **Generate** a CSV report with detailed information
4. **Create** JIRA issues linked to the parent initiative INFERENG-4646

## Quick Start

### Prerequisites

- **GitHub CLI**: `gh` installed and authenticated
  ```bash
  gh auth login
  ```

- **MCP Atlassian**: Configured in `~/.claude/settings.json`
  - See [JIRA_SETUP.md](JIRA_SETUP.md) for configuration details

- **JIRA Access**: Permissions to create issues in INFERENG project
  - Verify access to: https://issues.redhat.com/browse/INFERENG-4646

### Running the Workflow

1. **Load the workflow in ACP**
   - Select "vLLM Bug Triage to JIRA" from workflows list

2. **Run commands in sequence:**
   ```
   /fetch
   /analyze
   /generate-csv
   /create-jira
   ```

   Or simply say:
   ```
   Start the triage process for vLLM bug fixes
   ```

3. **Review outputs** in `artifacts/vllm-triage/`:
   - `vllm-bugfixes.csv` - Prioritized bug fix list
   - `analysis-summary.md` - Analysis summary
   - `jira-issues.md` - Created JIRA issue links

## Workflow Commands

### /fetch - Fetch Bug Fixes

Fetches all bug fixes from vLLM repository that were closed after v0.13 release.

**Process:**
1. Determines v0.13 release date from GitHub
2. Fetches closed issues with "bug" label
3. Finds associated pull requests
4. Saves raw data to JSON

**Output:**
- `artifacts/vllm-triage/bugfixes-raw.json`

### /analyze - Analyze and Prioritize

Analyzes each bug fix and assigns priority based on impact and severity.

**Priority Levels:**
- **Critical**: Security, crashes, data corruption, major performance regressions
- **High**: Incorrect results, broken core features, significant performance issues
- **Medium**: Minor incorrect behavior, moderate issues
- **Low**: Edge cases, cosmetic issues, minor inconveniences

**Output:**
- `artifacts/vllm-triage/bugfixes-analyzed.json`
- `artifacts/vllm-triage/analysis-summary.md`

### /generate-csv - Generate CSV Report

Creates a CSV file with all prioritized bug fixes.

**CSV Columns:**
- Priority
- Issue Number
- Title
- Labels
- Created Date
- Closed Date
- PR Link
- Short Description

**Output:**
- `artifacts/vllm-triage/vllm-bugfixes.csv`

### /create-jira - Create JIRA Issues

Creates JIRA issues in the INFERENG project, linked to INFERENG-4646.

**Process:**
1. Verifies access to INFERENG-4646
2. Creates test issues for approval
3. Bulk creates approved issues
4. Links all issues to parent initiative

**Output:**
- `artifacts/vllm-triage/jira-issues.md` - Summary with links
- `artifacts/vllm-triage/jira-mapping.json` - GitHub to JIRA mapping

## Files and Templates

```
workflows/vllm-triage/
├── .ambient/
│   └── ambient.json                    # Workflow configuration
├── .claude/
│   └── commands/
│       ├── fetch.md                    # /fetch command
│       ├── analyze.md                  # /analyze command
│       ├── generate-csv.md             # /generate-csv command
│       └── create-jira.md              # /create-jira command
├── templates/
│   ├── bugfix-template.csv             # CSV format example
│   └── jira-description-template.md    # JIRA description template
├── JIRA_SETUP.md                       # JIRA configuration guide
└── README.md                           # This file
```

## Priority Classification

### Critical Priority

Examples:
- CVE/security vulnerabilities
- Crash on startup or common operations
- Data corruption or loss
- Major performance regression (>50% slower)
- Broken multi-GPU functionality

### High Priority

Examples:
- Incorrect inference outputs
- Memory leaks in production scenarios
- Compatibility issues with popular models
- Significant performance issues (20-50% regression)
- Broken distributed inference features

### Medium Priority

Examples:
- Minor incorrect behavior in edge cases
- Moderate performance impact (5-20% regression)
- Usability issues in common workflows
- Documentation improvements
- Compatibility with less common configurations

### Low Priority

Examples:
- Cosmetic issues
- Edge case bugs with workarounds
- Minor performance improvements (<5%)
- Development/testing tool issues
- Deprecation warnings

## JIRA Integration

### Parent Initiative

All created JIRA issues are linked to:
- **INFERENG-4646**: Parent initiative for vLLM bug fix tracking
- **URL**: https://issues.redhat.com/browse/INFERENG-4646

### Issue Format

**Summary:** `[vLLM] {Original Issue Title}`

**Description:**
```
Bug fix from vLLM upstream repository.

GitHub Issue: #{issue_number}
GitHub PR: {pr_link}
Priority: {priority}
Labels: {labels}
Closed: {closed_date}

{short_description}

Original issue: https://github.com/vllm-project/vllm/issues/{issue_number}
```

**Labels:** `vllm`, `upstream`, `bug-fix`, `triage`

**Priority:** Mapped from CSV priority (Critical → Highest, etc.)

### Testing Before Bulk Creation

The workflow creates 2-3 test issues first and asks for approval before bulk creation. This allows you to:

1. Verify JIRA issue format
2. Confirm parent linking works
3. Check permissions
4. Approve or adjust before creating all issues

## Outputs

All outputs are saved to `artifacts/vllm-triage/`:

| File | Description |
|------|-------------|
| `bugfixes-raw.json` | Raw GitHub data |
| `bugfixes-analyzed.json` | Analyzed and prioritized data |
| `vllm-bugfixes.csv` | **CSV report (main deliverable)** |
| `analysis-summary.md` | Summary statistics and insights |
| `jira-issues.md` | **JIRA issue links and summary** |
| `jira-mapping.json` | GitHub to JIRA mapping |
| `jira-failures.json` | Any failed JIRA creations |

## Example Usage

```
You: Start the triage process for vLLM bug fixes

Claude: Starting vLLM bug triage workflow...

        [/fetch] Fetching bug fixes from vLLM repository...
        ✓ Found v0.13 release date: 2024-08-15
        ✓ Fetched 247 closed bug issues
        ✓ Saved to artifacts/vllm-triage/bugfixes-raw.json

        [/analyze] Analyzing and prioritizing bug fixes...
        ✓ Analyzed 247 bugs
        ✓ Priority breakdown:
          - Critical: 12
          - High: 34
          - Medium: 156
          - Low: 45
        ✓ Saved to artifacts/vllm-triage/analysis-summary.md

        [/generate-csv] Generating CSV report...
        ✓ Created vllm-bugfixes.csv with 247 entries
        ✓ CSV ready for review

        [/create-jira] Creating JIRA issues...
        ✓ Verified access to INFERENG-4646
        ✓ Creating 3 test issues first...

        Test issues created:
        - INFERENG-5001: [vLLM] Fix CUDA OOM in multi-GPU setup
        - INFERENG-5002: [vLLM] Incorrect output with Llama 3
        - INFERENG-5003: [vLLM] Memory leak in KV cache

        Review these issues in JIRA. Should I continue with bulk creation?

You: Yes, create all Critical and High priority issues

Claude: ✓ Creating 46 JIRA issues (12 Critical + 34 High)...
        ✓ All issues created successfully
        ✓ Summary saved to artifacts/vllm-triage/jira-issues.md

        Workflow complete!
        - CSV: artifacts/vllm-triage/vllm-bugfixes.csv
        - JIRA: artifacts/vllm-triage/jira-issues.md
```

## Customization

### Adjust Priority Criteria

Edit `.ambient/ambient.json` systemPrompt or command files to change how bugs are prioritized.

### Change CSV Format

Modify `templates/bugfix-template.csv` and `/generate-csv` command to add/remove columns.

### Customize JIRA Format

Edit `templates/jira-description-template.md` to change JIRA issue description format.

### Filter Bug Fixes

Modify `/fetch` command to add additional filters (e.g., specific labels, date ranges).

## Troubleshooting

### GitHub CLI Issues

```bash
# Verify gh is installed and authenticated
gh auth status

# Test repository access
gh repo view vllm-project/vllm
```

### MCP Atlassian Not Connected

See [JIRA_SETUP.md](JIRA_SETUP.md) for troubleshooting MCP connection issues.

### JIRA Permission Errors

1. Verify you can access INFERENG-4646 in your browser
2. Try creating a test issue manually in JIRA UI
3. Contact JIRA admin if permission issues persist

### Rate Limiting

The workflow includes automatic rate limiting (1-2 seconds between requests). If you still hit limits, consider:

- Creating issues in smaller batches
- Waiting a few minutes before retrying
- Using JIRA bulk import instead

## Support

For issues or questions:

1. Review this README and [JIRA_SETUP.md](JIRA_SETUP.md)
2. Check command files in `.claude/commands/` for details
3. Open an issue at https://github.com/ambient-code/workflows

## License

MIT
