# Event-Based Camera Labs: Data Processing & Motion Compensation

Hands-on labs exploring event-based vision using the MVSEC dataset and eWiz library.

## Overview

Two complementary labs covering:
1. **Lab 1**: Event data loading, frame-based encoding, and temporal analysis
2. **Lab 2**: Motion compensation and optical flow estimation

## What are Event-Based Cameras?

Event-based cameras capture brightness changes asynchronously at the pixel level, not continuous frames. Each event contains:
- **Location** (x, y)
- **Timestamp** (t)
- **Polarity** (p): +1 or -1 for brightness increase/decrease

## Setup

### Installation
```bash
# Install eWiz library
# Follow: https://github.com/CIRS-Girona/ewiz

# Install dependencies
pip install numpy matplotlib opencv-python
```

### Dataset
- **MVSEC** (Multi-Vehicle Stereo Event Camera)
- DAVIS346B sensor (260×346 resolution)
- Download: [Indoor Flying 1 (eWiz format)](https://drive.google.com/drive/folders/1orzPdKZk1NNHhkuW2iA3bTpb11d5JSzg?usp=sharing)

## Lab 1: Event Data & Encoding

### Tasks
1. **Data Loading**: Render and visualize event sequences
2. **Frame Conversion**: Convert events to 5-frame sequences
3. **Temporal Analysis**: Compare 0.2s vs 1.0s windows

### Key Findings
- **Short sequences (0.2s)**: Higher event density, clearer motion, better for fast objects
- **Long sequences (1.0s)**: More dispersed events, comprehensive view, better for slow motion
- **Event count encoding**: Simple but loses timing precision and polarity dynamics


## Lab 2: Motion Compensation

### Concept
Motion compensation warps events to sharpen image details by estimating camera motion. It optimizes a loss function to increase event consistency and reduce variance.

### Tasks
1. **Standard Sequence**: Apply motion compensation to 10.0s-10.2s interval
2. **Temporal Impact**: Test short (0.15s) and long (3.2s) sequences
3. **Parameter Tuning**: Modify patch initialization scales

### Key Results

| Sequence | Duration | Loss | AEE | Quality |
|----------|----------|------|-----|---------|
| Standard | 0.2s | 2.95 | 8.79 | Good - sharp IWE, reasonable flow |
| Short | 0.15s | 8.00 | 60.70 | Poor - insufficient event data |
| Long | 3.2s | 1.31 | 17.79 | Better - more event data, clearer edges |
| Fine Init | 0.2s | 3.20 | 40.54 | Poor - noisy, lacks coarse-to-fine stability |

### Evaluation Metric: AEE
**Average Endpoint Error** measures Euclidean distance between predicted and ground truth optical flow, averaged over non-zero pixels. Lower = better.

### Performance Insights
- **Short sequences**: Insufficient events → poor convergence
- **Long sequences**: More event data → better motion estimation
- **Patch initialization**: Coarse-to-fine approach (scales 1-5) works best
- **Fine-only initialization** (scales 4-5): Unstable, noisy, poor performance

### Improvement Strategies
- Increase optimization iterations
- Use multi-scale optimization (coarse → fine)
- Add regularization to penalize noisy flow fields


### Applications
- High-speed tracking
- Low-latency robotics
- Optical flow estimation
- Autonomous navigation

## Resources
- [MVSEC Dataset](https://daniilidis-group.github.io/mvsec/)
- [eWiz Documentation](https://ewiz.readthedocs.io)
- [eWiz GitHub](https://github.com/CIRS-Girona/ewiz)

