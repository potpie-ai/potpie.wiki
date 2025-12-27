Authors: [Gurunandan S](https://github.com/nndn)

Potpie's SWE-bench agent resolves **63% (189/300)** of issues on SWE-bench Lite using **Claude Opus 4.5** as the underlying model. 

| Metric | Value |
| ----- | ----- |
| **Resolution Rate** | 63.0% (189/300)\* |
| Model | Claude Opus 4.5 |
| Submitted Instances | 294/300 (98.0%) |
| Completed Instances | 291/300 (97.0%) |
| Error Instances | 3 |
| Empty Patches | 0 |

\* *One additional instance (sphinx-doc\_\_sphinx-8595) produced a diff matching the gold solution but was not counted as resolved by the evaluation script. Including this instance Potpie’s agent scores 63.33%*

The code for evaluation run can be found [here](https://github.com/potpie-ai/potpie/tree/feat/swe-agent).

## Contents

1. Introduction
2. System and constraints  
3. Method  
4. Orchestration  
5. Tools   
6. Context  guardrails  
7. Appendix: Repository pointer map

## 1. Introduction

Potpie’s SWE-bench agent is an autonomous debugging and coding agent, implemented as a _custom agent_ on Potpie’s SDLC automation platform. It is designed to produce correct, constraint-compliant patches by separating responsibilities: a **supervisor** that owns requirements and gates, and a **single default delegate agent** to think and execute, invoked for bounded, tool-heavy work. Each delegation runs with an empty message history plus only the bounded context the supervisor provides, keeping the supervisor lightweight while still enabling grounded localization, root-cause analysis, generalization, and patch drafting.

This report provides a detailed account of the systems and methodologies that we used for solving SWE-bench problems.

## 2. System and constraints

### 2.1 Knowledge Graph Creation

Potpie builds a **code knowledge graph** from the repository snapshot and then runs an **inference/enrichment pass** so nodes are retrievable by intent, while still resolving to **precise anchored spans** (`file_path`, `start_line`, `end_line`) for evidence and edits. 

1. Graph construction (structure-first)

* Creates nodes for **files** and **code elements** (CLASS / FUNCTION / INTERFACE).  
* Stores core node properties in Neo4j: `node_id`, `name`, `type`, `file_path`, `start_line`, `end_line`, `text`, `repoId`, `entityId`, and `class_name` (when applicable).  
* Persists relationships:  
  * `CONTAINS`: file → contained element  
  * `CALLS`  
  * `INHERITS` 
  * `CONTAINS`  
  * `REFERENCES`: cross-element references (default type)

2. Inference/enrichment (retrieval-first)

* Generates **LLM docstrings** and **embeddings** for code element nodes.  
* Stores enrichment directly on Neo4j nodes as properties: `docstring`, `embedding`, and `tags`.  
* Creates a **vector index** over `embedding` so semantic search can retrieve relevant nodes efficiently.

*Note: Potpie uses content hash to avoid recomputing inference for identical code content across projects. This helps save token cost and reduces inference time over subsequent changes to the repo.*

Using semantic search methods like embedding or docstring search helps quickly find relevant code, documentation, or past solutions for issue triage. These high-level results are then precisely located using anchored spans within the codebase for grounded inspection. This precision helps agents to examine the exact code, enabling focused, clean fixes and the generation of minimal diffs, thus reducing the risk of side effects.

### 2.2 End-to-end system

The input to our system is the SWE-bench issue text + repo snapshot . Sometimes the issue text contains suggested fixes or anticipated root causes, which are usually either partial solutions or red herrings. Thus, in our system the issue is treated as symptom + constraints, but not the final patch plan. 

The input is then passed to a Supervisor/Delegate agent loop where the solution is generated and refined over time:

1. Supervisor: requirements + plan + gates
   * Uses the knowledge graph and fetches file code to extract a short requirements checklist consisting of what must change and what must not change.  
   * Restates hard constraints (no test edits, minimal diff, unified diff export).  
   * Decides which bounded investigations are needed and invokes the subagent a number of times until we reach a solution.  
2. Delegated runs (0..N): bounded investigation and patch generation
   * The supervisor invokes the subagent  with a narrowly scoped task, e.g.:  
     * triage (find implicated nodes/call sites),
     * confirm root cause (pinpoint the wrong assumption),
     * generalize (sibling locations + edge cases),
     * draft minimal patch/diff in workspace.
   * Each delegated run returns a **structured Task Result** (findings + anchored evidence pointers; optionally a candidate diff).  
3. Supervisor: synthesis + diff review + constraint check + expor
   * Synthesizes evidence into a patch plan.  
   * Reviews candidate edits with `show_diff` tool against requirements + evidence anchors.  
   * Re-checks constraints (no tests touched, diff scope minimal).  
   * Exports the final unified diff.

### 2.3 Constraints enforced for SWE-bench

The system treats benchmark constraints as **hard gates** checked immediately before exporting the diff:

* **Patch output format :** The output patch should always be a correctly formatted diff.  
* **Minimal change policy**: The system prioritises small edits by default, for multi-file changes the system requires explicit justification.  
* **Tool-bounded context**: All file reads and tool outputs are capped to preserve context.  
* **No test modifications**: No tests must be edited during the whole execution.  
* **No execution in-loop**: The agent loop does not run tests; verification is done via tool-based inspection and constraint validation.

## 3. Method: Debugging loop

Potpie’s SWE-bench agent follows a **step-by-step approach explicitly encoded in the prompt**, and reinforced with lightweight state tools so that the run stays on track even under long instruction sets and context. Each of the following steps heavily uses the knowledge graph and bash tools in order to gather the correct context for the step. 

The goal is to **progress through a deterministic debugging sequence**: extract intent> triage > generalize root cause > design solution > refine plan > scrutinize result > enumerate edge cases > gen patch > verify. The following diagram and explanation illustrates this process.

```mermaid
flowchart TD
    A["Issue intake: user-reported issue + repo snapshot"] --> B["Extract problem from issue: symptom + constraints + requirements"]

    B --> C["Gather context & form hypothesis: KG queries + symbol fetch + bounded reads + repo search"]
    C --> G1{"Gate: anchored evidence exists? (path + line spans, symbol id)"}
    G1 -- "No" --> C
    G1 -- "Yes" --> D["Generalize + find root cause: failing path + sibling pointers + invariants"]

    D --> E["Design solution in repo context: smallest design-correct change"]
    E --> F["Refine solution using repo idioms: reuse utilities + preserve patterns/contracts"]

    F --> H["Deep scrutiny & verification planning: failure-mode checklist + regression map"]
    H --> I["Tabulate edge cases & inputs: expected behavior table"]

    I --> J["Patch generation: workspace-scoped edits + show_diff review"]
    J --> G2{"Gate: minimal diff + scope justified? (no broad refactors)"}
    G2 -- "No" --> E
    G2 -- "Yes" --> K["Final verification gates: Requirements tool + Todo tool + Verification tool"]

    K --> G3{"Gate: all requirements met + SWE-bench constraints satisfied? (no test edits, unified diff, minimal scope)"}
    G3 -- "No" --> E
    G3 -- "Yes" --> L["Export unified diff: export_changes(format=diff)"]

    subgraph StateTools["State tools used throughout"]
        R["Requirements tool: tracks requirements + forces checklist completion"]
        T["Todo tool: keeps run on-track over long context"]
        V["Verification tool: checks diff vs requirements/constraints"]
    end

    B -. "updates" .-> R
    C -. "updates" .-> T
    D -. "updates" .-> T
    E -. "updates" .-> T
    J -. "reviewed by" .-> V
    K -. "enforced by" .-> R
    K -. "enforced by" .-> T
    K -. "enforced by" .-> V
```

### 3.1 Extract the problem from the user-reported issue

**Goal:** Convert the issue text into a precise problem statement and constraints.

**Output:**

* Symptom re-statement (what’s failing, observable behavior).  
* Hard constraints (benchmark rules + repo constraints).  
* A short, verifiable requirement list (what must be true after the fix).

### 3.2 Gather context and form a hypothesis

**Goal:** Identify the smallest set of code locations that could plausibly explain the symptom.

**Procedure:** In order to gather context, the agent performs Knowledge Graph queries for semantic narrowing, grounded code search in the graph, bounded file reads, and sandboxed repo search (grep/find) when needed.

**Validation/Gating:** Every claim must point to anchored evidence:

* spans`(file_path, start_line, end_line)`  
* `node_id`  
* minimal call-site context needed to justify the hypothesis

### 3.3 Generalize the problem and find root cause

**Goal:** Confirm the failing logic path and ensure the fix addresses the *pattern* that hidden tests may exercise.

**Output:**

* Root cause in one sentence (wrong assumption + location).  
* Sibling pointers (other files/nodes that share the same pattern).  
* Edge-case inventory across normal / empty / null / boundary / error paths.  
* Input, output and invariant truths for the touched code (what flows in, what must remain true, what downstream behavior could break).

### 3.4 Design the solution in the context of the repo

**Goal:** Choose the smallest design-correct change that fits existing architecture. Prefer solutions that align with existing patterns, abstractions, and contracts already present in the codebase.

**Output:** A well defined implementation plan.

### 3.5 Refine the solution by reusing utilities and idioms

**Goal:** Avoid introducing new mechanisms when the repo already has the right primitives.

**Procedure:** The step performs the following checks:

* Can existing helpers/utilities be reused?  
* Is the change consistent with repository style and error-handling patterns?  
* Does the fix preserve public/internal interfaces and invariants?

### 3.6 Deep scrutiny and verification planning 

**Goal:** Proactively pressure-test the designed solution before writing code.

**Output:**

* A structured checklist of failure modes to guard against.  
* A concrete “what could regress” map tied to impacted call paths.

### 3.7 Tabulate edge cases and input variants

**Goal:** Make coverage expectations concrete.

**Output:** A small table of representative inputs/contexts and expected behavior, including boundary cases and negative paths. This table becomes a reference when reviewing the diff for completeness.

### 3.8 Patch generation

**Goal:** Implement the smallest diff that satisfies the requirements without expanding scope.

**Procedure:** Edits are performed only through line-scoped workspace actions (insert/update/delete/replace) and reviewed with `show_diff` before export.

**Gating/Validation:** Multi-file diffs or broad refactors are rejected unless earlier anchored evidence demands it.

### 3.9 Final verification gates

Before returning the final unified diff, the supervisor runs explicit verification gates:

* **Requirements tool:** tracks requirements extracted early and enforces that the agent checks *all of them* before final output, critical when the prompt contains many simultaneous instructions.  
* **Todo tool:** maintains a long-horizon task list so the run doesn’t drift (what’s done, what’s pending, what must be checked next), even as context is pruned/compressed.  
* **Verification tool:** validates the proposed diff against the requirements checklist and benchmark constraints (no test edits, minimal scope, correct diff format, any configured file-count policy).

This converts the run from “best-effort reasoning” into a **checklisted, tool-audited loop** where progress is explicit and final output is gated.

## 4. Orchestration: supervisor + isolated subagents

### 4.1 Responsibilities

* **Supervisor:** Owns requirements and constraints, decomposes tasks, sets gates, synthesizes evidence into a patch plan, reviews the diff, and emits the final unified diff.  
* **Subagents:** Execute tool-heavy work (triage, analysis, implementation) and return structured results: findings, anchored evidence pointers, and optionally a candidate patch/diff.

### 4.2 Isolation contract

Subagents receive only:
* `task_description`
* `bounded_context`
* `tool access`

They do **not** receive:
* prior conversation history  
* prior tool logs/results  
* supervisor scratchpad

Operationally, subagents run with an empty message history plus only the context the supervisor provides. This limits context growth and reduces drift.

### 4.3 Supervisor stays lightweight; subagents do heavy work

The supervisor focuses on planning, gating, and generation. Investigation and implementation are pushed into subagents to keep the supervisor context stable while still enabling grounded debugging.

### 4.4 Structured completion contract

Each subagent must end with **`Task Result`**. The supervisor consumes this section as the authoritative output, which keeps generation deterministic and reduces noise from raw tool transcripts.

## 5. Tools and patch emission pipeline

These tools help the agent fetch precise code context by either querying the Knowledge Graphs, Github APIs, or running unix commands.

### 5.1 Read and explore 

These tools help the agent fetch precise code context by either querying the Github APIs, running unix commands on a read only sandbox running on gvisor. These are responsible for the direct code context required by the agent. 

* `fetch_file`: bounded, line-numbered reads for precise referencing  
* `bash_command`: sandboxed repo exploration (grep/find/awk-style workflows), Potpie runs   
* `analyze_code_structure`: Performs tree-sitter structural parsing on larger code blocks and provides the overview of the file so that other tool can fetch precise code changes

### 5.2 Patch construction 

All edits occur in a virtual workspace using explicit actions:

* **edit**: `insert_lines`, `update_file_lines`, `delete_lines`, `replace_in_file`  
* **inspect**: `show_updated_file`, `show_diff`  
* **export**: `export_changes(format="diff")`

This enforces line-scoped changes and makes review explicit: the supervisor can compare the diff against evidence spans before emitting the final patch.

### 5.3 Managers for long-running agent state

Potpie maintains explicit managers for run state:

* Todo manager  
* Requirement manager  
* Code changes manager

These are implemented through tools and are reset at the start of each run to prevent cross-task contamination and keep benchmark executions clean.

### 5.4 Knowledge Graph access via tools only

KG access is performed through tools (no direct model guessing about repo layout):

* `ask_knowledge_graph_queries` for semantic search  
* `get_code_from_node_id` for grounded fetch  
* `get_node_neighbours_from_node_id` for relationship traversal  
* `get_nodes_from_tags` to triage nodes faster based on task type

## 6. Context guardrails

SWE-bench runs often fail due to “run died” failure modes (protocol errors, oversized outputs, context blowups). Potpie targets these directly.

### 6.1 Bounded tool outputs

Tool outputs are capped to prevent runaway logs and uncontrolled context growth. In practice, tool outputs (including `fetch_file` and `bash_command`) are bound to **\~80,000 characters**.

### 6.2 History processing

Potpie begins compression/pruning with a deterministic policy:

* **Keeps all user messages.**  
* **Keeps the last 7 tool results in full.**  
* Removes older tool calls/results  to preserve tool call/result pairing correctness.

## 7. Example: Solving astropy__astropy-14365

This example demonstrates Potpie's debugging loop on a case-sensitivity bug in Astropy's QDP file parser. This task was not resolved by other agents on the SWE-bench Lite leaderboard.

### Issue Summary:

QDP commands like "READ SERR 1 2" should be case-insensitive per the QDP specification, but astropy.io.ascii.qdp raises ValueError for lowercase commands like "read serr 1 2".

#### Step 1: Extract problem and set requirements

The agent first documents the requirements that must be satisfied:
```
## THOUGHT:

## I've set up my TODO list. Let me document the requirements and start investigating.

## 

## Requirements extracted:

## 1. QDP file parsing must be case-insensitive for commands

## 2. The fix should handle all QDP commands, not just "READ SERR"

## 3. The fix should be minimal and contained to a single file

## 4. Existing uppercase command parsing must continue to work

## 5. No changes to test files
```

#### Step 2: Triage via code exploration

The agent uses Potpie's code exploration tools to locate the error source:

```
## THOUGHT:

## The error message mentions `astropy.io.ascii.qdp`. Let me search for the error 

## and analyze the code structure.

## 

## ACTION (bash\_command):

## grep \-r "Unrecognized QDP line" ./astropy/

## 

## OBSERVATION:

## ./astropy/io/ascii/qdp.py:78: raise ValueError(f"Unrecognized QDP line: {line}")

## 

## THOUGHT:

## Found the file at `./astropy/io/ascii/qdp.py`. The error is raised at line 78.

## Let me fetch the code around that line to understand the function.

## 

## ACTION (fetch\_file):

## path: ./astropy/io/ascii/qdp.py

## start\_line: 60

## end\_line: 80
```

#### Step 3: Identify root cause
After examining the code, the agent pinpoints the exact issue:
```
## THOUGHT:

## I can see the issue clearly now\! On line 63, there's a regex pattern:

##     \_command\_re \= r"READ \[TS\]ERR(\\s+\[0-9\]+)+"

## 

## This regex only matches uppercase "READ" and "SERR/TERR". The bug is that the 

## regex is case-sensitive: it's compiled without the `re.IGNORECASE` flag at line 71.
```

#### Step 4: Generalize and find sibling locations
This is where Potpie's mandatory generalization step prevents an incomplete fix. The agent explicitly searches for related code paths:

```
## THOUGHT:

## Let me search for any other places where case-sensitivity might be an issue...

## 

## I see that the parsed commands are used at line 300:

##     err\_specs\[command\[1\].lower()\] \= \[int(c) for c in command\[2:\]\]

## 

## The code already uses `.lower()` to normalize after parsing. But there's 

## ANOTHER issue at line 309:

##     if v \== "NO":

## 

## If I add re.IGNORECASE to the regex, lowercase "no" would be recognized as 

## valid data, but then this line would FAIL to convert it to a masked value\!

## 

## Root cause (two locations):

## 1. Line 71: Regex compiled without re.IGNORECASE

## 2. Line 309: "NO" check is case-sensitive
```

#### Step 5: Verify edge cases won't break
The agent spawns a subagent to systematically verify the fix handles edge cases:

```
## 🤖 Subagent Starting...

## 

## I'll verify that values like "NORTH", "No1", "nope" won't be incorrectly matched.

## 

## The regex alternation (decimal|NO|\[-+\]?nan) uses EXACT string matching.

## re.IGNORECASE only makes NO match no/No/nO. It does NOT enable partial matches.

## 

## | Input  | Matches? | Why?                                    |

## |--------|----------|-----------------------------------------|

## | north  | ❌ NO    | "NO" requires exactly 2 chars           |

## | No1    | ❌ NO    | Separator expected after "NO"           |

## | NOPE   | ❌ NO    | "NO" requires exactly 2 chars           |

## | nope   | ❌ NO    | Same as above                           |

## 

## ✅ Subagent Complete: Edge cases verified safe.
```

#### Step 6: Generate minimal patch
The agent applies two surgical edits:
```
## ACTION (update\_file\_lines):

## file: astropy/io/ascii/qdp.py

## line: 71

## old: \_line\_type\_re \= re.compile(\_type\_re)

## new: \_line\_type\_re \= re.compile(\_type\_re, re.IGNORECASE)

## 

## ACTION (update\_file\_lines):

## file: astropy/io/ascii/qdp.py  

## line: 309

## old: if v \== "NO":

## new: if v.upper() \== "NO":
```

#### Step 7: Final verification gates
Before export, the agent runs its verification tools:
```
## THOUGHT:

## Let me verify each requirement:

## 

## ✅ QDP parsing is now case-insensitive for commands (re.IGNORECASE added)

## ✅ Both SERR and TERR commands handled (\[TS\]ERR pattern unchanged)

## ✅ Minimal change: 2 lines in 1 file

## ✅ Uppercase commands still work (IGNORECASE is additive)

## ✅ No test files modified

## **```**

### **Final Patch**

## **diff**

## ```diff 

## \--git a/astropy/io/ascii/qdp.py b/astropy/io/ascii/qdp.py

## \--- a/astropy/io/ascii/qdp.py

## +++ b/astropy/io/ascii/qdp.py

## @@ \-68,7 +68,7 @@

##     \_new\_re \= rf"NO({sep}NO)+"

##     \_data\_re \= rf"({\_decimal\_re}|NO|\[-+\]?nan)({sep}({\_decimal\_re}|NO|\[-+\]?nan))\*)"

##     \_type\_re \= rf"^\\s\*((?P\<command>{\_command\_re})|(?P\<new>{\_new\_re})|(?P\<data>{\_data\_re})?\\s\*(\\\!(?P\<comment>.\*))?)\\s\*$"

## \-    \_line\_type\_re \= re.compile(\_type\_re)

## +    \_line\_type\_re \= re.compile(\_type\_re, re.IGNORECASE)

##     line \= line.strip()

##     if not line:

##         return "comment"

## @@ \-306,7 +306,7 @@

##  

##             values \= \[\]

##             for v in line.split(delimiter):

## \-                if v \== "NO":

## +                if v.upper() \== "NO":

##                     values.append(np.ma.masked)

##                 else:

##                     \# Understand if number is int or float

```

### Note on Tool Selection

In this trace, the agent primarily used `bash_command` (grep/find) for triage rather than the Knowledge Graph semantic search tools. This reflects a pattern we observed where Claude Opus 4.5 gravitates toward familiar unix commands even when `ask_knowledge_graph_queries` is available. While the KG tools are called in most traces, bash commands tend to dominate for straightforward error-string searches like this one.

The Knowledge Graph's primary value in the overall pipeline is the structured indexing created during graph construction: every function, class, and method is mapped to precisely anchored spans. This enables bounded context fetches throughout the run and prevents the context bloat that causes many agent failures on SWE-bench.

### Why This Example Matters

This task illustrates Potpie's core design principles:

1. Re-derive, then patch: The agent traced the actual control flow rather than applying a surface-level fix to just the regex.

2. Mandatory generalization: The agent discovered that fixing only the regex would create a new bug in data processing. A second location needed updating.

3. Anchored evidence: Every claim pointed to specific line numbers and code spans.

4. Verification gates: The subagent explicitly verified edge cases before the fix was finalized.

A naive fix (adding only `re.IGNORECASE`) would have passed the visible test case but broken data parsing for lowercase `"no"` values. This is exactly the kind of hidden test failure that SWE-bench is designed to catch.

## 8. Challenges & Limitations

While Potpie's agent achieved strong results on SWE-bench Lite, we identified two key limitations that constrained performance and inform our roadmap:

### 1. Read-only sandbox prevents test-driven feedback loops

The current execution environment is read-only, meaning the agent cannot generate and run its own tests to validate changes before submission. This breaks a critical feedback loop that human developers rely on: write fix → write test → run test → iterate. Without this capability, the agent must rely entirely on static analysis and reasoning to assess patch correctness, which limits its ability to catch runtime errors or edge cases. We observed several failures where the agent's patch was logically sound but failed hidden tests due to subtle behavioral differences that would have been caught with a simple reproduction test.

*Planned improvement:* Adding a writable sandbox with test execution is our highest-priority infrastructure change for the next iteration.

### 2. Reflective verification can cause runaway execution

The agent's step-by-step verification approach, while effective for correctness, occasionally causes it to get stuck in extended reasoning loops. Some runs exceeded practical time limits as the agent repeatedly re-verified requirements or explored edge cases exhaustively. Our current Celery-based orchestration handles this via worker timeouts, which forcibly terminate these long-running tasks, resulting in no submission rather than a potentially correct late submission.

*Planned improvement:* Once the test execution feedback loop is in place, we plan to implement an adaptive termination policy: after N turns without a passing test, the agent will force-submit its best candidate patch rather than continuing indefinitely.

## Appendix: repository references

**Branch:** [https://github.com/potpie-ai/potpie/tree/feat/swe-agent](https://github.com/potpie-ai/potpie/tree/feat/swe-agent)

All the changes made and the  custom agents created are currently residing in the feat/swe-agent branch of the Potpie repository, the team is actively working on productionising the learnings from this experiment into Potpie’s agent infrastructure for use by the general open source community. Here is a reference to the specific files in this branch that are used to build the index and run the agent.

#### **Orchestration / Agents**

* `app/modules/intelligence/agents/chat_agents/system_agents/swebdebug_agent.py`  
* `app/modules/intelligence/agents/chat_agents/pydantic_multi_agent.py`

#### KG build + access

* `app/modules/parsing/knowledge_graph/inference_service.py`  
* `app/modules/intelligence/tools/kg_based_tools/*`

#### Repo understanding / exploration

* `app/modules/parsing/graph_construction/parsing_repomap.py`  
* `app/modules/intelligence/tools/code_query_tools/code_analysis.py`  
* `app/modules/intelligence/tools/code_query_tools/bash_command_tool.py`  
* `app/modules/intelligence/tools/code_query_tools/get_file_content_by_path.py`

