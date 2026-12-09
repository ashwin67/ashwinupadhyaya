---
layout: post
title: Building a magical gaming table
date: 2026-12-09
---

With all the AI advances, I started to feel that my software skills were atrophying. More importantly, I started questioning the use of my software coding skills. And whether any knowledge skills were useful anymore.

But one day last month, I looked at the pile of hardware sitting idle on my table. 

- An Annin Robotics AR3 6-axis robot arm that I built two years ago with a lot of reliability issues.
- A really old TurtleBot3 Burger collecting dust.
- An Anycubic Vyper 3D printer which is not great but was usable.
- Some boards like a Raspberry Pi 3B, an Arduino Mega and various electronic components.
- Various equipment to put these things to use.

![Scavenged hardware](/images/diy/hardware_scavenged_parts.jpg)

So, I asked myself if I could really put my atrophying brain to good use and build something out of this.

Instead of buying a bunch of new hardware first, I started bouncing ideas around with Gemini Neon using whatever was already on my desk. We went through more than twenty concepts—from a signal-delayed "Mini-Mars" rover mission in the living room to ferrofluid sculptures.

With the help of Gemini, I generated and rejected at least 20 ideas but rejected most. Every idea I actually liked had the same three things: 
- Mechanical movements hidden from user's view.
- Reuse of parts from my hardware pile.
- Fun.

That is how I landed on Chaturanga (named after the ancient Sanskrit ancestor of chess). The idea is a living-room coffee table with a 2D CoreXY magnetic gantry hidden underneath to move chess pieces on its own, paired with a modular retro arcade console. Software and systems architecture are familiar ground for me; mechanical tolerances are not. So the real test was whether I could use AI based simulation and math to realize a mechanical system that demands high accuracies.

Thus began project chaturanga.
![Scavenged hardware](/images/diy/chess_table.png)
