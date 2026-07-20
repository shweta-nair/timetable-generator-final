# Timetable Generator
Automated timetable generation with a CP-SAT-based scheduling engine.

## Setup
pip install -r requirements.txt
python app.py

## Data
timetable.db ships pre-populated (synthetic data) so you don't need to
rebuild the schema. To reload from source spreadsheets: python import_csv.py
