# Drivers and Zones – INFO-H600 project

PySpark pipeline that assigns 4 million GPS positions of drivers in Lima (Peru) to 51 city zones
using the ray casting point-in-polygon algorithm, then analyses driver activity.

## Questions answered
- **Exercise 1:** the 10 zones visited by the most distinct drivers
- **Exercise 2:** positions outside every zone, activity per hour, busiest hour per zone,
  distance and speed per driver
- How Spark parallelises each step (broadcast join, two-phase aggregation, grid index)

## Main results
| Rank | Zone | Distinct drivers |
|------|------|------------------|
| 1 | 22 | 10 823 (73.9 %) |
| 2 | 21 | 8 039 (54.9 %) |
| 3 | 14 | 4 150 (28.3 %) |

Full results and discussion: [report](report/INFO-H600_Drivers_and_Zones_report.pdf)

## Repository structure
- `notebooks/` – commented Jupyter notebook
- `data/` – `drivers.csv` (GPS positions, via Git LFS) and `zones.json` (zone polygons)
- `report/` – project report (PDF)
- `docs/` – project announcement

## How to run
```bash
git lfs install
git clone https://github.com/<your-username>/info-h600-drivers-zones.git
cd info-h600-drivers-zones
pip install -r requirements.txt
jupyter notebook notebooks/final_project.ipynb
```
Java 17 or 21 is required by Spark. The notebook also runs in Google Colab.

### Notebook path change
The notebook sits in `notebooks/`, one folder away from `data/`. When running it locally, make sure
the line `DATA_DIR` in Step 2 points to the data folder:

```python
DATA_DIR = "../data"
```

In Google Colab, the notebook reads the files from Google Drive instead
(`/content/drive/MyDrive/info-h600/data`).

## Tech stack
Python · PySpark · Spark SQL · Jupyter
