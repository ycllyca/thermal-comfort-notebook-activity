# Teaching materials: Scaffolded computational notebook activity for thermal comfort analysis

This repository contains the teaching materials for a scaffolded Google Colab activity on thermal comfort analysis. The activity was run in a third-year undergraduate building sustainability course at Monash University in Semester 2, 2024, as an in-class assessment worth 5% of the course grade. Students used a pre-configured notebook to analyse indoor sensor data, check image-recognition outputs, and interpret Predicted Mean Vote (PMV) thermal comfort results, then answered a five-question worksheet.

The materials are provided as they were used in class.

## Contents

| File | Description | Used in |
| --- | --- | --- |
| `CA3-Part2__Briefing_Document.pdf` | Briefing document given to students (version of 3 Oct 2024): task overview, Colab set-up instructions, task descriptions, marking criteria | Week 1 and week 2 |
| `Teaching_Material.ipynb` | Demonstration notebook (distributed to students as `Demo_python_colab.ipynb`) | Week 1 demonstration and self-paced practice |
| `CA3-P2_Demo_Table_1.pdf` | Input parameters for the demonstration notebook | Week 1 |
| `Student_Material.ipynb` | Assessment notebook (distributed to students as `Assessment_python_colab.ipynb`) | Week 2 assessed class |
| `CA3-P2_Table_1_Groups_A-E.pdf` | Input parameters for the assessment notebook, one page per group (A–E) | Week 2 |
| `CA3Part2_Worksheet.pdf` | Worksheet with the five assessment questions (eight sub-items) | Week 2 |
| `CA3-P2_Worksheet_Marking_Rubric.pdf` | Scoring criteria for the closed-response and written discussion items | Marking |
| `Survey.pdf` | Post-task survey instrument with full response options | After the worksheet (optional) |
| `Example_Material.ipynb` | The demonstration notebook executed with the CA3-P2 Demo Table 1 parameters, showing the expected outputs of each task | Reference for instructors |
| `Discussion_Response_Examples.pdf` | Anonymised student responses to the three written discussion items (1.2, 2.2, 5.2) at each awarded rubric band, with the rationale for each band and a summary of common patterns and misconceptions | Reference for marking |
| `sample_data/` | Minimal example dataset: excerpts of the six sensor files, the floor plan and three Unsplash-licensed images, with instructions in `sample_data/README.md` | Running the notebooks independently |

Not included: student submissions, marks and survey responses (these are covered by the ethics approval, MUHREC Project ID 42113; the only student work included is the set of anonymised discussion responses in `Discussion_Response_Examples.pdf`), the full raw sensor record, the occupant and clothing images used in class, and the instructional videos. A minimal example dataset is provided instead in `sample_data/` (see below); the full sensor record is available from the authors on reasonable request. Image outputs in Tasks 3 and 4 have been cleared from `Example_Material.ipynb`; the posture labels produced in Task 3 are retained.

## Activity structure

| Task | Notebook output | Worksheet item(s) |
| --- | --- | --- |
| 1. Temporal analysis | Summary table and time-series plots of air velocity, air temperature and relative humidity for one sensor over one hour | 1.1 (closed-response), 1.2 (discussion) |
| 2. Spatial analysis | Heatmaps of the same three variables across the room at one timestamp | 2.1 (closed-response), 2.2 (discussion) |
| 3. Posture | MoveNet keypoints and a sitting/standing label for two occupant images | 3 (closed-response; judgement of model output) |
| 4. Clothing | Two pre-generated clothing-detection images | 4 (closed-response; judgement of model output) |
| 5. PMV | PMV time series for a standing and a seated occupant | 5.1 (closed-response), 5.2 (discussion) |

In each task, students edit only the marked parameters (time window, sensor ID, timestamp or image path) using the values in their input table. All other code is pre-configured.

## Running the notebooks

The notebooks were written for Google Colab and read data from a course Google Shared Drive:

```
/content/drive/Shareddrives/_Study Camp/HOBO/hobodata4/   # sensor CSV files, one per logger
/content/drive/Shareddrives/_Study Camp/HOBO/E2_Lec.png   # floor plan used as heatmap background
/content/drive/Shareddrives/_Study Camp/HOBO/img/         # occupant and clothing images
```

These paths are internal to the course and will not resolve elsewhere.

**Sample data.** The `sample_data/` folder contains a minimal dataset for running the notebooks independently: excerpts of the six sensor files covering the time windows in all input tables, the floor plan, and three Unsplash-licensed images (seated, standing and clothing). `sample_data/README.md` lists the paths to change and the sources and licences of the images. The pre-generated clothing-detection images used in the assessment are not included.

To run the notebooks with your own data, change `folder_path`, `floorplan_path` and the image paths, and update `sensor_positions`, `room_width` and `room_length` in Task 2.

Expected input format: one CSV file per logger, with the logger ID as the first word of the file name, and the columns `Date-Time (AEST)` (format `%m/%d/%Y %H:%M:%S`), `Air Velocity (ms)`, `Temperature (°C)`, `RH (%)` and `Light (lux)`.

## Software versions

The versions below are those recorded in student-executed notebooks during the class (October 2024). The notebooks install packages without pinning versions, so current Colab images will install newer releases.

| Component | Version |
| --- | --- |
| Python (Google Colab) | 3.10 |
| pythermalcomfort | 2.10.0 |
| TensorFlow | 2.17.0 |
| TensorFlow Hub | 0.16.1 |
| inference-sdk (Roboflow) | 0.22.2 |
| SciPy | 1.13.1 |
| Posture model | MoveNet SinglePose Lightning v4 (`https://tfhub.dev/google/movenet/singlepose/lightning/4`) |
| Clothing model | Roboflow Universe `clothing-detection-scn9m`, version 1 (`https://universe.roboflow.com/object-detection-bounding-box-fg9op/clothing-detection-scn9m/model/1`) |

With pythermalcomfort 3.0 or later, `from pythermalcomfort.models import pmv_ppd` raises an ImportError because the function was renamed. To run the notebooks today, replace the install cell in Task 5 with:

```
!pip install "pythermalcomfort<3.0.0"
```

`Example_Material.ipynb` was generated in December 2026 on Google Colab with this change and no other code changes, using Python 3.13, TensorFlow 2.22.0, TensorFlow Hub 0.16.1, inference-sdk 1.11.0 and SciPy 1.16.3.

## Technical details

### Sensor data

- Six HOBO MX1104 loggers (Onset Computer Corporation, USA), each with a T-DCI-F300-1A3 air-velocity sensor (Degree Controls, Inc., USA), recorded air velocity, air temperature, relative humidity and light every 10 seconds.
- All exercises use data from 20 August 2024. The demonstration uses 09:20:30–10:20:30; Groups A–E use consecutive one-hour windows from 10:20:30 to 15:20:30 (see the input tables).
- The notebooks use the raw 10-second readings. No averaging or smoothing is applied. Rows with any missing value in the three environmental variables are removed (`dropna`).
- The light (lux) column is displayed in the Task 1 table but is not used in any later step. Worksheet item 1.1 asks students to identify which of the four displayed variables influence thermal comfort.

### Heatmaps (Task 2)

- Sensor coordinates used for plotting, as defined in the notebook (`room_width = 13.8`, `room_length = 124.8`, in plot units):

  | Logger ID | x | y |
  | --- | --- | --- |
  | 21629560 | 0 | 0 |
  | 21629561 | 0 | 62.4 |
  | 21629562 | 0 | 124.8 |
  | 21629455 | 13.8 | 0 |
  | 21629456 | 13.8 | 62.4 |
  | 21629457 | 13.8 | 124.8 |

- The six loggers were placed along the two long sides of the room, three on each side. Their actual positions are shown on the floor plan in the heatmap outputs of `Example_Material.ipynb`. For plotting, the readings on each side are assigned to the two ends and the midpoint of that side, so the heatmaps show relative spatial patterns rather than an exact spatial distribution. Values are interpolated onto a 100 × 100 grid with `scipy.interpolate.griddata(..., method='linear')` using the six readings at the selected timestamp, and drawn with `matplotlib.contourf` using the `coolwarm` colour map (red = higher values).
- Because the plotting coordinates lie at the corners and the midpoints of the long sides, the interpolation covers the whole rectangle without extrapolation. All values away from the two long sides, including the centre of the room, are interpolated rather than measured.

### Posture detection (Task 3)

- MoveNet returns 17 keypoints as (y, x, confidence), normalised to the image.
- The rule takes index `[1]` of the hip, knee and ankle keypoints, averages the left and right sides, and compares the hip-to-knee distance with the knee-to-ankle distance: `standing` if hip-to-knee < knee-to-ankle, otherwise `seated`.
- Worksheet question 3 asks students to judge whether each detected label is correct.

### Clothing detection (Task 4)

- Students viewed two pre-generated detection images (`dress1.png`, `dress2.png`) produced in advance with the Roboflow model above. The Roboflow client cell is included, but its `api_url` and `api_key` are blank and no inference is run in class.
- In the pre-generated outputs, image 1 is labelled `dress` and `shoe`; image 2, which shows a dress, is labelled `shirt` and `skirt`.

### PMV calculation (Task 5)

- Function: `pythermalcomfort.models.pmv_ppd` (version 2.10.0), SI units.
- Inputs for each 10-second reading:

  | Argument | Value |
  | --- | --- |
  | `tdb` (air temperature, °C) | Measured air temperature |
  | `tr` (mean radiant temperature, °C) | Set equal to measured air temperature |
  | `vr` (relative air speed, m/s) | Measured air velocity, used directly |
  | `rh` (relative humidity, %) | Measured relative humidity |
  | `met` | 1.2 met (standing, relaxed) for `PMV_standing`; 1.0 met (seated, quiet) for `PMV_seated` |
  | `clo` | 0.5 clo (typical summer indoor clothing) in the assessment notebook; 1.0 clo (typical winter indoor clothing) in the demonstration notebook |
  | Other options | `limit_inputs=False`; defaults `wme=0`, `standard='ISO'`, `units='SI'`, `airspeed_control=True` |

- Both PMV series are computed for every student. The metabolic rate and clothing insulation are fixed values; they are not assigned from the Task 3 or Task 4 detection results. The detection tasks ask students to judge the model outputs, and the reference tables in Task 5 show how such outputs could inform `met` and `clo` in practice.
- With `limit_inputs=False`, PMV is returned even when inputs fall outside the applicability range of ISO 7730 and ASHRAE 55.

## Licence

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.

## Contact

Yuchen Liu (Yuchen.Liu1@monash.edu) and Jin Zhou (jenny.zhou@monash.edu), Monash University.
