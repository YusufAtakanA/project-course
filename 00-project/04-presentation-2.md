---
project_outline: "[[00-project/01-project-outline]]"
---


<!-- @slide Title -->
<!-- @layout AAB -->
<!-- @slide-gradient right zinc-950 45% -> teal-950 -->

<!-- @set-align left -->

<!-- @space -->

# Camera-Based Monitoring, Automatic Tracking, and Route-Behaviour Analysis of Ant Colony Individuals

<!-- @color teal-300 -->
Presentation 2: specification, technical proposal, semester-2 plan  
Author: Yusuf Atakan AKYUZ  
Neptun: OKG649  
Supervisor: Tamás STORCZ  
Project ID: 2026-ST-04

<!-- @space -->

***

<!-- @gradient left teal-900/40 -> transparent 70% -->
<!-- @contain -->

![Ant](images/ant.png)

---

<!-- @slide Since presentation 1 -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Since presentation 1

<!-- @set-align left -->
<!-- @set-width 75% -->

- **Supervisor consultation:** four new questions about the path to the food.

<!-- @reveal 1 -->
- **Species:** *Messor structor*, a seed-harvesting ant, in an open arena with one seed pile.

<!-- @reveal 2 -->
- **Zero start:** a fresh paper floor before every session, instead of ethanol.

<!-- @reveal 3 -->
- **Deposit rule:** passages closer to the food count more, agreed with the supervisor.

<!-- @reveal 4 -->
- **Three** tracking approaches are compared instead of two.

<!-- @reveal end -->

<!-- @note -->
> **Why paper:** trails are laid on the paper, so a fresh sheet removes them. No study shows that ethanol removes *Messor* trail chemicals. **Why Messor matters:** the literature values (half-life, deposit gradient) come from *Lasius niger*, so for *Messor* they are only start values.

---

<!-- @slide Specification summary -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Specification summary

<!-- @set-align left -->
<!-- @set-scale 90% -->
<!-- @columns 2 4 -->

### What the system does

- One role: the **Researcher**
- Four views: Recordings, Tracking, Trail map, Comparison
- **17** requirements: 15 Must, 2 Should
- Each one has Given / When / Then criteria
- 4 non-functional requirements

<!-- @col-break -->

### Key rules

- Estimate, not measurement
- Fresh paper floor: start at zero
- Not observed = missing data
- Lost ant: trajectory ends
- Test recordings used only once

<!-- @columns -->

<!-- @note -->
> **Non-functional:** results are readable, a rerun gives the same results, efficiency is measured on documented hardware, and a failed run does not damage saved results. **Test data used once:** settings are chosen on pilot recordings, then fixed; each recording is used for only one purpose (training, choosing settings, or final evaluation).

---

<!-- @slide Supervisor questions -->
<!-- @layout AB -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### The supervisor's questions

<!-- @set-align left -->

1. Is there a **path to the food**?

<!-- @reveal 1 -->
2. Do ants **stay on it or roam**?

<!-- @reveal 2 -->
3. Where do **returning ants join** it?

<!-- @reveal 3 -->
4. Does the **width** grow with the number of ants?

<!-- @reveal 4 -->
<!-- @color teal-300 -->
New requirements FR-10 to FR-13: two Must, two Should.

<!-- @reveal end -->

<!-- @note -->
> *Messor structor* mostly forages alone and recruits nestmates only to dense seed patches, and its trails can be wide. So "no narrow path" is accepted as a result. FR-12 needs unbroken tracks from the food, and FR-13 needs many crossings, so both are Should.

***

<!-- @bg teal-950/30 -->
<!-- @contain -->

![Path, roaming ants, a returning ant's join point, and width lines](images/path-analysis.png)

---

<!-- @slide User journeys -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Main user journeys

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
1 · **Track** the ants  2 · **Analyze** pathways, the path to the food, trails, and prediction  3 · **Compare** the three approaches

<!-- @reveal end -->

---

<!-- @slide Requirements -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

## Functional requirements

<!-- @set-scale 85% -->

| Requirements | What | Priority |
| --- | --- | --- |
| FR-01 to 05 | Recordings, 2D map, detect, identify, track | Must |
| FR-06 to 09 | Pathways, trail map, formation, one ant | Must |
| FR-10 to 13 | Path to the food, roaming, join point, width | Must / Should |
| FR-14 | Path prediction | Must |
| FR-15, 16 | Reliability, comparison of three approaches | Must |
| FR-17 | Save results | Must |

---

<!-- @slide Technical proposal -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

## Initial technical proposal

```mermaid
  %%{init: {"themeVariables": {"lineColor": "#5eead4", "edgeLabelBackground": "transparent"}, "themeCSS": ".edgeLabel, .edgeLabel p, .edgeLabel span, .labelBkg { background: transparent !important; background-color: transparent !important; color: #99f6e4 !important; }"}}%%
flowchart LR
  C["Two 4K<br/>cameras"] --> D["Detect<br/>A · B · C"]
  D --> M["2D map<br/>in mm"]
  M --> T["Track and<br/>smooth"]
  T --> P["Traffic and<br/>trail maps"]
  P --> A["Path analysis,<br/>prediction"]
  classDef see fill:#042f2e,stroke:#2dd4bf,stroke-width:2px,color:#ccfbf1
  classDef infer fill:#451a03,stroke:#f59e0b,stroke-width:2px,color:#fef3c7
  class C,D,M,T see
  class P,A infer
  linkStyle default stroke:#5eead4,stroke-width:2px
```

<!-- @reveal 1 -->
**Python 3.12** · OpenCV · PyTorch · a **Streamlit** app with the four views

<!-- @reveal end -->

<!-- @note -->
> **Why Python:** every library we need is written for Python, and the heavy computation runs in compiled code inside them. **Storage:** CSV files for results, a YAML file for settings; videos stay outside Git.

---

<!-- @slide Recording -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

### Recording and the common 2D map

<!-- @set-align left -->
<!-- @set-width 80% -->

- Open arena, about **60 × 100 cm**; nest entrance and seed pile at fixed places

<!-- @reveal 1 -->
- **Two 4K cameras** straight above, 25–30 fps, 2 cm overlap

<!-- @reveal 2 -->
- At least **4 px per mm**: a small worker (4 mm) is about 16 px long

<!-- @reveal 3 -->
- **ArUco markers** on the floor turn pixels into millimetres

<!-- @reveal 4 -->
- An **LED flash** at start and end keeps the cameras in sync

<!-- @reveal 5 -->
- A **seam line** in the overlap: an ant is counted once

<!-- @reveal end -->

<!-- @note -->
> **Homography:** a formula that maps camera pixels onto the flat arena floor, computed from markers at known positions. **Seam line:** in the overlap strip, each side belongs to one camera, so no ant is reported twice.

---

<!-- @slide Three approaches -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

## Three approaches, one pipeline

<!-- @set-align left -->
<!-- @columns 3 3 -->

### A · Classical

- Subtract the empty arena
- Keep ant-sized blobs
- Hungarian matching
- No training, CPU

<!-- @col-break -->

### B · YOLO

- Small YOLO detector
- Trained on our labels
- ByteTrack
- Needs a GPU

<!-- @col-break -->

### C · DeepLabCut

- Head, thorax, gaster tip
- Gives body direction
- ByteTrack, as in B
- GPU, image tiles

<!-- @columns -->

<!-- @reveal 1 -->
Same labels (CVAT, 3 points per ant), same 2D map, same evaluation.

<!-- @reveal end -->

<!-- @note -->
> **A vs B:** classical vs deep learning, the contrast the abstract asks for. **B vs C:** same tracker, so they differ only in the detector. **Risk for C:** multi-animal DeepLabCut was tested with up to 14 animals; our ants are small, so the image is cut into tiles. Fallback: run DeepLabCut only on crops around YOLO's detections.

---

<!-- @slide Two maps -->
<!-- @layout AB -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### From passages to trails

<!-- @set-align left -->
<!-- @set-scale 90% -->

A **passage**: an ant moves into another 1 cm cell. Standing adds nothing.

$$
P_c \leftarrow (1-\rho)\,P_c + n_c
$$

$$
\tau_c \leftarrow (1-\rho)\,\tau_c + n_c\,e^{-d_c/L}
$$

<!-- @reveal 1 -->
- Half-life: **33 min** to start, 15–60 min tested

<!-- @reveal 2 -->
- L = **0.3 ×** the nest–food distance (from *Lasius niger*)

<!-- @reveal end -->

<!-- @note -->
> **Rule:** the pheromone update of Ant Colony Optimization (Dorigo et al. 1996), used in reverse: deposits come from observed passages. ρ = 1 − 2^(−Δt/t½). **n:** passages into the cell. **d:** distance from the food. **Two maps:** near the nest a passage gets only about 1/28 of the weight, so the path is found on the traffic map P, and τ is the pheromone estimate. **Half-life:** 47 min mean lifetime measured in *Lasius niger* (Beckers et al. 1993); *M. capitatus* trails last about 30 min. **k:** also tested at 0.2, 0.5, and without weighting.

***

<!-- @bg teal-950/30 -->
<!-- @contain -->

![Traffic map is flat; pheromone estimate grows toward the food](images/two-maps.png)

---

<!-- @slide Path analysis -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

### Path analysis and prediction

<!-- @set-align left -->
<!-- @set-width 85% -->
<!-- @set-scale 90% -->

- **Path cell:** traffic P at least θ (start: 1 ant per minute)

<!-- @reveal 1 -->
- **Path to the food:** path cells connect nest and food, and still do 3 minutes later

<!-- @reveal 2 -->
- **Roaming:** the share of passages outside the path cells

<!-- @reveal 3 -->
- **Join point:** the first path cell a returning ant enters and stays on

<!-- @reveal 4 -->
- **Width:** the spread of crossing points at 3 lines across the path

<!-- @reveal 5 -->
- **Prediction:** 3 cells ahead, highest τ, stops off the path

<!-- @reveal end -->

<!-- @note -->
> **Unknown, not no:** if the only link goes through unobserved cells. **Width:** 10th to 90th percentile of the crossing points, once 30 crossings are recorded; never read from the thresholded map, because that widens with traffic by construction. **Prediction baselines:** "keep going straight" and "choose by P instead of τ". A good prediction does not prove pheromone use: *Messor* foragers return to places they searched before.

---

<!-- @slide Evaluation -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### How the approaches are evaluated

<!-- @set-align left -->
<!-- @set-width 85% -->
<!-- @set-scale 90% -->

- **Accuracy:** missed and false detections, ID switches, broken trajectories, MOTA, IDF1

<!-- @reveal 1 -->
- **Efficiency:** processing time ÷ recording duration, same laptop, median of 3 runs

<!-- @reveal 2 -->
- **Conditions:** lighting, background, ant density, occlusion

<!-- @reveal 3 -->
- **Data split:** training, choosing settings, final test; each recording used once

<!-- @reveal 4 -->
- **Public datasets** to start early: ANTS (10 sequences with labelled tracks) and DAMUNT (dense scenes)

<!-- @reveal end -->

<!-- @note -->
> **Matching:** a detected position counts as correct within about 3 mm of the labelled one, which is fair to A, which gives only points. **Labelling:** about 20–25 hours in CVAT. **Hardware:** RTX 5070 laptop GPU, documented with the results. **Public data:** ANTS (Wu et al. 2022, CC BY 4.0) and DAMUNT (CC BY-NC-SA 3.0) let approach A be tested while the colony hibernates.

---

<!-- @slide First test -->
<!-- @layout ABB -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

### First test: DeepLabCut

<!-- @set-align left -->
<!-- @set-scale 85% -->

- Public ANTS video: 10 ants, 1080p
- Trained on sequences 1–4, tested on unseen sequence 5

<!-- @reveal 1 -->
- Found **98.6%** of the ants; **98.8%** correct

<!-- @reveal 2 -->
- MOTA **0.97**, IDF1 **0.98**

<!-- @reveal 3 -->
- **14.7** frames/s on the laptop GPU

<!-- @reveal end -->

<!-- @note -->
> **Green ring:** the hand-labelled ant. **Red:** DeepLabCut's track with a 1 s trail. **Caveats:** an easy scene (white dish, large ants); one point per ant, because the public labels are boxes, so no body direction yet; DeepLabCut's own tracker was told there are 10 ants, which an open arena cannot know. With 2 × 4K cameras and tiles, processing will be slower than real time; that is measured in semester 2. **Fixes needed:** 6 data-loading workers (GPU from 1% to 92% busy) and a box size for the one-point tracker.

***

<!-- @bg teal-950/30 -->
<!-- @contain -->

![DeepLabCut tracking ten ants: green rings are the labelled ants, red dots and trails are DeepLabCut's tracks](images/deeplabcut-test.webp)

---

<!-- @slide Semester-2 plan -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Semester-2 implementation plan

<!-- @set-scale 85% -->

| Weeks | Work | Result |
| --- | --- | --- |
| 1–3 | Arena, recording script, calibration; approach A on public datasets | First tracker tested |
| 4–6 | Pilot recordings; set grid width, θ, half-life; labelling in CVAT | Settings fixed, reference clips |
| 7–9 | Approaches B and C; evaluation of A, B, C | Accuracy and efficiency |
| 10–12 | Trail maps, path analysis (FR-10 to FR-13), prediction | Answers to the four questions |
| 13–14 | Streamlit app, final test recordings, report | Final results |

<!-- @note -->
> **Why this order:** the colony hibernates from about late November to February, so the first weeks use public datasets. Pilot recordings start in March.

---

<!-- @slide Risks -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

## Main risks

<!-- @set-scale 85% -->

| Risk | Fallback |
| --- | --- |
| *Messor* forms no narrow path | Report a wide band or "no path" |
| Small workers: only 16 px | Image tiles or a smaller arena |
| DeepLabCut: too many ants | Run it on crops around YOLO's ants |
| Half-life unknown | Remove the food, watch traffic fade |
| Prediction is not proof | Compare with simple baselines |

---

<!-- @slide Next steps -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

## Open questions and next steps

<!-- @set-align left -->
<!-- @set-width 75% -->

- Confirm with the supervisor: "no narrow path" as a valid result, the paper floor procedure, the observation conditions.

<!-- @reveal 1 -->
- Ask the seller where the colony comes from: *M. structor* or *M. ibericus*.

<!-- @reveal 2 -->
- Start semester 2 with approach A on the public datasets.

<!-- @reveal end -->

<!-- @callout question -->
> Questions?
