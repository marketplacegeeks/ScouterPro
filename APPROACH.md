# Product Intelligence Extraction System — Approach Document

## 1. Business Requirements

### 1.1 Problem Statement

The client needs to rapidly profile industrial/chemical products across their market dimensions. For any product name given, the client requires a structured intelligence report covering where the product is used, in what proportions, and how it behaves in each context.

### 1.2 Inputs

- **Product name** (free text, any product type — industrial chemicals, commodities, consumer goods, raw materials, etc.)
- Examples: "Methylene Chloride", "CS Flakes", "CS Lye"

### 1.3 Required Outputs

For each product, the system returns an **interactive tree visualization**, 4 levels deep:

```
[Product Name]                          ← Root
├── Pharmaceuticals (30%)               ← Level 2: Industry Segment + % share
│   ├── Application: Solvent for API extraction
│   ├── Characteristic: Purity Grade    ← Level 3: Characteristic
│   │   └── ≥99.5%; USP/EP standards   ← Level 4: Characteristic Details
│   ├── Characteristic: Boiling Point
│   │   └── 39.6°C — enables low-temp extraction
│   └── Characteristic: Non-reactivity
│       └── Chemically inert to most APIs
├── Paint & Coatings (20%)
│   └── ...
└── Electronics (15%)
    └── ...
```

**Data fields per node:**

| Level | Field | Precision |
|---|---|---|
| 2 | Industry Segment + % share | Top 5–10 segments; directional % only |
| 3 | Application | Specific use case per segment |
| 3 | Characteristic name | Physical/chemical property name |
| 4 | Characteristic details | Values, grades, standards, context |

### 1.4 UI (Minimal — for feedback loop context only)

The client interacts with the output through two surfaces:

1. **Tree view** — displays the 4-level hierarchy; the client reads and reviews it
2. **Chat box** — the client's input channel back into the agent system

The chat box is the **only feedback mechanism**. Two message types enter through it:
- A **correction** (e.g., "The pharma share should be higher, closer to 40%")
- A **follow-up question** (e.g., "What grades of Methylene Chloride are used in paint stripping?")

### 1.5 Usage Pattern

- **One product at a time, on demand**
- Client types a product name → system generates the tree → client explores and refines via chat
- Must be repeatable across many different products
- Eventual integration with a login-protected industry database (Kompass or similar) — deferred to Phase 2

### 1.6 Data Sources (Priority Order)

1. **LLM knowledge** — baseline; reliable for well-documented chemicals
2. **Web search** — supplements with current market context, reports, trade publications
3. **Login-protected databases** — Phase 2; client will provide credentials when ready

### 1.7 Non-Functional Requirements

- **Speed**: Parallel subagent execution to minimize total response time
- **Context management**: Each subagent operates on a bounded, focused context — no single agent holds the full conversation
- **Repeatability**: Identical product inputs should produce consistent, structured output
- **Extensibility**: Architecture should accommodate the database integration in Phase 2 without a full rebuild

---

## 2. Agent Architecture

### 2.1 Philosophy

The system uses a **fan-out / fan-in multi-agent pattern**:

1. A lightweight **Orchestrator** decomposes the task and spawns subagents in parallel
2. **Specialist subagents** each handle a bounded piece of the problem
3. The Orchestrator **assembles** results into the final structured report

This gives us two things the client needs:
- **Speed** — industry segment deep-dives run in parallel, not sequentially
- **Context management** — each subagent has a small, focused context window; no single agent accumulates unbounded state

---

### 2.2 Agent Map

```
User Input: "Methylene Chloride"
        │
        ▼
┌─────────────────────────┐
│     ORCHESTRATOR        │  ← Thin coordinator. Receives product name,
│                         │    calls Segment Discovery, then fans out.
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│  SEGMENT DISCOVERY      │  ← Finds top 5–10 industry segments with
│  AGENT                  │    directional % share. Returns structured list.
└─────────────┬───────────┘
              │  (returns: [Pharma 30%, Paint 20%, Electronics 15%, ...])
              │
              ▼  Fan-out: one subagent per segment, run IN PARALLEL
    ┌─────────┬──────────┬──────────┬─────────┐
    │         │          │          │         │
    ▼         ▼          ▼          ▼         ▼
┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐
│Segment│ │Segment│ │Segment│ │Segment│ │Segment│
│Deep   │ │Deep   │ │Deep   │ │Deep   │ │Deep   │
│Dive   │ │Dive   │ │Dive   │ │Dive   │ │Dive   │
│Agent 1│ │Agent 2│ │Agent 3│ │Agent 4│ │Agent N│
└───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘
    │         │          │          │         │
    └─────────┴──────────┴──────────┴─────────┘
              │
              ▼  Fan-in
┌─────────────────────────┐
│     SYNTHESIS AGENT     │  ← Assembles all segment reports into the
│                         │    final structured output (Excel / JSON / report)
└─────────────────────────┘
              │
              ▼
     Structured Output
```

---

### 2.3 Agent Responsibilities

#### Orchestrator Agent
- **Input**: Product name (string)
- **Responsibilities**:
  - Validate and normalize the product name
  - Call Segment Discovery Agent
  - Spawn one Segment Deep Dive Agent per discovered segment (parallel)
  - Pass results to Synthesis Agent
  - Return final output to user
- **Context budget**: Minimal — only coordinates, never accumulates research

---

#### Segment Discovery Agent
- **Input**: Product name
- **Output**: List of `{ segment: string, share_pct_approx: number, confidence: "high" | "medium" | "low" }` (5–10 entries)
- **How it works**:
  - LLM knowledge first (reliable for well-documented chemicals)
  - Web search supplement (trade reports, industry publications, chemical databases)
  - Returns ranked list, highest share first
- **Context budget**: Small — one focused research task

---

#### Segment Deep Dive Agent (one per segment, run in parallel)
- **Input**: Product name + one specific industry segment
- **Output**:
  ```json
  {
    "segment": "Pharmaceuticals",
    "share_pct_approx": 30,
    "application": "Solvent for API extraction and purification",
    "characteristics": [
      {
        "name": "Purity Grade",
        "detail": "Pharmaceutical grade (≥99.5%) required; USP/EP standards"
      },
      {
        "name": "Boiling Point",
        "detail": "39.6°C — enables low-temperature extraction without degrading heat-sensitive APIs"
      },
      {
        "name": "Non-reactivity",
        "detail": "Chemically inert to most APIs; critical to avoid side reactions"
      }
    ]
  }
  ```
- **How it works**:
  - LLM knowledge for the application (highly reliable for chemicals in known segments)
  - Web search for specific characteristics if LLM is uncertain
  - Returns exactly the fields needed — no extra context accumulated
- **Context budget**: Small — focused on one segment only

---

#### Synthesis Agent
- **Input**: All segment deep dive results (array of JSON objects)
- **Output**: Final structured report — either:
  - JSON (for downstream processing)
  - Formatted table (for direct client use)
  - Excel-compatible CSV (if client wants the spreadsheet format)
- **How it works**:
  - Assembles results
  - Sorts by % share descending
  - Applies consistent formatting
  - Flags any segments where confidence was low

---

### 2.4 Parallelism and Speed

The critical performance gain is the **fan-out of Deep Dive Agents**:

- **Sequential approach**: 8 segments × ~15 seconds each = **~2 minutes**
- **Parallel approach**: 8 segments running simultaneously = **~15–20 seconds total**

This is why subagents are essential — not just for context management, but for real speed.

---

### 2.5 Context Management Strategy

Each subagent is **context-isolated**:

| Agent | What it knows | What it does NOT carry |
|---|---|---|
| Orchestrator | Product name + segment list | Individual segment research |
| Segment Discovery | Product name only | Application/characteristic details |
| Deep Dive (per segment) | Product name + one segment | Other segments, full conversation history |
| Synthesis | All JSON results | Raw web search content, reasoning chains |

This prevents context bloat and ensures each agent stays fast and focused.

---

## 3. Feedback Loop — How Client Input Re-enters the System

This is the critical design question: when the client types something in the chat box, which agent handles it, and what happens to the tree?

### 3.1 Feedback Classification Agent

Every chat message first passes through a lightweight **Intent Classifier Agent** before anything else happens. It reads the message and the current tree state, then returns one of two intents:

| Intent | Description | Example |
|---|---|---|
| `CORRECTION` | Client is disputing a value or fact in the tree | "The pharma share should be ~40%, not 30%" |
| `FOLLOW_UP` | Client wants to go deeper on something | "What specific grades are used in paint stripping?" |

This classification step keeps the downstream agents clean — they never need to guess what the client meant.

---

### 3.2 Correction Flow

```
Client: "Pharma share is wrong, should be ~40%"
        │
        ▼
┌──────────────────────┐
│  INTENT CLASSIFIER   │  → intent: CORRECTION
│  AGENT               │    target_node: "Pharmaceuticals"
│                      │    correction: "share ≈ 40%"
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  CORRECTION AGENT    │  Receives: product name + affected segment
│                      │           + client correction as explicit context
│                      │  Re-runs the Segment Deep Dive Agent for THAT
│                      │  segment only — with the correction injected
└──────────┬───────────┘
           │
           ▼
  Tree node updated in place.
  Only the corrected branch refreshes — rest of tree unchanged.
```

**Key design decisions:**
- A correction triggers a **targeted re-run**, not a full regeneration
- The correction is passed as explicit context to the re-spawned Deep Dive Agent: *"The client indicates share is ~40% — use this as the anchor"*
- The agent still does its own research, but the client's input is weighted as a strong prior
- Other segments are untouched — no wasted compute

---

### 3.3 Follow-up Flow

```
Client: "What grades of Methylene Chloride are used in paint stripping?"
        │
        ▼
┌──────────────────────┐
│  INTENT CLASSIFIER   │  → intent: FOLLOW_UP
│  AGENT               │    related_node: "Paint & Coatings"
│                      │    question: "grades used in paint stripping"
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  CONVERSATION AGENT  │  Receives: product name + relevant tree node
│                      │           + client's question
│                      │  Researches the specific question (LLM + web search)
│                      │  Returns: a conversational answer
└──────────┬───────────┘
           │
           ├──► Sends answer to chat box (always)
           │
           └──► Optionally adds a new node to the tree
                (e.g., adds "Grade: Technical grade (98%)" under
                 Paint & Coatings > Characteristic Details)
```

**Key design decisions:**
- The Conversation Agent gets the **current tree node as context**, not the full tree — stays lightweight
- It decides whether the answer is tree-worthy (adds a node) or chat-only (just replies)
- This prevents the tree from bloating with every conversational exchange

---

### 3.4 Full System Flow with Feedback Loop

```
                    ┌─────────────────┐
                    │   CLIENT INPUT  │
                    │  (product name) │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  ORCHESTRATOR   │
                    └────────┬────────┘
                             │
                   ┌─────────┴──────────┐
                   │                    │
                   ▼                    ▼
          ┌──────────────┐     [Parallel Deep Dive Agents]
          │   SEGMENT    │──►  Agent 1, Agent 2 ... Agent N
          │  DISCOVERY   │           │
          └──────────────┘           ▼
                                ┌──────────────┐
                                │  SYNTHESIS   │──► Tree rendered to client
                                └──────────────┘
                                        │
                    ────────────────────┘
                    Client reviews tree
                    Client types in chat box
                    ────────────────────┐
                                        │
                                        ▼
                              ┌─────────────────┐
                              │ INTENT          │
                              │ CLASSIFIER      │
                              └────────┬────────┘
                                       │
                         ┌─────────────┴─────────────┐
                         │                           │
                         ▼                           ▼
               ┌──────────────────┐      ┌──────────────────┐
               │  CORRECTION      │      │  CONVERSATION    │
               │  AGENT           │      │  AGENT           │
               │  (re-runs one    │      │  (answers + may  │
               │   Deep Dive)     │      │   add tree node) │
               └────────┬─────────┘      └────────┬─────────┘
                        │                          │
                        ▼                          ▼
               Node updated in tree        Chat reply sent
                                      (+ optional node added)
```

---

### 3.5 What the Orchestrator Holds (State)

The Orchestrator maintains minimal shared state between the initial run and any feedback cycles:

| State field | Purpose |
|---|---|
| `product_name` | Passed to every agent |
| `tree_snapshot` | Current tree as JSON — updated after each correction |
| `session_id` | Links all agents in one product session |

No agent other than the Orchestrator holds this state. Subagents receive only what they need for their specific task.

---

## 4. Phase 2: Database Integration

When the client provides database credentials:

- A **Database Retrieval Agent** is added to the Segment Discovery step
- It logs into the specified database (Kompass, ICIS, ChemAnalyst, etc.), searches for the product, and extracts segment share data
- This agent runs **alongside** the LLM + web search path, and the Synthesis Agent reconciles the results
- The core architecture does not change — database is one more data source

---

## 4. Open Questions

Remaining before build starts:

1. **Which database**: Which login-protected database does the client have access to? (Kompass, ICIS, ChemAnalyst, other?) — needed to design the Phase 2 retrieval agent
2. **Chat correction behaviour**: When the client corrects a node in the tree via chat, should the system re-run the relevant agent to regenerate that node, or allow manual override?
3. **Export**: Should the final tree be exportable to Excel/PDF, or is the on-screen UI sufficient?
4. **Authentication**: Is this a multi-user product (each client has a login), or single-user (one client, no auth needed)?
