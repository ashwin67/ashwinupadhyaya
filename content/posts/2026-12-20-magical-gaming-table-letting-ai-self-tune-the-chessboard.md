---
layout: post
title: "Magical gaming table (jumping ahead!): Letting an AI agent self-tune my chessboard"
date: 2026-12-20
---

I am going to jump way ahead in this series and skip a few posts in between. Since [Part 2](/posts/2026-12-12-magical-gaming-table-part-2-engineering-workflow/), a lot has happened—assembling the CoreXY gantry, fighting belt clamps, wiring the electronics onto an MDF plank, figuring out why magnet-to-magnet chess pieces pull each other across the board, and designing 3D-printable pieces with flush IKEA screws underneath. I will come back and write those up properly later.

The reason I am skipping ahead today is simple: what just happened on my workbench genuinely amazed me, and I was too excited to wait.

First, look at the state of my test setup right now:

![My hotchpotch bench setup with a cardboard camera tower](/images/chaturanga/hotchpotch_bench_setup.jpg)

It is a complete hotchpotch. A hand-drawn pencil grid on a loose test board, a Raspberry Pi 3B balanced on a scrap of wood, and a spare Raspberry Pi Camera v2.1 held upright by a strip of cardboard and packing tape. Nothing here is finished—not even close. But I decided it was time for closed-loop autonomous testing.

### How this experiment started

I was actually stuck. I had just finished printing the 16 white chess pieces when my 3D printer's hotend broke, so I couldn't print the black pieces yet. At the same time, the wide-angle Pi Camera Module 3 I ordered was still two days away. I couldn't play a real game anyway.

So instead of pausing, I asked Antigravity a simple question: even with this crooked spare v2.1 camera, could it move all 16 white pieces from `a1–h2` all the way to `a7–h8` through crowded, difficult paths—taking a photo over SSH from the Raspberry Pi after every single move, checking with image processing whether the move actually worked, stopping to figure out a fix whenever something went wrong, and continuing up to a max of 100 moves?

It said yes. I taped the camera to the cardboard strip, lined it up until all 64 squares were in frame, kicked off the `/goal` prompt, and stepped back.

I want to be completely honest here: **I did not run these tests, tune the parameters, or debug the failures myself.** I prompted the agent, gave it serial access to the Arduino Mega and SSH access to the Raspberry Pi, and just watched it work.

Here is the 55-second recap of all 73 moves it ended up making:

<iframe width="560" height="315" src="https://www.youtube.com/embed/e0evqINC_GI" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### What amazed me most

What blew my mind wasn't that the pieces moved—I had already seen the gantry move. It was watching an AI agent actually *see* the physical world through a crooked cardboard-taped camera, notice when reality didn't match what it expected, stop safely, figure out why, change its own code, and carry on without asking me once.

To give a quick flavor of the kinds of things it caught and fixed on its own during those 73 moves:

- **Learning to see past the camera angle:** Tall pieces viewed from the side visually leaned into neighboring empty squares and triggered false alarms, so it switched to checking only where each piece's base meets the board.
- **Recovering from real physical slips:** When an off-center pawn missed the magnet, it wrote a small spiral pickup sweep to catch it automatically. When a heavy Rook dropped mid-move at higher speed, it slowed down, tuned the overshoot, recovered the piece, and never dropped one again.
- **Fixing its own blind spots:** It caught a bug where edge-row pieces weren't getting centered properly, and even rewrote its own path planner after spotting that a passing Rook had nudged a stationary neighbor when an open lane was right next door.

![Before and after results summary](/images/chaturanga/03_results_summary_table.jpg)

When it wrapped up, all 16 pieces were standing upright in two surprisingly straight lines on `a7–h7` and `a8–h8`, roughly within a millimeter of center. It then rolled all the improvements back into the main codebase, updated the tests, logs, and Kanban board, and committed everything to Git.

In [Part 1](/posts/2026-12-09-building-a-magical-gaming-table/), I wondered whether my software skills were atrophying in the age of AI. Watching an agent take a cardboard-taped camera, notice a slight nudge on a real piece of plastic, trace it back to its own code, fix it, and prove the fix on live hardware—all from a single prompt while I watched—gave me a very real glimpse of where engineering is heading.

I'm not lying but I am feeling as scared as I am excited by all of this.

And here is a quick phone video of the board running 8 continuous moves with those freshly tuned settings:

<iframe width="560" height="315" src="https://www.youtube.com/embed/6qZUKm-Q3iU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
