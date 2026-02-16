# Step-by-Step Guide: Testing vLLM Triage Workflow in ACP

This guide walks you through loading and testing the vLLM Bug Triage workflow in the Ambient Code Platform (ACP).

## Prerequisites

Before you begin, ensure you have:

- ✅ Access to ACP (Ambient Code Platform)
- ✅ GitHub CLI (`gh`) installed and authenticated
- ✅ MCP Atlassian configured (see [JIRA_SETUP.md](JIRA_SETUP.md))
- ✅ Access to JIRA INFERENG project

## Part 1: Load the Workflow in ACP

### Step 1: Open ACP

1. Open your web browser
2. Navigate to the Ambient Code Platform URL
3. Log in with your credentials

### Step 2: Access Custom Workflow

1. Look for the **Workflows panel** (usually on the left sidebar)
2. At the top or bottom of the workflows list, find **"Custom Workflow..."** button
3. Click **"Custom Workflow..."**

   ```
   ┌─────────────────────────┐
   │ Workflows               │
   ├─────────────────────────┤
   │ • Triage Backlog        │
   │ • Bug Fix Workflow      │
   │ • Spec Kit              │
   │ • PRD/RFE Workflow      │
   ├─────────────────────────┤
   │ [Custom Workflow...]    │ ← Click here
   └─────────────────────────┘
   ```

### Step 3: Configure Custom Workflow

A dialog will appear with three input fields. Fill them in **exactly** as shown:

**Field 1 - Repository URL:**
```
https://github.com/ashraf-bhuiyan/workflows_git_jira
```

**Field 2 - Branch:**
```
ashraf_github_triage_jira
```

**Field 3 - Path:**
```
workflows/vllm-triage
```

### Step 4: Load the Workflow

1. Double-check all three fields are correct
2. Click **"Load"** or **"Apply"** button
3. Wait for ACP to fetch the workflow from GitHub (~5-10 seconds)

### Step 5: Verify Workflow Loaded

You should see the startup prompt:

```
Welcome to the vLLM Bug Triage to JIRA Workflow!

This workflow helps you:
1. Fetch bug fixes from vLLM GitHub repository since v0.13 release
2. Analyze and prioritize them based on impact and severity
3. Generate a CSV report with detailed information
4. Create JIRA issues under the INFERENG-4646 initiative

**WORKFLOW PHASES:**

1. /fetch - Fetch all bug fixes from vLLM repo since v0.13
2. /analyze - Analyze and prioritize the bug fixes
3. /generate-csv - Create CSV report with prioritized list
4. /create-jira - Create JIRA issues linked to INFERENG-4646

...
```

✅ **Success!** Your workflow is now loaded.

---

## Part 2: Test Phase 1 - Fetch Bug Fixes

### Step 6: Run /fetch Command

1. In the chat input, type:
   ```
   /fetch
   ```

2. Press Enter

### Step 7: Watch the Fetch Process

Claude will:

1. **Determine v0.13 release date**
   ```
   Checking vLLM releases to find v0.13...
   ✓ Found v0.13 release date: 2024-08-15
   ```

2. **Fetch closed bug issues**
   ```
   Fetching issues with label 'bug' closed after 2024-08-15...
   ```
   This may take 30-60 seconds depending on the number of issues.

3. **Fetch associated pull requests**
   ```
   Finding PRs that fixed these issues...
   ```

4. **Save raw data**
   ```
   ✓ Saved 247 bug fixes to artifacts/vllm-triage/bugfixes-raw.json
   ```

### Step 8: Verify Fetch Output

You should see output like:

```
Fetched 247 bug fixes from vLLM repository
Date range: 2024-08-15 (v0.13 release) to 2025-02-15
Saved raw data to artifacts/vllm-triage/bugfixes-raw.json

Sample bugs:
- #1234: Fix memory leak in KV cache
- #1235: Resolve CUDA OOM in multi-GPU setup
- #1236: Fix incorrect output tokens with certain models
...

Next: Run /analyze to prioritize these bug fixes
```

✅ **Phase 1 Complete!** Bug fixes have been fetched.

---

## Part 3: Test Phase 2 - Analyze Bug Fixes

### Step 9: Run /analyze Command

1. In the chat input, type:
   ```
   /analyze
   ```

2. Press Enter

### Step 10: Watch the Analysis Process

Claude will:

1. **Load raw bug data**
   ```
   Reading bugfixes-raw.json...
   Found 247 bug fixes to analyze
   ```

2. **Analyze each bug** (this may take 1-2 minutes)
   ```
   Analyzing bug fixes...
   - Evaluating impact and severity
   - Determining relevance to Inference Engineering
   - Assigning priorities
   ```

3. **Sort by priority**
   ```
   Sorting by priority: Critical → High → Medium → Low
   ```

4. **Generate analysis summary**
   ```
   ✓ Analysis complete
   ✓ Saved to artifacts/vllm-triage/bugfixes-analyzed.json
   ✓ Summary saved to artifacts/vllm-triage/analysis-summary.md
   ```

### Step 11: Review Analysis Summary

Claude will display a summary like:

```
Analysis Complete!

Total bugs analyzed: 247

Priority Breakdown:
- Critical: 12 bugs (security, crashes, data corruption)
- High: 34 bugs (incorrect results, major features broken)
- Medium: 156 bugs (minor incorrect behavior, moderate issues)
- Low: 45 bugs (edge cases, cosmetic issues)

Top Critical Issues:
1. #1234 - CUDA OOM in multi-GPU setup
2. #1245 - Incorrect output with Llama 3 models
3. #1256 - Memory leak in long-running inference
...

Next: Run /generate-csv to create the CSV report
```

✅ **Phase 2 Complete!** Bug fixes have been analyzed and prioritized.

---

## Part 4: Test Phase 3 - Generate CSV Report

### Step 12: Run /generate-csv Command

1. In the chat input, type:
   ```
   /generate-csv
   ```

2. Press Enter

### Step 13: Watch CSV Generation

Claude will:

1. **Load analyzed data**
   ```
   Loading bugfixes-analyzed.json...
   ```

2. **Create CSV file**
   ```
   Generating CSV with columns:
   - Priority
   - Issue Number
   - Title
   - Labels
   - Created Date
   - Closed Date
   - PR Link
   - Short Description
   ```

3. **Format and save**
   ```
   ✓ CSV generated: artifacts/vllm-triage/vllm-bugfixes.csv
   ✓ 247 bug fixes exported
   ```

### Step 14: Download and Review CSV

1. Claude will provide a way to download or view the CSV
2. Open the CSV file (it should look like this):

   ```csv
   Priority,Issue Number,Title,Labels,Created Date,Closed Date,PR Link,Short Description
   Critical,#1234,Fix CUDA OOM in multi-GPU setup,"bug,multi-gpu",2024-09-01,2024-09-05,https://github.com/vllm-project/vllm/pull/1235,"CUDA out of memory errors when using multiple GPUs..."
   High,#1245,Incorrect output with Llama 3,"bug,model",2024-09-10,2024-09-18,https://github.com/vllm-project/vllm/pull/1246,"Llama 3 models producing incorrect tokens..."
   ...
   ```

3. **Review the CSV** to ensure:
   - ✅ All columns are present
   - ✅ Priorities are correct (Critical/High/Medium/Low)
   - ✅ Dates are in YYYY-MM-DD format
   - ✅ Descriptions are concise and clear

✅ **Phase 3 Complete!** CSV report has been generated.

---

## Part 5: Test Phase 4 - Create JIRA Issues

### Step 15: Verify JIRA Access (IMPORTANT!)

Before creating JIRA issues, verify your setup:

1. Check that MCP Atlassian is connected:
   ```
   Can you verify access to INFERENG-4646?
   ```

2. Claude should respond:
   ```
   ✓ MCP Atlassian connected
   ✓ Access to INFERENG-4646 confirmed
   ✓ Project: INFERENG
   ✓ Issue type available: Task
   ```

If MCP is not connected, see [JIRA_SETUP.md](JIRA_SETUP.md) for troubleshooting.

### Step 16: Run /create-jira Command

1. In the chat input, type:
   ```
   /create-jira
   ```

2. Press Enter

### Step 17: Review Test Issues (IMPORTANT!)

Claude will **create 2-3 test issues first**:

```
Creating test issues first for your review...

Test issues created:
1. INFERENG-5001: [vLLM] Fix CUDA OOM in multi-GPU setup
   https://issues.redhat.com/browse/INFERENG-5001

2. INFERENG-5002: [vLLM] Incorrect output with Llama 3
   https://issues.redhat.com/browse/INFERENG-5002

3. INFERENG-5003: [vLLM] Memory leak in KV cache
   https://issues.redhat.com/browse/INFERENG-5003

Please review these issues in JIRA:
- Check the description format
- Verify parent link to INFERENG-4646
- Confirm priority mapping is correct

Should I continue with bulk creation?
```

### Step 18: Review Test Issues in JIRA

1. **Open each test issue link** in your browser
2. **Verify the following:**
   - ✅ Summary format: `[vLLM] {Title}`
   - ✅ Description includes GitHub issue and PR links
   - ✅ Priority is mapped correctly
   - ✅ Linked to parent initiative INFERENG-4646
   - ✅ Labels include: vllm, upstream, bug-fix, triage

3. **Check the parent link:**
   - Go to https://issues.redhat.com/browse/INFERENG-4646
   - Verify the test issues appear as sub-tasks or linked issues

### Step 19: Approve or Adjust

**Option A: Approve bulk creation**
```
Yes, create all Critical and High priority issues
```

**Option B: Create only critical issues**
```
Create only Critical priority issues for now
```

**Option C: Stop and adjust**
```
Stop. I need to adjust the JIRA description format first.
```

### Step 20: Watch Bulk Creation (If Approved)

If you approve, Claude will:

1. **Create issues in batches**
   ```
   Creating JIRA issues...
   Progress: 10/46 (Critical and High priority)
   ```

2. **Handle rate limiting**
   ```
   Rate limit: waiting 2 seconds between requests...
   ```

3. **Save results**
   ```
   ✓ Created 46 JIRA issues
   ✓ Summary saved to artifacts/vllm-triage/jira-issues.md
   ✓ Mapping saved to artifacts/vllm-triage/jira-mapping.json
   ```

### Step 21: Review JIRA Summary

Claude will provide a summary:

```
JIRA Issues Created Successfully!

Total: 46 issues
- Critical: 12 issues
- High: 34 issues

Summary: artifacts/vllm-triage/jira-issues.md

All issues linked to: https://issues.redhat.com/browse/INFERENG-4646

Sample created issues:
- INFERENG-5001: [vLLM] Fix CUDA OOM in multi-GPU setup
- INFERENG-5002: [vLLM] Incorrect output with Llama 3
- INFERENG-5003: [vLLM] Memory leak in KV cache
...

View all issues in JIRA or check the summary file for complete list.
```

✅ **Phase 4 Complete!** JIRA issues have been created.

---

## Part 6: Verify Complete Workflow

### Step 22: Check All Outputs

In your file explorer or via Claude, verify these files exist:

```
artifacts/vllm-triage/
├── bugfixes-raw.json          ✓ Raw GitHub data
├── bugfixes-analyzed.json     ✓ Analyzed and prioritized data
├── vllm-bugfixes.csv          ✓ CSV report (main deliverable)
├── analysis-summary.md        ✓ Summary statistics
├── jira-issues.md             ✓ JIRA issue links and summary
├── jira-mapping.json          ✓ GitHub to JIRA mapping
└── jira-failures.json         (Only if there were failures)
```

### Step 23: Final Verification in JIRA

1. Go to https://issues.redhat.com/browse/INFERENG-4646
2. Verify all created issues are listed as sub-tasks or linked
3. Review a few issues to ensure quality
4. Check that priorities are appropriate

### Step 24: Download Deliverables

Download the key deliverables:

1. **vllm-bugfixes.csv** - Share with team for review
2. **jira-issues.md** - Summary of created JIRA issues
3. **analysis-summary.md** - Analysis insights

---

## Troubleshooting

### Issue: Workflow doesn't load

**Solution:**
1. Verify repository URL is correct
2. Check branch name matches exactly: `ashraf_github_triage_jira`
3. Ensure path is: `workflows/vllm-triage`
4. Try refreshing the browser

### Issue: /fetch fails with GitHub API error

**Solution:**
1. Verify `gh` CLI is authenticated: `gh auth status`
2. Check repository access: `gh repo view vllm-project/vllm`
3. Try running with explicit repo: `/fetch from vllm-project/vllm`

### Issue: MCP Atlassian tools not available

**Solution:**
1. Restart Claude Code to reconnect MCP servers
2. Check `~/.claude/settings.json` configuration
3. Test: `uvx mcp-atlassian --help`
4. See [JIRA_SETUP.md](JIRA_SETUP.md) for detailed troubleshooting

### Issue: JIRA permission errors

**Solution:**
1. Verify access to INFERENG project in browser
2. Try creating a test issue manually in JIRA UI
3. Check API token is valid and not expired
4. Contact JIRA admin for permissions

### Issue: Rate limiting

**Solution:**
1. Wait a few minutes
2. Create issues in smaller batches
3. The workflow includes automatic delays (1-2 seconds)

---

## Tips for Success

1. **Start small**: Test with /fetch first, review results before proceeding
2. **Review at each phase**: Don't rush through all commands at once
3. **Test JIRA first**: Create 2-3 test issues before bulk creation
4. **Save the CSV**: This is your main deliverable - review it carefully
5. **Document issues**: If you find bugs in the workflow, note them for improvement

---

## Alternative: Run All Phases at Once

If you're confident, you can run all phases in one go:

```
Start the triage process for vLLM bug fixes
```

Claude will:
1. Run /fetch
2. Run /analyze
3. Run /generate-csv
4. Run /create-jira (with approval step)

This is faster but gives you less control over each phase.

---

## Next Steps After Testing

1. **Review the CSV** with your team
2. **Update INFERENG-4646** with progress notes
3. **Share JIRA issue links** with stakeholders
4. **Provide feedback** on the workflow for improvements
5. **Run again** for future vLLM releases (just update v0.13 to new version)

---

## Success Criteria

You'll know the test was successful if:

✅ All 4 commands complete without errors
✅ CSV file contains prioritized bug fixes with all columns
✅ JIRA issues are created and linked to INFERENG-4646
✅ Each JIRA issue has proper format and metadata
✅ Test issues can be reviewed before bulk creation

---

## Support

If you encounter issues:

1. Check this guide's troubleshooting section
2. Review [JIRA_SETUP.md](JIRA_SETUP.md) for JIRA-specific issues
3. Check command files in `.claude/commands/` for detailed documentation
4. Ask Claude for help with specific errors

Happy testing! 🚀
