---
project_outline: "[[00-project/01-project-outline]]"
---


<!-- @slide Title -->
<!-- @layout AAB -->
<!-- @slide-gradient right zinc-950 45% -> teal-950 -->

<!-- @set-align left -->

<!-- @space -->

<!-- 5xl -->
# Camera-Based Monitoring, Automatic Tracking, and Route-Behaviour Analysis of Ant Colony Individuals

<!-- @color teal-300 -->
Author: Yusuf Atakan AKYUZ  
Neptun: OKG649  
Supervisor: Tamás STORCZ  
Project ID: 2026-ST-04

<!-- @space -->

***

<!-- @gradient left teal-900/40 -> transparent 70% -->
<!-- @contain -->

![Red wood ant](images/ant.png)

---

<!-- @slide Problem -->
<!-- @layout AAB -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Problem

<!-- @set-align left -->

- Ants mark the routes they use often with **pheromone**. This is central to how a colony coordinates its movement without a leader.

<!-- @reveal 1 -->
- Pheromone trails **cannot be seen** in a video.

<!-- @reveal 2 -->
- Ant **movement** can be seen.

<!-- @reveal 3 -->
<!-- @callout question -->
> Can we track ants in an ant farm and estimate the pheromone trails from their routes? And can we predict the path an ant will take next?

<!-- @reveal end -->

***

<!-- @bg teal-950/30 -->
<!-- @contain -->

![Ant trails branching from the nest towards the food](images/trails.png)

---

<!-- @slide Project idea -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### From video to trails

```mermaid
  %%{init: {"themeVariables": {"lineColor": "#5eead4", "edgeLabelBackground": "transparent"}, "themeCSS": ".edgeLabel, .edgeLabel p, .edgeLabel span, .labelBkg { background: transparent !important; background-color: transparent !important; color: #99f6e4 !important; }"}}%%
flowchart LR
  V["Multi-camera<br/>video"] --> D["Detect<br/>ants"]
  D --> I["Identify<br/>virtual ID"]
  I --> T["Track<br/>trajectories"]
  T --> P["Estimate<br/>pheromone trails"]
  P --> G["Predict<br/>an ant's path"]
  classDef see fill:#042f2e,stroke:#2dd4bf,stroke-width:2px,color:#ccfbf1
  classDef infer fill:#451a03,stroke:#f59e0b,stroke-width:2px,color:#fef3c7
  class V,D,I,T see
  class P,G infer
  linkStyle default stroke:#5eead4,stroke-width:2px
```

<!-- @reveal 1 -->
The estimate is **indirect**: it comes from movement, not from a chemical measurement.

<!-- @reveal end -->

<!-- @note -->
> **Virtual ID:** a number the software gives an ant so it can be followed from frame to frame. Nothing is put on the ant. If the ant is lost, its trajectory ends; when it reappears it gets a new ID.

---

<!-- @slide Target users -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Target users

<!-- @set-align left -->
<!-- @set-width 70% -->

**Researchers** who study ant behavior and swarm intelligence. The system has one role: the **Researcher**.

<!-- @reveal 1 -->
The researcher wants to:

- see where each ant went
- find the frequently used pathways
- see the estimated pheromone trails and how they form
- compare a predicted path with the trajectory the ant actually followed
- know how reliable the tracking is

<!-- @reveal end -->

---

<!-- @slide Planned scope -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Planned scope

<!-- @set-align left -->
<!-- @columns 2 4 -->

### In scope

- Real ants, ant farm, several cameras
- Track each ant, save its trajectory
- Frequently used pathways
- Estimated pheromone trail map
- How trails form and are reinforced
- Path prediction for one ant
- Tracking reliability
- Comparison of two tracking approaches

<!-- @col-break -->

<!-- @reveal 1 -->
### Out of scope

- Chemical measurement of pheromone
- Simulated ants
- 3D reconstruction
- Physical marking of ants
- Building a swarm-intelligence model

<!-- @reveal end -->

<!-- @columns -->

---

<!-- @slide Rules -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### Rules behind the results

<!-- @set-align left -->
<!-- @set-width 70% -->

- Before each session the surface is cleaned with **70% ethanol**. We assume no trails are left, so the estimate starts at **zero**.

<!-- @reveal 1 -->
- Not observed means **missing data**, not zero.

<!-- @reveal 2 -->
- When an ant is lost, its trajectory **ends**. Nothing is filled in.

<!-- @reveal 3 -->
- A **prediction** is never saved as a trajectory and never used in the estimate.

<!-- @reveal 4 -->
- An ant seen by two cameras at the same time is counted **once**.

<!-- @reveal end -->

<!-- @note -->
> **Ethanol:** the zero start is an assumption. Open question: does it remove every trail, and does it disturb the ants? Clean with the ants off the surface and let it dry.

---

<!-- @slide User journeys -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Initial user journeys

```mermaid
  %%{init: {"themeVariables": {"lineColor": "#5eead4", "edgeLabelBackground": "transparent"}, "themeCSS": ".edgeLabel, .edgeLabel p, .edgeLabel span, .labelBkg { background: transparent !important; background-color: transparent !important; color: #99f6e4 !important; }"}}%%
flowchart LR
  R["Recordings"] -->|run tracking| T["Tracking"]
  T -->|saved trajectories| M["Trail map"]
  R -->|reference recordings| C["Comparison"]
  classDef screen fill:#042f2e,stroke:#2dd4bf,stroke-width:2px,color:#ccfbf1
  classDef result fill:#451a03,stroke:#f59e0b,stroke-width:2px,color:#fef3c7
  class R,T screen
  class M,C result
  linkStyle default stroke:#5eead4,stroke-width:2px
```

<!-- @reveal 1 -->
Four screens, three journeys.

<!-- @reveal end -->

---

<!-- @slide Journey 1 -->
<!-- @layout AAB -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### Journey 1: Track the ants

<!-- @set-align left -->

1. Add the camera recordings of one session.

<!-- @reveal 1 -->
2. The system joins the camera views into one 2D map.

<!-- @reveal 2 -->
3. It detects the ants, gives each a virtual ID, and tracks it.

<!-- @reveal 3 -->
4. Each trajectory is saved as positions with timestamps.

<!-- @reveal 4 -->
5. The researcher reviews the trajectories on the map.

<!-- @reveal end -->

***

<!-- @bg teal-950/30 -->
<!-- @contain -->

<!-- @reveal 2 -->
![Virtual IDs: each dot is one ant in one frame; a lost ant returns with a new ID](images/tracking.png)

---

<!-- @slide Journey 2 -->
<!-- @layout AAB -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### Journey 2: Pathways, trails, and prediction

<!-- @set-align left -->

1. Select a time interval.

<!-- @reveal 1 -->
2. See how often and in which direction each area was traveled.

<!-- @reveal 2 -->
3. See the frequently used pathways and the estimated pheromone trail map.

<!-- @reveal 3 -->
4. Step through time and watch the trails form.

<!-- @reveal 4 -->
5. Select an ant: its predicted path is drawn next to its real trajectory.

<!-- @reveal end -->

<!-- @note -->
> **Prediction:** uses only the trails estimated up to the selected time. At the start of a session there are no trails yet, so no path is predicted.

***

<!-- @bg teal-950/30 -->
<!-- @contain -->

<!-- @reveal 2 -->
![Estimated trail map with a predicted path next to the actual trajectory](images/trail-map.png)

---

<!-- @slide Journey 3 -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### Journey 3: Compare two tracking approaches

<!-- @set-align left -->
<!-- @set-width 70% -->

1. Select manually checked reference recordings made under different observation conditions.

<!-- @reveal 1 -->
2. The system runs both approaches on the same recordings.

<!-- @reveal 2 -->
3. It reports tracking accuracy for each condition.

<!-- @reveal 3 -->
4. It reports processing time compared with recording duration.

<!-- @reveal 4 -->
5. The researcher decides which approach suits continuous observation.

<!-- @reveal end -->

<!-- @note -->
> **Reference recordings:** checked by hand, so accuracy has an independent reference. **Conditions:** candidates are lighting, background, ant density, occlusion. **Accuracy:** missed and false detections, identity switches, broken trajectories. **Continuous:** live observation; recorded video is the baseline.

---

<!-- @slide Next steps -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Next steps

<!-- @set-align left -->
<!-- @set-width 70% -->

- Agree in the technical specification: which observation conditions, how many cameras, and where.

<!-- @reveal 1 -->
- Pilot recordings: test the camera placement and the ethanol cleaning.

<!-- @reveal 2 -->
- Technical specification: the two approaches, the pheromone estimation rule, and the prediction method.

<!-- @reveal end -->
