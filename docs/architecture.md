# Architecture

## Scope of this release

Current implementation (v0.2.1 experimental pre-release): **local Markdown workspace + optional Git transport + optional Google Drive adapter**. GitHub works through ordinary Git credentials and remotes, not a dedicated REST API adapter. Drive uses explicit Markdown push/pull with Desktop OAuth (`drive.file`) and an app-visible folder. Offline fake-API tests and OAuth doctor tests have passed; real-account OAuth and end-to-end transfers remain unverified.

```mermaid
flowchart LR
    U[User / assistant] -->|Verified explicit checkpoint| CLI[Python CLI]
    CLI --> CORE[Validation + document core]
    CORE --> FS[Local Markdown files]
    FS --> GIT[Local Git repository]
    GIT -->|Explicit user-triggered push| REMOTE[GitHub or other Git remote]
    FS --> RESUME[Bounded resume context]
    RESUME --> NEW[New AI conversation]
    FS --> DRIVE[Experimental Drive adapter]
    DRIVE -->|Explicit push / pull| FOLDER[App-owned Drive folder]
    OAUTH[Desktop OAuth drive.file] --> DRIVE
```

## Data model

Each project has a stable, lowercase/hyphenated slug and seven Markdown documents. `CURRENT_STATE.md` reserves an explicitly delimited managed block. Checkpoint edits only this block and appends to `SESSION_LOG.md`; optional dated entry goes to `DECISIONS.md`. Other manual notes remain. `PROJECTS_INDEX.md` lists project links.

Storage independence is achieved through plain Markdown files. The v0.2 Drive adapter preserves that document schema. A general provider interface is a future refactor, not yet shipped.

## State transition

```mermaid
stateDiagram-v2
    [*] --> Initialized: init + create
    Initialized --> Active: explicit checkpoint
    Active --> Active: explicit checkpoint
    Active --> Resume: read documents
    Resume --> Active: next session and later checkpoint
```

## Consistency and safety

- A checkpoint validates inputs before writing. It uses atomic replacement for each file, but **not** an atomic multi-file transaction.
- The user may provide `--expected-state-sha256` to reject a stale `CURRENT_STATE.md` version. Without the precondition, a later checkpoint overwrites the managed state section (history remains appended).
- The Git layer refuses an already-staged unrelated index and stages only supplied managed paths; `sync` requires a clean working tree and tests remote commit ancestry before pushing. No force push.
- Basic regex checks for obvious secrets and symlink checks are defense-in-depth, not comprehensive guarantees.
- Trust boundary: the CLI cannot prove that the supplied status is factual; an assistant must label verified vs inferred details before calling it.

## Next architecture milestone

Complete the [operator-run live OAuth acceptance](drive-oauth-acceptance.md) before calling the experimental adapter production-tested. Then prioritize concurrency-safe write preconditions, explicit conflict visualization and recovery from partial transfers. A general provider protocol (create/read/write/verify/history) remains a possible later refactor. See [roadmap](roadmap.md).

## Experimental Google Drive adapter — v0.2

`src/chathandoffkit/drive_backend.py` is an optional module. Installed-app OAuth (`drive.file`) creates an app-owned private folder. A local ignored `.chathandoff/drive.json` persists its folder ID and per-document SHA-256 last-transfer baseline. `drive push` and `drive pull` are explicit and compare both sides before writing. No automatic deletions or GitHub↔Drive two-way synchronization. CI exercises a fake Drive API rather than live OAuth.

```mermaid
flowchart LR
    M[Portable Markdown Memory] --> C[Explicit CLI checkpoint]
    C --> G[Git remote / GitHub]
    M --> A[Experimental Drive adapter]
    O[User-granted OAuth drive.file] --> A
    A --> D[App-owned Drive folder]
    A --> S[Local baseline & conflict checks]
```
