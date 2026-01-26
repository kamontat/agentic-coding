## Agentic Coding (AC)

We are trying to create agentic-coding framework that just works.

## Constitution

- The repository must have git initiated
- All documents should stay at `.agentic` directory
- Changes is the requests to create/update/modify/delete anything from repository
    - All Changes must have linked spec (even if spec is not existed yet)
- Specification is the single-source-of-truth of the user requirement
    - Example spec are `ui-design`, `techstack`, `parser-logic`, etc.

```
/                         <- Called **Root directory**
  .agentic/               <- Called **Agentic directory**
    changes/              <- Called **Changes directory**
      <changes-name>/     <- Called **Proposal directory**
        proposal.md       <- Show objective, and what need to changes (no technical)
        tasks.md          <- Show technical steps to implement the proposal
        tests.md          <- Show how to test the changes once it implement
        specs.md          <- Show the affacted spec
    specs/                <- Called **Canonical directory**
      <spec-name>/        <- Called **Spec directory**
        spec.md           <- Show purpose and requirement of the spec
        changelog.md      <- Show the historic changes
    memories/             <- Called **Memory directory**
      CONSTITUTION.md     <- Show set of rules must be always respect by AI
      <name>.md           <- Additional memory file when user ask to remember
    templates/            <- Called **Template directory**
      changes/            <- Called **Changes template directory**
        proposal.md.hbs   <- Proposal template
        tasks.md.hbs      <- Tasks template
        tests.md.hbs      <- Tests template
        specs.md.hbs      <- Affacted spec templates
      specs/              <- Called **Canonical template directory**
        spec.md.hbs       <- Spec template
        changelog.md.hbs  <- Spec changelog template
    README.md             <- Show explaination and introduction to agentic-coding mode
```

- `<changes-name>` should be short name (less than 6 word separated by dash)
- `<spec-name>` should be short name (less than 4 word separated by dash)

## Workflow

0. Use `agentic.0.initiate` (called `Initiate phase`)
    - analyze repository
    - initiate constitution
    - create AGENTS.md
1. Use `agentic.1-a.create-proposal <text>` (called `Create Proposal phase`)
    - find short name for the proposal
    - create proposal directory based on user argument (`.agentic/changes/<name>`)
    - filling necessary information by using changes template directory as base
2. Use `agentic.1-b.revise-proposal <text>` (called `Revise Proposal phase`) **[Optional]**
    - update proposal files based on user feedback
    - iterate until proposal meets expectations
    - no code implementation in this phase
    - *Skip if proposal from 1-a already meets expectations*
3. Use `agentic.2-a.prototype [proposal]` (called `Prototype phase`)
    - read task from proposal
    - create minimum working code that match proposal
    - create unit-test and/or e2e-test (if applicable)
    - validate the result match expectation from proposal
4. Use `agentic.2-b.refine <text>` (called `Refine phase`) **[Optional]**
    - update the code based on user argument
    - update the test based on user argument
    - update the proposal based on user argument
    - *Skip if implementation from 2-a already meets expectations*
5. Use `agentic.3.archive` (called `Archive phase`)
    - update affacted spec requirement (if applicable)
    - update affacted spec changelog
    - delete the proposal from change directory
6. Use `agentic.4.finalize` (called `Finalize phase`)
    - update document (e.g. README.md, docs/)
    - read previous chat to create git commit

### Individual flow

```mermaid
sequenceDiagram
    actor D as Dev
    participant M as branch/main
    actor A as AI

    D->>A: /agentic.0.initiate
    A->>M: init constitution/agents
    D-->>M: review

    D->>A: /agentic.1-a.create-proposal <text>
    A->>M: create file/folder
    D-->>M: review
    opt if proposal needs revision
        loop until proposal meets expectation
            D->>A: /agentic.1-b.revise-proposal <text>
            A->>M: update proposal files
            D-->>M: review
        end
    end

    D->>A: /agentic.2-a.prototype [proposal]
    A->>M: implement mvp code
    D-->>M: check the result
    opt if implementation needs refinement
        loop until met expectation
            D->>A: /agentic.2-b.refine <text>
            A->>M: implement more
            D-->>M: check the result
        end
    end

    D->>A: /agentic.3.archive [proposal]
    A->>M: update proposal and spec
    D-->>M: validate the result

    D->>A: /agentic.4.finalize
    A->>M: update docs and git commit
```

### Team flow

```mermaid
sequenceDiagram
    actor T as Team
    actor D as Dev
    participant M as branch/main
    participant F as branch/feature
    actor A as AI

    T->>A: /agentic.0.initiate
    A->>M: init constitution/agents
    T-->>M: review

    loop all planned stories
        T->>A: /agentic.1-a.create-proposal <text>
        A->>M: create file/folder
        T-->>M: review
        opt if proposal needs revision
            loop until proposal meets expectation
                T->>A: /agentic.1-b.revise-proposal <text>
                A->>M: update proposal files
                T-->>M: review
            end
        end
        destroy T
    end

    D-->>F: switch to feature branch
    D->>A: /agentic.2-a.prototype [proposal]
    A->>F: implement mvp code
    D-->>F: check the result
    opt if implementation needs refinement
        loop until met expectation
            D->>A: /agentic.2-b.refine <text>
            A->>F: implement more
            D-->>F: check the result
        end
    end

    D->>A: /agentic.3.archive [proposal]
    A->>F: update proposal and spec
    D-->>F: validate the result

    D->>A: /agentic.4.finalize
    A->>F: update docs and git commit
    D-->>F: push to remote (github)
```
