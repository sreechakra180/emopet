# EmoPet

A digital pet that remembers your day and reacts to your mood.

<!-- demo:start -->
[![Watch the demo of EmoPet](https://sreechakra180.github.io/project-videos/emopet/thumb.jpg)](https://sreechakra180.github.io/project-videos/emopet/)

**[Watch the video](https://sreechakra180.github.io/project-videos/emopet/)** (2:49, AI voice) · [Google Drive](https://drive.google.com/file/d/1SEjatt9tqGQyunwuexrQL1KxZZvEPQSo/view) · **[MP4 file](https://sreechakra180.github.io/project-videos/emopet/video.mp4)** · [Architecture](./ARCHITECTURE.md) · [Narration script](./DEMO_SCRIPT.md)

**Status:** Completed as a document - nothing built
<!-- demo:end -->

## The problem

Many people feel alone, and most apps do not remember how they felt yesterday.

## What it does

- A pet that grows with you
- Memory of shared moments
- Gentle daily check-in
- Plan in three phases

## How it works

```mermaid
flowchart LR
    n00["You<br/>Mood and moments"]
    n10["Pet memory<br/>What mattered"]
    n20["Reaction<br/>Comfort or play"]
    n30["Growth<br/>Baby to elder"]
    n00 --> n10
    n10 --> n20
    n20 --> n30
```

| Part | Where | What it does |
|---|---|---|
| Concept | `EmoPet.pdf` | Six-page product design |

## Design decisions

- Memory first, because it makes the pet personal

## Run it

```
Open EmoPet.pdf
```

## Built with

Product design document

## Known limits

- No code in this folder
- The document mentions beta users, but the folder holds no data that shows them
- Not a replacement for medical help
