# Mollusk

> Status: in development · personal project
> Repository: [Ghigog/mollusk](https://github.com/Ghigog/mollusk)
> · private · Python + Rust + Ollama · last commit 27 December 2026

A creature that lives in a living-room NUC and runs it, so the machine is
operated by talking to him rather than through a desktop and a file manager.

## What Navi gave him

Navi ([Ghigog/navi-agent](https://github.com/Ghigog/navi-agent)) was a
separate app: an Electron desktop companion with a persistent mood. In
December 2026 she was folded into Mollusk, to:

1. bring all of her enhancements into one project, and
2. get off the Nintendo branding her name and look came from.

Already in Mollusk's code, and credited to her there:

- **Feelings** (`daemon/mind/feelings.py`) — Courage, Wisdom and Power, each
  high or low, picking one of eight feelings. A new Mollusk starts shy, like a
  new Navi.
- **The honesty rule** — a feeling may colour how he speaks, never what is
  true or what he did.
- **The gut** (`daemon/mind/watch.py`) — an answer that claims an action when
  no skill ran is caught before it is heard.
- **The hurt** (`daemon/mind/bond.py`) — a mean moment holds trust down until
  something kind repairs it.
- **Fatigue** — hours of model time tire him, and dozing brings him back.

What she also worked out, and hands over as lessons: deciding whether now is
a good time to speak (activity signal, interruption gate, silent-or-speak
turn), acting in other apps through the accessibility tree behind a
deny-by-default gate, and one mind on a server with several bodies (Mac,
Android, Telegram).

## A body you can read

A glowing text creature on a black screen with a `>_` prompt and no badges.
Position, tilt, colour and tail length show courage, wisdom, temperature and
how full the disk is. He speaks his answers in English or Spanish.

## Three processes

Ollama; a Python daemon holding the skills, the mind, the safety layer and
the agent loop; and the screen, now a native Rust app that replaces the
browser page, over WebSocket.

Exact commands ("pause", "louder") run with **no model call**. Anything else
goes to the brain, an Ollama tool-calling loop capped at five turns. A request
that worked is remembered, so a similar one later is quicker.

## The safety layer

Each call is judged on its **declared effects** rather than its arguments,
and returns allow, confirm or deny:

- **Allow** — reads.
- **Confirm** — system changes.
- **Deny** — privilege escalation, formatting a disk, writes to `~/.ssh`,
  shell rc files, or Mollusk's own code.

Deletes move to a daemon-owned trash and stay recoverable, so the only
confirmation is on emptying it.

> The README is candid that this is defence in depth, not a wall: a process
> the agent spawns can rewrite `guardrail.py`.

## Related

[Orison](orison.md) (game master) is the other local-model companion, and
also uses Navi's emotion system.
