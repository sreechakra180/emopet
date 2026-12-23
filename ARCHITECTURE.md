# Architecture: EmoPet

## Overview

Many people feel alone, and most apps do not remember how they felt yesterday. A digital pet that remembers your day and reacts to your mood.

## Diagram

```mermaid
flowchart LR
  n0["You<br/><small>Mood and moments</small>"]
  n1["Pet memory<br/><small>What mattered</small>"]
  n2["Reaction<br/><small>Comfort or play</small>"]
  n3["Growth<br/><small>Baby to elder</small>"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Concept | `EmoPet.pdf` | Six-page product design |

## Data flow

1. Create a pet
2. Share how you feel
3. The pet remembers
4. It reacts and grows

## Key design decisions

- Memory first, because it makes the pet personal

## Limitations and current status

**Status:** Completed as a document - nothing built

- No code in this folder
- The document mentions beta users, but the folder holds no data that shows them
- Not a replacement for medical help
- The most points are given for a crisis, which rewards feeling bad
- There is no plan for a person in real danger
- Training on therapy conversations needs the clear permission of the patients
