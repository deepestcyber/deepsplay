# 38. The rotation moves on after an override or interrupt

Date: 2026-12-04

## Status

Accepted

Amends [25](0025-time-windows-and-overrides.md) and
[32](0032-interrupts.md).

## Context

When an override or an interrupt ends, the screen goes back to the rotation
with the page it cut off, shown again with a fresh display time (ADR 25,
ADR 32). A page that was nearly over then runs its full time again, and a
page that is often cut off, by a doorbell interrupt for example, is seen
more than the others.

## Decision

A rotation page cut off by an override or an interrupt counts as done, as
if it had called `Deepsplay.done()` (ADR 31): when the screen goes back to
the rotation, it goes on with the next page, in sequential order the one
after it, in random order a new pick (ADR 37). If that is the same page (a
single active page), it is loaded again.

This holds however the override or interrupt ends (its window or duration,
`done()`, `DELETE`), and when several of them followed each other before
the rotation came back.

Unchanged: an override cut off by another override or an interrupt comes
back while its window is open, and an interrupt cut off by another one does
not (ADR 25, ADR 32).

## Consequences

- No page is shown twice in a row because of an interruption, and an
  interruption never extends a page's share of the rotation.
- A page cut off right after it appeared is not seen in that round.
