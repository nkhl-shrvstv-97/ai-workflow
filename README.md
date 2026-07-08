# Local Developer AI Agent Workflow & Setup (Claude Code)

This repository documents a highly optimized, local developer workflow using Claude Code to automate requirement analysis, implementation planning, execution with checkpointing, code review, and git compliance. 

This workflow was built to scale personal development throughput, ensure strict code quality, and maintain state persistence across local agent sessions.

---

## Workflow Architecture at a Glance

The flowchart below illustrates the complete lifecycle of a task, from importing a Jira ticket to code review and PR generation.

```mermaid
graph TD
    %% Define styles
    classDef primary fill:#4F46E5,stroke:#312E81,stroke-width:2px,color:#fff;
    classDef secondary fill:#0D9488,stroke:#115E59,stroke-width:2px,color:#fff;
    classDef user fill:#D97706,stroke:#78350F,stroke-width:2px,color:#fff;
    classDef file fill:#374151,stroke:#1F2937,stroke-width:2px,color:#fff;

    %% Nodes
    A[Jira Ticket ID / Details] --> B(Claude Code Main Agent)
    B -->|Reads Instructions| C[CLAUDE.md]
    B -->|Calls Server| D(Atlassian MCP)
    D -->|Fetches Ticket Info| B
    
    B --> E{Existing Plan?}
    E -->|Yes| F[Prompt: Resume Plan?]
    E -->|No| G[Generate Baseline Plan]
    
    G --> H[PROBLEM_STATEMENT.md<br>IMPLEMENTATION.md<br>TEST_PLAN.md]
    H -->|Trigger Subagent| I(Gemini Subagent)
    I --> J[Alternative Implementation & Test Plan]
    
    H & J --> K{User Choice}
    K -->|Claude Plan| L[Selected Plan]
    K -->|Gemini Plan| L
    K -->|Tie-Breaker| M(Codex Judge Subagent)
    M -->|Evaluates both plans| L
    
    L --> N[Summarize & Get Go-Ahead]
    N -->|Approved| O(Execution Phase: Step-by-Step)
    
    O -->|Complete Step| P[Tick Checkbox in IMPLEMENTATION.md]
    P -->|Requires Permission| Q{User Approves Next Step?}
    Q -->|Yes| O
    Q -->|Session Interrupted| R[State Saved in IMPLEMENTATION.md]
    R -->|Restart Workflow| E

    O -->|All Steps Done| S(Pre-push Reviewer Subagent)
    S -->|Diff & Commit Analysis| T{Suggestions/Edits?}
    T -->|Yes| U[Iterate & Apply Changes]
    U --> S
    T -->|No| V(PR Helper Subagent)
    V -->|Git Commit & PR Description Compliance| W[Push & Create PR]

    %% Apply Styles
    class B,I,M,S,V primary;
    class K,Q,N user;
    class H,J,L,R file;
    class E,T secondary;
```

---

## Workflow Component Deep-Dive

### 1. Requirements & The "Tri-Agent Consensus" Model
When a task starts (typically triggered by providing a Jira ticket ID), the core agent initializes the environment:
* **Workflow Initialization & Information Gathering**: The Claude Code main agent reads `CLAUDE.md`, which contains the workflow rules. These instructions direct the agent to utilize the **Atlassian MCP (Model Context Protocol)** tool to fetch the ticket details, comments, and attachments to establish full context.
* **Dual-Plan Generation**:
  * **Claude** acts as the primary planner and creates standard target artifacts (`PROBLEM_STATEMENT.md`, `IMPLEMENTATION.md`, and `TEST_PLAN.md`).
  * A secondary **Gemini Subagent** is triggered in parallel to analyze the problem statement and suggest an alternative implementation approach and testing strategy.
* **Consensus & Selection**: 
  * I was presented with both approaches.
  * If the choice wasn't obvious, I could call upon a **Tie-Breaker Subagent (Codex)** to evaluate both plans objectively, analyze trade-offs (e.g., complexity, performance, maintainability), and recommend the superior design.

---

### 2. Checkpoint-Driven Execution & State Persistence
To prevent context loss during terminal terminations, rate limits, or manual session cancellations:
* **State Machine via Markdown**: The final approved implementation plan is documented directly within `IMPLEMENTATION.md` with task checkboxes (`- [ ]`).
* **Interactive Approvals**: The agent summarizes its planned action before starting the step. Once approved, it executes the step, verifies it, and updates the checkboxes in `IMPLEMENTATION.md` by marking them complete (`- [x]`).
* **Fault Tolerance**: If the session is interrupted, re-running the agent on the same ticket checks the existing `IMPLEMENTATION.md` checklist, automatically detects the last completed step, and asks: *"Would you like to resume implementing the plan?"*

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent as Claude Agent
    participant Plan as IMPLEMENTATION.md (Checklist)

    User->>Agent: Run ticket context
    Agent->>Plan: Check for existing checklist in IMPLEMENTATION.md
    alt Checklist exists
        Agent-->>User: "Previous implementation detected. Resume from step 3?"
    else Checklist does not exist
        Agent->>Plan: Create steps 1-5 checklist in IMPLEMENTATION.md
    end
    loop For each step
        Agent->>User: Summarize plan for Step X & ask permission
        User->>Agent: Approve
        Agent->>Agent: Run code edits & verify tests
        Agent->>Plan: Update checklist (- [x] Step X)
    end
```

---

### 3. Pull Request Lifecycle Subagents
Two dedicated subagents handle quality assurance and standard compliance before any code is pushed:

* **PR Reviewer Subagent**:
  * Runs locally right before pushing changes to GitHub.
  * Leverages Gemini within a Claude Code subagent to perform a comprehensive code review.
  * Analyzes the local changes (diff) against the target branch and compares them with existing commits on the PR to ensure continuity and prevent regressions.
  * Suggests improvements, refactoring targets, or missing edge cases, and could apply them with my consent.
* **PR Commit Helper Subagent**:
  * Helps generate high-quality commit messages and pull request descriptions.
  * Evaluates commit quality against the rules defined in [How to Write a Git Commit Message](https://cbea.ms/git-commit/) as well as an internal organization document for commit conventions, ensuring full compliance.

---

### 4. Terminal Automation & Workspace Orchestration
To optimize screen real estate and manage multiple CLI tools efficiently, custom shell functions were created in the Zsh environment configuration:

* **LTCG (Launch Terminal Claude Large)**:
  * **Why it was created**: The built-in terminal pane within the IDE (IntelliJ) is relatively small and constrained, which makes reading extensive agent plans and execution logs difficult.
  * **What it does**: Automatically opens a new, maximized external iTerm2 window, changes its directory to the current active project, and launches the Claude Code CLI in that dedicated window to maximize visual space.
  
* **LCG (Launch Claude Gemini Side-by-Side)**:
  * **Why it was created**: To easily coordinate multiple active local agent terminals simultaneously, allowing side-by-side comparison and coordination.
  * **What it does**: Launches the Claude Code CLI in the active IDE terminal pane, and concurrently opens a separate, external iTerm2 window, changes its directory to the active project, and launches a Gemini CLI/interaction session in it. This permits rapid manual context-switching and side-by-side agent interaction.

---

## Practical Learnings & Efficacy

* **High Efficacy in Solution Design**: I found this multi-agent setup to be highly effective for designing systems and outlining implementation plans before writing any code.
* **Efficacy in Implementation**:
  * The automated execution loop worked best for smaller, targeted features.
  * It performed exceptionally well for tickets that were highly detailed and clear (usually written by other AI planning agents with explicit problem statements and acceptance criteria).
* **My Intervention & Iteration Loop**:
  * For larger tasks, I usually intervened a lot during the implementation phase.
  * My typical debugging loop involved asking a separate running Claude Code agent to run the system with the newer changes using the bash tool, read if there were any errors, fix them, and run again to check.
  * Once I confirmed that a solution worked, I would write the verified approach to the end of `IMPLEMENTATION.md` as notes for the main agent to ingest and continue from.

---
*Created as part of the AI Workflow Walkthrough portfolio using antigravity cli with gemini 3.5 flash.*
