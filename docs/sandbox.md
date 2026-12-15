---
layout: docs
title: "Sandbox"
permalink: /docs/sandbox/
---

{% raw %}
Vigil integrates with four sandboxes:

| Sandbox | Hosting | MCP source |
|---|---|---|
| Hybrid Analysis | cloud (Falcon) | `core/integrations/hybrid_analysis/tool.py` |
| Any.Run | cloud | `core/integrations/anyrun/tool.py` |
| Joe Sandbox | cloud or on-prem | external MCP (`joe-sandbox`) wired via `mcp-config.json` |
| CAPE Sandbox | self-hosted (bring your own) | `core/integrations/cape_sandbox/tool.py` |

The Malware Analyst agent loads CAPE, Hybrid Analysis, and Any.Run;
Joe Sandbox is wired as an external MCP server and as a daemon
auto-submission target. The daemon has an opt-in
auto-submission pipeline that ties sandbox output back to findings and
cases.

## Architecture

```
┌────────────────┐      ┌──────────────────────┐      ┌──────────────────┐
│  Poller/SIEM   │─────▶│ FindingProcessor     │─────▶│ Response queue   │
│  (finding in)  │      │ ._enrich_finding()   │      │ Investigation q. │
└────────────────┘      │   • VirusTotal       │      └──────────────────┘
                        │   • Shodan           │
                        │   • Sandbox submit ◀─┼──── services/daemon/sandbox_submitter.py
                        └──────────────────────┘            (safety gates +
                                                             hash-cache lookup)
                                 │
                                 ▼
                        enrichment.sandbox_submissions = {hash: {cape:{task_id}}}
                                 │
                                 ▼  (every SANDBOX_POLL_INTERVAL s)
                        services/daemon/sandbox_poller.py
                                 │
                                 ├─ fetches completed report
                                 ├─ writes back to finding.enrichment.sandbox_reports
                                 └─ core/cases/sandbox_correlation_service.py
                                         │
                                         ▼
                                CaseEvidence (analysis_results = raw report)
                                CaseIOC      (ips, domains, hashes, mutexes)
```

## Configuration

All env vars live in `env.example`. Minimum for CAPE:

```bash
CAPE_SANDBOX_ENABLED=true
CAPE_SANDBOX_URL=http://cape.internal:8000   # example — env.example ships http://localhost:8000
CAPE_SANDBOX_API_KEY=<token>
```

Hybrid Analysis and Any.Run are enabled with their own flags:

```bash
HYBRID_ANALYSIS_ENABLED=true
ANYRUN_ENABLED=true
```

Joe Sandbox has its own variables:

```bash
JOE_SANDBOX_ENABLED=true
JOE_SANDBOX_URL=https://jbxcloud.joesecurity.org/api
JOE_SANDBOX_API_KEY=<key>
```

Enable the pipeline (off by default):

```bash
SANDBOX_AUTO_SUBMIT=true
```

Safety knobs (defaults shown):

```bash
SANDBOX_MAX_FILE_SIZE_MB=100
SANDBOX_ALLOWED_FILE_TYPES=exe,dll,doc,docx,xls,xlsx,pdf,js,vbs,ps1,bat,msi
SANDBOX_ANALYSIS_TIMEOUT=300   # seconds before a submission is marked expired
SANDBOX_POLL_INTERVAL=60       # seconds between poller passes
```

## Safety posture

- **Opt-in**: the master `SANDBOX_AUTO_SUBMIT` switch defaults to `false`.
- **Hash-only (daemon)**: the daemon never uploads binary bytes. Submission is via hash
  search against the sandbox's own cache. A sandbox returning "unknown"
  means a human operator must upload the sample manually; no submit tool
  is bound to the agent (its sandbox bindings are reads only). Note the CAPE MCP tool also offers a file upload
  (`cape_submit_file`) outside the daemon path.
- **Allowlist + size cap**: safety gating lives in
  `services/daemon/sandbox_submitter.py::is_hash_safe_to_submit`.
- **API-only transport**: no shared filesystems between Vigil and the
  sandbox; all traffic is HTTP(S) REST; use HTTPS for non-local CAPE
  endpoints.

## Result correlation

Completed reports are written into existing tables — no schema changes:

- `case_evidence` row per `(case_id, sandbox, task_id)` with
  `evidence_type="sandbox_report"` and the raw report in
  `analysis_results`.
- `case_iocs` rows for network and dropped-file indicators. Each IOC's
  `enrichment_data.sandbox_runs[]` records which sandbox/task observed it
  (dedup + merge on re-observation).
- Reputation/threat-level fields on `CaseIOC` are derived from the
  sandbox's malscore via `_score_to_threat_level` /
  `_score_to_confidence`.

## Future work

- **Self-hosted CAPE via docker-compose.** CAPE needs KVM and Windows
  guest VMs, which don't fit cleanly inside Docker Desktop. A production
  deployment typically runs CAPE on a bare-metal or dedicated Linux host
  with nested virtualisation. We document `CAPE_SANDBOX_URL` as external
  and leave the infra outside this repo.
- **Binary upload path.** When the daemon gains access to the original
  file bytes (e.g. via email attachment extraction or network capture
  ingestion), add a file-upload branch to `SandboxSubmitter` (currently
  hash-only via `submit_hash`) that uploads via `cape_submit_file`;
  Hybrid Analysis has no file-submit tool.
- **Signature merge with MITRE Analyst.** Sandbox reports surface
  `mitre_techniques`; the correlation service records them on evidence,
  but the MITRE Analyst agent does not yet read them back.
{% endraw %}
