---
title: "Out of the cupboard"
date: 2026-08-17
draft: false
machine: "amiga-500-plus"
outcome: "pending"
tags: ["battery damage", "cleaning", "getting started", "kickstart rom"]
# Social card image. Without this, bundle order picks alphabetically and a macro
# close-up ends up as the link preview; the whole board reads better at 1200x630.
socialImage: "full-motherboard.jpeg"
# What I watched around this entry. `note` is what it gave me -- fill it in after
# watching, not before. status: watched | queued
videos:
  - title: "Amiga 500+ Gary and Board repairs"
    channel: ""
    url: "https://www.youtube.com/watch?v=agAn9Er2v1E"
    published: "2024-03-31"
    status: "queued"
    note: >
      Same machine, same fault. Notably the owner lost socket positions and several
      of Gary's legs while removing it for cleaning -- which is the exact operation
      I have already done, apparently more luckily than I realised.
---

The Amiga has come back out of storage, and this is where the documenting starts —
which means the first thing I have to write down is a mistake I made before I
knew it was one.

## What I got wrong the first time

When I originally opened the machine and found the green crust around the
real-time clock battery, I desoldered the battery and removed it. That felt like
the fix. It was not.

The leaked electrolyte is alkaline, and it is hygroscopic — it pulls moisture out
of the air. Taking the battery out stops the leak getting *worse*, but the residue
that has already spread across the board carries on attacking traces, pads and IC
legs for as long as it is sitting there. Neutralising and cleaning it off is the
actual repair. I did not know that, so the board went into a cupboard with the
residue still on it, and has been quietly getting worse ever since.

{{< requester title="Operator Error" button="Continue" >}}
Removing a leaking battery is not the same as dealing with a leaking battery.
Neutralise and clean the residue, or the damage keeps spreading in storage.
{{< /requester >}}

## The board

{{< photo src="full-motherboard.jpeg" alt="The full Amiga 500+ motherboard out of its case, sitting on a black surface" caption="The whole board. Silkscreen bottom right reads **C= A500+ REV 8A**, and next to it the development codename **B52/ROCK LOBSTER**." >}}

Two useful things came out of just looking at it properly.

**The board is a Rev 8A.** That is printed on the silkscreen bottom right, so
that is one blank in the record filled in without needing to measure anything.

**The Kickstart ROM is missing.** The socket labelled `ROM`, below and left of Fat
Agnus, is empty. I only noticed when I got the machine out this time. Without a
Kickstart ROM the machine cannot boot at all, no matter what else is or isn't
wrong with it — so that is a hard blocker sitting on top of the corrosion problem
rather than a symptom of it.

There is also what looks like an aftermarket ROM switcher daughterboard soldered
in near the keyboard connector, which may well explain where the ROM went. I need
to confirm what that board actually is before drawing conclusions.

## Where the battery was

{{< photo src="old-battery-location.jpeg" alt="Close-up of the empty battery footprint, showing turquoise corrosion across surrounding pads, vias and resistor legs" caption="The empty `BATTERY` footprint. Note that the corrosion is not confined to it — there is verdigris on vias, resistor legs and solder joints well outside the outline." >}}

This is the bit that makes the scale of the problem obvious. The battery itself is
long gone, but the pale turquoise crust has spread across the surrounding vias and
component legs — `R113`, `R141`, `R132`, `R102`, `C12`, and onwards toward `U12`.

Every one of those green patches is a solder joint or a via that needs
neutralising, cleaning, and then testing.

{{< photo src="corrosion-under-battery.jpeg" alt="Close-up showing corrosion on the solder joints of U12 and U13 and on nearby header pins" caption="Looking the other way from the battery footprint: corrosion on the pins of `U12` (SN74LS244N) and `U13` (DM74LS373N), and on the header pins to the right." >}}

`U12` and `U13` are 74LS-series buffers in the area the board labels `DATA PATH`,
and they sit right next to the battery. Their solder joints have taken a lot of
it. The header pins to the right of them have visible green on several pins too,
so the residue has travelled in that direction as well.

## Gary

{{< photo src="under-gary.jpeg" alt="The Gary chip after removal from its socket, with heavy green corrosion on its legs, lying beside the empty and also corroded socket" caption="Gary (`U5`) after I pulled it out to look underneath. The legs are heavily corroded, and so are the socket contacts and the board beneath it." >}}

Gary — `U5` on this board, and physically the chip closest to the battery — is
where the [CRG](https://www.youtube.com/@CRG) Discord told me to look first. On
their recommendation I pulled it out of its socket, and that is where the worst of
the damage turned out to be: the legs are badly corroded, and so are the socket
contacts and the board visible through the socket window.

I would not have thought to do that on my own. I would probably have cleaned what
I could see and assumed the sockets were fine.

That matters more than it might look. A corroded socket makes intermittent
contact even after the chip is cleaned, so the socket is a candidate for
replacement rather than just cleaning. And the legs being corroded means the
electrolyte wicked *up* the pins, which is exactly the mechanism I was warned
about: what you can see on the surface is not the full extent.

## The plan

1. **Photograph everything** — done, though I will want more once it is clean and
   under magnification.
2. **Clean.** White vinegar to neutralise the alkaline residue, distilled water to
   rinse the vinegar off, then 99% isopropyl alcohol, then dry thoroughly. Days of
   drying, not hours.
3. **Inspect under magnification** to find the real extent — including scraping
   back solder mask where a trace is suspect but not visibly broken.
4. **Map the damage** net by net against the schematic, starting with the `U5`
   socket, `U12` and `U13`, and record every reading.
5. **Source a Kickstart ROM**, and work out what the ROM switcher board is.
6. **Sort the PSU** before the board ever sees voltage again.

## What I am not doing

Powering it on. Not to see what happens, and not for a better story. There is
nothing to learn from applying voltage to a corroded board that I cannot learn
more safely with a multimeter and no power at all.

## Next

Clean the board and see what is actually left of it.
