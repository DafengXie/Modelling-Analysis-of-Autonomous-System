Three-Dimensional Minimum Interception Time
Course: MCG5138 – Modelling & Analysis for Autonomous Systems  
University: University of Ottawa  
Term: Fall 2026

Project overview
This project investigates three-dimensional relative motion and minimum encounter time using an analytical velocity phase-space framework. The accompanying Python notebook provides a numerical illustration of motion under uniform gravity, prescribed release delays, geometric sensing feasibility, and probabilistic identification using a Markov model.
The example considers three identical targets with coincident initial positions and velocities. Their trajectories therefore overlap. Identification is represented by a specified separation threshold rather than physical contact.
Project file
`MCG5138_project_codes_V5.ipynb` — Jupyter Notebook containing the mathematical calculations, numerical outputs, figures, animation and consistency checks.
Software requirements
Python 3 (the supplied notebook metadata specifies Python 3.13.5)
Jupyter Notebook, JupyterLab or Google Colab
NumPy
Matplotlib
IPython
FFmpeg with H.264 encoding support (optional, for MP4 export)
The Python libraries can be installed using:
```bash
pip install numpy matplotlib ipython notebook
```
FFmpeg is a separate system dependency and must be available to Matplotlib for video export.
Notebook organization
Section	Description
Problem inputs	Defines the numerical scenario and validates the input values.
1. Target motion	Calculates position, velocity, endpoint, travel duration, peak altitude and initial separation.
2. Sensing chances and total sensing time	Contains the deterministic relative-motion and timing analysis used in the project.
3. Probability of sensing every target	Introduces the assumed independent-observation probability model.
4. Markov transition matrix	Represents the number of identified targets as discrete states and evaluates the probability distribution.
5. Plots of this simulation	Presents the calculated motion and numerical results graphically.
6. Playback	Provides a Matplotlib animation displayed using HTML, with an optional MP4 export cell.
7. Checks against the same inputs	Contains assertions for consistency of the numerical results and probability calculations.
Target-motion inputs and conventions
Positions are expressed in metres, velocities in metres per second, acceleration in metres per second squared and time in seconds. The positive z-axis points upward.
The target endpoint is not determined by a hard-coded travel duration. The notebook supports two endpoint definitions: a specified elevation on the descending trajectory, or specified Cartesian coordinates that must lie on the trajectory. An inconsistent endpoint produces an error.
The three targets share the same mathematical trajectory. Some three-dimensional figures use adjusted display proportions for readability; these do not change the underlying physical coordinates.
Visualization and animation
The notebook includes three-dimensional geometry, horizontal plan and altitude views, timing and separation graphs, process snapshots, and a Markov probability plot. The animation is displayed within the notebook using IPython HTML. The optional video export cell writes `Dorado_animation.mp4` to the working directory when FFmpeg is available.
Modelling assumptions and limitations
Objects are represented as idealized point particles with known initial conditions.
Gravity is uniform and constant; identical gravitational acceleration cancels in relative motion during common motion.
Aerodynamic drag, propulsion dynamics, heading-rate limits, obstacles and measurement errors are not represented.
The Dorado speed parameter in the free-flight formulation is an initial speed at release, not a constant instantaneous speed under gravity.
Identification probabilities are assumed rather than experimentally measured. The Markov model assumes independent observations and an absorbing identified state for each target.
Numerical minima obtained from a sampled grid are resolution-dependent, not proof of a continuous global optimum.
The notebook is an idealized academic model and is not validated for operational use.
Verification
The supplied notebook contains saved outputs reporting that its consistency checks passed. These checks cover endpoint consistency, trajectory/contact consistency, normalization of Markov probabilities, and agreement between the Markov result and the direct probability expression. This README documents the supplied V5 notebook; its calculations have not been independently rerun as part of preparing this documentation.
