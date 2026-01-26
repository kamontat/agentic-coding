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
      <changes-name>/     <- Called **Plan directory**
        proposal.md       <- Show objective, and what need to changes (no technical)
        tasks.md          <- Show technical steps to implement the plan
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

1. Use `agentic.0.initiate [text]` (called `Initiate phase`)
    - analyze repository
    - initiate constitution
    - create AGENTS.md
2. Use `agentic.1-a.create-plan <text>` (called `Create Plan phase`)
    - find short name for the plan
    - create plan directory based on user argument (`.agentic/changes/<name>`)
    - filling necessary information by using changes template directory as base
3. Use `agentic.1-b.refine-plan <text>` (called `Refine Plan phase`) **[Optional]**
    - update plan files based on user feedback
    - iterate until plan meets expectations
    - no code implementation in this phase
    - *Skip if plan from 1-a already meets expectations*
4. Use `agentic.2-a.build-app [plan]` (called `Build App phase`)
    - read task from plan
    - create minimum working code that match plan
    - create unit-test and/or e2e-test (if applicable)
    - validate the result match expectation from plan
5. Use `agentic.2-b.iterate-app <text>` (called `Iterate App phase`) **[Optional]**
    - update the code based on user argument
    - update the test based on user argument
    - update the plan based on user argument
    - *Skip if implementation from 2-a already meets expectations*
6. Use `agentic.3.archive [plan]` (called `Archive phase`)
    - update affacted spec requirement (if applicable)
    - update affacted spec changelog
    - delete the plan from change directory
7. Use `agentic.4.deploy` (called `Deploy phase`)
    - update document (e.g. README.md, docs/)
    - read previous chat to create git commit

### Individual flow

```mermaid
sequenceDiagram
    actor D as Dev
    participant M as branch/main
    actor A as AI

    D->>A: /agentic.0.initiate [text]
    A->>M: init constitution/agents
    D-->>M: review

    D->>A: /agentic.1-a.create-plan <text>
    A->>M: create file/folder
    D-->>M: review
    opt if plan needs refinement
        loop until plan meets expectation
            D->>A: /agentic.1-b.refine-plan <text>
            A->>M: update plan files
            D-->>M: review
        end
    end

    D->>A: /agentic.2-a.build-app [plan]
    A->>M: implement mvp code
    D-->>M: check the result
    opt if implementation needs iteration
        loop until met expectation
            D->>A: /agentic.2-b.iterate-app <text>
            A->>M: implement more
            D-->>M: check the result
        end
    end

    D->>A: /agentic.3.archive [plan]
    A->>M: update plan and spec
    D-->>M: validate the result

    D->>A: /agentic.4.deploy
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

    T->>A: /agentic.0.initiate [text]
    A->>M: init constitution/agents
    T-->>M: review

    loop all planned stories
        T->>A: /agentic.1-a.create-plan <text>
        A->>M: create file/folder
        T-->>M: review
        opt if plan needs refinement
            loop until plan meets expectation
                T->>A: /agentic.1-b.refine-plan <text>
                A->>M: update plan files
                T-->>M: review
            end
        end
        destroy T
    end

    D-->>F: switch to feature branch
    D->>A: /agentic.2-a.build-app [plan]
    A->>F: implement mvp code
    D-->>F: check the result
    opt if implementation needs iteration
        loop until met expectation
            D->>A: /agentic.2-b.iterate-app <text>
            A->>F: implement more
            D-->>F: check the result
        end
    end

    D->>A: /agentic.3.archive [plan]
    A->>F: update plan and spec
    D-->>F: validate the result

    D->>A: /agentic.4.deploy
    A->>F: update docs and git commit
    D-->>F: push to remote (github)
```
