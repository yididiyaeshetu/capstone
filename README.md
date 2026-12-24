# capstone
# AI Agent and Guardrails (Member 3, FR-AGT-01 to FR-AGT-04)

## 1. The three components
| Component | Requirement | File | In -> Out |
|---|---|---|---|
| Treatment plan agent | FR-AGT-01 | app/agent.py | CV result, weather, RAG passages -> cited plan |
| Safety guardrails | FR-AGT-02, 04 | app/guardrails.py, app/common.py | draft -> pass, or escalate |
| Follow-up Q&A | FR-AGT-03 | app/chat.py | question and scan -> grounded answer |

"Three components" is our split of your four requirements; adjust the names if your team uses others.

## 2. Role in the system
This is Layer 5. Member 4's backend calls it. It calls Member 2's RAG service and Amazon Bedrock.
It is stateless: it stores nothing and has no database or S3 access.

## 3. Architecture
```
Farmer app (M5) -> Backend (M4) --> CV service (M1)
                      |  ^  \--> RDS PostgreSQL, S3
          plan / chat v  |
             +---- ai-agent :8003 (M3) ----+
             | gate -> retrieve -> generate -> verify
             | chat  -------^ (same guardrails)
             +-------|---------------|-----+
              RAG service (M2)   Amazon Bedrock
```

## 4. Workflows
**Plan**
1. Failed photo quality: `retake_required`; no model call.
2. No prediction, or confidence under 0.70: escalate; no model call.
3. Retrieve passages; drop those under MIN_RELEVANCE. None, or RAG down: escalate.
4. The model drafts JSON in which every claim names its source chunk.
5. Code checks citations, banned and unsupported chemicals, doses and numbers.
   A second model call fact-checks each claim. Any failure: escalate.
6. Add `[n]` citations and a weather note written by code.

**Chat:** escalated or low-confidence scans get no advice. Otherwise: retrieve, answer, same checks.

## 5. Technology
- Python, FastAPI, Pydantic: strict contracts that reject bad input.
- LangGraph: the plan pipeline, with early exits.
- Amazon Bedrock (Converse API): satisfies FR-INF-01; no model keys on the server.
- Gemini: optional (`LLM_PROVIDER=gemini`), as your role's row suggests.
- Guardrails are plain Python instead of the Guardrails AI library: easier to test and explain.
  Tell your evaluator, since the SRS lists that library as recommended.

## 6. Folder structure
```
ai-agent/
  app/            config, schemas, llm, rag_client, guardrails, common, agent, chat, main
  mocks/          mock_rag.py (sample data)
  tests/          test_agent.py
  integration/    agentClient.js (for Member 4)
  Dockerfile  docker-compose.yml  requirements*.txt  .env.example
```
Put the `ai-agent` folder at the root of the team repository.

## 7. Implementation plan
1. Run the tests (section 14).
2. Run the offline demo (section 11).
3. Agree the contracts with Members 1, 2, 4 and 5 (section 15).
4. Switch to Bedrock and try real passages.
5. Replace the mock RAG with Member 2's service.
6. Deploy with Member 6 and rehearse section 16.

## 8. Code
All files are in this folder.

## 9. API contracts
Both POSTs need the header `X-Internal-Key`. `GET /health` is open.

`POST /v1/agent/plan`
```json
{"scan_id":"s1",
 "cv":{"quality_passed":true,"quality_issue":null,"crop":"tomato",
       "predictions":[{"label":"Early Blight","category":"fungal","confidence":0.89,"bbox":[120,85,340,290]}]},
 "weather":{"temperature_c":22,"humidity_pct":85,"rain_probability_pct":70},
 "farm":{"region":"Oromia","growth_stage":"flowering"}}
```
Response: the SRS fields (`diagnosis_summary`, `needs_expert_escalation`, `treatment_steps`,
`dosage_and_timing`, `citations`) plus `scan_id`, `status` (completed | escalated | retake_required),
`preventive_measures`, `weather_note`, `uncertainty_notice`, `escalation_reasons`.

`POST /v1/agent/chat`
```json
{"scan":{"scan_id":"s1","crop":"tomato","label":"Early Blight","category":"fungal",
         "confidence":0.89,"needs_expert_escalation":false,
         "weather":{"rain_probability_pct":70}},
 "question":"Is it safe to spray before rainfall?",
 "history":[]}
```
Response: `{"scan_id","status":"answered|refused|unavailable","message_text","citations",
"weather_note","needs_expert_escalation"}`

**Needed from Member 2 (proposed; the SRS defines only the response):** `POST /v1/retrieve` with
`{"crop","condition","category","growth_stage","query","top_k"}`, returning the SRS `passages` shape.

Errors: 401 wrong key, 422 invalid input, 503 key not configured.

## 10. Data (stored by Member 4)
| Response field | Column |
|---|---|
| the whole plan response | Scans.treatment_plan_json |
| citations | Scans.citations_json |
| needs_expert_escalation | Scans.needs_expert_escalation |
| status | Scans.status |
| question and message_text | ChatMessages.message_text (two rows), citations_json |

Show `weather_note` and `uncertainty_notice` to the farmer.

## 11. Docker
```bash
cp .env.example .env      # set INTERNAL_API_KEY to: openssl rand -hex 32
docker compose --profile demo up --build
```
In the team's compose file, add the `ai-agent` service without `ports`, so only other containers
reach it. Give the backend the same INTERNAL_API_KEY.

## 12. AWS deployment (with Member 6)
1. In the Bedrock console, confirm your account can call the model in your region.
2. Attach an IAM role to the EC2 instance:
```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"bedrock:InvokeModel","Resource":[
 "arn:aws:bedrock:us-east-1:ACCOUNT_ID:inference-profile/global.amazon.nova-2-lite-v1:0",
 "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-2-lite-v1:0",
 "arn:aws:bedrock:::foundation-model/amazon.nova-2-lite-v1:0"]}]}
```
3. Let containers use that role:
   `aws ec2 modify-instance-metadata-options --instance-id i-XXXX --http-tokens required --http-put-response-hop-limit 2`
4. Install Docker and the Compose plugin, clone the repository, create `.env` with
   `LLM_PROVIDER=bedrock`, then `docker compose up -d --build`.
5. Do not open port 8003 in the security group. Only the web entry point should be public.

The `global.` model ID may process requests in any AWS region. Set a budget alert: each plan or
answer makes two model calls (one with `VERIFY_WITH_LLM=false`, which is less safe).

## 13. Environment variables
See `.env.example`. Required: `INTERNAL_API_KEY`, `LLM_PROVIDER`, `RAG_URL`.
For Gemini also `GEMINI_API_KEY`, `GEMINI_MODEL`. Never commit `.env`.
`mock` only copies sentences from passages; never use it for real farmers.

## 14. Testing and debugging
```bash
pip install -r requirements-dev.txt && python -m pytest -q
docker compose logs -f ai-agent
```
| Symptom | Check |
|---|---|
| `ai_unavailable` | IAM role, model ID, region, hop limit |
| `knowledge_service_unavailable` | RAG_URL, Member 2's service, shared key |
| `no_verified_evidence` | ingested documents, MIN_RELEVANCE |
| `guardrail:...` | the reason names the rule; check the source passage |

### Limits of the guardrails
They reduce risk but cannot prove advice is correct. Chemical names outside the list in
`guardrails.py` and subtle rewording rely on the second model check, which can be wrong.
Dose detection is English only. Have an agronomist review sample plans and the banned list.

## 15. Team checklist
- [ ] M1: send the SRS CV JSON with `confidence` from 0 to 1; use category `healthy` for healthy leaves.
- [ ] M2: provide `/v1/retrieve`; check the internal key; relevance_score from 0 to 1.
- [ ] M4: use `integration/agentClient.js`; send weather as in section 9; verify the user owns the scan
      and build the chat `scan` object from the database, never from the browser.
- [ ] M5: show citations as links, both notices, and the escalation state.
- [ ] M6: network, IAM role, hop limit, secrets.

## 16. Demo
1. Blurry photo -> `retake_required`.
2. Clear diseased leaf -> cited plan with weather note.
3. Ask "Is it safe to spray before rainfall?" -> cited answer.
4. Ambiguous image -> escalated, no dosage.
5. Agronomist resolves the case (M4, M5).
6. Outbreak chart and alert (M4, M5).
