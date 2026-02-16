# /analyze - Analyze and Prioritize Bug Fixes

## Purpose

Analyze the fetched bug fixes and assign priority levels based on impact, severity, and relevance to Red Hat's Inference Engineering team.

## Prerequisites

- `/fetch` command must have been run successfully
- `artifacts/vllm-triage/bugfixes-raw.json` must exist

## Process

1. **Load Raw Bug Fix Data**
   - Read `artifacts/vllm-triage/bugfixes-raw.json`
   - Parse issue details, labels, descriptions

2. **Analyze Each Bug Fix**
   For each bug, evaluate:

   **Impact Assessment:**
   - Core functionality (inference, model loading, tokenization): High impact
   - Performance/scalability: Medium-High impact
   - Edge cases, specific configurations: Low-Medium impact

   **Severity Classification:**
   - Crashes, data corruption, security: Critical
   - Incorrect results, major feature broken: High
   - Performance degradation, usability issues: Medium
   - Minor issues, cosmetic problems: Low

   **Relevance to Inference Engineering:**
   - Multi-GPU, distributed inference: High relevance
   - Model compatibility, quantization: High relevance
   - Deployment, serving features: Medium relevance
   - Development tools, testing: Low relevance

3. **Assign Priority**
   Combine the above factors to assign one of:
   - **Critical**: Security, crashes, data corruption, major perf regression
   - **High**: Incorrect results, broken core features, significant perf issues
   - **Medium**: Minor incorrect behavior, moderate issues
   - **Low**: Edge cases, cosmetic, minor inconveniences

4. **Extract Key Information**
   For each bug, create a structured record:
   - Priority (Critical/High/Medium/Low)
   - Issue Number
   - Title
   - Labels (comma-separated)
   - Created Date
   - Closed Date
   - PR Link(s)
   - Short Description (1-2 sentences summarizing the bug and fix)

5. **Sort by Priority**
   - Order: Critical → High → Medium → Low
   - Within each priority, sort by closed date (most recent first)

6. **Generate Analysis Summary**
   Create `artifacts/vllm-triage/analysis-summary.md` with:
   - Total bugs analyzed
   - Breakdown by priority (counts)
   - Top 10 critical/high priority bugs
   - Notable patterns or clusters
   - Recommendations for JIRA issue creation

## Output

- `artifacts/vllm-triage/bugfixes-analyzed.json` - Analyzed and prioritized bug data
- `artifacts/vllm-triage/analysis-summary.md` - Summary report

## Priority Guidelines

### Critical Priority Examples
- CVE/security vulnerabilities
- Crash on startup or common operations
- Data corruption or loss
- Major performance regression (>50% slower)
- Broken multi-GPU functionality

### High Priority Examples
- Incorrect inference outputs
- Memory leaks in production scenarios
- Compatibility issues with popular models
- Significant performance issues (20-50% regression)
- Broken distributed inference features

### Medium Priority Examples
- Minor incorrect behavior in edge cases
- Moderate performance impact (5-20% regression)
- Usability issues in common workflows
- Documentation or error message improvements
- Compatibility with less common configurations

### Low Priority Examples
- Cosmetic issues
- Edge case bugs with workarounds
- Minor performance improvements (<5%)
- Development/testing tool issues
- Deprecation warnings

## Next Steps

After analysis, run `/generate-csv` to create the CSV report.
