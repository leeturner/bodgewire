---
title: "Gary"
date: 2026-08-17
# Stable key. Machines link to this page by putting `chip: "gary"` on a parts
# entry in data/machines/<slug>/parts.yaml.
chipKey: "gary"
# Both numbers are printed on the chip in this machine. 318072-01 is the one I am
# confident is the part number; 5719 may be a variant or lot marking -- confirm.
partNumbers: ["CSG 318072-01", "5719"]
aka: []
# Referenced from the log entry that took them, not copied here. Captions say
# which board, because a photo is machine-specific while this page is not.
photos:
  - page: "/log/2026-08-17-out-of-the-cupboard"
    src: "under-gary.jpeg"
    alt: "Gary removed from its socket, showing heavy green corrosion on its legs, beside the empty and also corroded socket"
    caption: "Gary from this A500+ Rev 8A, after removal. Corroded legs, corroded socket contacts, and corrosion on the board beneath."
# Function and test procedure are now written from a source. Still flagged as a
# stub because the failure-mode section is genuinely open -- clear this once that
# is answered rather than once the page merely looks full.
stub: true
sources:
  - title: "The board itself"
    url: ""
    note: "Designator, part numbers, socketing and physical position read directly off the A500+ Rev 8A"
  - title: "CRG Discord"
    url: "https://www.youtube.com/@CRG"
    note: "Advice to pull Gary and inspect underneath it"
  - title: "RetroSix Wiki: Gary (Amiga 500)"
    url: "https://retrosix.wiki/wiki/gary-amiga-500"
    note: "Function, pinout diagram, and expected per-pin signal behaviour. Written for the A500, not the A500+"
---

## Why it mattered here

Gary is the chip the [CRG](https://www.youtube.com/@CRG) Discord told me to look
under first, before anything else on the board. The reason is physical rather than
functional: on an A500+ Gary sits immediately next to the real-time clock battery,
so when that battery leaks, Gary is the chip in the blast radius.

That advice was worth having. I would have cleaned what I could see on the surface
and assumed the sockets were fine.

## On this board

Read off the board rather than looked up:

- Silkscreened `GARY`, designator **`U5`**.
- Marked `CSG 318072-01` and `5719`.
- **Socketed**, in a 48-pin DIP socket — which is what made inspecting underneath
  it possible without desoldering anything.
- Physically the closest chip to the `BATTERY` footprint.

## What was found underneath

Pulling it out — see [Out of the cupboard]({{< relref "log/2026-08-17-out-of-the-cupboard" >}})
— turned up the worst damage on the board:

- Heavy corrosion on the chip's legs.
- Corrosion on the socket's contacts.
- Corrosion on the board visible through the socket window.

Two consequences follow from that, neither of which is about what Gary does:

**The socket is a replacement candidate, not a cleaning job.** Corroded contacts
make intermittent connections even once the chip itself is clean, and an
intermittent fault is far harder to chase than a dead one.

**Corroded legs mean the electrolyte wicked upwards.** That is the mechanism I was
warned about — the residue travels along legs and under solder mask — so what is
visible on the surface understates the extent. Whether Gary itself survived is an
open question until it is cleaned and inspected properly.

## What it does

From the [RetroSix Wiki page on Gary](https://retrosix.wiki/wiki/gary-amiga-500),
which is written for the A500 rather than the A500+:

> The Gary chip provides bus traffic control signals for the address and data bus.

It is a consolidation job rather than a new idea — it replaced a pile of discrete
74-series logic and PALs that earlier machines like the A1000 used to do the same
work. That is consistent with what it looks like on the board: a 48-pin gate array
sitting in the middle of everything rather than a processor with a job title.

The part that matters for diagnosing a dead machine: **the 68000 cannot read the
ROM without it.** Gary is in the path for the CPU to load Kickstart at all, so
nothing whatsoever happens if Gary is not working. It is not a chip that causes a
subtle fault in one subsystem; it is one that causes total silence.

That has an awkward implication for this board, and it is worth being explicit
about it: **a broken Gary and a missing Kickstart ROM produce the same symptom** —
nothing. Since [the ROM socket on this machine is
empty]({{< relref "log/2026-08-17-out-of-the-cupboard" >}}), I cannot form any
judgement about Gary until a ROM is in place. The ROM has to be resolved first, or
every test is ambiguous.

## Testing it

The [RetroSix Wiki page on Gary](https://retrosix.wiki/wiki/gary-amiga-500) has
what you need: an annotated pinout photograph showing all 48 pins, and a per-pin
reference of how each signal should behave in a working machine — steady 5V, steady
0V, pulsing, or a clock at a given frequency.

I am not going to reproduce that table here. Somebody sat down and compiled it, and
they fund the wiki through donations to keep it free. Copying it onto this site
would remove the reason to visit the page that paid for the work. **Go and read it
there, and drop them a donation if you can.**

The one thing worth saying about it that is not a copy: **most of Gary's pins are
steady DC levels**, and only a minority are pulsing or clock lines. That is useful
before buying tools — a multimeter gets you round a good deal of this chip, and the
oscilloscope is for the remainder rather than the whole job.

Four things about that procedure I need to be honest about before treating it as a
plan:

**It needs an oscilloscope, not a multimeter.** Most of the interesting pins are
described as *pulsing*, and a multimeter cannot tell you a pulsing line from a
badly-behaved one. The subset expected to sit steady at 5V or 0V can be checked
with a meter; the rest cannot.

**It needs the board powered.** Everything here is a live-signal test, so none of
it can happen until the board is cleaned, dried, and the PSU has been verified.

**It needs a ROM fitted.** Several signals are described as pulsing *during boot*
and then settling. With no Kickstart there is no boot, so those behaviours cannot
be observed as described.

**It is written for the A500.** Anything revision-specific needs checking against
an A500+ Rev 8A rather than assumed.

Once the board is clean, a ROM is fitted and the PSU is verified, the meter-testable
pins become a real test plan — and at that point the readings go into this machine's
measurements, because those are mine: what I actually measured on this board, next
to what the source says I should have seen.

## Failure modes

Still open. The source above describes how a *healthy* Gary behaves, which is not
the same as describing how it fails:

- What does a partly-dead Gary look like, as distinct from a dead one?
- Is Gary itself commonly killed by battery leakage, or does the chip usually
  survive while the socket and the traces around it fail?
- Can it be tested in circuit, or only by substitution?
- If substitution is the only real test, where does a replacement come from and at
  what price?
