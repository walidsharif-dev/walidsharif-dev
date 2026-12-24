[![Walid Sharif · Robotics, AI and venture decisions · Perth, Western Australia](harbour.jpg)](https://walidsharif-dev.github.io/night-shift/)

I’m **Walid Sharif**, a founder in Perth. I build small experiments to explore decisions I’d face before backing a technology venture. How does a robot respond when its route disappears? How many deliveries would make it worth paying for?

[My background](https://walidsharif.com/) · [Ascentborn, entrepreneurship and mentorship](https://ascentborn.com/) · [Portfolio roadmap](https://github.com/walidsharif-dev/walidsharif-dev/blob/main/ROADMAP.md)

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

## When a better route makes a worse rule

Giving one robot priority resolved four blocked shifts in the simulation. Keeping that new order for every shift made the overall result worse. The original order completed **61 of 65** cases. The replacement completed **57**. Choosing among six orders for each known closure found a complete schedule for all 65.

[Explore the closure map](https://walidsharif-dev.github.io/night-shift/dispatch.html) · [Reproduce the comparison](https://github.com/walidsharif-dev/night-shift#when-a-different-dispatch-order-helps) · [Read the results](https://github.com/walidsharif-dev/night-shift/blob/main/closures.csv)

The harbour and costs are fictional. Each experiment runs in your browser. I use OpenAI Codex to help develop, document and test the work. The repositories describe the assumptions and limits of each model.
