---
layout: post
title: "Magical gaming table, Part 2: Engineering the workflow"
date: 2026-12-12
---

Once I decided to build [Chaturanga](/posts/2026-12-09-building-a-magical-gaming-table/), the obvious temptation was to start ordering parts and firing up the 3D printer. But I know from experience that these projects can start small and grow huge. Eventually, the complexity of managing all the things causes loss of focus and the project starts slowing down.

So, I decided to create an agentic project manager for the engineer in me. I also use this approach at work to tackle complex ideas. To break it down, here is what I do:

- Use a good tool such as Antigravity with Gemini Neon and set up a folder to work on.
- Connect relevant capabilities such as Google Drive, Github etc.
- Tell the agent that it is a technical project manager who will keep track of every aspect of the project
  - managing a kanban board
  - breaking down the project into multiple streams (mechanics, electronics, software, and the retro arcade module)
  - splitting the documentation into separate focused files instead of one giant unreadable doc (roadmap, architecture, BOM, decision register, and a test log)
  - keeping track of what is scavenged, what is ordered, and what is still missing
  - tracking verification gates so I don't jump ahead to cutting wood before the basics actually work

![Project management](/images/diy/chaturanga_project_management.png)

The biggest benefit is removing mental overhead when I actually sit down at the workbench. When I only have an hour in the evening, I don't want to spend half of it figuring out where I left off. Instead, I just open up antigravity and ask "What is the next step?". 

Sometimes that is as simple as pulling a power supply out of the old robot box or setting the DIP switches on a stepper driver. Once I say it is done, it checks off the list, updates the docs, and tells me what to do next. The progress percentage gives me a good feeling.

![chaturanga_kanban_progress](/images/diy/chaturanga_kanban_progress.png)

Since I have all the context in one place, it is easy to generate small tools like a Kanban board and 3D assembly viewers—and concept images too.

![chaturanga_concept](/images/diy/Chaturanga_Modular_Arcade_Concept.jpg)

I keep reinforcing the rules of the game as I learn. When it comes to managing this project, the AI does the job while I keep reviewing its performance and making sure that its philosophy is aligned with mine. This way, I get more time to focus on what I love most: Making things.