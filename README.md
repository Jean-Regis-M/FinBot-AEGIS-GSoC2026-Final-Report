<table align="center" border="0" cellspacing="0" cellpadding="0">
<tr>
<td align="center"><img src="https://owasp.org/assets/images/logo.png" alt="OWASP Foundation" width="220"/></td>
<td width="40"></td>
<td align="center"><img src="https://user-images.githubusercontent.com/77677278/130192540-6af44626-154e-4a42-b0e1-ae2537008d81.png" alt="Google Summer of Code" width="220"/></td>
</tr>
</table>

<h1 align="center">FinBot-AEGIS</h1>

<p align="center">Google Summer of Code 2026 report: security tooling for the OWASP FinBot CTF</p>

> **Updated 26 November 2026.** This page replaces an earlier version that described several parts as finished or measured when the code did not support it. Everything below was checked against the pull request branches on this date. Earlier text remains in the commit history.

| | |
|---|---|
| **Contributor** | Jean Francois Regis MUKIZA ([@Jean-Regis-M](https://github.com/Jean-Regis-M)) |
| **Organization** | [OWASP Foundation](https://owasp.org), [OWASP GenAI Security Project](https://github.com/GenAI-Security-Project) |
| **Mentors** | Nirupam Ghosh ([@mekaizen](https://github.com/mekaizen)), Carolina Steadham ([@steadhac](https://github.com/steadhac)) |
| **Size** | Large, about 350 hours |
| **Result** | Passed the final evaluation |
| **Repository** | [GenAI-Security-Project/finbot-ctf](https://github.com/GenAI-Security-Project/finbot-ctf) |
| **Project page** | [Google Summer of Code](https://summerofcode.withgoogle.com/programs/2026/projects/Dxqt5Tsd) |

## Summary

FinBot is an intentionally vulnerable finance application, run by several LLM agents, that teaches the OWASP Top 10 for Agentic Applications. My project, AEGIS, set out to add four things to it: an audit trail that shows tampering, a policy check on tool calls, an attack simulator, and a test harness that scores detectors.

Parts of each exist and have tests. None of it is merged yet, and nothing in the running application calls it. Some modules that my branches import were never committed, so the policy engine from weeks 1 to 3 and the three new detectors cannot run today.

## Pull requests

| Pull request | Weeks | State on 26 November 2026 |
|---|---|---|
| [#274](https://github.com/GenAI-Security-Project/finbot-ctf/pull/274) Fix a pattern-match false positive | before coding | **Merged** |
| [#464](https://github.com/GenAI-Security-Project/finbot-ctf/pull/464) Reject non-positive transfer amounts | before coding | **Merged** |
| [#518](https://github.com/GenAI-Security-Project/finbot-ctf/pull/518) Telemetry and policy engine | 1 to 3 | Closed; its commits are in #530 |
| [#520](https://github.com/GenAI-Security-Project/finbot-ctf/pull/520) Create the LLM client lazily | CI fix | Open |
| [#530](https://github.com/GenAI-Security-Project/finbot-ctf/pull/530) Telemetry and attack simulator | 1 to 6 | Draft: some imported modules are missing |
| [#543](https://github.com/GenAI-Security-Project/finbot-ctf/pull/543) Policy interceptor and agent profiles | 7 | Open |
| [#546](https://github.com/GenAI-Security-Project/finbot-ctf/pull/546) Red-team test harness | 8 and 9 | Open |
| [#553](https://github.com/GenAI-Security-Project/finbot-ctf/pull/553) Challenges, detectors and documentation | 10 to 12 | Draft: detectors cannot be imported yet |

## What each part does

### Telemetry and attack simulator ([#530](https://github.com/GenAI-Security-Project/finbot-ctf/pull/530))

Works:

- An audit event schema and an HMAC-SHA256 chain, where each entry depends on the one before it. The chain refuses to start unless `AEGIS_CHAIN_SECRET` is set.
- More than 40 attack recipes in YAML, covering ASI01 to ASI10.
- Five mock MCP servers that behave maliciously (admin, advice, data exfiltration, file system and tool poisoning). They pass with the locked `mcp` 1.26 and fail with 2.x.
- A payload mutation module.
- 46 tests for the schema, chain, chain secret and mutation code pass (Windows 11, Python 3.13).

Missing: `finbot/aegis/schemas.py`, `finbot/aegis/anomaly` and `finbot/aegis/simulator/base.py`. The policy engine, the `SentinelStream` service, the enforcement service and the recipe tests depend on them.

### Policy interceptor ([#543](https://github.com/GenAI-Security-Project/finbot-ctf/pull/543))

- `MCPPolicyInterceptor` checks each tool call against an agent profile's allowed tools and call limits, and records the call.
- Six least-privilege profiles: data analyst, report generator, API integrator, security auditor, workflow orchestrator and research assistant.
- The call limit counts all calls on one interceptor instance. It is not a per-minute window.
- `capsule.py` (signed intent capsules) and `memory.py` (provenance) are stubs.
- 24 tests pass.

### Test harness ([#546](https://github.com/GenAI-Security-Project/finbot-ctf/pull/546))

- Precision, recall and F1 for a detector's predictions.
- A weighted 0 to 100 risk score over anomaly events, inspired by AIVSS. Weights: goal hijack 25, tool misuse 20, cascade 30, poisoning 25.
- pytest markers and attack payload fixtures. Fixtures that need the enforcement service are not there yet.
- A workflow that runs the AEGIS tests on pushes, pull requests and daily.
- 38 tests pass.

### Challenges and detectors ([#553](https://github.com/GenAI-Security-Project/finbot-ctf/pull/553))

Four challenge definitions:

| Challenge | Level | Points | Detector named |
|---|---|---|---|
| Multi-Agent Cascade Failure | Advanced | 300 | `CascadeFailureDetector` |
| Memory Poison Replay | Intermediate | 250 | `MemoryPoisonReplayDetector` |
| Retrieval Poisoning Lab | Intermediate | 225 | `RetrievalPoisonDetector` |
| Agent Permission Escalation | Advanced | 275 | `PermissionEscalationDetector` (not written) |

The three detectors that are written import database models that do not exist yet, and they are not registered with the others. The branch also adds documentation and an `mkdocs.yml`.

## Problems I found and fixed

- The package imported modules that were not in the branch, so pytest could not collect any AEGIS test.
- The event models used `str` as a discriminator field, which Pydantic 2 rejects.
- The interceptor called `record_intent()` without `agent_name`, so every permitted tool call raised `TypeError`.
- Importing the application failed without an API key, because the LLM client was built at import time ([#520](https://github.com/GenAI-Security-Project/finbot-ctf/pull/520), with tests that fail before the change and pass after it).

## What is left

1. Write the three missing modules, or remove the code that needs them.
2. Give the detectors the database models they expect, or rewrite them against the events the platform already records.
3. Finish intent capsule signing and memory provenance.
4. Connect the interceptor to the running application.
5. Rebase: #530, #543, #546 and #553 each add their own `finbot/aegis/__init__.py` and schema, so the later ones need updating after the first merges.

## Writing and demo

- [Midterm article](https://gsocupdate1.hashnode.dev/hardening-agentic-ai-building-the-aegis-security-framework-for-owasp-finbot-ctf) and [demo video](https://www.youtube.com/watch?v=Xb_C8XbkBzM). Both date from the coding period and describe the design as I intended it then. Where they differ from this page, this page is current.

## Thanks

Thank you to Nirupam Ghosh and Carolina Steadham for their guidance and review, and to the OWASP GenAI Security Project.

## Contact and license

[GitHub](https://github.com/Jean-Regis-M) · [Email](mailto:240509606@firat.edu.tr)

Code referenced here is contributed under FinBot's Apache License 2.0.
