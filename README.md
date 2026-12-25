<img src="images/cover.png" alt="Journey Bunny. Which ship should carry which cargo, why, and what would change the answer." width="100%">

# Journey Bunny

A planning tool for ship traders. It works out which ship should carry which cargo, explains why, and says what would change the answer.

| | |
|:--|:--|
| **When** | September to December 2026 (Term 7) |
| **Where** | Supply Chain Digitalisation and Design (40.318), SUTD |
| **Client** | Cargill Ocean Transportation |
| **Team** | Six: Joshua, Vivian, Nicole, Lincoln, Chris and Ray |
| **My part** | Pricing method, rate calculator, run comparison, the web app and the final build. I opened 33 of the 42 merged pull requests |
| **Built with** | Python, SciPy, FastAPI, React, TypeScript |
| **Code** | Private, shared only with the teaching team and Cargill |

## In short

Picture a trader with 15 ships and 11 cargoes. Three cargoes must be carried because the contracts are signed. The other eight are optional. Every ship is somewhere different, burns fuel differently and costs a different amount to hire.

That gives 165 possible pairs and about 449 million ways to combine them. Journey Bunny finds the best one, proves it is the best, and shows its reasoning.

**On Cargill's sample data:**

- All three signed cargoes are covered.
- The plan earns **$6.39 million** over ten voyages.
- That is **$156,526 more** than giving each cargo its best ship one at a time.
- It matches all 25 figures in Cargill's own worked example.

## What it does

| Question a trader asks | Tool |
|:--|:--|
| Which ship should take which cargo? | **Fleet Allocation** builds the best plan and proves it |
| Why this ship and not the next one? | **Vessel Leaderboard** ranks every ship and splits the gap into dollars |
| What price should I use? | **Rates & Offers** fills in missing prices and shows where each came from |
| What if fuel goes up or a port is slow? | **Scenario Analysis** finds the point where the plan should change |
| How do two plans compare? | **Compare Runs** puts them side by side |
| Can I just ask? | **BunnyGPT** answers in plain English, using the same calculations |

## See it on one cargo

Vessel A and Vessel B can both carry the same iron ore from Brazil to China. A comes out ahead, but only just.

<img src="images/why.png" alt="Vessel A costs $361,737 less to hire but $331,083 more in fuel and $21,217 less in freight, leaving a lead of $9,438, or 0.9 percent." width="100%">

A single "best ship" label would hide how close this is. The tool shows both ships and warns that a fuel rise of just 2.9% flips the answer. That is the chart at the top of this page.

## How it works

```mermaid
flowchart LR
    A[Ships, cargoes,<br/>ports, fuel prices] --> B[Work out<br/>every voyage]
    B --> C{Can it be done?<br/>Size, weight,<br/>depth, dates}
    C -- no --> D[Say why not]
    C -- yes --> E[Find the best<br/>whole plan]
    E --> F[Explain it]
    E --> G[Stress-test it]
```

The planning step is an optimisation problem. Each possible voyage is a yes or no. Each ship sails at most once, each signed cargo is carried exactly once, and the solver finds the most profitable set. It also proves that no other set earns more.

## Decisions that shaped it

**Prices first, our costs second.** Nineteen of the prices weren't in the data. Our first method worked them out from our own costs, which was circular: of course our plan looked fine against prices we had made ourselves. We changed it to start from market reference prices, use our costs only as a check, and label each price High, Medium or Low depending on how good the evidence is.

**Built, then thrown away.** I tried pricing ship hire by the month each cargo loads. It sounded right, but a ship is hired when it is handed over, not when it loads. We took it out and wrote down why.

**Total profit, not profit per day.** Traders often talk in daily earnings. Chasing that number gave a plan with just three voyages, because it dropped any voyage below the average even when it made money. Planning on total profit gave ten voyages and $3.6 million more, so we recommend that and show daily earnings next to it.

**A default that hid the answer.** In testing, one scenario search said "No switching point detected". The search was right, but by default it only looked at our own ships and left out the one that takes over. We changed the default to include every ship.

**Fewer steps.** In scripted walkthroughs, getting to a full fleet plan took six actions. After we changed what the app opens with, it took two.

## What makes it different

Big shipping platforms already plan voyages, and we didn't set out to replace them. We focused on the questions around the answer. Why this ship? How close was it? What would change my mind? All 61 pairs that can't work come with a reason, such as arriving 2.1 days after the loading window closes.

## Who did what

I led the scope and owned the pricing method, the rate calculator and run comparison. I also moved the app to React and brought everyone's work together for the final build. Vivian led the ranking and scenario work, Lincoln built BunnyGPT, Nicole took on the port map, and Chris and Ray ran the user testing.

We used AI coding tools throughout. That made checking more important, so the project has 856 automated tests, and we compared our results with every example Cargill gave us.

## Limits

- It plans one voyage per ship, not a whole year.
- Market prices are reasoned assumptions, not real quotes. Results move with them, from $4.1 million to $6.4 million.
- Weather, emissions and charges for port delays aren't included.

## Skills this shows

| Skill | Where |
|:--|:--|
| Operations research | Finding the best fleet plan and proving it |
| Commercial reasoning | Prices with evidence levels, not one guess |
| Sensitivity analysis | The point where the best choice changes |
| Leading a build | Scope, ownership and merging work from six people |

<sub>All ships, cargoes and prices are sample data made for the course. They are not real Cargill positions or rates.</sub>

[Back to my profile](https://github.com/joshualee123456)
