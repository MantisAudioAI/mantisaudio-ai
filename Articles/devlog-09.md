---
title: "Developer Log #09 — Mantis Pocket"
description: "Why I'm designing Mantis Pocket, a mobile groovebox for making music on the go, and how it's coming together alongside the rest of the Mantis lineup."
image: Articles/devlog-09-banner.png
---

![Mantis Pocket](devlog-09-banner.png)

# Developer Log #09 — Mantis Pocket

### A Studio for the Time I Actually Have

Most of what I build at Mantis Audio AI lives in the big studio world: plugins, DAWs, hardware style instruments. I love that world.

But I have to be honest about how I make music most weeks. Between kids, work and grad school, I can't get into my studio nearly as much as I'd like. What I do have, almost all the time, is my phone.

That gap is the reason for Mantis Pocket.

#### The Need

I already make a lot of music on my phone. Sometimes it's a quick idea I have to catch before it's gone. Sometimes it turns into a full demo. Sometimes it becomes a finished song.

I've used Koala Sampler, FL Studio Mobile, Korg Gadget and SP-1200 style apps. They're all good at what they do. None of them quite fits the way I work: a fast groovebox I can sketch on that can also carry an idea all the way to a high-quality export.

I don't think I'm alone in that. A lot of people make music in the small pockets of time they have, on the device they already carry.

And a good mobile tool can be someone's first step into beatmaking, sampling and sound design, long before they buy a plugin or a synth. I don't want to build only for the studio and skip that person.

#### What Mantis Pocket Is

Mantis Pocket is a portable groovebox with a blue/gray hardware look: green LCDs, black pads, cyan accents. This week I locked the visual design across eight screens.

The plan includes:

- **Six tracks:** drums, a sampler and four ROMpler keyboard tracks
- **SoundFont (SF2) import**, so I can bring in my own instrument collection
- **Per-track FX** with shared delay and reverb, plus a **Freeze** option to keep CPU load and latency in check
- **Song mode** with pattern chains and scenes
- **Export options:** mastered or unmastered audio, stems or a full song with MIDI
- **Project Exchange**, a bundle that carries a song over to my MA-8000 recorder, the Mantis Four Track or another DAW

Use it as a scratch pad for ideas you'll finish on a bigger system later. Or finish the whole song right there.

#### Where It Stands

Mantis Pocket is the most demanding project on my list. Real-time audio on a phone, a sequencer, per-track effects and file exchange all have to work together without a single glitch.

That's not something I want to rush.

So I'm developing it steadily, alongside everything else in the Mantis lineup. The VSTs and standalone grooveboxes are only a few weeks away from at least beta releases.

The hardware work for Behringer and Akai models is moving along steadily too, on about the same timeline. Some of that depends on the manufacturers and developers updating their open source projects, so I'm building what I can now and staying ready for their next updates.

I wanted to write this down while the idea is fresh. This is a tool I really need, and honestly, I think a lot of other people need it too.
