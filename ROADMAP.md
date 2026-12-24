# Research roadmap

A harbour operator comparing dispatch with extra equipment needs to know what counts as success. The first check below compares two published simulations of the same fictional yard. The remaining questions are proposals.

## Two ways to count a shift

| Measure across 65 single closures | Fixed 123 | Fixed 231 |
| --- | ---: | ---: |
| All three tractors arrive by 40 s | 61 | 57 |
| Final lift finishes by 28 s with one crane and 4 s lifts | 56 | 57 |
| At least one tractor fails to arrive within the planning horizon | 4 | 8 |

The first measure favours order 123. The second favours 231 by one case. In five shifts under order 123, the last tractor arrives at exactly 28 s. The crane still needs four seconds. The two models agree on when the tractors arrive.

### Reproduce the comparison

1. Run `node benchmark.mjs --csv` in [Night Shift at 79ecbfa](https://github.com/walidsharif-dev/night-shift/tree/79ecbfad36e91f327c0a35c8f96030c7ae5b0292) using Node.js 24. The output should match the [published CSV](https://github.com/walidsharif-dev/night-shift/blob/79ecbfad36e91f327c0a35c8f96030c7ae5b0292/closures.csv).
2. Open `index.html` from [HARBOUR 2050 at 94ae605](https://github.com/walidsharif-dev/harbour-2050/tree/94ae60521c53e3faaf78484413d20968d499a845) and follow the [Closure lab export and check instructions](https://github.com/walidsharif-dev/harbour-2050/tree/94ae60521c53e3faaf78484413d20968d499a845#reproduce-the-closure-comparison).
3. Keep rows with one crane and a fixed order. Match each row to Night Shift by `x`, `y` and the three-digit policy. If any arrival is missing, the corresponding Night Shift value should be blank. Otherwise compare the largest of the three arrival times with that value.

All 390 combinations of six orders and 65 closures matched in this check. The comparison uses one layout and related routing methods. It establishes consistency between the two examples. Independent replication and testing against real operations remain open.

## Next questions

| Project | Current capability | Next question |
| --- | --- | --- |
| [HARBOUR 2050](https://github.com/walidsharif-dev/harbour-2050) | Routing and crane queues | How does the choice change if incomplete shifts cost more than late ones? |
| [Civilisation 2222](https://walidsharif.com/lab/civilisation-2222/) | Choices in a fictional city | Which constraints remain after two different uses of the same budget? |
| [Night Shift](https://github.com/walidsharif-dev/night-shift/blob/main/ROADMAP.md) | Harbour robotics simulator | Which closures change the preferred order as the cut-off moves? |
| [Detour](https://github.com/walidsharif-dev/detour/blob/main/ROADMAP.md) | Multi-robot pathfinding with A* | Which robot has to yield to restore a blocked shift? |
| [Reach](https://github.com/walidsharif-dev/reach/blob/main/ROADMAP.md) | Two-link inverse kinematics | Can a keyboard user complete a cargo transfer? |
| [Dock School](https://github.com/walidsharif-dev/dock-school/blob/main/ROADMAP.md) | Q-learning rover simulator | How does a frozen policy perform on an unfamiliar grid? |
| [Pilot or Pass?](https://github.com/walidsharif-dev/pilot-or-pass/blob/main/ROADMAP.md) | Robotics trial payback model | How do missed shifts change the recovery period? |
| [Lightwake](https://github.com/walidsharif-dev/lightwake/blob/main/ROADMAP.md) | Generative art from robot routes | Can a viewer distinguish a wait from a second visit? |

## Near term

Repeat the published examples across browsers. Record issues that affect first-time use, including keyboard navigation, reduced motion and the smallest screen tested. Confirm that the two routing engines stay in step.

## Further experiments

Compare a frozen rover policy with a replanned route on a changed map. Use synthetic shifts to show what delays could do to the cash model, with every conversion from time to cost explicitly stated. The current projects use separate assumptions and do not yet make that conversion.

## Longer term

Explore whether one fictional shift could be replayed as a route, a budget decision and a print. Before linking the models, define how waiting, deadlines and missed deliveries are represented in each.

[Report an observation](CONTRIBUTING.md) · [Presentation guide](DESIGN.md)
