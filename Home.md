# BA and Systems Toolkit wiki

24 resources in 4 folders. Every file carries a worked example. This wiki is the map of the repo.

## Pick by task

| Task | Resource |
|---|---|
| Write a business-level spec | [Requirements spec](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/requirements-spec.md) |
| Write testable stories | [User stories and acceptance criteria](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/user-stories-and-acceptance-criteria.md) |
| Map a process and its owners | [Process map and RACI](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/process-map-and-raci.md) |
| Agree what a field means | [Data dictionary](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/data-dictionary.md) |
| Specify an integration | [API and data mapping](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/api-data-mapping.md) |
| Settle a performance dispute | [Latency control matrix](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/latency-control-matrix.md) |
| Compare vendors | [Vendor evaluation scorecard](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/vendor-evaluation-scorecard.md) |
| Separate facts from assumptions | [Traceability conventions](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/traceability-conventions.md) |
| Track open questions | [Workshop question log](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/workshop-question-log.md) |
| Run UAT with evidence | [UAT pack](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/uat-pack.md) |

## Evals learning path

Read in this order. About 60 minutes in total.

| # | Resource | Minutes |
|---|---|---|
| 1 | [Evals overview](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/README.md) | 5 |
| 2 | [Acceptance criteria for AI](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/acceptance-criteria-for-ai.md) | 10 |
| 3 | [Eval set design](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/eval-set-design.md) | 10 |
| 4 | [Eval test cases](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/eval-test-cases.md) and the [golden set sample](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/golden-set-sample.csv) | 10 |
| 5 | [LLM judge rubrics](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/llm-judge-rubrics.md) | 5 |
| 6 | [RAG eval](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/rag-eval.md) | 5 |
| 7 | [Agent eval](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/agent-eval.md) | 10 |
| 8 | [Red team checklist](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/red-team-checklist.md) | 5 |

## Automation and messaging

| Resource | Stack |
|---|---|
| [Tool selection](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/automation/tool-selection.md) | Zapier, n8n, Airtable, Make |
| [WhatsApp order status](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/automation/n8n-whatsapp-order-status.md) | n8n, Shopify, WhatsApp Business Platform |
| [AI inbox triage](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/automation/n8n-ai-inbox-triage.md) | n8n, LLM, human review |
| [Lead pipeline](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/automation/zapier-and-airtable-lead-pipeline.md) | Airtable, Zapier |
| [WhatsApp requirements guide](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/guides/whatsapp-business-platform-requirements.md) | WhatsApp Business Platform |

## Conventions used everywhere

| Convention | Rule |
|---|---|
| IDs | Every requirement, rule and test has one |
| Numbers | Under 2 s at p95, not fast |
| Source tags | Confirmed, inferred or to be confirmed |
| Control | Full, Partial or None on every dependency |
| Worked examples | Illustrative data, never client data |

## Related repos

- [ai-product-playbook](https://github.com/Sarang-Shaikh/ai-product-playbook)
- [process-maps](https://github.com/Sarang-Shaikh/process-maps)
- [requirements-elicitation](https://github.com/Sarang-Shaikh/requirements-elicitation)
