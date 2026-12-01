---
project_outline: "[[01-project-outline]]"
---
# Camera-Based Monitoring, Automatic Tracking, and Route-Behaviour Analysis of Ant Colony Individuals

## 1. Actors and permissions

| Role | Needs | Responsibility / access |
| --- | --- | --- |
| Researcher | Observe ant movement in the ant farm, find the frequently used pathways and whether a path to the food forms, see how ants use that path, estimate pheromone trails from the observed routes, and predict where an ant will go. | Adds camera recordings, runs tracking, reviews trajectories, the pheromone trail map, and path predictions, and compares approaches. |

The system has one user role.

## 2. Use cases / user stories

### Track ants and reconstruct trajectories

- **Actor:** Researcher
- **Precondition:** Recordings from the ant-farm cameras are available.
- **Main flow:**
  1. The actor adds the camera recordings of one observation session.
  2. The system combines the camera views into one 2D map of the ant farm.
  3. The system detects the ants, gives each ant a virtual ID, and tracks it over time.
  4. The system saves the trajectory of each ant as positions with timestamps.
  5. The actor reviews the trajectories on the map.
- **Alternative / error flows:** An unreadable recording is reported and skipped. If an ant is lost, for example behind another ant, its trajectory ends and the unseen part is not filled in. A period without recording is shown as missing data.
- **Postcondition:** The trajectories of the session are saved and can be reopened.

### Identify pathways and estimate pheromone trails

- **Actor:** Researcher
- **Precondition:** Saved trajectories exist for the selected session, and the nest entrance and the food are marked on the map.
- **Main flow:**
  1. The actor selects a time interval.
  2. The system shows how often each area was traveled, in which direction, and how this changed over time.
  3. The system highlights the frequently used pathways.
  4. The system shows whether a path links the nest and the food, and when it formed.
  5. The system shows how much of the movement is on the path and how much is roaming, and where ants returning from the food join the path.
  6. The system shows the width of the path against the number of ants that have passed.
  7. The system shows the estimated pheromone trail map: spatial distribution and relative intensity.
  8. The actor steps through time to see how the trails form and are reinforced.
  9. The actor selects one ant to compare its trajectory with the pathways and trails.
  10. The system predicts where the selected ant will go after the selected time, using only the pheromone trails estimated up to that time.
  11. The actor compares the prediction with the trajectory the ant actually followed.
- **Alternative / error flows:** Areas or periods that were not observed are shown as missing data, not as zero intensity. If no path links the nest and the food, the system reports "no path", and join points and path width are not shown. Where no trails are estimated yet, for example at the start of a session, no path is predicted.
- **Postcondition:** The pathway and pheromone trail maps are saved with their time interval.

### Compare alternative approaches

- **Actor:** Researcher
- **Precondition:** The three tracking approaches and manually checked reference recordings are available.
- **Main flow:**
  1. The actor selects reference recordings made under different observation conditions.
  2. The system runs all three approaches on the same recordings.
  3. The system reports the tracking accuracy of each approach for each observation condition.
  4. The system reports the computational efficiency of each approach: processing time compared with recording duration.
  5. The actor decides which approach is more suitable for continuous observation.
- **Alternative / error flows:** If the approaches were not run on the same recordings, no comparison is shown.
- **Postcondition:** The comparison is saved and the choice is supported by measured results.

## 3. Functional requirements

| Requirement                                                                 | Acceptance criteria                                                                                                                                                                                                                                                    | Priority |
| --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-01: Add multi-camera recordings.                                         | Given readable recordings from two or more cameras of the same session, when they are added, then each is listed with its camera and recording time. Unreadable files are reported, and periods without recording are shown as missing data.                           | Must     |
| FR-02: Combine the camera views into one 2D map.                            | Given recordings from two cameras of the same session, when they are combined, then positions from both cameras are shown on one 2D map of the ant farm, and an ant visible in both cameras at the same time appears once.                                             | Must     |
| FR-03: Detect ants.                                                         | Given a frame with several visible ants, when the frame is analyzed, then the position of each visible ant is marked.                                                                                                                                                  | Must     |
| FR-04: Identify individual ants.                                            | Given several ants detected in a frame, when identities are assigned, then each ant has its own virtual ID and no two ants in the same frame share an ID.                                                                                                              | Must     |
| FR-05: Track ants and reconstruct trajectories.                             | Given an identified ant that stays visible, when the following frames are analyzed, then the ant keeps its ID and its positions are saved with timestamps as one trajectory that is shown on the 2D map. If the ant is lost, the trajectory ends.                      | Must     |
| FR-06: Analyze movement and identify frequently used pathways.              | Given saved trajectories and a selected time interval, when the analysis is run, then the map shows how often each area was traveled (movement frequency), the direction of travel, and how usage changed over time, and the frequently used pathways are highlighted. | Must     |
| FR-07: Estimate pheromone trails. | Given saved trajectories and a selected time, when the estimation is run, then a map shows the spatial distribution and relative intensity of the estimated trails, calculated from the start of the session. Passages closer to the food count more. The map is labeled as an estimate, and unobserved areas are shown as missing data. | Must |
| FR-08: Show trail formation over time.                                      | Given the results of a session, when the researcher steps through time, then the pathway and pheromone trail maps show the state at the selected time, so trail formation and reinforcement can be followed.                                                           | Must     |
| FR-09: Relate individual movement to collective pathways.                   | Given a selected ant, when it is opened, then its trajectory is drawn over the pathway and pheromone trail maps.                                                                                                                                                       | Must     |
| FR-10: Detect a path to the food. | Given saved trajectories and the marked nest entrance and food, when the analysis is run, then the system reports whether a path links the nest and the food and when it first formed, or "no path". | Must |
| FR-11: Measure on-path and roaming movement. | Given a detected path and a time interval, when the analysis is run, then the share of movement on the path and off the path (roaming) is shown over time, and each trajectory shows its on-path and roaming parts. | Must |
| FR-12: Find where returning ants join the path. | Given a detected path and trajectories that leave the food, when the analysis is run, then the point where each one joins the path is marked; trajectories that end before joining are counted as "not joined". | Should |
| FR-13: Relate path width to the number of ants that passed. | Given a detected path, when the analysis is run, then the path width at fixed lines across the path is shown against the number of ants that have crossed each line. | Should |
| FR-14: Predict the path of an ant. | Given a selected ant and a selected time, when a prediction is requested, then the path the ant is expected to take after that time is drawn on the map, marked as a prediction, next to the trajectory the ant actually followed. The prediction uses only the pheromone trails estimated up to that time. Where no path lies ahead, no path is predicted. | Must |
| FR-15: Measure tracking reliability under different observation conditions. | Given manually checked reference recordings, each labeled with its observation condition, when they are evaluated, then tracking accuracy (missed and false detections, identity switches, and broken trajectories) is reported for each condition.                    | Must     |
| FR-16: Compare the alternative approaches. | Given the three approaches run on the same reference recordings and the same computer, when the comparison is opened, then their tracking accuracy and computational efficiency (processing time and recording duration) are shown side by side. | Must |
| FR-17: Save results. | Given completed results, when the application is reopened, then the trajectories, maps, path results, and comparison are still available. | Must |

Priority: **Must** = required for the final product; **Should** = important; **Could** = optional if time permits.

ID's are added to the specification in order to make it easier to reference them later in the process.

## 4. Business rules and constraints

| Rule or constraint | Rationale |
| --- | --- |
| Only real ants in a controlled ant farm are observed. No simulated ants are used. | The project studies real colony behavior. |
| The ant farm is an open arena with one nest entrance and one food source (a seed pile) at fixed positions, marked on the 2D map. | The path, roaming, join points, and distance-to-food weighting are measured relative to them. |
| The pheromone trail map is an estimate derived from the observed routes. It shows relative intensity and is always labeled as an estimate. | It is an indirect representation of chemical signaling activity, not a measurement of pheromone concentration. |
| Before each observation session, the paper floor of the arena is replaced with a fresh sheet. Each session is assumed to start with no pheromone trails, so the estimate starts at zero. | Trails are laid on the paper, so a fresh sheet removes them, and every session starts from the same state. |
| Multiple cameras observe the same ant farm in 2D. An ant seen by more than one camera at the same time is counted once. | Counting the same ant twice would falsely strengthen a trail. |
| An ant keeps its virtual ID until it is lost; then its trajectory ends and the unseen part is not filled in. | Invented paths would distort the pathways and the pheromone estimate. |
| A predicted path is always marked as a prediction. It is never saved as a trajectory and never used in the pheromone estimate. | Keeps prediction separate from observation. A predicted path counted as a route would strengthen the trail it was predicted from. |
| Periods or areas that were not observed are missing data, not zero activity or zero pheromone. Trajectories are not joined across a gap. | Missing data does not mean that no ants moved. |
| Tracking accuracy is measured against manually checked reference recordings. | Accuracy needs an independent reference. |
| Approaches are compared on the same recordings, the same reference data, and the same computer. | Makes the accuracy and efficiency results comparable. |
| Settings are chosen on pilot recordings and then fixed. Each recording is used for only one purpose: training, choosing settings, or final evaluation. | Results are not tuned on the data they are tested on. |

## 5. User interface and workflow

The application has four views. In **Recordings**, the researcher adds the camera recordings of a session. In **Tracking**, the detected ants, their virtual IDs, and their trajectories are shown on a 2D map of the ant farm. In **Trail map**, the frequently used pathways and the estimated pheromone trail intensity are shown for a selected time interval, and a time slider shows how the trails form. The same view shows whether a path to the food exists, how much movement is on the path or roaming, where returning ants join it, and the path width. The predicted path of a selected ant is drawn on the same map. In **Comparison**, the tracking accuracy of the three approaches for each observation condition and their computational efficiency are shown side by side.

```mermaid
flowchart LR
  R["Recordings<br/>add camera recordings,<br/>see missing periods"]
  T["Tracking<br/>2D map with ants,<br/>virtual IDs, trajectories"]
  M["Trail map<br/>frequent pathways, path to food,<br/>estimated pheromone trails,<br/>predicted path of an ant"]
  C["Comparison<br/>accuracy and efficiency<br/>of three approaches"]
  R -->|run tracking| T
  T -->|saved trajectories| M
  R -->|reference recordings| C
```

## 6. Non-functional requirements

| Requirement | How it will be verified |
| --- | --- |
| Results are easy to read: virtual IDs, direction, intensity scale, and time interval are labeled, and the pheromone map is marked as an estimate. | A person who did not build the system explains a saved map correctly. |
| Repeating the analysis on the same recordings with the same settings gives the same results. | Run the analysis twice from the same saved detections and compare the outputs (deep-learning detection on a graphics card is not bit-exact). |
| Computational efficiency is measured on documented hardware. | Record the recording duration and the wall-clock processing time of each approach. |
| A failed import or an interrupted run does not damage recordings or saved results. | Add an unreadable file and stop a run; confirm that earlier results still open. |

## 7. Open questions and risks

| Question / risk                                                                                                                                                             | Impact                                                                           | Owner   | Resolution / decision                                                                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| How are observed routes turned into relative pheromone intensity, and should older passages count less?                                                                     | The estimate depends on this rule and cannot be checked chemically.              | Student | Defined in section 8: passages counted on a grid, weighted by distance to the food (e^(−d/L)), with ACO-style evaporation. Grid width, L, and half-life are set by experiments. |
| How is the path of an ant predicted from the estimated trails, and how far ahead?                                                                                           | Decides how useful the prediction is and how it is checked.                      | Student | Candidate in section 8. The path threshold and the prediction horizon are set by experiments.                                                                                   |
| Does a fresh paper floor remove all existing trails, and does changing it disturb the ants?                                                                                 | The zero-pheromone start of each session depends on it.                          | Student | Replace the paper while the nest is closed, before the session starts.                                                                                                          |
| Ants cross, cluster, and hide. Can individual identity be kept reliably?                                                                                                    | Identity errors create wrong trajectories.                                       | Student | End uncertain trajectories instead of guessing; measure identity switches against reference recordings.                                                                         |
| Which observation conditions are compared?                                                                                                                                  | Decides what the reliability results cover.                                      | Student | Candidates: lighting, background, ant density, and occlusion.                                                                                                                   |
| How many cameras are needed and where are they placed?                                                                                                                      | Poor placement lowers detail or leaves unobserved areas.                         | Student | Decided in section 8: two 4K cameras above the arena with an overlap strip. Checked on pilot recordings.                                                                        |
| Which approaches are compared?                                                                                                                                              | Their accuracy and efficiency may differ.                                        | Student | Decided in section 8: classical image processing, YOLO with ByteTrack, and DeepLabCut.                                                                                          |
| Is continuous (live) observation practical?                                                                                                                                 | Processing must keep up with recording.                                          | Student | Decide from the measured processing time. Analysis of recorded video is the baseline.                                                                                           |
| How much manually checked reference data is needed?                                                                                                                         | Too little data weakens the accuracy results.                                    | Student | Decide on it after pilot recordings.                                                                                                                                            |
| Which species exactly is the colony? *Messor structor* was split into five species in 2018, and colonies from western Europe are often *M. ibericus* (Steiner et al. 2018). | Behavior and literature values can differ between species.                       | Student | Ask the seller for the origin of the colony and record it with the data.                                                                                                        |
| Does *Messor structor* form a path to the food? It mostly forages alone and recruits nestmates only to dense seed patches (Hahn & Maschwitz 1985).                          | FR-10 to FR-13 depend on it.                                                     | Student | Offer one dense seed pile after 4–6 days without seeds, with a colony of a few hundred workers. "No narrow path" is accepted as a result.                                       |
| When does a cell count as part of the path?                                                                                                                                 | Path detection, roaming share, join points, and width depend on the threshold θ. | Student | Set θ on pilot recordings; also report results for a second value.                                                                                                              |
| When can recordings be made?                                                                                                                                                | Sellers recommend hibernating the colony from late November to February.         | Student | Plan pilot recordings from March; keep the arena at about 24 °C and log the temperature.                                                                                        |

## 8. Initial technical specification proposal

### Proposed solution

The system is written in Python. It has two parts: a processing pipeline that turns the camera recordings into trajectories and maps, and a Streamlit app that shows the four views of section 5. The ants are *Messor structor*, a harvester ant, observed in an open arena with one nest entrance and one seed pile.

**1. Recording and the common 2D map.**

- Two 4K cameras look straight down on the arena (about 60 × 100 cm). Their views overlap in a strip of about 2 cm. They record at 25–30 frames per second with fixed exposure under constant, diffuse light. At least 4 pixels per millimetre are needed, so that a small worker (about 4 mm) is about 16 pixels long.
- ArUco markers lie flat on the arena floor at known positions. For each camera and session, a homography converts pixel positions into millimetres on one common 2D map.
- One recording script captures both cameras and saves a timestamp for every frame. An LED flash seen by both cameras at the start and the end checks that they are in sync.
- In the overlap, a fixed seam line decides which camera reports an ant, so an ant seen by both cameras appears once.

**2. Detection and tracking: three approaches compared.** Each camera image is analyzed by one of three approaches. The detected positions are converted to the 2D map and merged. The approaches differ in detection and in how positions are linked over time; the smoothing, the maps, and the evaluation are the same for all three.

- **A. Classical image processing.** An image of the empty arena is subtracted from each frame; the differences are thresholded into blobs, and blobs within the ant size range are kept. The size range covers small and large workers (4–9.5 mm) and ants carrying a seed; blobs that never move, such as dropped seeds, are ignored. Positions are linked from frame to frame with the Hungarian algorithm, limited to the distance an ant can walk in one frame. No training data is needed, and it runs on the processor (CPU).
- **B. YOLO + ByteTrack.** A small YOLO detector is trained on labelled frames of our recordings, and ByteTrack links the detections. It needs labelled frames and a graphics card (GPU).
- **C. DeepLabCut + ByteTrack.** A DeepLabCut model finds each ant and three body points: head, thorax, and gaster tip. Because the ants are small, each camera image is cut into tiles. The midpoint between head and gaster tip is the ant's position, and the body axis gives its direction, also when it stands still. The positions are linked with ByteTrack, as in B, so B and C differ only in the detector. It needs labelled frames and a GPU.

For all approaches, a trajectory ends when the ant is lost and is never filled in (section 4). Trajectories are smoothed with a Savitzky–Golay filter; the raw positions are also kept. The ants are labelled once in CVAT with three points each (head, thorax, gaster tip); the training data for B and C and the reference tracks are all made from these labels. Accuracy is measured against the labelled reference clips, matching positions by distance (for example within 3 mm): missed and false detections, identity switches, broken trajectories, MOTA, and IDF1. Efficiency is the processing time divided by the recording duration on the same computer (median of three runs).

**3. Grid.** The 2D map is divided into square cells of width *w*. **The width of the grid will be decided based on experiments:** maps are built from the same pilot recordings with several widths, and the width that separates neighbouring routes without splitting one route into several is kept fixed for the final evaluation. The start value is about 1 cm, close to the length of a worker. A cell must be narrower than about a third of the path width, so that a path covers several cells.

**4. Count passages, not time spent standing.** A passage is counted when two consecutive positions of one trajectory lie in different cells; it is added to the cell entered. The first position of a trajectory is not a passage, so an ant that is lost and found again, or is already there when recording starts, adds nothing until it moves into another cell. If two consecutive positions are not in neighbouring cells, every cell on the straight line between them counts as entered, but only if the step is not longer than an ant can walk in that time; a longer step is a tracking error and ends the trajectory.

- Trail pheromone is laid while the ant walks: *Messor* scouts drag the tip of the abdomen on the ground on their way back from food (Grasso et al. 1998, in *M. capitatus*).
- A standing ant is not strengthening the trail. Standing leaves at most passive footprint chemicals, which are not trail pheromone (Lenoir et al. 2009, in *Lasius niger*).

**5. Calculation formula: two maps.** At each time step Δt (one video frame), every cell *c* is updated with the pheromone update rule of Ant Colony Optimization (Dorigo et al. 1996). It is used in reverse: the deposits come from observed passages instead of simulated ants. The same rule gives two maps:

$$P_c(t + \Delta t) = (1 - \rho)\,P_c(t) + n_c(t)$$

$$\tau_c(t + \Delta t) = (1 - \rho)\,\tau_c(t) + n_c(t)\,e^{-d_c / L}$$

| Symbol | Meaning                                                                                                                                                                                                                                                                                                                                                                         |
| --- | --- |
| P<sub>c</sub>(t) | Traffic map: recent passages through cell *c*. Used for the pathways (FR-06) and the path analysis (FR-10 to FR-13).                                                                                                                                                                                                                                                            |
| τ<sub>c</sub>(t) | Estimated relative pheromone intensity of cell *c* (FR-07). Used for the prediction (FR-14).                                                                                                                                                                                                                                                                                    |
| n<sub>c</sub>(t) | Number of passages into cell *c* during the time step.                                                                                                                                                                                                                                                                                                                          |
| d<sub>c</sub> | Straight-line distance from the food to cell *c* (the arena is open). Passages closer to the food count more                                                                                                                                                                                                                                                                    |
| L | Decay length of the deposit: L = k · D, where D is the distance from the nest entrance to the food. The start value k = 0.3 comes from *Lasius niger*: on a 20 cm and a 100 cm runway, L was about 0.3 × the runway length (Czaczkes et al. 2024). No data exist for *Messor*, so maps are also made with k = 0.2, k = 0.5, and without weighting.                              |
| ρ | Evaporation: the fraction lost per time step, ρ = 1 − 2<sup>−Δt / t½</sup> (0 ≤ ρ < 1; ρ = 0 is the no-evaporation variant). Dorigo et al. (1996) write the same rule with ρ as the fraction kept.                                                                                                                                                                              |
| t<sub>½</sub> | Trail half-life: the time after which the value halves when no ant passes. No value is known for *Messor structor*; in *M. capitatus*, trails stay active for about 30 minutes after the last reinforcement (Plowes et al. 2013). The start value is 33 min (from the 47 min mean lifetime measured in *Lasius niger*, Beckers et al. 1993), and 15–60 min is tested in pilots. |
| P<sub>c</sub>(0) = τ<sub>c</sub>(0) = 0 | Every session starts at zero because the paper floor is replaced (section 4).                                                                                                                                                                                                                                                                                                   |

Both maps are always calculated from the start of the session; a selected time only chooses which state is shown. Evaporation removes the same fraction from every cell, so with steady traffic a cell settles in proportion to its (weighted) passage rate, and the busiest routes stay the strongest. Two maps are needed because a passage near the nest gets only about 1/28 of the weight of a passage at the food (e<sup>1/0.3</sup> ≈ 28): a path defined on τ would break up near the nest.

**6. Rules from the functional specification applied to the calculation.**

- An ant seen by two cameras at the same time is merged first, so it adds one passage.
- Cells and periods that no camera observed are marked as missing data. During a gap no passages are added but the maps keep evaporating; after the gap the estimate is marked partial (it may be too low), because the passages during the gap are unknown.
- A lost ant's trajectory ends; no passages are added for the part that was not seen.
- Predicted paths never add passages.

**7. Path analysis (FR-10 to FR-13).** A cell is a path cell when P<sub>c</sub> ≥ θ. The threshold θ is given in ants per minute (start value: 1 ant per minute) and is set on pilot recordings.

- **Path to the food (FR-10):** a path exists when path cells form one connected group that touches both the nest-entrance zone and the food zone. The formation time is the first moment this is true and still true 3 minutes later. If the only link goes through unobserved cells, the answer is "unknown", not "no".
- **On the path or roaming (FR-11):** the share of passages into path cells per minute. Passages inside the nest and food zones are left out.
- **Where returning ants join (FR-12):** after an ant leaves the food zone, its join point is the first path cell it enters and stays on for at least 3 cells. The result is the distribution of the join points' distance from the food, and the share of ants that never join.
- **Path width (FR-13):** at three lines across the path (near the food, in the middle, near the nest), the width is the spread of the points where trajectories cross the line (10th to 90th percentile), shown once at least 30 crossings are recorded, and plotted against the number of crossings. Crossings are counted rather than individual ants, because a virtual ID changes when an ant is lost. The width is not read from the path cells, because a thresholded map widens with traffic by construction.

**8. Path prediction (candidate).** From the ant's current cell, the candidates are the 3 neighbouring cells ahead: straight on and 45° to either side of the ant's last step. Cells already on the predicted path, cells with missing data, and cells outside the arena are not candidates. The candidate with the highest τ is chosen; on a tie, straight on is preferred. The prediction stops when no candidate is a path cell, at the nest or the food, or at the prediction horizon, which is set in pilots. Only maps up to the selected time are used. The prediction is compared with two simple baselines: keep going straight, and choose by the traffic map P instead of τ.

### Technology direction

| Area | Candidate technology / approach | Reason for consideration | Open question / risk |
| --- | --- | --- | --- |
| Programming language | Python 3.12 | All needed libraries are written for Python; the heavy computation runs in compiled code inside them. | The RTX 5070 graphics card needs PyTorch 2.7 or newer with CUDA 12.8. |
| Video, calibration, and image processing | OpenCV | Reads video, finds ArUco markers, computes the homography, and does background subtraction. | Webcams may change their frame rate in low light; the saved timestamps are checked. |
| Approach A | OpenCV background subtraction + Hungarian algorithm (SciPy) | No training data; fast on the CPU; easy to explain. | Touching ants merge into one blob. |
| Approach B | YOLO (Ultralytics, nano model) + ByteTrack (trackers library) | Standard deep-learning detector and tracker; separates touching ants better. | Needs labelled frames and a GPU. Ants are small, so a larger input size (1280 px) is needed. Ultralytics is AGPL-3.0 licensed. |
| Approach C | DeepLabCut 3 (PyTorch): a detector plus 3 body points per ant, run on image tiles; detections go to ByteTrack as in B | Gives each ant's body direction, also when it stands still; widely used for animal pose estimation; LGPL-3.0 licence. | Multi-animal DeepLabCut was tested with up to 14 animals (Lauer et al. 2022); its detector shrinks large images, so tiles are needed; speed on 4K video is unknown; support for the RTX 50 series is not official. |
| Labelling and accuracy | CVAT, 3 points per ant (head, thorax, gaster tip) labelled once; YOLO boxes, DeepLabCut labels, and reference tracks are derived from them; MOTA, IDF1, identity switches, and broken trajectories with distance matching | One labelling effort serves B, C, and the evaluation. | About 20–25 hours of labelling; reference clips stay short (about 30 s). |
| Calculation of pheromone intensity | Reverse use of the ACO pheromone update (Dorigo et al. 1996) with distance weighting: **τ ← (1 − ρ) · τ + n · e<sup>−d/L</sup>** for each grid cell | A simple deposit-and-evaporation rule; it does not need permanent ant identities. | Half-life and k are not known for *Messor*; start values from related ants are tested over a range. |
| Spatial grid and path analysis | NumPy grid; connected regions with SciPy | Few lines of code; easy to test. | The grid width and the path threshold θ are set by experiments. |
| Path prediction (candidate) | Step by step to the cell ahead with the highest τ | Uses the same map and gives the same path on every run. | Ants also use route memory, so pheromone alone will not explain every choice. |
| Storage | CSV files for trajectories and results; a YAML file for settings; videos kept outside Git with a list of recordings | Simple and readable. | Large video files need a separate backup. |
| User interface | Streamlit app with four pages (the four views of section 5) | Pure Python; sliders, tables, and charts are built in. | The app reruns on every interaction, so results are cached. |

### Initial architecture sketch

```mermaid
flowchart LR
  V["Camera videos"] --> D["Detect ants<br/>(A, B or C)"]
  K["ArUco markers"] --> H["Pixel to mm"]
  D --> H
  H --> M["Merge cameras"]
  M --> T["Track on 2D map"]
  T --> S["Smooth trajectories"]
  S --> G["Traffic and<br/>pheromone maps"]
  G --> PA["Path analysis"]
  G --> PR["Path prediction"]
  R["Labelled clips"] --> E["Accuracy and<br/>efficiency"]
  S --> E
  PA --> UI["Streamlit app"]
  PR --> UI
  E --> UI
```

### Feasibility and technical risks

| Risk / assumption | Validation planned for semester 2 | Fallback approach |
| --- | --- | --- |
| *Messor structor* may not form a narrow path: it mostly forages alone, recruits only to dense seed patches, and its trails can be wide and diffuse (Hahn & Maschwitz 1985; Plowes et al. 2013). | Pilot sessions with one dense pile of crushed seeds after 4–6 days without seeds, and a colony of a few hundred workers. | Report a wide band or "no path" as a result; FR-12 and FR-13 then describe the band. |
| Small workers are only about 16 pixels long. | Measure the detection of small workers on pilot clips for each approach. | Cut the image into tiles, use a smaller arena, or use a higher resolution. |
| DeepLabCut may not handle hundreds of small ants, or may be too slow. | On one pilot clip, measure the share of small workers found and the processing time of C, and compare with A and B. | Run DeepLabCut only on crops around B's detections, so that it adds the body direction to B; or make C optional and estimate the direction from the blob shape in A. |
| The two cameras may be badly calibrated or out of sync. | Check the error at markers not used for the homography (target: below 1 mm) and the LED offset between the cameras. | Recalibrate every session; use cameras with a hardware trigger. |
| Border jitter: an ant standing near a cell border flickers between two cells and creates false passages. | Count passages on pilot clips automatically and by hand, and compare. | Count an entry only after the ant has moved a minimum distance since its last counted entry. |
| The trail half-life is unknown for *Messor structor*. | Remove the food in a pilot session and measure how fast traffic on the old path fades; build maps with half-lives of 15–60 min and check which one best matches where the next passages happen. | Report a no-evaporation and an evaporation variant side by side, as in Perna et al. (2012). |
| A good prediction does not prove pheromone use: *Messor* foragers return to places they searched before (Plowes et al. 2013). | Compare the prediction with the two baselines (straight on; traffic map). | Report the prediction as "following recent traffic", not as proof of pheromone use. |

### References

- Beckers, R., Deneubourg, J. L., & Goss, S. (1993). Modulation of trail laying in the ant *Lasius niger* (Hymenoptera: Formicidae) and its role in the collective selection of a food source. *Journal of Insect Behavior*, 6(6), 751–759. https://doi.org/10.1007/BF01201674
- Czaczkes, T. J., Olivera-Rodriguez, F.-J., & Poissonnier, L.-A. (2024). Ants (*Lasius niger*) deposit more pheromone close to food sources and further from the nest but do not attempt to update erroneous pheromone trails. *Insectes Sociaux*, 71(4), 367–376. https://doi.org/10.1007/s00040-024-00995-y
- Dorigo, M., Maniezzo, V., & Colorni, A. (1996). Ant system: optimization by a colony of cooperating agents. *IEEE Transactions on Systems, Man, and Cybernetics, Part B*, 26(1), 29–41. https://doi.org/10.1109/3477.484436
- Grasso, D. A., Mori, A., & Le Moli, F. (1998). Chemical communication during foraging in the harvesting ant *Messor capitatus* (Hymenoptera, Formicidae). *Insectes Sociaux*, 45(1), 85–96. https://doi.org/10.1007/s000400050071
- Hahn, M., & Maschwitz, U. (1985). Foraging strategies and recruitment behaviour in the European harvester ant *Messor rufitarsis* (F.). *Oecologia*, 68(1), 45–51. https://doi.org/10.1007/BF00379472
- Lauer, J., Zhou, M., Ye, S., Menegas, W., Schneider, S., Nath, T., Rahman, M. M., Di Santo, V., Soberanes, D., Feng, G., Murthy, V. N., Lauder, G., Dulac, C., Mathis, M. W., & Mathis, A. (2022). Multi-animal pose estimation, identification and tracking with DeepLabCut. *Nature Methods*, 19(4), 496–504. https://doi.org/10.1038/s41592-022-01443-0
- Lenoir, A., Depickère, S., Devers, S., Christidès, J.-P., & Detrain, C. (2009). Hydrocarbons in the ant *Lasius niger*: from the cuticle to the nest and home range marking. *Journal of Chemical Ecology*, 35(8), 913–921. https://doi.org/10.1007/s10886-009-9669-6
- Perna, A., Granovskiy, B., Garnier, S., Nicolis, S. C., Labédan, M., Theraulaz, G., Fourcassié, V., & Sumpter, D. J. T. (2012). Individual rules for trail pattern formation in Argentine ants (*Linepithema humile*). *PLoS Computational Biology*, 8(7), e1002592. https://doi.org/10.1371/journal.pcbi.1002592
- Plowes, N. J. R., Johnson, R. A., & Hölldobler, B. (2013). Foraging behavior in the ant genus *Messor* (Hymenoptera: Formicidae: Myrmicinae). *Myrmecological News*, 18, 33–49.
- Steiner, F. M., Csősz, S., Markó, B., Gamisch, A., Rinnhofer, L., Folterbauer, C., Hammerle, S., Stauffer, C., Arthofer, W., & Schlick-Steiner, B. C. (2018). Turning one into five: integrative taxonomy uncovers complex evolution of cryptic species in the harvester ant *Messor* "structor". *Molecular Phylogenetics and Evolution*, 127, 387–404. https://doi.org/10.1016/j.ympev.2018.04.005
