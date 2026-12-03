# ELE456 lecture notes

[Download the lecture notes (PDF)](main.pdf)

## License and preparation

Copyright © 2026 Paolo Stegagno, to the extent copyright applies.
Unless otherwise noted, the notes, diagrams, and their LaTeX/TikZ sources are
licensed under [Creative Commons Attribution-NonCommercial 4.0 International
(CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).
You may share and adapt the material for noncommercial purposes with appropriate
attribution, a link to the license, and an indication of changes. Commercial
uses outside the license require separate permission from Paolo Stegagno.
See [LICENSE](LICENSE) for the full terms. The license does not restrict uses
that are otherwise permitted by law or material in the public domain.

Suggested attribution: Paolo Stegagno, *ELE456 Lecture Notes*, 2026,
CC BY-NC 4.0. Include a link to this repository when redistributing the notes.

These notes are prepared with AI assistance from Paolo Stegagno's lecture
transcripts and board material and reviewed by the instructor. Errors may
remain; please report suspected mistakes to help improve the notes.

## Contents

Chapters are organized by topic and may draw on more than one class.
Original inputs remain grouped by lecture under `lectures/`.
The first chapter combines the September 10, 2026
board image and transcript into a textbook-style chapter titled
"Introduction and linear algebra," with definitions and worked matrix examples.
Course logistics and recording references are excluded from the student notes.
Chapter 2, "Reference frames and planar rotations," develops coordinate
transformations with six editable TikZ figures and an additional exercise page.
Chapter 3, "Planar rigid transformations and homogeneous coordinates," adds
translation, homogeneous matrices, composition, and inversion, with four TikZ
figures and a page of exercises.
Chapter 4, "Three-dimensional rotations and orientation representations," develops
elementary spatial rotations, the intrinsic Z--Y--X convention, and angle
recovery, with vector diagrams, a practical unit-quaternion introduction from
lecture 05, and seven practice exercises.
Chapter 5, "Three-dimensional rigid transformations and pose," covers spatial
homogeneous transformations, inversion, numerical rounding, and pose, with
a vector diagram and seven exercises.
Chapter 6, "Robot systems and sensing," introduces sensing, actuation,
processing, and the robot--environment feedback loop using the end of lecture
05. Lecture 06 extends it with sensor classification, ADC conversion, gain, bias,
noise and calibration, ultrasound, infrared reflection, and planar laser
scanning. Five vector diagrams and seven exercises support the chapter,
including scan indexing and transformations from sensor to robot coordinates.
Chapter 7, "Cameras and perspective projection," covers grayscale and RGB
images, Bayer sampling, pinhole geometry, pixel coordinates, calibration,
depth ambiguity, and camera-to-world transformations. Five vector figures
and seven exercises accompany the worked projection example.
Chapter 8, "Motors, transmissions, and speed control," follows the actuation
chain through PWM, motor drivers, gearing, encoders, wheel-speed estimation,
and feedback. Five vector diagrams, two worked motion examples, and seven
exercises connect electrical commands to mechanical motion.
Chapter 9, "Differential-drive kinematics and odometry," combines two deliveries
of the October 8 lecture. It develops wheel/body velocity mappings, the unicycle
model, numerical integration, encoder updates, and odometry drift, with six
vector figures, worked examples, and seven exercises.
Chapter 10, "Robotic arms and direct kinematics," introduces links, revolute
and prismatic joints, configuration variables, transform chains, and direct
versus inverse kinematics. Lecture 11 extends it with the standard
Denavit--Hartenberg convention, common normals, signed parameter definitions,
the intermediate-frame derivation, and a procedure for building the forward
map. Lecture 12 adds special frame choices, complete planar RR and spatial
RRP examples, and a coaxial RP illustration. Eight vector figures and
twenty-one exercises support the chapter's geometric and matrix models.
Chapter 11, "Configuration and task spaces," draws on both deliveries of
lecture 13. It develops configuration and task coordinates, the RP forward
map, joint limits, reachable sets, and the meaning of configuration-space
obstacles. Four vector diagrams and seven exercises connect the coordinate
rectangle with the reachable annular sector.
Chapter 12, "Paths and trajectory timing," draws on both deliveries of
lecture 14. It distinguishes paths from trajectories, treats periodic joint
coordinates and sampled references, and develops trapezoidal and triangular
velocity profiles. Four vector diagrams, a worked timing example, and seven
exercises accompany the derivations.
Chapter 13, "Configuration-space obstacles and path planning," develops
the RP contact-boundary construction, obstacle enlargement for circular
robots, and generalized Voronoi roadmaps from both deliveries of lecture 15.
Lecture 16 extends it with graph representation, the complete weighted
Dijkstra example and its modified-goal counterexample, a brief introduction
to A*, and exact cell decomposition using a sweep line. Seven vector figures
and fourteen exercises accompany the chapter.

Chapter 14 introduces Python and ROS 2 nodes and topics from lecture 18.
Chapter 15, "Mobile robot position control," combines lectures 19 and 20:
feedback linearization, the offset control point, odometry subscription,
quaternion-to-yaw conversion, a complete controller, velocity limits, and
the axle-center variant. Chapter 16, "Mapping with a known robot pose,"
begins with lecture 21: scan transformations, occupancy grids, cell indices,
free-space evidence along rays, and the first scan-processing implementation.
The mapping code stops before grid allocation and updates, leaving room for
the following implementation lecture. Three new vector figures and seven
exercises support the chapter.

For correspondence with the classes, lecture 10 covers Sections 10.1--10.6;
lecture 11 covers Sections 10.7--10.10; lecture 12 covers Sections
10.11--10.13. Section 10.14 groups the exercises into arm kinematics,
DH fundamentals, and DH examples/special cases.
Lectures 13 and 14 correspond to Chapters 11 and 12, respectively.
Lecture 15 covers Sections 13.1--13.4; lecture 16 covers Sections 13.5--13.8.
Section 13.9 groups exercises by these two lectures.
Appendix A collects the rotation-conversion reference formulas, including
scalar-first unit quaternions and singular-case notes.

## Build

From this folder, run:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

The second pass resolves the table of contents and cross-references. The output
is `main.pdf`. A TeX distribution such as MiKTeX or TeX Live is required.
Alternatively, use `latexmk -pdf main.tex` if latexmk and its dependencies are installed.
On Overleaf, upload the project and select `main.tex` as the main document.

## Organization

- `main.tex`: title, contents, and chapter inclusion order.
- `preamble.tex`: shared formatting, packages, and notation.
- `chapters/lecture01.tex`: first lecture notes.
- `chapters/lecture02.tex`: second lecture notes.
- `chapters/lecture03.tex`: third lecture notes.
- `chapters/lecture04.tex`: Chapter 4, drawing on lectures 04 and 05.
- `chapters/lecture05.tex`: Chapter 5, spatial transformations and pose.
- `chapters/lecture06.tex`: Chapter 6, drawing on lectures 05 and 06.
- `chapters/lecture07.tex`: Chapter 7, cameras and perspective projection.
- `chapters/lecture08.tex`: Chapter 8, motors, transmissions, and speed control.
- `chapters/lecture09.tex`: Chapter 9, differential-drive kinematics and odometry.
- `chapters/lecture10.tex`: Chapter 10, robotic arms and direct kinematics.
- `chapters/lecture10-dh.tex`: DH sections of Chapter 10, sourced from lecture 11.
- `chapters/lecture10-dh-examples.tex`: special cases and worked DH examples from lecture 12.
- `chapters/lecture11.tex`: Chapter 11, configuration and task spaces, from lecture 13.
- `chapters/lecture12.tex`: Chapter 12, paths and trajectory timing, from lecture 14.
- `chapters/lecture13.tex`: Chapter 13, C-obstacles and path planning, from lecture 15.
- `chapters/lecture13-search.tex`: graph search and sweep-line sections from lecture 16.
- `chapters/lecture13-sampling.tex`: approximate decomposition, PRM, search trees,
  and motion primitives from lecture 17.
- `chapters/lecture14.tex`: Python essentials, ROS 2 nodes/topics, publisher,
  subscriber, and package execution from lecture 18.
- `figures/lecture14/`: modular robot architecture and publisher/subscriber flow.
- `chapters/lecture15.tex`: mobile robot position control, feedback linearization,
  and the preliminary velocity-command test from lecture 19 (two class sessions).
- `chapters/lecture15-implementation.tex`: odometry feedback, quaternion-to-yaw
  conversion, controller implementation, saturation, and the axle-center variant
  from lecture 20 (two class sessions).
- `figures/lecture15/`: offset control point, proportional feedback, and control loop.
- `chapters/lecture16.tex`: mapping with a known pose, occupancy grids, cell
  indexing, ray updates, and the initial scan-processing node from lecture 21.
- `figures/lecture16/`: scan transformation, grid coordinates, and free-space rays.
- `appendices/rotation-conversions.tex`: conversion reference adapted from the supplied handout.
- `figures/lecture02/`: vector diagrams drawn in TikZ and included by the chapter.
- `figures/lecture03/`: diagrams for affine and homogeneous transformations.
- `figures/lecture04/`: elementary rotations, angle sequence, and atan2 diagrams.
- `figures/lecture05/`: spatial coordinate-transformation diagram.
- `figures/lecture06/`: robot feedback, measurement errors, ultrasound, scan coverage, and polar-coordinate diagrams.
- `figures/lecture07/`: grayscale, Bayer sampling, pinhole, image-coordinate, and viewing-ray diagrams.
- `figures/lecture08/`: actuation chain, PWM, cylinder, transmission, and encoder diagrams.
- `figures/lecture09/`: drive geometry, motion cases, velocity projection, integration, sampling, and drift diagrams.
- `figures/lecture10/`: joint symbols, serial-chain topology, planar RR geometry, workspace, DH frame geometry, and RR/RRP/coaxial examples.
- `figures/lecture11/`: configuration descriptions, RP frames, mapped spaces, and path comparison.
- `figures/lecture12/`: periodic coordinates, joint interpolation, and motion profiles.
- `figures/lecture13/`: RP C-obstacles, obstacle enlargement, and Voronoi geometry/roadmap.
- `tools/generate_sampling_figures.py`: regenerates the six lecture 17 vector
  figures and checks their example paths, using only the Python standard library.
- `tools/generate_voronoi_figure.py`: regenerates the computed Voronoi figure
  using NumPy and SciPy. These are optional authoring dependencies; the normal
  LaTeX build uses the generated TikZ file directly.
- `chapters/lecture-template.tex`: starting point for future lectures.
- `lectures/`: original boards and transcripts (local only, excluded from Git).
- `editorial-notes.md`: source decisions and details requiring confirmation.

## Add a lecture

1. Put the next board material, transcript, and code in `lectures/22/`, then `23/`, etc.
2. Assign each topic to the appropriate chapter, extending an existing chapter
   when a class continues that topic. Record the source mapping in `editorial-notes.md`.
3. Extend the appropriate chapter when a topic continues. For new
   chapters, copy `chapters/lecture-template.tex` and use a descriptive title
   and unique labels. The `lectureNN.tex` filenames now identify chapter slots.
4. Include new chapters in `main.tex` before `\appendix`.
5. Build twice. Chapter, section, and equation numbering update automatically.

Use board images to resolve spoken matrix entries and the transcript to explain
the reasoning. Correct clear transcription errors, preserve the scope of the
lecture, and record unresolved ambiguities in `editorial-notes.md` rather than
inventing details. Write directly about the subject, without references to the
board, recording, or classroom discussion. Keep syllabus material and software
setup logistics out of the chapters.

Figures use TikZ (the PGF package), compiled directly by pdfLaTeX. They need
no external graphics editor or image conversion. World axes are black, robot
axes red, and sensor axes blue; every axis is also labeled explicitly.
