[![Walid Sharif · Robotics, AI and venture decisions · Perth, Western Australia](harbour.jpg)](https://walidsharif-dev.github.io/harbour-2050/)

I’m **Walid Sharif**, an entrepreneur in Perth, Western Australia. I use simulations to explore how robotics can change transport and industrial operations. If a port misses its deadline, would you change the dispatch order or buy another crane?

[About me](https://walidsharif.com/) · [The Sharif Letters on Substack](https://substack.com/@walidsharifdev) · [Studio](https://walidsharif.com/studio/) · [YouTube](https://www.youtube.com/@WalidSharifDev) · [X](https://x.com/WalidsharifDev) · [Ascentborn](https://ascentborn.com/)  
[Hugging Face](https://huggingface.co/walidsharif-dev) · [Kaggle](https://www.kaggle.com/walidsharifdev) · [ORCID](https://orcid.org/0009-0008-0214-3095) · [Research roadmap](https://github.com/walidsharif-dev/walidsharif-dev/blob/main/ROADMAP.md)

## HARBOUR 2050 · Would a second crane help?

**[Run the simulation](https://walidsharif-dev.github.io/harbour-2050/)** and choose **Add a crane**. In the opening scenario the final lift still finishes at 32 simulated seconds. Change the dispatch order and one crane finishes at 28. Tighten the cut-off to 26 seconds to see when the second crane matters.

Across 65 possible lane closures on this fictional quay, switching from order 123 to 231 gives one more on-time finish. It also doubles the number of incomplete shifts from four to eight. [Check the result](https://github.com/walidsharif-dev/harbour-2050#reproduce-the-closure-comparison) using the exported arrivals, one crane, four-second lifts and a 28-second cut-off.

I commissioned the simulation. The [project record](https://github.com/walidsharif-dev/harbour-2050#project-record) explains who contributed to the work. The results await independent replication and the paper has yet to undergo external peer review.

[Research notes](https://walidsharif.com/research/harbour-2050/) · [Technical paper (PDF)](https://walidsharif.com/research/harbour-2050/Intelligence-Before-Infrastructure.pdf) · [GitHub project](https://github.com/walidsharif-dev/harbour-2050)

## Civilisation 2222 · What would you fund first?

[Explore the fictional city](https://huggingface.co/spaces/walidsharif-dev/civilisation-2222) and compare two proposals with the same budget. Which constraint does each leave unresolved?

[About Civilisation 2222](https://walidsharif.com/lab/civilisation-2222/) · [Innovation Laboratory](https://walidsharif.com/lab/)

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

## Night Shift · Why do the counts change?

Night Shift counts all three arrivals within 40 seconds. Under order 123, **61 of 65** closures pass that test. In five of those shifts the last tractor arrives at 28 seconds. HARBOUR 2050 gives the crane until that same second to finish loading, so those five arrive too late for a four-second lift. That leaves **56 of 65** on time. Order 231 passes both tests in 57 cases. [Compare the two models](https://github.com/walidsharif-dev/walidsharif-dev/blob/main/ROADMAP.md#two-ways-to-count-a-shift).

[Explore the closure map](https://walidsharif-dev.github.io/night-shift/dispatch.html) · [Reproduce the comparison](https://github.com/walidsharif-dev/night-shift#when-a-different-dispatch-order-helps) · [Read the results](https://github.com/walidsharif-dev/night-shift/blob/main/closures.csv)

The harbour and costs are fictional. Each experiment runs in your browser. The repositories describe the assumptions and limits of each model.

[Editorial Policy](https://walidsharif.com/editorial-policy/)
