# Multiscale Crowd Behaviour Analysis

### A Multiscale Unsupervised Crowd Behaviour Discovery and State-Transition Prediction Framework

An academic Computer Vision and Machine Learning project focused on analysing collective pedestrian behaviour through multiscale trajectory features, unsupervised behavioural discovery, and short-term state-transition forecasting using the MADRAS dataset.

---

## Overview

Understanding crowd behaviour requires more than analysing the speed or position of individual pedestrians. The interactions between nearby pedestrians and the collective movement patterns within larger spatial regions also play an important role.

This project develops a multiscale framework for discovering and analysing collective crowd behaviour using pedestrian trajectory data from the **MADRAS (Multi-Agent Dynamic Real-World Analysis of Situations) dataset**.

The framework combines three levels of behavioural information:

- **Individual-level features:** Pedestrian movement characteristics such as speed, velocity, heading, and acceleration.
- **Local-level features:** Neighbourhood interactions, local density, directional alignment, and movement coherence.
- **Regional-level features:** Aggregated crowd characteristics calculated over spatial grid cells.

The extracted features are used for unsupervised behavioural state discovery, temporal transition analysis, and short-term behavioural state forecasting.

The project also explores behavioural instability, spatial associations, and proxy-based early-warning indicators.

## Problem Statement

Traditional crowd analysis often relies on individual movement characteristics or aggregate measurements such as crowd density and average velocity.

However, these measurements alone may not fully capture the interactions and collective movement patterns that emerge within a crowd.

This project investigates whether combining individual movement, local pedestrian interactions, and regional crowd-level features can help identify recurring collective behavioural patterns and analyse how these patterns evolve over time.

## Objectives

- Analyse and preprocess pedestrian trajectory data.
- Extract individual, local-interaction, and regional movement features.
- Develop a multiscale representation of collective crowd behaviour.
- Discover recurring behavioural states using unsupervised clustering.
- Evaluate behavioural consistency across multiple video sequences.
- Analyse temporal transitions between discovered behavioural states.
- Forecast future behavioural states using machine learning models.
- Compare forecasting performance against a persistence baseline.
- Explore behavioural instability and proxy-based early-warning indicators.

## Dataset

**MADRAS – Multi-Agent Dynamic Real-World Analysis of Situations**

The project uses pedestrian trajectory recordings from the MADRAS dataset.

Dataset source: [MADRAS Dataset – Zenodo](https://zenodo.org/records/13830435)

### Dataset Statistics

| Parameter | Details |
|---|---|
| Dataset | MADRAS |
| Sequences analysed | 9 TopView sequences |
| Video frame rate | 30 FPS |
| Collective regional records | 513,725 |
| Feature columns | 24 |
| Spatial grid | 10 × 6 |
| Grid-cell dimensions | 1 m × 1 m |
| Sequence-frame combinations | 41,018 |

The dataset contains pedestrian identities, frame information, timestamps, and spatial coordinates.

**Note:** The original dataset is not included in this repository and must be obtained separately from its official source.

## Methodology

The proposed framework follows a multistage processing and analysis pipeline.

### 1. Trajectory Preprocessing and Movement Analysis

Raw pedestrian trajectories are processed to analyse individual movement characteristics.

Key operations include:

- Trajectory sorting and continuity analysis.
- Displacement calculation.
- Speed and heading estimation.
- Acceleration calculation.
- Trajectory segmentation.
- Savitzky–Golay smoothing.
- Trajectory-quality checks.

### 2. Multiscale Feature Engineering

The framework extracts features at three spatial scales.

**Individual-Level Features**

Describe the movement of individual pedestrians.

- Position coordinates.
- Velocity components.
- Speed.
- Heading.
- Acceleration.

**Local-Level Features**

Capture interactions within a 2-metre neighbourhood around each pedestrian.

- Neighbour count.
- Local density.
- Neighbourhood mean speed.
- Speed variation.
- Local flow coherence.
- Directional disagreement.
- Focal-neighbour alignment.

Spatial neighbourhood queries are performed using KD-tree structures.

**Regional-Level Features**

Pedestrian observations are aggregated into a 10 × 6 spatial grid with 1 m × 1 m cells.

Regional measurements include:

- Pedestrian count.
- Regional density.
- Mean speed.
- Velocity components.
- Regional flow speed.
- Flow coherence.
- Directional disagreement.
- Aggregated local interaction measurements.

The final collective regional feature dataset contains 513,725 records and 24 columns.

### 3. Unsupervised Behaviour Discovery

Unsupervised clustering is applied to the extracted collective regional features to identify recurring behavioural patterns without relying on manually assigned behavioural labels.

The final analysis identifies two relative behavioural profiles:

| Behavioural State | Interpretation |
|---|---|
| Faster / More-Aligned | Relatively higher movement speed and stronger directional alignment |
| Slower / Less-Aligned | Relatively lower movement speed and weaker directional alignment |

These are statistical descriptions of the extracted features and should not be interpreted as direct safety or danger classifications.

### 4. Cross-Sequence Evaluation

Leave-One-Sequence-Out (LOSO) evaluation is used to examine the consistency of discovered behavioural patterns across different recordings.

Cluster-label canonicalisation is also performed to maintain consistent interpretations of behavioural states across sequences.

### 5. State-Transition Analysis and Forecasting

The temporal evolution of discovered behavioural states is analysed through state-transition modelling.

Future behavioural states are forecast at multiple time horizons using:

- Logistic Regression
- Random Forest

Both models are compared against a persistence baseline to evaluate whether machine learning provides improvements over simply retaining the current behavioural state.

### 6. Instability and Early-Warning Analysis

Additional research extensions investigate:

- Composite behavioural instability modelling.
- Feature-removal sensitivity analysis.
- Spatial associations between neighbouring regions.
- Proxy-defined congestion-like event identification.
- Cross-sequence early-warning evaluation.
- Warning-to-event matching and lead-time analysis.

These extensions are exploratory and do not establish validated real-world bottleneck prediction.

## System Architecture

The overall framework can be represented as follows:

```text
           MADRAS Dataset
                 |
                 v
       Trajectory Inspection
                 |
                 v
       Trajectory Preprocessing
                 |
                 v
       Movement Feature Extraction
                 |
                 v
       Multiscale Feature Engineering
                 |
       +---------+---------+
       |         |         |
       v         v         v
   Individual  Local   Regional
   Features  Features  Features
       |         |         |
       +---------+---------+
                 |
                 v
       Collective Regional Dataset
                 |
                 v
       Unsupervised Clustering
                 |
                 v
       Behavioural State Discovery
                 |
                 v
       Cross-Sequence Evaluation
                 |
                 v
       Temporal State Transitions
                 |
                 v
       Future-State Forecasting
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Persistence  Logistic  Random
     Baseline   Regression Forest
                 |
                 v
        Comparative Evaluation
                 |
                 v
       Research Extensions
                 |
       +---------+----------+
       |         |          |
       v         v          v
   Instability  Spatial   Early-Warning
    Analysis   Analysis    Evaluation
```

## Key Results

### Dataset and Feature Engineering

- 9 TopView sequences processed.
- 513,725 collective regional observations generated.
- 24 feature columns.
- 41,018 sequence-frame combinations.
- Regional aggregation performed using a 1 m × 1 m grid.

### Behaviour Discovery

Two recurring relative behavioural profiles were identified:

- Faster / More-Aligned
- Slower / Less-Aligned

The profiles were examined using movement speed, regional flow speed, directional disagreement, local flow coherence, and focal alignment.

### State-Transition Forecasting

Forecasting was evaluated at four horizons:

| Frames Ahead | Approximate Time |
|---|---|
| 1 frame | 0.033 seconds |
| 5 frames | 0.167 seconds |
| 15 frames | 0.5 seconds |
| 30 frames | 1 second |

Logistic Regression and Random Forest were compared against a persistence baseline using:

- Accuracy
- Balanced Accuracy
- Macro-F1 Score

The 1-second forecasting experiment achieved a Random Forest accuracy of 89.60%.

### Exploratory Early-Warning Evaluation

The Leave-One-Sequence-Out evaluation produced the following pooled results:

| Metric | Result |
|---|---:|
| Proxy-defined events | 775 |
| Events with matched warnings | 156 |
| Event detection rate | 20.13% |
| Warning precision | 9.08% |
| Mean warning lead time | 0.299 seconds |
| Median warning lead time | 0.233 seconds |

These results represent exploratory evaluation against proxy-defined congestion-like events, not independently verified bottleneck events.

## Repository Structure

```text
multiscale-crowd-behaviour-analysis/
│
├── behaviour_discovery/
│
├── preprocessing/
│   ├── analyze_movement_multi.py
│   └── preprocess_motion_multi.py
│
├── features/
│   ├── extract_local_features_multi.py
│   └── extract_regional_features_multi.py
│
├── transition_prediction/
│
├── evaluation/
│   ├── run_final_integrated_analysis.py
│   ├── canonicalize_loso_clusters.py
│   ├── run_multiscale_ablation.py
│   ├── validate_multisequence_features.py
│   ├── inspect_all_topview_sequences.py
│   ├── run_multisequence_geometry_analysis.py
│   ├── run_research_extensions.py
│   ├── run_loso_instability_transfer.py
│   ├── run_instability_sensitivity.py
│   ├── run_spatial_matched_analysis.py
│   └── run_spatial_block_matched.py
│
├── visualizations/
│
├── results/
│
├── app.py
├── requirements.txt
└── README.md
```

*The structure above represents the principal project components. Refer to the repository for the complete file inventory.*

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn |
| Spatial Analysis | SciPy |
| Trajectory Processing | Savitzky–Golay Filtering |
| Data Visualisation | Matplotlib, Seaborn |
| Development Tools | Jupyter Notebook, Git, VS Code |

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/multiscale-crowd-behaviour-analysis.git

cd multiscale-crowd-behaviour-analysis
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the dataset

Download the MADRAS pedestrian trajectory dataset from:

https://zenodo.org/records/13830435

Place the required trajectory and geometry files in the directory structure expected by the processing scripts.

**Note:** Some scripts use project-specific input and output paths. Update these paths according to your local dataset and repository organisation before execution.

## Execution Workflow

The general execution sequence is:

1. Inspect the input trajectory data.
2. Run movement analysis and trajectory preprocessing.
3. Generate smoothed movement features.
4. Extract local neighbourhood features.
5. Generate regional collective features.
6. Validate the extracted features.
7. Perform unsupervised behavioural clustering.
8. Execute cross-sequence clustering evaluation.
9. Analyse state transitions and perform future-state forecasting.
10. Run instability, spatial association, geometry, and early-warning experiments.

Individual scripts may depend on intermediate CSV files generated by earlier stages. Follow their configured input and output paths.

## Limitations

- The discovered behavioural states do not have independent human-annotated ground-truth labels.
- The two behavioural states represent relative statistical patterns rather than established safety categories.
- Centred Savitzky–Golay smoothing can incorporate future observations into features used for forecasting. Consequently, the current forecasting evaluation is offline and not strictly causal.
- Proxy-defined congestion-like events are not equivalent to independently verified bottleneck events.
- Early-warning performance is limited and requires further investigation.
- Spatial and geometry associations are observational and do not establish causality.
- Real-time deployment and operational crowd-safety performance have not been validated.

## Future Work

- Implement causal trajectory smoothing and strictly past-only feature extraction.
- Improve behavioural-state validation using independently annotated data.
- Explore alternative clustering and temporal modelling approaches.
- Investigate LSTM, GRU, temporal convolution, and transformer-based forecasting methods.
- Improve early-warning coverage and precision.
- Validate against independently annotated congestion and bottleneck events.
- Explore spatial-temporal graph representations.
- Investigate real-time processing after rigorous prospective evaluation.

## Team Contributions

This project was developed collaboratively as part of an academic Computer Vision project.

**Member 1 – Sai Preeti**

Data Processing & Multiscale Feature Engineering

- MADRAS dataset inspection and trajectory preprocessing.
- Individual movement analysis.
- Local neighbourhood feature extraction.
- Regional feature engineering using spatial grids.
- Geometry-based analysis.

**Member 2 – Dishi Sharma**

Unsupervised Behaviour Discovery & Forecasting

- Behavioural clustering and state discovery.
- Cross-sequence clustering evaluation.
- Cluster-label canonicalisation.
- Temporal state-transition analysis.
- Logistic Regression and Random Forest forecasting.

**Member 3 – Josheni K S**

Instability Modelling & Early-Warning Evaluation

- Composite instability index development.
- Feature sensitivity analysis.
- Spatial association analysis.
- Proxy-defined event identification.
- Cross-sequence early-warning evaluation.

## Acknowledgements

We acknowledge the MADRAS dataset creators for providing the pedestrian trajectory data used in this study.

This work was carried out collaboratively as an academic project. The original team implementation and research contributions are acknowledged.

Original collaborative project repository:  
https://github.com/JosheniKS23/MADRAS-Crowd-Behaviour-Analysis

## References

- Dufour, O. et al. (2025). *Dense Crowd Dynamics and Pedestrian Trajectories: A Multiscale Field Dataset from the Festival of Lights in Lyon.* Scientific Data, 12, 718. https://doi.org/10.1038/s41597-025-04732-3
- MADRAS Pedestrian Trajectory Dataset: https://zenodo.org/records/13830435

---

**Project Type:** Academic Computer Vision & Machine Learning Research Project

**Focus Areas:** Crowd Behaviour Analysis | Multiscale Feature Engineering | Unsupervised Learning | Spatial Analysis | State-Transition Forecasting
