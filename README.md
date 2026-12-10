# BTIL — Basketball Tactical Intelligence Lab

**Details Win Games.**  
Analytics Cup 2.0 · Basketball · USA  
Diego Turconi

## Why BTIL?

Basketball games can be decided by just a few points. Small tactical or strategic details can contribute to that difference, but identifying them across many games demands considerable time and expertise.

My question is: **How can complex tracking data become an open platform that allows people to explore, visualize and inform tactical decisions from multiple perspectives?**

BTIL connects sports knowledge, data engineering, spatial geometry, visual analysis and data science. I prioritized a reliable analytical foundation before building the interactive interface, so that the presentation layer can evolve without losing the logic behind the analysis.

## From data to tactical understanding

The notebook processes the official SkillCorner competition data: tracking coordinates, dynamic events and game metadata. It synchronizes events and frames, identifies offensive and defensive roles, normalizes spatial orientation, links shots to preceding screens and checks the consistency of the resulting datasets.

Basketball offers many avenues for analysis, including transition offense, possessions without screens and other tactical actions. I chose the pick-and-roll as the first in-depth application. Rather than treating every screen as equivalent, BTIL lets users examine different combinations of ball handlers, screeners, defensive responses, movements and observed outcomes.

The interface provides four connected views:

- **Team Overview:** team-level offensive and defensive indicators.
- **Offensive Analysis:** shot distribution, temporal association with screens and offensive partnerships.
- **Pick & Roll:** offensive pairs, defensive coverage, matchup exploration and a tactical matrix.
- **Tactical Replay:** reconstructed player movements, frame-by-frame inspection and generated video based on tracking data, not external broadcast footage.

Coaches, analysts and other basketball stakeholders can navigate these views without writing code.

## What the analysis shows

The sample includes ten games, 823 picks in the tracking dataset, 741 complete pre-screen dynamic observations and 609 associated shots. These are different analytical samples, not interchangeable counts of possessions.

One example illustrates the approach: when comparing Over and Under, the ball handler's assigned defender was closer at the screen in all ten games on average within each game. The mean between-game difference was approximately 0.72 metres. However, differences in observed shot conversion between the main coverages remained uncertain. This is descriptive evidence, not a causal ranking of defensive strategies.

I also explored classification models for shot conversion and regression models for shot quality, using tactical and spatial information. Predictive evaluation held out games rather than randomly mixing shots from the same game. The tested models did not consistently improve on their corresponding baselines. The demonstrated contribution is therefore descriptive and tactical; larger datasets would enable further predictive research.

## Reproduce the project

Validated development environment: Python 3.11.9, Windows, VS Code with Jupyter support. Install FFmpeg and make it available on PATH. Use the pinned Python dependencies in `requirements.txt`.

From the BTIL repository directory:

```bash
python -m venv .venv
```

Activate it:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

```bash
python -m pip install -r requirements.txt
ffmpeg -version
```

Use only the official competition dataset obtained from [SkillCorner's basketball open-data repository](https://github.com/SkillCorner/opendata-basketball). Obtain the same ten-game sample used here, including the actual Git LFS tracking files, not pointer files. By default, organize the folders as:

```text
parent/
  basketball-tactical-intelligence/
    notebooks/BTIL_Production.ipynb
    requirements.txt
  opendata-basketball/
    data/matches/<gameId>/
```

Alternatively, set the `BTIL_DATA_DIR` environment variable to the absolute directory containing `matches/` before starting the notebook kernel. Each game folder requires its game metadata, dynamic events and compressed tracking files.

Open `notebooks/BTIL_Production.ipynb`, select the new environment as the kernel, restart it and run all cells in order. Use an interactive Jupyter-compatible front end with widget support. The final smoke test should report **12/12** passed checks. Inspect the dashboard, select a team, explore a matchup and verify both replay modes. The reference sample has fixed IDs and dataset-specific orientation corrections, so substituting other games requires adaptation. SkillCorner documents spatial coordinates in feet; BTIL converts distances to metres. Physical calibration was not independently verified.

Generated reports and outputs stay local and are not included in this repository.

## Impact and future work

A manual workflow might require roughly ten seconds to review a screen and another minute to tag it. Across hundreds of screens, automating the organization and reconstruction of plays could free hours for interpretation. This is an illustrative assumption, not a measured time-saving study.

The same analytical workflow can be extended from ten games to larger collections without manually recoding every play, although computational time will grow. Future work includes broader tactical actions, additional context, more robust out-of-sample evaluation and further interface refinements.

The goal is to make tactical analysis accessible, reproducible and extensible for the basketball community.

## Credits and license

Data: SkillCorner. See its [data documentation](https://github.com/SkillCorner/opendata-basketball/tree/main/docs) for definitions and coordinate conventions. The dataset is not redistributed here. BTIL's original code and documentation are released under the MIT license; third-party dependencies and data retain their own terms. See `LICENSE.md`.
