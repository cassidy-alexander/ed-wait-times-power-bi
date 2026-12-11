# Emergency Department Wait Times

A Power BI portfolio project examining patient flow and
door-to-provider wait times across four fictional emergency departments.

## Project status

Data preparation and validation complete. Power BI report in progress.

## Data

The dataset contains 11,200 synthetic ED visits from 2025.
All patients, physicians, supervisors, and locations are fictional.

## Run the data preparation

1. Install the packages in `requirements.txt`.
2. Open `prepare_ed_data.ipynb` from the repository folder.
3. Restart the kernel and run all cells.
4. Review `quality/data_quality_report.csv`.
5. Use the tables in `processed/` for the Power BI model.

## Tables

- `ed_visits.csv`: encounters and calculated patient-flow fields
- `patients.csv`: synthetic patient details
- `physicians.csv`: physician details and supervisor IDs
- `supervisors.csv`: ED medical directors