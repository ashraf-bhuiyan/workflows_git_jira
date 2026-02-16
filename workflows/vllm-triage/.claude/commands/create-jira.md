# /create-jira - Create JIRA Issues

## Purpose

Create JIRA issues in the INFERENG project, linked to the parent initiative INFERENG-4646, based on the prioritized bug fix list.

## Prerequisites

- `/generate-csv` command must have been run successfully
- `artifacts/vllm-triage/vllm-bugfixes.csv` must exist
- MCP Atlassian server must be configured and connected
- User must have permission to create issues in INFERENG project
- Verify access to parent initiative: https://issues.redhat.com/browse/INFERENG-4646

## Process

1. **Verify JIRA Access**
   - Use `mcp__mcp-atlassian__jira_get_issue` to verify access to INFERENG-4646
   - Confirm the issue exists and is accessible
   - Extract project key (should be "INFERENG")

2. **Determine Issue Type**
   - Use `mcp__mcp-atlassian__jira_search_fields` to check available issue types
   - Prefer "Task" for tracking bug fixes from vLLM
   - Fallback to "Bug" if Task is not available

3. **Prepare JIRA Issue Data**
   For each bug in the CSV (or top N if too many):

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

   **Priority Mapping:**
   - Critical → Highest
   - High → High
   - Medium → Medium
   - Low → Low

4. **Create Issues Strategically**

   **Option A: Test First (Recommended)**
   - Create 2-3 test issues first
   - Review them in JIRA
   - Ask user for approval before bulk creation

   **Option B: Batch Create**
   - If approved, create all issues
   - Use rate limiting (1-2 per second)
   - Handle errors gracefully

5. **Link to Parent Initiative**
   - Use `additional_fields` parameter with `{'parent': 'INFERENG-4646'}`
   - This creates a parent-child relationship
   - If parent linking fails, try creating a standard issue link instead

6. **Track Created Issues**
   - Maintain a list of created JIRA keys
   - Map each JIRA key back to the original GitHub issue
   - Save mapping to `artifacts/vllm-triage/jira-issues.md`

7. **Generate Summary Report**
   Create `artifacts/vllm-triage/jira-issues.md` with:
   - Total issues created
   - List of JIRA keys with links
   - Mapping table: Priority | GitHub Issue | JIRA Key | Link
   - Any errors or failures
   - Link to parent initiative

## Output

- `artifacts/vllm-triage/jira-issues.md` - Summary of created JIRA issues with links
- `artifacts/vllm-triage/jira-mapping.json` - JSON mapping of GitHub issues to JIRA keys

## Example JIRA Issue

**Summary:** `[vLLM] Fix CUDA OOM in multi-GPU setup`

**Description:**
```
Bug fix from vLLM upstream repository.

GitHub Issue: #1234
GitHub PR: https://github.com/vllm-project/vllm/pull/1235
Priority: Critical
Labels: bug, multi-gpu, critical
Closed: 2024-09-05

CUDA out of memory errors when using multiple GPUs with large models. Fixed memory allocation strategy to properly distribute model weights across GPUs and manage KV cache more efficiently.

Original issue: https://github.com/vllm-project/vllm/issues/1234
```

**Fields:**
- Project: INFERENG
- Issue Type: Task
- Priority: Highest
- Parent: INFERENG-4646
- Labels: vllm, upstream, bug-fix

## Error Handling

If JIRA creation fails:
- Log the error
- Continue with next issue
- Report all failures in summary
- Save failed issues to `artifacts/vllm-triage/jira-failures.json`

Common issues:
- Permission denied → Check user permissions in INFERENG project
- Invalid parent → Verify INFERENG-4646 exists and accepts sub-tasks
- Rate limiting → Add delays between requests
- Invalid issue type → Use alternative issue type

## Recommendations

1. **Start Small**: Create 2-3 test issues first
2. **Get Approval**: Show the user the test issues before bulk creation
3. **Prioritize**: Consider creating only Critical/High priority issues first
4. **Set Limits**: Ask user if there's a maximum number of issues to create
5. **Add Labels**: Use labels like "vllm", "upstream", "triage" for tracking

## Next Steps

After creating JIRA issues:
1. Review the created issues in JIRA
2. Share the summary report with stakeholders
3. Update INFERENG-4646 with progress
