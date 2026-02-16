# /generate-csv - Generate CSV Report

## Purpose

Generate a CSV file with all prioritized bug fixes in a format ready for review and JIRA import.

## Prerequisites

- `/analyze` command must have been run successfully
- `artifacts/vllm-triage/bugfixes-analyzed.json` must exist

## Process

1. **Load Analyzed Data**
   - Read `artifacts/vllm-triage/bugfixes-analyzed.json`
   - Verify data structure and completeness

2. **Create CSV File**
   Generate CSV with the following columns:

   | Column | Description | Example |
   |--------|-------------|---------|
   | Priority | Critical/High/Medium/Low | Critical |
   | Issue Number | GitHub issue number | #1234 |
   | Title | Issue title | Fix memory leak in KV cache |
   | Labels | Comma-separated GitHub labels | bug, performance, multi-gpu |
   | Created Date | Issue creation date | 2024-09-01 |
   | Closed Date | Issue close date | 2024-09-15 |
   | PR Link | Link to fixing PR | https://github.com/vllm-project/vllm/pull/1235 |
   | Short Description | 1-2 sentence summary | Memory leak when using KV cache with long sequences. Fixed by properly releasing GPU memory after batch processing. |

3. **Format CSV Properly**
   - Use proper CSV escaping for commas in descriptions
   - Quote fields containing newlines or special characters
   - Use UTF-8 encoding
   - Include header row
   - Sort by priority (Critical first)

4. **Save CSV File**
   - Write to `artifacts/vllm-triage/vllm-bugfixes.csv`
   - Ensure proper line endings (Unix-style)

5. **Generate Statistics**
   Add summary at the end of analysis-summary.md:
   - Total bugs in CSV
   - Breakdown by priority
   - CSV file location
   - Next steps for JIRA creation

## Output

- `artifacts/vllm-triage/vllm-bugfixes.csv` - CSV report ready for review
- Updated `artifacts/vllm-triage/analysis-summary.md` with CSV stats

## Example CSV Content

```csv
Priority,Issue Number,Title,Labels,Created Date,Closed Date,PR Link,Short Description
Critical,#1234,Fix CUDA OOM in multi-GPU setup,"bug,multi-gpu,critical",2024-09-01,2024-09-05,https://github.com/vllm-project/vllm/pull/1235,"CUDA out of memory errors when using multiple GPUs with large models. Fixed memory allocation strategy."
High,#1245,Incorrect output with Llama 3,"bug,model-compatibility",2024-09-10,2024-09-18,https://github.com/vllm-project/vllm/pull/1246,"Llama 3 models producing incorrect tokens due to tokenizer config. Updated tokenizer initialization."
Medium,#1256,Performance regression in batch processing,"bug,performance",2024-09-15,2024-09-22,https://github.com/vllm-project/vllm/pull/1257,"20% slowdown in batch processing introduced in v0.12. Optimized attention kernel."
```

## Validation

Before completing:
- Verify CSV has correct number of rows (header + bug count)
- Check that all priorities are valid (Critical/High/Medium/Low)
- Ensure no missing required fields
- Confirm dates are in YYYY-MM-DD format
- Validate URLs are complete

## Next Steps

After generating CSV:
1. Review the CSV file manually
2. Run `/create-jira` to create JIRA issues from the prioritized list
