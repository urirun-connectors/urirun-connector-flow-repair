# Error Catalog — urirun-connector-flow-repair

Consumer error catalog required by `wellmanifest/logs` for `urirun-connectors/urirun-connector-flow-repair` (`flow://`).

## Operational Error Surface

| Exception | Source | Summary |
| --- | --- | --- |
| `RuntimeError` | `urirun_connector_flow_repair/core.py` | Raised when the LLM backend returns an error payload (`llm error: ...`). |
| `SystemExit` | `urirun_connector_flow_repair/core.py`, `scripts/ci_urirun_llm_smoke.py` | Propagates CLI and smoke-check exit statuses. |

## Runbook Registration Rule

Whenever `urirun-connector-flow-repair` introduces a custom structured error code `{CODE}`, register it in this catalog with a matching `errors/{CODE}.md` runbook.
