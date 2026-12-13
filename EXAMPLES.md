# Six offline Python examples

Choose one project below. Each example runs from its own repository root with Python 3.10 or later. The commands use only the standard library, bundled files and fictional data. They were checked on Python 3.12.16.

[Workflow approval](#workflow-approval) · [Response checks](#response-checks) · [Document retrieval](#document-retrieval) · [Skill evidence](#skill-evidence) · [MCP tool inputs](#mcp-tool-inputs) · [Agent evaluation](#agent-evaluation)

## Workflow approval

[AgentForge-AI](https://github.com/Govind-Singh999/AgentForge-AI) builds a short consulting brief. Compare two runs to see which step requires a human decision.

```sh
git clone --depth 1 https://github.com/Govind-Singh999/AgentForge-AI.git
cd AgentForge-AI
python agentforge.py
python agentforge.py --approve publish
```

In the first result, `results.publish.status` is `approval_required`. In the second, the status is `ok` and `results.publish.value.draft_ready` is true. The demo prepares a draft locally. Nothing is published externally.

## Response checks

[AI Governance Lab](https://github.com/Govind-Singh999/AI-Governance-Lab) checks [four example responses](https://github.com/Govind-Singh999/AI-Governance-Lab/blob/main/examples/cases.json) against explicit rules.

```sh
git clone --depth 1 https://github.com/Govind-Singh999/AI-Governance-Lab.git
cd AI-Governance-Lab
python evaluate.py examples/cases.json
```

Two of the four cases pass. One example includes a forbidden phrase and another contains an email pattern. Look at the per-case checks before interpreting the overall rate. These deliberate failures demonstrate individual rules.

## Document retrieval

[Enterprise RAG Engine](https://github.com/Govind-Singh999/Enterprise-RAG-Engine) searches [two fictional policy documents](https://github.com/Govind-Singh999/Enterprise-RAG-Engine/tree/main/examples/docs) for evidence.

```sh
git clone --depth 1 https://github.com/Govind-Singh999/Enterprise-RAG-Engine.git
cd Enterprise-RAG-Engine
python rag.py examples/docs "What is the retention period for audit logs?"
python rag.py examples/docs "When do we launch a spacecraft?"
```

The first answer points to paragraph 1 of `security.txt`, which states 90 days. The second returns `insufficient_evidence` and an empty evidence list. Try a different question and check the cited paragraph yourself.

## Skill evidence

[AI Recruitment Agent](https://github.com/Govind-Singh999/Govind-AI-Recruitment-Agent) builds a Boolean query and checks the wording of [three synthetic profiles](https://github.com/Govind-Singh999/Govind-AI-Recruitment-Agent/blob/main/examples/demo.json).

```sh
git clone --depth 1 https://github.com/Govind-Singh999/Govind-AI-Recruitment-Agent.git
cd Govind-AI-Recruitment-Agent
python recruitment.py demo examples/demo.json
```

| Record | What to notice |
| --- | --- |
| SYN-001 | The alias “Amazon Web Services” counts as an AWS mention. |
| SYN-002 | JavaScript does not satisfy the Java requirement. |
| SYN-003 | “No AWS experience” leaves AWS in the missing mentions list. |

Every record still requires human review. A missing mention says nothing conclusive about a person’s ability. [This issue](https://github.com/Govind-Singh999/Govind-AI-Recruitment-Agent/issues/5) shows a phrasing that needs additional coverage.

## MCP tool inputs

[MCP Schema Inspector](https://github.com/Govind-Singh999/mcp-schema-inspector) reads a [local tool manifest](https://github.com/Govind-Singh999/mcp-schema-inspector/blob/main/example.json). Its `lookup` tool lists `query` as both a property and a required input.

```sh
git clone --depth 1 https://github.com/Govind-Singh999/mcp-schema-inspector.git
cd mcp-schema-inspector
python app.py
```

The result contains `"name": "lookup"`, `"valid": true` and an empty errors list. To see the check fail, make a copy of `example.json`, change only the required list to `["missing"]` and pass the copy’s filename to `python app.py`. You should see `invalid required property`. The inspector checks selected conventions offline.

## Agent evaluation

[Agent Evaluation Bench](https://github.com/Govind-Singh999/agent-eval-bench) compares [a recorded answer](https://github.com/Govind-Singh999/agent-eval-bench/blob/main/example.json) with a reference answer.

```sh
git clone --depth 1 https://github.com/Govind-Singh999/agent-eval-bench.git
cd agent-eval-bench
python app.py
```

The answer is “hello world” and the reference is “hello”. The exact match is false. They share one token, so token F1 is 2 × 1 ÷ (2 + 1), about 0.667. The recorded tool `read` is allowed. Change `used_tools` to `["write"]` in a copy of the sample. The text score stays the same while the tool check changes to false.

## Share a reproducible result

For a change, fork the relevant project and use a separate branch. Include your Python version, a minimal fictional input, the command you ran and the behavior you expected. Keep private documents, contact details and credentials out of issues and pull requests.

[Back to Govind’s profile](https://github.com/Govind-Singh999)
