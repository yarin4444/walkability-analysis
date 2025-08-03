# Walkability: Sense and Analyze

This repository supports the thesis "Walkability: Sense and Analyze", part of the national study on smart mobility in the automated and connected era (WIT² Index).

## 📦 Structure

- `/data`: Raw sensor files (`.mat`, `.csv`)
- `/video`: Raw GoPro videos
- `/sensors`: Code for processing and analyzing sensor data (IMU, GPS, etc.)
- `/video_tools`: Tools for extracting frames, syncing with sensor logs
- `/analysis`: Graphs and result outputs
- `/notebooks`: Jupyter notebooks for exploratory analysis

## 🚀 Getting Started

1. Clone the repository
2. Set up Python environment:
   ```bash
   pip install -r requirements.txt
   ```
3. Use Jupyter for initial exploration or `main.py` to run the full pipeline.

## 🔍 Goals

- Analyze pedestrian walkability via wearable sensor data and video footage
- Extract key mobility indicators: speed, acceleration, environmental stress
- Sync data from iPhone + GoPro for spatial-temporal analysis

## 📚 Requirements

See `requirements.txt` for Python packages used.

## 🎓 Author

Yarin Hausler  
Master's in Mechatronics Engineering  
BG University
