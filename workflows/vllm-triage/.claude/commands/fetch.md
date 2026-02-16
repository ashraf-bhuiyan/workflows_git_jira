# /fetch - Fetch vLLM Bug Fixes

## Purpose

Fetch all bug fixes from the vLLM GitHub repository (https://github.com/vllm-project/vllm) that were closed after the v0.13 release.

## Prerequisites

- GitHub CLI (`gh`) installed and authenticated
- Internet connection to access GitHub API
- `artifacts/vllm-triage/` directory will be created if it doesn't exist

## Process

1. **Determine v0.13 Release Date**
   - Use `gh api repos/vllm-project/vllm/releases` to find v0.13 release date
   - Extract the `published_at` timestamp for v0.13
   - Store this date for filtering

2. **Fetch Closed Bug Issues**
   - Query GitHub for issues with label "bug" that were closed after v0.13
   - Use `gh issue list --repo vllm-project/vllm --state closed --label bug --limit 1000 --json number,title,labels,createdAt,closedAt,url,body`
   - Filter results to only include issues closed after v0.13 release date

3. **Fetch Associated Pull Requests**
   - For each bug issue, find the associated PR that fixed it
   - Use `gh pr list --repo vllm-project/vllm --state merged --search "fixes #<issue_number>"`
   - Extract PR number and link

4. **Save Raw Data**
   - Combine issue and PR information
   - Save to `artifacts/vllm-triage/bugfixes-raw.json`
   - Include fields: issue number, title, labels, created date, closed date, PR number, PR link, body

5. **Display Summary**
   - Report total number of bug fixes found
   - Show date range (v0.13 release date to today)
   - Display example of first few bugs

## Output

- `artifacts/vllm-triage/bugfixes-raw.json` - Raw JSON data of all fetched bug fixes
- Console output with summary statistics

## Example

```
Fetched 247 bug fixes from vLLM repository
Date range: 2024-08-15 (v0.13 release) to 2025-02-15
Saved raw data to artifacts/vllm-triage/bugfixes-raw.json

Sample bugs:
- #1234: Fix memory leak in KV cache
- #1235: Resolve CUDA OOM in multi-GPU setup
- #1236: Fix incorrect output tokens with certain models
...
```

## Next Steps

After fetching, run `/analyze` to prioritize the bug fixes.
