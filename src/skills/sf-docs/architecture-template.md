# Architecture

The shape of this system: what it is, what it talks to, what it's made of, and where it runs.
Code-level detail lives in `openwiki/`. Significant decisions live in `docs/adr/`.

## Context (C4 level 1)
<!-- The system as one box: who uses it and which other systems it talks to. -->
```mermaid
flowchart LR
  user[User] --> system[This system]
  system --> other[Other system]
```

| Actor / system | Relationship |
|---|---|

## Containers (C4 level 2)
<!-- The deployable/runnable parts: apps, services, databases, queues. -->
```mermaid
flowchart LR
  api[API] --> db[(Database)]
```

| Container | Technology | Responsibility | Code |
|---|---|---|---|

## Integration boundaries
| External system | Direction | Protocol | Owned by | Notes |
|---|---|---|---|---|

## Deployment
| Environment | Where it runs | How it's deployed | Config profile |
|---|---|---|---|

## Key decisions
<!-- Links to the ADRs that shaped this. -->
-
