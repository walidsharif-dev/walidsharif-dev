[![Walid Sharif · Robotics, AI and venture decisions · Perth, Western Australia](harbour.jpg)](https://walidsharif-dev.github.io/harbour-2050/)

I’m **Walid Sharif**, a founder in Perth. I use small experiments to explore decisions I’d face before backing a technology venture. How does a robot respond when its route disappears? How many deliveries would make it worth paying for?

[My background](https://walidsharif.com/) · [My ORCID record](https://orcid.org/0009-0008-0214-3095) · [Ascentborn, entrepreneurship and mentorship](https://ascentborn.com/) · [Portfolio roadmap](https://github.com/walidsharif-dev/walidsharif-dev/blob/main/ROADMAP.md)

## Civilisation 2222 · What would you fund first?

In [Civilisation 2222](https://walidsharif.com/lab/civilisation-2222/), give two council members the same budget. Which constraint does each proposal leave unresolved? The fictional world links five experiments. The Planet futures model runs from 2026 to 2222.

[Launch on Hugging Face](https://huggingface.co/spaces/walidsharif-dev/civilisation-2222) · [Explore the Innovation Laboratory](https://walidsharif.com/lab/) · [More experiments on Hugging Face](https://huggingface.co/walidsharif-dev)

## HARBOUR 2050 · Would a second crane help?

I commissioned HARBOUR 2050 to compare dispatch decisions and crane capacity in a fictional terminal. OpenAI Codex assisted with development, analysis, testing and writing. The technical paper has not undergone external peer review, and the results have not been independently replicated.

**[Run HARBOUR 2050](https://walidsharif-dev.github.io/harbour-2050/)** and choose **Add a crane**. The final lift still finishes at 32 simulated seconds. Change priority and one crane finishes at 28. Tighten the cut-off to 26 seconds. Which combination meets it now?

The last tractor can reach the quay on time while the ship still misses its deadline. In the [research centre](https://walidsharif.com/research/harbour-2050/), test what a one-second delay costs across 65 possible lane closures.

[Read the technical paper (PDF)](https://walidsharif.com/research/harbour-2050/Intelligence-Before-Infrastructure.pdf) · [View the project on GitHub](https://github.com/walidsharif-dev/harbour-2050)

## A night in the harbour

**[Start the shift](https://walidsharif-dev.github.io/night-shift/)** and close the central lane. The blue robot takes six extra seconds. Follow its route in Detour, then turn the same journey into a print in Lightwake.

[Watch the 36-second walkthrough](https://walidsharif-dev.github.io/night-shift/watch.html) · [Explore the source](https://github.com/walidsharif-dev/night-shift)

| Experiment | Try one change | How it works |
| --- | --- | --- |
| [Detour](https://walidsharif-dev.github.io/detour/) | Close the northern bypass too. Which robot has to wait? | [A* and reservations](https://github.com/walidsharif-dev/detour) |
| [Reach](https://walidsharif-dev.github.io/reach/) | Reverse the elbow while keeping the gripper still. | [Inverse kinematics](https://github.com/walidsharif-dev/reach) |
| [Dock School](https://walidsharif-dev.github.io/dock-school/) | Train a rover, then seal the goal. | [Q-learning](https://github.com/walidsharif-dev/dock-school) |
| [Pilot or Pass?](https://walidsharif-dev.github.io/pilot-or-pass/) | Increase monthly volume from 791 to 792 moves. | [Trial economics](https://github.com/walidsharif-dev/pilot-or-pass) |
| [Lightwake](https://walidsharif-dev.github.io/lightwake/) | Draw three different prints from a single route history. | [Generative art](https://github.com/walidsharif-dev/lightwake) |

## Night Shift · When a better route makes a worse rule

Giving one robot priority resolved four blocked shifts in the simulation. Keeping that new order for every shift made the overall result worse. The original order completed **61 of 65** cases. The replacement completed **57**. Choosing among six orders for each known closure found a complete schedule for all 65.

[Explore the closure map](https://walidsharif-dev.github.io/night-shift/dispatch.html) · [Reproduce the comparison](https://github.com/walidsharif-dev/night-shift#when-a-different-dispatch-order-helps) · [Read the results](https://github.com/walidsharif-dev/night-shift/blob/main/closures.csv)

The harbour and costs are fictional. Each experiment runs in your browser. I use OpenAI Codex to help develop, document and test the work. The repositories describe the assumptions and limits of each model.
